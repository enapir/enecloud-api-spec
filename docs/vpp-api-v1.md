# ENECloud EMS VPP API 説明書

**バージョン**: 1.5
**ステータス**: **正式版（Released）**
**最終更新日**: 2026年11月23日
**作成者**: 株式会社ナピル ソリューション事業部 EMS開発担当
**ライセンス**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — 出典表示のもと、引用・再配布・本仕様に準拠した実装が可能です。
**OpenAPI 定義**: <a href="../openapi/vpp-openapi-v1.yaml" download="vpp-openapi-v1.yaml"><code>vpp-openapi-v1.yaml</code></a>（ダウンロード）

> ### 本書の位置づけ
>
> 本書は **VPP API v1**（パスプレフィックス `/v1/vpp/{vpp_id}/`）の仕様です。
> 本 API は、複数の物理 EMS（1 VPP あたり最大 100 メンバー）を **1 つの VPP（仮想発電所）** として束ね、アグリゲーターが単一インターフェースで一括制御・計測できるようにします。
> 物理 EMS API [v2](ems-openapi-v2.md) と一体で運用する前提です（**VPP v1.5 ↔ 物理 EMS v2.3**）。
>
> アグリゲーターのデータ取得（監視・精算）は **VPP API のみで完結** します（v1.3 原則）。

---

## 目次

1. [概要](#1-概要)
   - 1.1 [VPP（Virtual Power Plant）の目的](#11-vppvirtual-power-plantの目的)
   - 1.2 [アグリゲーター向け推奨パターン](#12-アグリゲーター向け推奨パターン)
   - 1.3 [電力分配の基本動作](#13-電力分配の基本動作)
   - 1.4 [用語・フィールド対応表（VPP API ⇔ 物理 EMS API）](#14-用語フィールド対応表vpp-api--物理-ems-api)
2. [基本情報](#2-基本情報)
   - 2.1 [Base URL](#21-base-url)
   - 2.2 [認証](#22-認証)
   - 2.3 [電力種別・データ形式](#23-電力種別データ形式)
   - 2.4 [レートリミット](#24-レートリミット)
3. [API 一覧](#3-api-一覧)
4. [メンバー管理 API](#4-メンバー管理-api)
   - 4.1 [GET `/members`（一覧取得）](#41-get-members一覧取得)
   - 4.2 [POST `/members`（登録）](#42-post-members登録)
   - 4.3 [POST `/members/{ems_id}`（パラメータ更新）](#43-post-membersems_idパラメータ更新)
   - 4.4 [DELETE `/members/{ems_id}`（削除）](#44-delete-membersems_id削除)
5. [リアルタイム状態取得 `/status` `/status/details`](#5-リアルタイム状態取得-status-statusdetails)
6. [有効電力制御 `/control/active_power`](#6-有効電力制御-controlactive_power)
   - 6.1 [baseline_kw について](#61-baseline_kw-について)
7. [スケジュール管理 API](#7-スケジュール管理-api)
   - 7.1 [GET `/control/active_power/schedules`（一覧取得）](#71-get-controlactive_powerschedules一覧取得)
   - 7.2 [DELETE `/control/active_power/schedules`（削除）](#72-delete-controlactive_powerschedules削除)
8. [履歴 API](#8-履歴-api)
   - 8.1 [POST `/measurements/active_power`（瞬時電力履歴）](#81-post-measurementsactive_power瞬時電力履歴)
   - 8.2 [POST `/measurements/energy`（電力量履歴）](#82-post-measurementsenergy電力量履歴)
9. [エラーコード体系](#9-エラーコード体系)
10. [パラメータ範囲仕様](#10-パラメータ範囲仕様)
11. [市場別利用フロー（参考）](#11-市場別利用フロー参考)
12. [変更履歴](#12-変更履歴)

---

## 1. 概要

### 1.1 VPP（Virtual Power Plant）の目的

本 API は、複数の物理 EMS（蓄電池・発電所など）を **1 つの VPP（仮想発電所）** として束ね、  
VPP アグリゲーターが単一インターフェースで一括制御できる API です。

> **VPP は API 上で物理 EMS と同じ形をしています**: VPP API は物理 EMS API と**同じ JSON 構造・同じフィールド名**を採用するため（[§1.4 用語・フィールド対応表](#14-用語フィールド対応表vpp-api--物理-ems-api)）、クライアントは VPP を 1 台の EMS と同じ要領で扱えます。差分は members 関連フィールドの有無のみです。

```mermaid
graph TB
    AGG[アグリゲーター]
    VPP["VPP（仮想発電所）"]
    A["物理 EMS-A<br/>battery"]
    B["物理 EMS-B<br/>generator"]
    C["物理 EMS-C<br/>consumer"]

    AGG -->|VPP API| VPP
    VPP --> A
    VPP --> B
    VPP --> C
```

### 1.2 アグリゲーター向け推奨パターン

> **アグリゲーターは VPP API を唯一のインターフェースとして使用することを推奨**。物理 EMS が 1 台のみの場合も、VPP に 1 メンバーとして登録することで以下のメリットが得られる:
> - **API 表面の統一**: VPP API は EMS API と**同じ JSON 構造・同じフィールド名**を採用し、差分は **members 関連フィールド**（`vpp_id` / `members[]` / `member_baselines[]` / `uncovered_kw`）の有無のみ。電力系の値フィールド（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `fcr_response_kw` / `compound_breakdown` / `import_*_available` / `export_*_available` 等）は両 API で完全同名（[§1.4 用語・フィールド対応表](#14-用語フィールド対応表vpp-api--物理-ems-api)参照）
> - **将来の拡張性**: 1 台 → 複数台への移行時、クライアント実装の変更不要（VPP にメンバー追加するのみ）
> - **役割分離の明確化**: VPP = アグリゲーターの境界 / 物理 EMS = 個別リソースの境界
>
> 物理 EMS API（[`ems-openapi-v2.md`](ems-openapi-v2.md)）はリソース側（EMS 制御装置）から見たインターフェースで、**`consumer` メンバーと consumer component を含む `multi_component` メンバーの DR ベースライン値（30 分粒度、連系点の受電の基準値）を `/baseline` で登録・取得する場合**（[EMS §9.6](ems-openapi-v2.md#96-ベースライン管理-baseline)）、**`/specifications` で仕様情報を参照する場合**、および **VPP 配信済みのスケジュールを参照する場合**（`GET /control/active_power/schedules`）にアグリゲーターが直接呼び出す。EMS 運用担当による保守・診断でも直接呼び出す。VPP 配下メンバーへの市場応動・運用指令は、VPP API 経由でのみ行う（下記）。
>
> **VPP 配下メンバーへの直接指令の禁止**: VPP で登録するスケジュールと、物理 EMS API へ直接登録するスケジュールは併存できない。VPP に登録中のメンバーの物理 EMS API へ直接 `/control/active_power` を POST した場合と、`/control/active_power/schedules` を DELETE した場合は、物理 EMS が 409 `managed_by_vpp` で拒否する（物理 EMS API [§9.4](ems-openapi-v2.md#vpp-に登録中の-ems-への直接の指令)。VPP API からの配信・取り消しだけを受け付ける）。メンバーの物理 EMS 上のスケジュールは、VPP が配信したものだけになる。VPP 配下メンバーへの直接呼び出しは `/baseline` 登録・取得・`/specifications` 参照・スケジュール参照・保守診断に限定すること。メンバー登録の時点で物理 EMS 上に残っているスケジュールは、VPP が取り消す（[§4.2](#42-post-members登録)）。VPP から削除した後の物理 EMS には、直接登録できる。配信結果の確認は、VPP `/status/details` の `members[].active_power.dispatched_delta_kw` と指令値の照合、または当該メンバーの物理 EMS API `GET /control/active_power/schedules` で行う。

**EMS が 1 台のみの場合の VPP 登録例**:

```json
// EMS 運用担当が事前登録（VPP に 1 メンバー）
{
  "vpp_id": "vpp_abc123...",
  "members": [{
    "ems_id": "a1b2c3d4e5f6789012345678901234ab",
    "label": "蓄電所1号",
    "resource_type": "battery",
    "allocation_weight": 100.0
  }]
}
```

アグリゲーターはこの VPP を介して FCR・調整力・JEPX 応動を実施。`allocation_weight: 100.0` で唯一のメンバーに全量配分される。

### 1.3 電力分配の基本動作

VPPは登録された全メンバーを常時分配対象とする。

```
各EMSへの delta_kw(i) = delta_kw × (weight_i / Σweight_in_service_weight_gt0)
```

- `in_service` かつ `allocation_weight>0` のメンバーを `allocation_weight` に従って自動按分
- メンバーが `out_of_service` になった場合、残りの `in_service` かつ `weight>0` のメンバーで自動再按分
- 60秒周期で各EMS の運転計画（物理 EMS APIで管理）を参照し再按分

> 運転計画（30分刻みのin/out_of_service・baseline）は物理 EMS APIで1台ずつ管理する。VPP APIは運転計画エンドポイントを持たない。
>
> **60秒周期再按分の適用範囲**: 再按分の対象は**メンバーの `status`（in/out_of_service）の変化と、メンバーの削除**。`allocation_weight`・`label` の変更は実行中の指令には反映されない（次回指令から、[§6 注意事項](#6-有効電力制御-controlactive_power) 参照）。メンバーを削除すると、当該メンバーに配信済みのスケジュールを取り消し（未実行は削除、実行中は打ち切り）、当該メンバーへの配分は実行時に残りのメンバーへ再按分する（[§4.4](#44-delete-membersems_id削除)）。実行中の再按分結果は `/status/details` の `members[].active_power.dispatched_delta_kw` で確認する（指令レスポンスの `uncovered_kw` は POST 時点の試算値であり更新されない。実行時の値は [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧で確認する）。

### 1.4 用語・フィールド対応表（VPP API ⇔ 物理 EMS API）

**設計原則**: VPP API は物理 EMS API と**同じ JSON 構造・同じフィールド名**を採用する。差分は members 関連フィールド（`vpp_id` / `members[]` / `member_baselines[]` / `uncovered_kw`）の有無のみ。同一フィールド名でも出現場所により意味が変わる点を下表で一覧化する。

凡例:
- **集計**: 配下 `in_service` メンバーの稼働中合算（VPP 内に保管せず、要求時に物理 EMS から引き当てる派生値）
- **指令**: VPP 全体への指令値（`allocation_weight` で按分配信）
- **個別**: 当該物理 EMS の値（EMS top-level と同形式）
- **OR集約**: 配下メンバーのいずれかが 1 なら 1
- **–**: 当該箇所に出現しない

| フィールド | EMS top-level | VPP top-level | VPP `members[].`内 | VPP 固有・特殊用途 |
|---|:---:|:---:|:---:|---|
| `ems_id` | ✓ 識別子 | – | ✓ メンバー識別子 | – |
| `vpp_id` | – | ✓ 識別子 | – | – |
| `current_kw` | 単機実測 | 集計 | 個別 | – |
| `baseline_kw` | 単機基準 | 集計 | 個別 | リクエスト `member_baselines[].baseline_kw` で必須指定（待機指令を除く。[§6.1](#61-baseline_kw-について)）|
| `delta_kw` | 単機 Δ | リクエスト = 指令 / レスポンス = 集計 | 個別 | – |
| `dispatched_delta_kw` | 単機配信値 | 集計 | 個別 | – |
| `fcr_response_kw` | 単機応動量 | リクエスト = 指令 / レスポンス = 集計 | 個別 | – |
| `compound_breakdown` | 単機内訳 | リクエスト = 指令 / レスポンス = 集計 | 按分結果 | – |
| `import_power_available` / `export_power_available` | 単機能力 | 集計 | 個別 | – |
| `import_energy_available` / `export_energy_available` | 単機能力（battery）| 集計 | 個別（battery）| – |
| `output_control_limit` | 単機 % | – | 個別 | – |
| `output_control_reason` | 単機理由 | – | 個別 | – |
| `fcr_active` | 単機 0/1 | OR集約 | 個別 | – |
| `dr_active` | 単機 0/1 | OR集約 | 個別 | – |
| `dr_target_reduction_kw` / `dr_actual_reduction_kw` | 単機 kW | – | 個別（consumer）| – |
| `active_sku` | 単機 SKU | 集約 | 個別 | – |
| `has_warning` | 単機 0/1 | OR集約 | 個別 | – |
| `soc` | 単機 % | – | 個別（battery）| – |
| `irradiance_w_m2` | 単機 W/m² | – | 個別（PV）| – |
| `actual_frequency` | 単機 Hz | – | 個別（メンバー間で同一）| 系統周波数は合算対象外。クライアントは任意メンバーの値を参照 |
| `members[]` | – | ✓ | – | `/status` / `/status/details` / `/measurements/*` / `/control/*` レスポンス共通、配下メンバー個別データ配列 |
| `members[].label` | – | – | ✓ | メンバー登録時のラベル |
| `members[].allocation_weight` | – | – | ✓ | 按分重み（[§4 メンバー管理 API](#4-メンバー管理-api) 由来）|
| `members[].dispatch_status` | (EMS の `dispatch_status` の拡張。VPP 独自値 `skipped_weight_zero` / `skipped_baseline_missing` / `failed` を追加) | – | ✓（`/control/*` のみ）| 指令配信結果（`dispatched` / `skipped_*` / `failed` / `pending`）|
| `members[].last_dispatch_status` | – | – | ✓（`/status` 系のみ）| 実行期間中のスケジュールの指令結果（なければ `null`。`skipped_weight_zero` 等 VPP 独自値を含む）|
| `member_baselines[]` | – | – | – | VPP `/control/active_power` **リクエスト必須**（待機指令を除く、§6）。全 `in_service` メンバーの `baseline_kw` を指定 |
| `uncovered_kw` | – | – | – | VPP `/control/active_power` レスポンス、能力超過等で配分できなかった残量 |

> **符号規則**: 両 API とも連系点基準（受電 = 正、送電 = 負）。物理 EMS API [§4.1](ems-openapi-v2.md#41-連系点基準の符号規則) と完全一致。

---

## 2. 基本情報

### 2.1 Base URL

> **Base URL について**: 本番／テスト環境のホスト名は公開仕様には含めません。ご契約時に個別提供します。
> 以下ではパスプレフィックス以降を記述します。

| 区分 | ホスト | パス |
|------|--------|------|
| 通常API | `{APIホスト}` | `/v1/vpp/{vpp_id}/` |
| 認証API | **`{認証ホスト}`（別ホスト）** | `/auth/refresh` |

- `{vpp_id}`: VPP ID（16バイトUUID = 32文字hex（ハイフン無し）、物理 EMS IDと同形式）
- VPP IDはEMS運用担当が払い出し
- **VPP API のパスプレフィックスは `/v1/vpp/`**（物理 EMS API は `/v2/ems/`）。両 API は独立したバージョン体系を持つが、運用時は **VPP v1.5 ↔ 物理 EMS v2.3** の組み合わせで使用する前提
- **例**: `/status` を呼び出す場合 → `{APIホスト}/v1/vpp/{vpp_id}/status`

> ⚠️ **`/auth/refresh` のみ URL 体系が異なります**: `/v1/vpp/{vpp_id}/` プレフィックスを**使用せず**、かつ **`{APIホスト}` とは別の `{認証ホスト}`** で提供されます（`{認証ホスト}/auth/refresh`）。`{APIホスト}/v1/vpp/{vpp_id}/auth/refresh` ではありません。物理 EMS API [§2 Base URL](ems-openapi-v2.md#base-url) と共通の扱いで、`{認証ホスト}` は `{APIホスト}` と併せてご契約時に個別提供します。

### 2.2 認証

物理 EMS API と共通の `/auth/refresh`（**`{認証ホスト}` 上、プレフィックス無し**。[§2.1 Base URL](#21-base-url) 参照）を使用します。Refresh Token は VPP ID に紐付いたものを使用してください。取得した Access Token は `{APIホスト}/v1/vpp/{vpp_id}/` 配下の全 API で使用します。

```mermaid
sequenceDiagram
    participant C as アグリゲーター
    participant A as /auth/refresh
    participant V as VPP API

    C->>A: POST /auth/refresh<br/>Authorization: Bearer {vpp_refresh_token}
    A-->>C: access_token
    C->>V: VPP API呼び出し<br/>Authorization: Bearer {access_token}
    V-->>C: レスポンス
```

### VPP ID仕様

既存の物理 EMS ID（[EMS §2 Base URL](ems-openapi-v2.md#base-url) 参照）と同形式:
- **形式**: **16 バイト UUID（32 文字 hex、ハイフン無し）**
- **例**: `f1b2c3d4e5f6789012345678901234ab`（32 文字 hex）
- **文字種**: `0-9`, `a-f`（小文字）

### 2.3 電力種別・データ形式

**本仕様の電力・電力量フィールドはすべて有効電力 (Active Power, kW) ベース**。物理 EMS API [§5.1 データ形式](ems-openapi-v2.md#51-データ形式) と整合。無効電力 (kvar)・皮相電力 (kVA)・力率は本 API のスコープ外（EMS制御装置側で自律管理）。

単位・数値精度（kW / kWh は小数第 1 位まで）・日時形式（ISO 8601 UTC、末尾 `Z` 必須）・ID 形式も物理 EMS API [§5.1](ems-openapi-v2.md#51-データ形式) と同一です。本書のサンプルは **`2026-04-04` を基準日**として記述しています（物理 EMS API 仕様書は `2025-06-13` を基準日とします）。

### HTTP ヘッダー規約

物理 EMS API [§2 HTTP ヘッダー規約](ems-openapi-v2.md#http-ヘッダー規約) と同形式。

#### リクエストヘッダー

| ヘッダー | 必須 | 説明 |
|---------|:----:|------|
| `Authorization` | ○ | `Bearer {access_token}` 形式（VPP用 Refresh Token から取得した Access Token）|
| `Content-Type` | POST/DELETE 時（本文あり）| `application/json; charset=utf-8` |
| `Accept` | 任意 | `application/json`（デフォルト）|
| `Idempotency-Key` | 任意 | `/control/active_power` での冪等性担保（最大 128 文字、24 時間保持、VPP ID 単位）|
| `X-Request-Id` | 任意 | クライアント側追跡用 ID（レスポンスにも返却）|

#### レスポンスヘッダー（共通）

| ヘッダー | 説明 |
|---------|------|
| `Content-Type` | `application/json; charset=utf-8` |
| `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `X-RateLimit-Reset` / `X-RateLimit-Reset-After` | レートリミット情報（[§2.4 レートリミット](#24-レートリミット) 参照）|
| `X-Request-Id` | リクエスト時指定があれば返却 |

### 2.4 レートリミット

物理 EMS APIと同様の制限を基本としつつ、**参照系と制御系を独立したバケット**で管理する（参照ポーリングの消費が市場応動時の制御を阻害しないため）。

| 項目 | 値 |
|------|-----|
| 参照系上限 | 1000回 / 1時間（VPP ID単位）。対象: `/members` GET・`/status`・`/status/details`・`/control/active_power/schedules` GET・`/measurements/active_power`・`/measurements/energy`（計 6 エンドポイント）|
| 制御系上限 | 200回 / 1時間（VPP ID単位、参照系とは**独立したバケット**）。対象: `/members` POST・`/members/{ems_id}` POST・`/members/{ems_id}` DELETE・`/control/active_power` POST・`/control/active_power/schedules` DELETE（計 5 エンドポイント）|
| 認証（`/auth/refresh`）| 1000回 / 1時間（**Refresh Token 単位**、上記 2 バケットとは独立）。別ホスト（`{認証ホスト}`）のため VPP ID 単位のバケットには計上されない |
| リセット周期 | 1時間（スライディングウィンドウ） |

> `X-RateLimit-*` レスポンスヘッダーは、呼び出したエンドポイントが属するバケットの値を返す。

> `/auth/refresh` は VPP ID に紐付く Refresh Token 単位で、物理 EMS API と共通のレートリミット（1000 回/時）が適用される。詳細は [ems-openapi-v2.md §5.2](ems-openapi-v2.md#52-レートリミット) 参照。

**レスポンスヘッダー**:

| ヘッダー | 説明 |
|---------|------|
| `X-RateLimit-Limit` | 上限リクエスト数（呼び出したエンドポイントのバケット上限: 参照系 1000 / 制御系 200） |
| `X-RateLimit-Remaining` | 残りリクエスト数 |
| `X-RateLimit-Reset` | カウントリセット時刻（Unix時刻、秒） |
| `X-RateLimit-Reset-After` | リセットまでの残り秒数 |

**超過時エラー（429 Too Many Requests）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 429,
    "message": "Rate limit exceeded",
    "details": "Request limit of 1000 per hour exceeded. Try again after 2026-04-04T11:00:00Z.",
    "error_type": "rate_limit_exceeded",
    "limit": 1000,
    "remaining": 0,
    "reset_time": "2026-04-04T11:00:00Z",
    "retry_after": 900
  },
  "timestamp": "2026-04-04T10:45:00Z"
}
```

---

## 3. API 一覧

> **認証エンドポイント** `/auth/refresh` は物理 EMS API と共通（[ems-openapi-v2.md §9.1](ems-openapi-v2.md#91-認証-authrefresh) 参照）。VPP用 Refresh Token を使用して Access Token を取得し、本表のVPPエンドポイント呼び出しに `Authorization: Bearer {access_token}` で付与する。

| 章 | カテゴリ | エンドポイント | メソッド | 概要 |
|---|----------|---------------|----------|------|
| 4.1 | **メンバー管理** | `/members` | GET | 物理 EMS一覧取得 |
| 4.2 | **メンバー管理** | `/members` | POST | 物理 EMS登録 |
| 4.3 | **メンバー管理** | `/members/{ems_id}` | POST | 物理 EMSパラメータ更新 |
| 4.4 | **メンバー管理** | `/members/{ems_id}` | DELETE | 物理 EMS削除 |
| 5 | **リアルタイム状態（概要）** | `/status` | GET | 配下EMS集計状態の**概要**（一覧監視用、最小フィールド）|
| 5 | **リアルタイム状態（詳細）** | `/status/details` | GET | 配下EMS集計状態の**詳細**（ドリルダウン用、全フィールド + 各メンバーの詳細）。`?include_components=true` で `multi_component` メンバーの component 個別状態も返却可 |
| 6 | **有効電力制御** | `/control/active_power` | POST | 有効電力指令（スケジュール登録、kW 系。即座指示は v1.5 で廃止）。`member_baselines[]` を**全 `in_service` メンバー分必須指定**（待機指令を除く。VPP は baseline を保管しない）。無効電力指令は将来 `/control/reactive_power` で別途追加予定 |
| 7.1 | **スケジュール管理** | `/control/active_power/schedules` | GET | スケジュール一覧取得（kW 系、無効電力スケジュールは将来 `/control/reactive_power/schedules` で別途）|
| 7.2 | **スケジュール管理** | `/control/active_power/schedules` | DELETE | スケジュールの取り消し（開始前は削除、実行中は打ち切り。`schedule_id` 指定または時間帯指定）|
| 8.1 | **履歴** | `/measurements/active_power` | POST | VPP電力値（kW）履歴データ取得（メンバー別 + VPP集計）。**保管 60 日 / サンプリング間隔 `1` / `60` / `1800` / `3600` / `86400` 秒の 5 値（デフォルト 60）/ 取得期間 最大 31 日 / 最大時系列ポイント数 44,640 件 / 複合上限 ポイント数 × 取得対象メンバー数 ≤ 446,400**。`include_components: true` で `multi_component` メンバーの component 個別値も返却可 |
| 8.2 | **履歴** | `/measurements/energy` | POST | VPP電力量（kWh）累積データ取得（メンバー別 + VPP集計）。**保管 12 か月（365 日）/ 最小集計単位 60 秒 / 取得期間 最大 31 日 / レスポンスは常に `data[]` 形式（省略時は期間全体 1 レコード）**。`interval_seconds`（`1800` / `3600` / `86400`、任意）指定でコマ別・日次の時系列返却（複合上限 レコード数 × 取得対象メンバー数 ≤ 44,640）、`ems_ids` 絞り込み、`include_components: true` で component 内訳（経路追跡フィールド）返却可 |

---

## 4. メンバー管理 API

VPP 配下の物理 EMS（メンバー）の登録・更新・削除・参照を行う API 群。

### 4.1 GET `/members`（一覧取得）

```
GET /v1/vpp/{vpp_id}/members
```

**概要**: VPPに登録されている物理 EMS一覧を確認

### レスポンス例

→ **[サンプル集 B.1.1](vpp-api-v1-samples.md#b11-get-members一覧取得)**

### レスポンス項目定義

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `vpp_id` | string | - | VPP識別子 |
| `members` | array | - | 物理 EMS一覧 |
| `total_count` | integer | - | 登録済み物理 EMS数 |
| `timestamp` | string | - | API応答時刻（ISO 8601形式） |

**members配列要素**:

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | 物理 EMS識別子（16バイトUUID = 32文字hex（ハイフン無し）） |
| `label` | string | 識別用ラベル（登録時に設定） |
| `resource_type` | string | リソース種別（`battery`: 蓄電池、`generator`: 発電所、`consumer`: 需要家、`multi_component`: `components.length ≥ 2` のサイト） |
| `allocation_weight` | number | 分配重み（デフォルト 100）。実分配比率 = weight_i / Σweight（in_service かつ weight>0 のメンバー合計）で計算 |
| `registered_at` | string | 登録時刻（ISO 8601形式） |

> **ベースラインは VPP に保管しない**: 各メンバーのベースライン値は指令時に `member_baselines[]` で必須指定する（待機指令を除く。[§6.1 baseline_kw について](#61-baseline_kw-について) 参照）。これにより VPP と物理 EMS の二重保管による不整合を排除し、`consumer` メンバー等の 30 分粒度のベースライン値（物理 EMS `/baseline`）と整合させる。

---

### 4.2 POST `/members`（登録）

```
POST /v1/vpp/{vpp_id}/members
```

**概要**: VPPに物理 EMSを追加登録

### リクエストパラメータ

```json
{
  "ems_id": "e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2",
  "label": "蓄電所D",
  "resource_type": "battery",
  "allocation_weight": 100
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `ems_id` | string | 必須 | 登録する物理 EMS ID（16バイトUUID = 32文字hex（ハイフン無し）） |
| `label` | string | 任意 | 識別用ラベル（最大64文字） |
| `resource_type` | string | 必須 | リソース種別（`battery` / `generator` / `consumer` / `multi_component`）。物理 EMS API（[ems-openapi-v2.md §3.1](ems-openapi-v2.md#31-統一リソースモデルcomponents-ベース)）の `components[]` 構成と整合: 単機サイトは `component_type` 値（battery / generator / consumer）、`components.length ≥ 2` のサイトは `multi_component`。登録時、VPP は当該 `ems_id` の物理 EMS `/specifications` と突合し、`components` 構成と不一致の場合は 400（`resource_type_mismatch`）|
| `allocation_weight` | number | 任意 | 分配重み（0〜999999.9）。省略時は100。合計制約なし。**`0`を設定すると登録を維持したまま分配から除外**（一時停止用途）。実分配比率 = weight_i / Σweight（in_serviceかつweight>0） |

> **ベースラインは VPP に保管しない**: 登録時にもパラメータ更新時にもベースライン値は指定できない。VPP `/control/active_power` 指令時に `member_baselines[]` で必須指定する（待機指令を除く。[§6.1 baseline_kw について](#61-baseline_kw-について) 参照）。

> **`measurement_point` は登録時に指定不可**。物理 EMS API `/specifications` で **EMS運用担当が制度・運用ルールに基づき審査・管理する静的属性**であり、VPP 側は読み取り専用（物理 EMS API [`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications) で参照）。計測点（`grid` = 受電点 / `device` = 機器点）の変更が必要な場合は、物理 EMS API `/specifications` 側で EMS運用担当に申請すること。詳細は [ems-openapi-v2.md §3.6](ems-openapi-v2.md#36-計測点受電点--機器点) 参照。

**resource_type の値**:

| 値 | 説明 | 下げ指令 | 上げ指令 | SOC | FCR |
|----|------|---------|------------|-----|-----|
| `battery` | 蓄電池 | 可（受電） | 可（送電） | あり | `fcr_capable: true` で参加可 |
| `generator` | 発電所 | 発電抑制として可（計画発電量の範囲。揚水のポンプ運転は分配しない。FIT 区分は不可）| 可（発電。変動電源（`pv` / `wind`）と FIT 区分は不可） | なし（揚水のみ上池容量あり）| `thermal`/`pumped_storage`/`biomass` 等のディスパッチ可能電源で `fcr_capable: true` で参加可 |
| `consumer` | 需要家（需要応答） | 不可（分配スキップ。battery を併設したサイトは `multi_component`）| 可（消費削減。`dr_capable: false` は不可） | なし | 高速応答 DR（`fcr_capable: true`）で参加可 |
| `multi_component` | 複数 component サイト（同一連系点に 2 つ以上の component、`components.length ≥ 2`）| component 構成に依存 | component 構成に依存 | battery component あれば | `fcr_capable` component を含む場合参加可 |

> 各メンバーの `fcr_capable` / `dr_capable` / `voltage_class` / `measurement_point` / `contract_kw` / `site_*_max_kw` / `generator_kind` / `marketable` 等の**静的仕様属性**は物理 EMS API（[`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications)）で参照。VPP API は **メンバー登録情報**（`ems_id` / `resource_type` / `label` / `allocation_weight`）のみを保持し、運用時はクライアントが `ems_id` で物理 EMS API の静的属性とキャッシュ突合する設計。

**allocation_weight について**:
- 合計制約なし。0以上の数を設定する
- **`weight=0` の意味**: 分配から除外されるが、メンバー登録は維持される（一時的な分配停止用途）。`out_of_service` とは独立した概念
- 実分配比率はサーバーが自動計算: `実分配比率(i) = weight_i / Σweight（in_serviceかつweight>0のメンバー合計）`
- 例: 3台を weight=100/100/100 で登録 → 各33.3%ずつ自動按分
- 例: 3台を weight=60/30/10 で登録 → 60%/30%/10%で按分
- 例: 25台を weight=100（デフォルト）で登録 → 等分。1台停止→残り24台で自動再按分
- 例: weight=0 に設定 → 停止せずに分配対象から除外（`out_of_service` にせず一時除外したい場合）
- 台数変動（追加・削除・停止）時も他メンバーの`allocation_weight`変更不要

**登録上限**:
- 1VPPに登録できる物理 EMS数は**最大100台**
- 上限超過時は400エラー

**複数 VPP への重複登録の禁止**:
- 1 つの物理 EMS は同時に 1 つの VPP にのみ登録できる。他 VPP に登録済みの `ems_id` を指定した場合は 409 エラー（`ems_registered_to_other_vpp`）。他 VPP から削除したメンバーは、削除の直後から登録できる（削除時に、削除元の VPP が配信したスケジュールを物理 EMS 上から取り消すため。[§4.4](#44-delete-membersems_id削除)）。同じ VPP にも削除の直後から再登録でき、再登録したメンバーは次の指令から分配対象
- 需給調整市場・容量市場におけるリソース二重カウント（kW の重複計上）を防止するためのシステム制約

**登録時点で物理 EMS 上に残っているスケジュールの取り消し**:
- VPP で登録するスケジュールと、物理 EMS API へ直接登録するスケジュールは併存できない（[§1](#1-概要)）。登録の時点で、当該物理 EMS 上に未完了のスケジュール（物理 EMS API に直接登録されたもの）が残っている場合、VPP は物理 EMS API の DELETE（時間帯指定）でそれらを取り消す（未実行は削除、実行中は取り消しの時刻（登録の受付時刻+1分を分単位に切り上げた時刻。[§7.2](#72-delete-controlactive_powerschedules削除)）で打ち切り。物理 EMS API [§9.5.3](ems-openapi-v2.md#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）。取り消した結果は、物理 EMS API の `GET /control/active_power/schedules`（打ち切られたスケジュールの `cancelled_at`）で確認する
- **登録すると、当該物理 EMS で実行中の指令は打ち切られる**。実行中の指令を完了させる場合は、完了後に登録する。取り消しの時刻以降、当該物理 EMS は VPP から指令が配信されるまで指令のない状態（自律運転）になる
- 取り消しに失敗した場合（通信断・タイムアウト・5xx。最大 3 回再試行後）は、登録せず 503 `member_cancel_failed` を返す（時間をおいて再送する）。物理 EMS への取り消しは時間帯指定の DELETE 1 回のため、物理 EMS 上では「すべて取り消された」か「何も取り消されていない」かのどちらかになる。503 は取り消しが届いたか不明の場合で、取り消し済みの分は元に戻さない。再送すると、すでに取り消し済みであれば何も取り消さずに登録を完了する
- 登録後は、当該物理 EMS への直接の `/control/active_power` の POST と `/control/active_power/schedules` の DELETE を、物理 EMS が 409 `managed_by_vpp` で拒否する

### レスポンス例

→ **[サンプル集 B.1.2](vpp-api-v1-samples.md#b12-post-members登録)**

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | `ems_id`の形式不正 |
| **400** | `resource_type`の値不正 |
| **400** | `resource_type`が物理 EMSの`components`構成と不一致（`resource_type_mismatch`）|
| **400** | 登録上限（100台）を超過 |
| **400** | 指定した`ems_id`の物理 EMSが存在しない（`ems_not_found`）|
| **409** | 指定した`ems_id`は既に登録済み（`ems_already_registered`）|
| **409** | 指定した`ems_id`は他のVPPに登録済み（`ems_registered_to_other_vpp`）|
| **503** | 当該物理 EMS 上に残っているスケジュールの取り消しに失敗（通信断・タイムアウト・5xx。最大 3 回再試行後）。メンバーは登録されない（`member_cancel_failed`。時間をおいて再送する）|

**409エラー例**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 409,
    "message": "EMS already registered",
    "details": "ems_id a1b2c3d4e5f6789012345678901234ab is already a member of this VPP",
    "error_type": "ems_already_registered",
    "ems_id": "a1b2c3d4e5f6789012345678901234ab"
  },
  "timestamp": "2026-04-04T10:00:00Z"
}
```

---

### 4.3 POST `/members/{ems_id}`（パラメータ更新）

```
POST /v1/vpp/{vpp_id}/members/{ems_id}
```

**概要**: 登録済み物理 EMSの`allocation_weight`・`label`を更新する。`ems_id`・`resource_type`は変更不可。ベースライン値はメンバー単位では保持しない（指令時に `member_baselines[]` で指定）。

### リクエストパラメータ

変更したい項目のみ指定（省略した項目は変更しない）。

```json
{
  "allocation_weight": 150,
  "label": "蓄電所D（更新）"
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `allocation_weight` | number | 任意 | 新しい分配重み（0〜999999.9）。合計制約なし。**`0`を設定すると登録を維持したまま分配から除外**（一時停止用途） |
| `label` | string | 任意 | 新しいラベル（最大64文字） |

### レスポンス例

→ **[サンプル集 B.1.3](vpp-api-v1-samples.md#b13-post-membersems_idパラメータ更新)**

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | 変更不可フィールド（`ems_id`・`resource_type`）または **廃止フィールド**（`default_baseline_kw` 等、[§12 変更履歴](#12-変更履歴)参照）を指定 |
| **404** | 指定した`ems_id`はこのVPPに登録されていない |

---

### 4.4 DELETE `/members/{ems_id}`（削除）

```
DELETE /v1/vpp/{vpp_id}/members/{ems_id}
```

**概要**: VPPから物理 EMSを削除（物理 EMSそのものは削除しない）

### パスパラメータ

| パラメータ | 説明 |
|-----------|------|
| `vpp_id` | VPP ID |
| `ems_id` | 削除する物理 EMS ID |

### レスポンス例

→ **[サンプル集 B.1.4](vpp-api-v1-samples.md#b14-delete-membersems_id削除)**

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **404** | 指定した`ems_id`はこのVPPに登録されていない |
| **503** | 当該メンバーの物理 EMS 上のスケジュールの取り消しに失敗（通信断・タイムアウト・5xx。最大 3 回再試行後）。メンバーは削除されない（`member_cancel_failed`。時間をおいて再送する）|

> **配信済みのスケジュールの扱い**: メンバーの削除時に、当該メンバーの物理 EMS に配信済みの VPP スケジュールを、物理 EMS API の DELETE（時間帯指定）で取り消す（物理 EMS API [§9.5](ems-openapi-v2.md#95-有効電力スケジュール管理-controlactive_powerschedules)）。
>
> - **物理 EMS 上のスケジュール**: 未実行のものは削除し、実行中のものは取り消しの時刻（削除の受付時刻+1分を分単位に切り上げた時刻。[§7.2](#72-delete-controlactive_powerschedules削除)）で打ち切る。取り消しの時刻以降、当該メンバーは指令のない状態（自律運転）に移行する。メンバーの物理 EMS 上のスケジュールは VPP が配信したものだけのため（[§1](#1-概要)）、取り消しの時刻以降のスケジュールはすべて取り消される。取り消しに失敗した場合は、メンバーを削除せず 503 `member_cancel_failed` を返す（物理 EMS への取り消しは時間帯指定の DELETE 1 回のため、物理 EMS 上では「すべて取り消された」か「何も取り消されていない」かのどちらかになる。503 は取り消しが届いたか不明の場合で、取り消し済みの分は元に戻さない。再送すると、すでに取り消し済みであれば何も取り消さずに削除を完了する）。削除の時点から取り消しの時刻までの実行分は、VPP の `/status`・`/measurements` には含まれない（この 2 分未満のあいだ、当該メンバーは応動を続けるが、VPP の集計値は指令値より小さく見える）。
> - **再按分**: 当該メンバーへの配分（実行中のスケジュールの残りの時間帯、未実行のスケジュール、POST 時点でスキップして物理 EMS に登録していないスケジュールを含む）は、実行時の再評価で外し、停止中のメンバーと同じく残りのメンバーへ再按分する。実行中のスケジュールの再按分は、取り消しの時刻（当該メンバーの打ち切りの時刻）から行う。
> - **§7.1 の一覧**: 削除の時点で、未実行のスケジュールの `members[]` から当該メンバーを除く。実行中・完了済みのスケジュールの `members[]` には残り、`dispatch_status` は削除時点の値のまま更新しない。VPP スケジュール自体（`end_time`・`cancelled_at`）は変更しない。
> - **削除後の指令**: 削除したメンバーは、待機指令を含め、以後の指令の配信対象にならない（`member_baselines[]` に含めた場合は 400 `member_baselines_unknown_ems`）。
> - **ほかの VPP への登録・再登録**: 削除の直後から、ほかの VPP にも同じ VPP にも登録できる。

---

## 5. リアルタイム状態取得 `/status` `/status/details`

VPP状態取得は **2 階層構成**（物理 EMS API [§9.2](ems-openapi-v2.md#92-リアルタイム状態取得-status-statusdetails) と整合）:

| エンドポイント | 用途 | レスポンス |
|---|---|---|
| **`GET /v1/vpp/{vpp_id}/status`**（概要）| 一覧監視・ダッシュボード | 集計値の概要 + 各メンバーの概要 |
| **`GET /v1/vpp/{vpp_id}/status/details`**（詳細）| ドリルダウン分析 | 集計値の詳細 + 各メンバーの詳細（`multi_component` メンバーのサイトレベル集約値含む）|

> 既存クライアントは `/status/details` を呼ぶことで全情報を取得可能。`/status` は v1.1 で**概要レベルに絞り込まれた**設計。

```
GET /v1/vpp/{vpp_id}/status
GET /v1/vpp/{vpp_id}/status/details
```

**概要 (`/status`)**: 配下の物理 EMS全体の集計状態の最小フィールドを返却（一覧監視用）
**詳細 (`/status/details`)**: 集計値の全フィールド + 各メンバーの詳細（精算・履行評価用）

> **`resource_type` は `/status` `/status/details` のいずれでも返却しない**（静的属性のため [VPP §4.1 GET `/members`](#41-get-members一覧取得) または物理 EMS API [`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications) で取得）。VPPメンバー一覧の解釈には EMS 登録時に取得した値を保持して利用する（物理 EMS API §9.2 と同方針）。

### レスポンス例（概要 `/status`）

→ **[サンプル集 B.2.1](vpp-api-v1-samples.md#b21-status概要)**

### `/status/details` 詳細

#### 概要

精算・履行評価・ドリルダウン分析用途で、VPP 全体の集計値と配下メンバーの**運用状態の全フィールド**を意味別ブロックに整理して返却する（物理 EMS API [§9.2.2](ems-openapi-v2.md#922-statusdetails-詳細) と同形式）。

**クエリパラメータ**:

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `include_components` | boolean | 任意 | `true`（`?include_components=true`）指定時、`multi_component` メンバーの `members[]` 要素に `components[]`（component 個別の現在状態）を含めて返却。各要素は物理 EMS API [§9.2.2](ems-openapi-v2.md#922-statusdetails-詳細) の `components[]` と同一定義（`component_id` / `component_type` / `status` + `active_power` / `capacity` / `resource_state` ブロックのサブセット）。デフォルト `false`（従来動作）。概要 `/status` では指定不可（無視される）|

**用途例**:
- VPP 全体の市場応動（FCR・待機指令を除く）の達成度分析（`active_power.delta_kw` ÷ `dispatched_delta_kw`）
- 配下メンバー別の応動状況・乖離分析（按分結果と実測の対比）
- 各メンバーの SOC・DR 履行量・出力制御理由・日射強度等の精密確認
- TSO 指令受信状況（電圧維持・並列継続等、将来枠）

#### 概要 (`/status`) との違い

| 観点 | `/status` 概要 | `/status/details` 詳細 |
|---|---|---|
| 構造 | **フラット**（top-level に直接フィールド）| **意味グループ別の階層**（VPP 集計値・各メンバーとも 5 ブロック）|
| 集計値返却項目 | 概要レベル（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `import_*_available` / `export_*_available` / `fcr_active` / `dr_active` / `has_warning` 等）| 全フィールド（`fcr_response_kw` / `active_sku` 等を追加）|
| メンバー返却項目 | 概要レベル（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `output_control_limit` / `has_warning` 等）| 全フィールド（`label` / `allocation_weight` / `active_sku` / `last_dispatch_status` / `fcr_response_kw` / `soc` / `dr_target/actual_reduction_kw` / `output_control_reason` / `irradiance_w_m2` 等を追加）|
| 用途 | ダッシュボード・一覧監視 | VPP 全体および個別メンバーの精密分析 |

#### レスポンス全体構造

VPP 集計値（top-level）も配下メンバー（`members[]` 各要素）も、**同じ 5 ブロック構造**で返却:

```json
{
  // ── ① top-level（識別・運用状態）──
  "vpp_id": "...", "status": 0,
  "active_sku": "...", "has_warning": 0, "timestamp": "...",

  // ── ② 有効電力（kW 系、VPP 集計）── 本仕様で返却
  "active_power":        { current_kw, baseline_kw, delta_kw,
                           dispatched_delta_kw,
                           fcr_active, fcr_response_kw },

  // ── ③ 無効電力（kvar 系）── 将来枠、本仕様では未返却
  "reactive_power":      { current_kvar, ..., voltage_control_active, ... },

  // ── ④ TSO 指令詳細（出力制御以外）── 将来枠、本仕様では未返却
  "tso_dispatch_detail": { voltage_dispatch: {...},
                           sync_dispatch: {...},
                           other_dispatch: [...] },

  // ── ⑤ 容量・可用量（VPP 集計）──
  "capacity":            { import_energy_available, export_energy_available,
                           import_power_available,  export_power_available },

  // ── ⑥ リソース種別固有 ──
  "resource_state":      { dr_active },

  // ── 配下メンバー一覧（各要素は上記 ①〜⑥ と同形式の階層構造）──
  "members": [
    {
      "ems_id": "...", "label": "...", "allocation_weight": 100,
      "status": 0, "has_warning": 0,
      "active_sku": "...", "last_dispatch_status": "...",
      "measure_timestamp": "...",
      "active_power":   { current_kw, baseline_kw, delta_kw, dispatched_delta_kw,
                          fcr_active, fcr_response_kw,
                          output_control_limit, output_control_reason },
      "reactive_power": { ... },          // 将来枠
      "tso_dispatch_detail": { ... },     // 将来枠
      "capacity":       { import_energy_available, export_energy_available,
                          import_power_available,  export_power_available },
      "resource_state": { soc,                              // battery
                          irradiance_w_m2,                  // generator
                          dr_active, dr_target/actual_reduction_kw }  // consumer
    }
  ]
}
```

> **VPP 集計値とメンバーの対称構造**: 集計値（top-level）もメンバー（`members[]` 各要素）も**完全に同じフィールド名・同じ 5 ブロック構造**で返却する。集計値の意味は「配下 `in_service` メンバーの稼働中合算」、メンバーの意味は「当該物理 EMS の値」と文脈で区別する。同名・同構造によりクライアントは集計値・メンバーを共通パーサーで処理可能。

> **将来枠の扱い**: `reactive_power` / `tso_dispatch_detail` ブロックは本仕様では **キー自体が存在しない**（`null` ではなく**ブロック非存在**）。物理 EMS API `/specifications` の `reactive_power_capable: true` / `tso_dispatch_capable: true` のリソースで実装完了後に返却対象となる。

> **静的属性は本 API では返却しない**: `resource_type` は VPP `/members` 取得（[§4.1](#41-get-members一覧取得)）で、`fcr_capable` / `dr_capable` / `voltage_class` / `measurement_point` / `contract_kw` / `site_*_max_kw` / `generator_kind` / `marketable` 等の `/specifications` 由来の静的属性は物理 EMS API [`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications) で取得。クライアントは登録時に取得した静的属性をキャッシュし、`/status/details` 応答の解釈に利用する設計。

---

### レスポンス例（詳細 `/status/details`）

→ **[サンプル集 B.2.2](vpp-api-v1-samples.md#b22-statusdetails詳細)**

### レスポンス項目定義

**集計値（VPP全体）**:

凡例: 階層列の **概要** = `/status` と `/status/details` の両方で返却 / **詳細** = `/status/details` のみ返却。**詳細階層は意味グループ別ブロック**（`active_power` / `capacity` / `resource_state` / 将来 `reactive_power` / `tso_dispatch_detail`）に分割（物理 EMS API §9.2.2 と整合）。

| 項目名 | 型 | 単位 | 階層 | グループ | 説明 |
|--------|------|------|:----:|:----:|------|
| `vpp_id` | string | - | 概要 | top | VPP識別子 |
| `status` | integer | - | 概要 | top | VPP状態（0: in service, 9: out of service）|
| `has_warning` | integer | - | 概要 | top | 配下に1台でも警告メンバー（`has_warning=1`）が存在すると 1（OR 集約）|
| `active_sku` | string\|null | - | 詳細 | top | VPP レベルで現在応動中の SKU。全 `in_service` メンバーで一致する場合のみ当該値、不一致時は `"mixed"`（メンバー間で SKU が異なる場合）、全メンバー `null` なら `null`（**複合応動中は `"compound"`**、[ems-openapi-v2.md §7.2](ems-openapi-v2.md#72-sku-フィールドの命名規則) 参照）|
| `members` | array | - | 概要 | top | 物理 EMS個別状態一覧（下記 members 配列要素表参照）|
| `timestamp` | string | - | 概要 | top | API応答時刻（ISO 8601形式） |
| `active_power.current_kw` | number | kW | 概要 | active_power | 全体現在電力（全resource_type・稼働中のみ合算、受電+/送電-）|
| `active_power.fcr_active` | integer | - | 概要 | active_power | 配下に `fcr_capable: true` かつ有効化中の EMS が 1 台以上存在（OR 集約）|
| `active_power.baseline_kw` | number | kW | 概要 | active_power | 全体ベースライン電力（稼働中メンバーの物理 EMS `/status` から引き当てた `baseline_kw` を合算した派生値、VPP 内には保管しない）。**用途**: 市場応札基準値合計の確認、FCR 応動レンジ `[baseline_kw ± fcr_response_kw]` の算出。**DR 履行精算には使用しない**（精算は物理 EMS 側で、各メンバーの `/baseline` の 30 分粒度値と連系点の受電量を用いて行われる）|
| `active_power.delta_kw` | number | kW | 概要 | active_power | 全体実測差分 = `current_kw - baseline_kw`（稼働中合算）|
| `active_power.dispatched_delta_kw` | number\|null | kW | 概要 | active_power | VPP全体の実行中指令Δ電力合計（稼働中メンバーの `active_power.dispatched_delta_kw` 合算）。**集計ルール**: `null` メンバーは合算から除外、ただし**全稼働中メンバーが `null` の場合は本フィールドも `null`**。FCR のみ実行中・実行中のスケジュールがない時（指令の終了後）は `null`。待機指令と、応動量 0 の指令（`delta_kw: 0`）の実行中は `0`（達成度は算出しない）。指令達成度 = `delta_kw / dispatched_delta_kw` |
| `active_power.fcr_response_kw` | number\|null | kW | 詳細 | active_power | VPP 全体の現在約定中 FCR 応動可能量（双方向幅、絶対値）。稼働中メンバーの `fcr_response_kw` の合算（`null` は除外。全稼働中メンバーが `null` なら `null`。いずれかの稼働中メンバーで FCR を含む指令の実行中は `active_sku` によらず非null）|
| `capacity.import_energy_available` | number | kWh | 概要 | capacity | 全体受電可能エネルギー（battery かつ稼働中のみ合算）|
| `capacity.export_energy_available` | number | kWh | 概要 | capacity | 全体送電可能エネルギー（battery かつ稼働中のみ合算）|
| `capacity.import_power_available` | number | kW | 概要 | capacity | 全体受電可能電力（稼働中のみ合算。generator 単機は 0（物理 EMS API は返却しないため VPP が 0 とする）、consumer は契約電力ベース（物理 EMS API と同じ））|
| `capacity.export_power_available` | number | kW | 概要 | capacity | 全体送電可能電力（稼働中のみ合算。全 resource_type 含む。consumer 単機は 0（物理 EMS API は返却しないため VPP が 0 とする））|
| `resource_state.dr_active` | integer | - | 概要 | resource_state | 配下に DR 削減モード実行中の consumer / `multi_component` メンバーが 1 台以上存在（OR 集約）|

> **注**: 概要 `/status` ではブロック構造を取らず**フラット返却**（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `fcr_active` / `dr_active` / `import_*_available` / `export_*_available` / `has_warning` を top-level に直接返却）。詳細 `/status/details` のみ上記の階層構造で返却する（物理 EMS API §9.2.2 の方針と整合）。

**VPP status 判定仕様**:

```mermaid
flowchart TD
    S([VPP status判定]) --> Q1{"メンバーが<br/>1台以上登録？"}
    Q1 -->|No| OUT9["status = 9<br/>out of service"]
    Q1 -->|Yes| Q2{"in_serviceが<br/>1台以上存在？"}
    Q2 -->|Yes| OUT0["status = 0<br/>in service"]
    Q2 -->|No 全台out_of_service| OUT9
```

- `/control/active_power` の POST 時に `dispatchable = 0`（全員 `out_of_service` または `allocation_weight=0`）の場合（FCR・FCR を含む `compound` では、`fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが 0 の場合）は 503 エラー（待機指令を除く、§6）。判定は POST 時点のメンバーの状態で行う。`status = 0` でも全員 weight=0 なら 503 になる点に注意

**members 配列要素**:

凡例: 階層列の **概要** = `/status` と `/status/details` の両方で返却 / **詳細** = `/status/details` のみ返却。**詳細階層では意味グループ別ブロック**（`active_power` / `capacity` / `resource_state` / 将来 `reactive_power` / `tso_dispatch_detail`）に分割（物理 EMS API §9.2.2 と整合）。

| 項目名 | 型 | 単位 | 適用 resource_type | 階層 | グループ | 説明 |
|--------|------|------|:-----------------:|:----:|:----:|------|
| `ems_id` | string | - | 全 | 概要 | top | 物理 EMS識別子 |
| `label` | string | - | 全 | 詳細 | top | 識別用ラベル |
| `allocation_weight` | number | - | 全 | 詳細 | top | 分配重み（VPPメンバー登録時の値）。実分配比率 = weight_i / Σweight（in_service かつ weight>0）|
| `status` | integer | - | 全 | 概要 | top | 状態（0: in service, 9: out of service）|
| `has_warning` | integer | - | 全 | 概要 | top | 警告フラグ（0: なし、1: あり）。物理 EMS API `/status` の `has_warning` のパススルー値 |
| `active_sku` | string\|null | - | 全 | 詳細 | top | 当該メンバーが現在応動中の SKU（非応動時・`status: 9` の間は `null`、**複合応動中は `"compound"`**。物理 EMS API [§7.2](ems-openapi-v2.md#72-sku-フィールドの命名規則)）|
| `last_dispatch_status` | string\|null | - | 全 | 詳細 | top | 当該メンバーの、実行期間中の VPP スケジュールの `members[].dispatch_status`（[§7.1](#71-get-controlactive_powerschedules一覧取得)。`dispatched` / `skipped_out_of_service` / `skipped_incompatible` / `skipped_weight_zero` / `skipped_baseline_missing` / `failed`）。VPP の判定結果のため、物理 EMS API の `last_dispatch_status` と異なる場合がある（例: 停止中のメンバーへの待機指令は `dispatched`）。実行期間中のスケジュールがなければ `null` |
| `measure_timestamp` | string | - | 全 | 概要 | top | 計測時刻（ISO 8601 形式）|
| `active_power.current_kw` | number | kW | 全 | 概要 | active_power | 現在有効電力（正: 受電, 負: 送電）|
| `active_power.fcr_active` | integer | - | 全 | 概要 | active_power | FCR 自立運転モード有効化フラグ（0/1）|
| `active_power.output_control_limit` | integer\|null | % | battery / generator / `multi_component` | 概要 | active_power | 出力制御上限（0〜100）。consumer は `null` |
| `active_power.baseline_kw` | number | kW | 全 | 概要 | active_power | ベースライン電力（物理 EMS の `/status` から引き当てた値: `consumer` 単機メンバーと、`negawatt-spot` の指令の実行中の `multi_component` メンバーは `/baseline` 登録値（未登録のスロットは 0）、その他は実行中の schedule の `baseline_kw`（未指定、または実行中の schedule がなければ 0））|
| `active_power.delta_kw` | number\|null | kW | 全 | 概要 | active_power | 実測差分 = `current_kw - baseline_kw`、`current_kw: null` 時は `null` |
| `active_power.dispatched_delta_kw` | number\|null | kW | 全 | 概要 | active_power | 現在実行中のスケジュールから配信された指令Δ電力。実行中のスケジュールがない時（指令未配信時、指令の終了後）・FCR のみ実行中は `null`。待機指令と、応動量 0 の指令（`delta_kw: 0`）の実行中は `0`（達成度は算出しない）、`status: 9`（out of service）の間は、待機指令の実行中でも `null`（物理 EMS API [§4.2](ems-openapi-v2.md#42-電力フィールドの関係式) と同じ）。達成度 = `delta_kw / dispatched_delta_kw` |
| `active_power.fcr_response_kw` | number\|null | kW | 全 | 詳細 | active_power | 当該メンバーへ配分された FCR 応動可能量。FCR を含む指令の実行中に非null（`status: 9` の間は `null`。物理 EMS API [§9.2.2](ems-openapi-v2.md#922-statusdetails-詳細)） |
| `active_power.output_control_reason` | string\|null | - | generator / `multi_component`（generator component を含む）| 詳細 | active_power | 出力制御の理由（`fit_curtailment` / `non_firm_congestion` / `manual` / `other` / `null`）|
| `capacity.import_energy_available` | number\|null | kWh | battery / `multi_component` | 概要 | capacity | 受電可能エネルギー（battery のみ非 null、`multi_component` は battery component を含む場合）|
| `capacity.export_energy_available` | number\|null | kWh | battery / `multi_component` | 概要 | capacity | 送電可能エネルギー（同上）|
| `capacity.import_power_available` | number | kW | 全 | 概要 | capacity | 受電可能電力（generator 単機は常に 0（物理 EMS API は返却しないため VPP が 0 とする）、consumer は契約電力ベース（物理 EMS API と同じ））|
| `capacity.export_power_available` | number | kW | 全 | 概要 | capacity | 送電可能電力（consumer 単機は常に 0（物理 EMS API は返却しないため VPP が 0 とする））|
| `resource_state.soc` | number\|null | % | battery のみ | 詳細 | resource_state | 現在 SOC。その他は `null` |
| `resource_state.dr_active` | integer\|null | - | consumer / `multi_component`（consumer component を含む）| 概要 | resource_state | DR 削減モード実行状態（0/1）。他種別は `null` |
| `resource_state.dr_target_reduction_kw` | number\|null | kW | consumer / `multi_component`（consumer component を含む）| 詳細 | resource_state | DR 指令削減量。非応動時 `null`、他種別は `null` |
| `resource_state.dr_actual_reduction_kw` | number\|null | kW | consumer / `multi_component`（consumer component を含む）| 詳細 | resource_state | DR 実履行量 = `baseline_kw - current_kw`。非応動時 `null` |
| `resource_state.irradiance_w_m2` | number\|null | W/m² | generator (PV) のみ | 詳細 | resource_state | 日射強度（任意、日射計を備える場合のみ非null）|
| `components` | array | - | `multi_component` のみ | 詳細（`?include_components=true` 指定時のみ）| top | component 個別の現在状態配列。各要素は物理 EMS API [§9.2.2](ems-openapi-v2.md#922-statusdetails-詳細) の `components[]` と同一定義（`component_id` / `component_type` / `status` + `active_power` / `capacity` / `resource_state` ブロックのサブセット）。蓄電池の充放電電力・PV の発電電力・component 別 `soc` はここで取得 |

> **概要 `/status` では members 要素もフラット返却**（`active_power.*` / `capacity.*` / `resource_state.*` を `current_kw` / `fcr_active` / `import_*_available` / `dr_active` 等として top-level に直接返却）。詳細 `/status/details` のみ上記の階層構造で返却（物理 EMS API §9.2.2 の方針と整合）。

> **詳細属性の参照先**: 各メンバーの **`fcr_capable` / `dr_capable` / `generator_kind` / `voltage_class` / `measurement_point` / `contract_kw` / `site_import_max_kw` / `site_export_max_kw` / `marketable`** 等の**静的仕様属性**は物理 EMS API `/specifications`（`site_capability` / `site_constraints` / `components[]`）で参照すること（VPP メンバー登録時に取得・キャッシュする運用を推奨）。VPP `/status` `/status/details` では運用状態（active 系・量的フィールド）のみ返却する。`resource_type` / `label` / `allocation_weight` 等の VPP メンバー登録情報は VPP メンバー管理 API（[§4 メンバー管理 API](#4-メンバー管理-api)）で参照。

> **`multi_component` メンバーの扱い**: VPP `/status` `/status/details` の `members[]` は **メンバー（物理 EMS）単位** で返却する。`resource_type: "multi_component"` のメンバーであってもデフォルトでは**サイトレベルの値のみ**返却する（`current_kw` は連系点合計、他フィールドはサイト全体の集約値）。サイト内 component 個別の状態（battery component の `soc` / 充放電電力、generator component の発電電力・`irradiance_w_m2` 等）が必要な場合は、詳細 `/status/details` で **`?include_components=true`** を指定すると `members[].components[]` に格納して返却される（フィールド定義は [ems-openapi-v2.md §9.2.2 詳細](ems-openapi-v2.md#922-statusdetails-詳細) の `components[]` と同一。概要 `/status` は component 個別値非対応）。

---

## 6. 有効電力制御 `/control/active_power`

```
POST /v1/vpp/{vpp_id}/control/active_power
```

**概要**: VPP全体への**有効電力指令**（kW 系）。`in_service` かつ `allocation_weight>0` のメンバーへ`allocation_weight`に従って自動按分する（待機指令は全登録メンバーへ配信、[待機指令の配信](#待機指令の配信)）。無効電力指令は将来 `/control/reactive_power` で別エンドポイント提供予定。  
物理 EMS API v2 の `/control/active_power`（[§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)）と同じ指令項目（`delta_kw` / `fcr_response_kw` / `sku` 等）に `member_baselines` を追加した形式。

### 6.1 baseline_kw について

#### 設計方針: VPP に baseline を保管しない

VPP API は配下メンバーの **ベースライン値を一切保管しない**。指令時にアグリゲーターが `member_baselines[]` で全 `in_service` メンバー分を必須指定し（待機指令を除く、§6）、VPP は受け取った値をそのまま各物理 EMS API の `/control/active_power` リクエストの `baseline_kw` として渡す。

**この設計を選んだ理由**:

| 観点 | VPP に保管した場合の問題 | 本設計での解決 |
|---|---|---|
| **二重保管リスク** | 物理 EMS `/baseline` を更新しても VPP `default_baseline_kw` は古いまま、精算で乖離 | VPP に保管しない → 物理 EMS が唯一の権威ある値 |
| **30 分粒度との不整合** | VPP `default_baseline_kw` は単一固定値、`consumer` の 30 分毎に変動する CBL を表現できない | 指令時パラメータなので時系列に対応可能 |
| **責務分離** | データの源泉まで VPP が持つとレイヤー分離が崩れる | VPP は配信・按分・集計に専念、保管は物理 EMS |

#### 値の取得経路（アグリゲーター実装）

VPP 指令前に、アグリゲーターは各メンバーの `baseline_kw` を以下の経路で取得し、`member_baselines[]` を組み立てる:

| メンバー種別 | 取得経路 | 値の性質 |
|---|---|---|
| `consumer` | 物理 EMS API `GET /baseline?start_time=...&end_time=...`（[ems-openapi-v2.md §9.6](ems-openapi-v2.md#96-ベースライン管理-baseline)）| 30 分粒度の CBL。開始時刻を含む 30 分スロットの値を指定する（物理 EMS は各スロットの登録値を使う）|
| `battery` | アグリゲーターが運用計画から決定 | 計画運転値（待機: 0、充電方向: 正、放電方向: 負）|
| `generator` | アグリゲーターが計画発電量から決定 | 計画発電量を**負値**で表現（例: 1500 kW 発電なら -1500）|
| `multi_component` | アグリゲーターがサイト合計を決定（`negawatt-spot` の指令では物理 EMS API `GET /baseline` の、開始時刻を含むスロットの値）| サイト連系点での合算値（`negawatt-spot` では連系点の受電の基準値。物理 EMS は各スロットの登録値を使う）|

#### 指令フロー

```mermaid
flowchart LR
    AGG[アグリゲーター]
    EMS_B["物理 EMS<br/>(consumer / DR を行う multi_component)<br/>GET /baseline"]
    PLAN["運用計画<br/>(アグリゲーター側)"]
    VPP["VPP API<br/>POST /control/active_power<br/>member_baselines 必須<br/>（待機指令を除く）"]
    EMS_A["物理 EMS<br/>(各メンバー)"]

    EMS_B -.->|30分CBL| AGG
    PLAN -.->|発電/運転計画| AGG
    AGG -->|member_baselines<br/>で全 in_service 分指定| VPP
    VPP -->|baseline_kw + delta_kw<br/>按分配信| EMS_A
```

**ベースライン関係式**:
```
dispatched_kw = baseline_kw + ΔkW
ΔkW = dispatched_kw - baseline_kw  （ベースラインからの変化量）
```

> **注**: 上式の `ΔkW` は数学記号表記。JSONレスポンスのフィールド名は `delta_kw`（同義、メンバー個別Δ）。VPP合計のΔ電力指令は `delta_kw`（リクエストパラメータ）で指定する。

#### 集計値の扱い

VPP `/status` / `/status/details` の `baseline_kw` や `members[].baseline_kw` は、**VPP 内に保管された値ではなく、リクエスト時に各メンバーの物理 EMS `/status` から取得して合算する派生値**。物理 EMS 側のベースラインは:
- `consumer`（単機）: `/baseline` 登録値（30 分スロット該当値。未登録のスロットは 0）
- `multi_component` で `negawatt-spot` の指令の実行中: `/baseline` 登録値（連系点の受電の基準値。未登録のスロットは 0）
- 上記以外: 実行中の `/control/active_power` schedule の `baseline_kw` 入力値（未指定、または実行中の schedule がない場合は 0）

`/serviceplan.baseline_kw`（物理 EMS API）は、保守診断の一環として直接参照できる（運転計画の確認用）。

#### 例: ベースライン活用（蓄電所A・需要家B）

```
指令時の member_baselines[] 構築:
  蓄電所A: 物理 EMSの schedule baseline = 0.0 kW（充放電なし）
  需要家B: 物理 EMSの GET /baseline 該当 30分スロット = +30.0 kW（通常消費）

指令値: delta_kw = -49.0 kW（VPP全体、2台均等）
member_baselines = [
  { ems_id: "A", baseline_kw: 0.0 },
  { ems_id: "B", baseline_kw: 30.0 }
]
  → 蓄電所A dispatched_kw = -24.5、baseline_kw = 0.0、delta_kw = -24.5（24.5kW 送電）
  → 需要家B dispatched_kw = +5.5、baseline_kw = +30.0、delta_kw = -24.5（消費を 30→5.5 kW へ削減）
```

#### 例: ベースライン活用（generator）

```
指令時の member_baselines[]:
  発電所X: アグリ計画発電量 1500 kW → baseline_kw = -1500.0

指令値: delta_kw = +700 kW（700kW 抑制方向）
member_baselines = [{ ems_id: "X", baseline_kw: -1500.0 }]
  → 発電所X dispatched_kw = -800、baseline_kw = -1500、delta_kw = +700（発電を 1500→800 kW へ抑制）
```

### FCR スケジュール設定パラメータ（`fcr_response_kw` 使用）

```json
{
  "type": "schedule",
  "fcr_response_kw": 60.0,
  "start_time": "2026-04-04T16:00:00Z",
  "end_time": "2026-04-04T20:00:00Z",
  "sku": "fcr",
  "member_baselines": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "baseline_kw": 0.0 },
    { "ems_id": "b2c3d4e5f6789012345678901234abcd", "baseline_kw": 25.0 },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "baseline_kw": 0.0 }
  ]
}
```

> FCR の場合、`fcr_response_kw` は **VPP全体の応動可能量（双方向幅、絶対値。0 より大きい値）**。応動レンジ = `[baseline_kw - 60, baseline_kw + 60]` の範囲で配下メンバーが自動応動。`delta_kw` は指定不可（400 エラー）。VPP 配下の `fcr_capable: true` メンバーへ `allocation_weight` に従って按分される。

### スケジュール設定パラメータ

```json
{
  "type": "schedule",
  "delta_kw": -49.0,
  "start_time": "2026-04-04T14:00:00Z",
  "end_time": "2026-04-04T16:00:00Z",
  "sku": "rr",
  "member_baselines": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "baseline_kw": 0.0 },
    { "ems_id": "b2c3d4e5f6789012345678901234abcd", "baseline_kw": 25.0 },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "baseline_kw": 0.0 }
  ]
}
```

> **`consumer` メンバーを含む場合**: 指令前に物理 EMS API `GET /baseline` で該当時間帯の 30 分粒度 CBL を取得し、`member_baselines[]` に反映する。consumer 単機メンバーの `member_baselines[].baseline_kw` は物理 EMS では使われず、物理 EMS は各 30 分スロットの `/baseline` 登録値を使う（物理 EMS API [§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)）。`multi_component` メンバーへの `negawatt-spot` の指令も同様で、物理 EMS は `/baseline` の登録値（連系点の受電の基準値）を基準に consumer component と battery（放電による負荷補填）に配分する。必須チェック・記録と、上げ指令の応動可能量（consumer 単機メンバーの削減の上限）の算出のために、開始時刻を含むスロットの登録値を指定する。
>
> **`member_baselines[].baseline_kw` の用途と精算の関係**: 本フィールドは**各メンバーの物理 EMS への指令の基準値（連系点目標電力 = `baseline_kw + delta_kw`）と schedule 記録用**であり（consumer 単機メンバーと、`multi_component` メンバーへの `negawatt-spot` の指令では、物理 EMS で `/baseline` の登録値に置き換わる）、**DR 履行精算には使用されない**。`consumer` メンバーと consumer component を含む `multi_component` メンバーの DR 履行は、物理 EMS 側で連系点の値から `dr_delivered_kwh = max(0, baseline_kwh - import_kwh)` として算出され、ここでの `baseline_kwh` は物理 EMS `/baseline` の 30 分粒度登録値の積分（[EMS §9.6.5](ems-openapi-v2.md#965-dr-履行評価への接続) 参照）。つまり、`member_baselines[].baseline_kw` が CBL と若干乖離していても精算結果は影響を受けない。`allocation_weight` による按分の比率の計算には使わない（下げ指令で generator・`multi_component` に分配するかどうか、発電抑制のクリップ、応動可能量の算出には使う。§6）。

### リクエストパラメータ定義

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `type` | string | 必須 | `schedule`（固定）。`immediate`（即座指示）と `duration_minutes` は v1.5 で廃止（指定時 400 `invalid_parameter`、物理 EMS API [§9.4](ems-openapi-v2.md#即座指示immediateの廃止) と同じ）|
| `delta_kw` | number | `sku: "fcr"` 以外で必須（compound 含む）、`sku: "fcr"` では指定不可 | VPP 全体への電力変化量（kW）（-999999.9〜999999.9）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。単方向 Δ 電力。`sku: "compound"` 時は複合 ΔkW 約定量（FCR 以外の最大値）。0 も指定できる（エラーにしない）。市場応札 SKU（`sku` が `null` 以外）の 0 は応動量 0 の指令（下記「応動量 0 の指令」）、`sku: null` の 0 は待機指令（[待機指令の配信](#待機指令の配信)）|
| `fcr_response_kw` | number | `sku: "fcr"` で必須 / `sku: "compound"` かつ FCR を含む場合に指定 / それ以外は指定不可 | VPP 全体の FCR 応動可能量（kW）（0 より大きく 999999.9 以下、双方向幅、絶対値。0 以下は 400 `fcr_response_kw_must_be_positive`）。応動レンジ = `[baseline_kw - fcr_response_kw, baseline_kw + fcr_response_kw]`。compound に含まれる場合も同フィールドで FCR 部分を表現 |
| `compound_breakdown` | object | **任意**（`sku: "compound"` 時の参考情報、`sku != "compound"` では指定不可。`null` は未指定と同じ扱い）| VPP 全体の複合商品容量内訳（参考情報）。キーは `fcr_response_kw` / `s-frr` / `frr` / `rr` の 2 つ以上の組み合わせ。例: `{ "fcr_response_kw": 5000, "s-frr": -8000, "frr": -10000, "rr": -15000 }`。`fcr_response_kw` を含む場合はトップレベル `fcr_response_kw` と一致、`s-frr` / `frr` / `rr` は `delta_kw` 同符号。指定された場合は**`s-frr` / `frr` / `rr` の最大値（絶対値）が `\|delta_kw\|` と一致**（内数ロジック。`fcr_response_kw` は含めない）。応動制御はトップレベル `delta_kw` / `fcr_response_kw` が担い、本フィールドは応札内訳の記録・監査用（[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `start_time` | string | 必須 | 開始時刻（ISO 8601形式）。現在時刻+1分〜+90日、1 分単位（物理 EMS API [§8.2](ems-openapi-v2.md#82-スケジュール登録パラメータ未来時刻) と同じ）|
| `end_time` | string | 必須 | 終了時刻（ISO 8601形式）。`start_time`+1分〜+24時間、1 分単位 |
| `sku` | string\|null | 条件付き必須 | 応札商品SKU。下記SKU一覧参照。`fcr`の場合は必須、それ以外は任意。省略時は `null`（市場応札を伴わない運用指令）|
| `member_baselines` | array | **必須**（待機指令を除く）| **全 `in_service` メンバー分**の baseline_kw を指定（VPP は baseline を保管しない）。`out_of_service` メンバーは省略可だが、実行時刻までに `in_service` へ復帰しうるメンバーを含め**全登録メンバー分の指定を推奨**（実行時に baseline 未指定のまま `in_service` となったメンバーは `skipped_baseline_missing`）。不足時 400 `member_baselines_incomplete`、未登録 ems_id 混入時 400 `member_baselines_unknown_ems`。待機指令では省略・空配列・一部のメンバーのみの指定も可（§6 待機指令の配信）|

> **`multi_component` メンバーの扱い**: VPP `/control/active_power` は **メンバー（物理 EMS）単位** で按分・配信する。`resource_type: "multi_component"` のメンバーには、物理 EMS API の**サイトレベル制御**（サイト全体の `delta_kw` / `fcr_response_kw`）として配信し、各 component への配分は物理 EMS が行う（[ems-openapi-v2.md §9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power) 参照）。物理 EMS API の `component_id` 指定の指令は v2.3 で廃止された（物理 EMS API [§9.4](ems-openapi-v2.md#コンポーネント指定の指令component_idの廃止)）ため、component 個別の指令はできない。物理 EMS が 200 で受理した場合、物理 EMS 内の component への配分の結果（`dispatched_components` で全 component が `skipped_incompatible` となる場合や、実行時のクリップを含む）は VPP の `dispatch_status`・`uncovered_kw` に反映しない。実際の応動は `/status/details` の `members[].active_power.dispatched_delta_kw` と `delta_kw` の差で確認する。`allocation_weight` による按分はメンバー（サイト全体）単位で行い、component 単位では行わない。

**市場応札SKU一覧**:

| SKU | 正式名称 | 日本語名 |
|-----|----------|----------|
| `fcr` | Frequency Containment Reserve | 一次調整力 |
| `s-frr` | Slow Frequency Restoration Reserve | 二次調整力① |
| `frr` | Frequency Restoration Reserve | 二次調整力② |
| `rr` | Replacement Reserve | 三次調整力① |
| `rr-fit` | Replacement Reserve FIT | 三次調整力② |
| `compound` | Compound Balancing Product | **複合商品**（一次調整力 / 二次調整力① / 二次調整力② / 三次調整力① のうち 2 商品以上を 1 約定で兼ねる前日商品。**内数ロジック**で運用、三次調整力② (`rr-fit`) は対象外。詳細は [ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `jepx-da` | JEPX Day Ahead | JEPXスポット |
| `jepx-ttv` | JEPX TTV | JEPX時間前 |
| `negawatt-spot` | Negawatt Spot | ネガワット・スポット |
| `null`（省略可）| なし | 市場応札を伴わない運用指令（充電・放電・待機・自家消費・テスト運転等）|

> **`delta_kw` と `fcr_response_kw` の使い分け**:
> - **`sku: "fcr"`**: `fcr_response_kw` が必須、`delta_kw` は指定不可
> - **`sku: "compound"` で FCR を含む**: `delta_kw`（複合 ΔkW 約定量）と `fcr_response_kw`（FCR 部分双方向応動幅）の**両方を指定**
> - **`sku: "compound"` で FCR を含まない、または単独 SKU（FCR 以外）**: `delta_kw` が必須、`fcr_response_kw` は指定不可
>
> FCR は VPP 配下の `fcr_capable: true` メンバーへ `fcr_response_kw` を `allocation_weight` に従って按分し、各メンバーに `fcr_response_kw` として配信する。FCR を含む compound では、`delta_kw` も `fcr_capable: true` のメンバーだけに同じ比率で按分する（各メンバーで `fcr_response_kw ≤ |delta_kw|` が保たれる。能力超過で `delta_kw` をクリップする場合も、`fcr_response_kw` が `|delta_kw|` を超えないようクリップする）。`fcr_capable: false` のメンバーは `skipped_incompatible`（`delta_kw` / `fcr_response_kw` とも `null`）で、503 も FCR と同じ条件で判定する。

**member_baselines配列要素**:

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `ems_id` | string | 必須 | 対象の物理 EMS ID（VPP 登録済みメンバー。`out_of_service` のメンバーも指定可）|
| `baseline_kw` | number | 必須 | ベースライン電力値（kW）（-999999.9〜999999.9）。`consumer` 単機メンバーは物理 EMS `/baseline` の開始時刻を含む 30 分スロット値（物理 EMS では使われず、各スロットの `/baseline` 登録値が使われる。`multi_component` メンバーへの `negawatt-spot` の指令も同様）、`generator` / `battery` はアグリの運転計画値 |

#### バリデーション一覧

物理 EMS API [§9.4 バリデーション](ems-openapi-v2.md#バリデーション) と整合する形で、VPP レベルの整合性チェックは以下の通り実施。

| 条件 | エラーコード | error_type | 対処 |
|------|:----:|------------|------|
| `sku: "fcr"` で `fcr_response_kw` 未指定 | 400 | `fcr_response_kw_required` | FCR 時は必須 |
| `sku: "fcr"` で `delta_kw` 指定 | 400 | `delta_kw_not_allowed_for_fcr` | FCR では `delta_kw` 指定不可 |
| `sku: "compound"` で `delta_kw` 未指定 | 400 | `delta_kw_required` | 複合商品では複合 ΔkW 約定量が必須 |
| `sku != "fcr"` かつ `sku != "compound"` で `delta_kw` 未指定 | 400 | `delta_kw_required` | 単独 SKU（FCR 以外）では必須 |
| `sku != "fcr"` かつ `sku != "compound"` で `fcr_response_kw` 指定 | 400 | `fcr_response_kw_not_allowed` | スタンドアロン SKU（FCR / compound 以外）では指定不可 |
| `fcr_response_kw ≤ 0` | 400 | `fcr_response_kw_must_be_positive` | 双方向幅は 0 より大きい値（`compound` で指定する場合も同じ）|
| `type` が `schedule` 以外、または `duration_minutes` を指定 | 400 | `invalid_parameter` | v1.5 で廃止。`type: "schedule"` と `start_time` / `end_time` で登録 |
| `start_time` / `end_time` が範囲外、または秒以下が 0 でない | 400 | `invalid_parameter` | §10 の範囲内で 1 分単位で指定 |
| `member_baselines` 未指定または空配列（待機指令を除く）| 400 | `member_baselines_required` | 全 `in_service` メンバー分の baseline_kw を必須指定 |
| `member_baselines[]` に `in_service` メンバーの一部が欠落（待機指令を除く）| 400 | `member_baselines_incomplete` | 全 `in_service` メンバー分を漏れなく指定 |
| `member_baselines[].ems_id` がVPPに未登録| 400 | `member_baselines_unknown_ems` | メンバー登録を先に実施 |
| `member_baselines[]` に同一 `ems_id` が重複 | 400 | `member_baselines_duplicate` | 各メンバーは 1 件のみ指定可 |
| 配下 `dispatchable` メンバー = 0（全員 out_of_service / weight=0。待機指令を除く。POST 時点で判定）| 503 | `no_dispatchable_members` | `/status` で稼働状況を確認し、復帰後に再送 |
| FCR・FCR を含む `compound` で、`fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバー = 0 | 503 | `no_dispatchable_members` | FCR応動可能なメンバー登録 |

> `compound` の内数チェック（`compound_breakdown_*`、`fcr_response_kw` が `|delta_kw|` を超える場合）と `schedule_split_too_narrow` は、[§9 エラーコード体系](#9-エラーコード体系) を参照。

**メンバー単位の整合性チェック（VPP は配信時に skipped_* で扱う）**:

VPP は配下メンバーの種別不一致を **エラーではなく、各メンバーの `dispatch_status` で表現**する。VPP全体の指令は受理し、不適合メンバーは按分対象から除外する設計。

| 条件 | dispatch_status | 説明 |
|------|----------------|------|
| メンバーが `status: 9`（out_of_service）| `skipped_out_of_service` | 残メンバーで自動再按分 |
| メンバーの `allocation_weight: 0` | `skipped_weight_zero` | 一時除外 |
| FCR、または FCR を含む compound で `fcr_capable: false` メンバー | `skipped_incompatible` | 残 fcr_capable メンバーで按分 |
| 下げ指令で `consumer` 単機メンバー、または `baseline_kw` が 0 以上（発電計画なし）の `generator` メンバー | `skipped_incompatible` | 残メンバーで再按分（generator は計画発電量の範囲で発電抑制として分配）|
| 下げ指令で、`baseline_kw` が 0 以上の `site_import_max_kw=0` の `multi_component` メンバー（受電不可で、下げる余地がない）| `skipped_incompatible` | 同上（`baseline_kw` が負のメンバーには、連系点目標 `baseline_kw + delta_kw` が 0 を超える分をクリップして分配）|
| 下げ指令で、consumer component のみで構成された `multi_component` メンバー | `skipped_incompatible` | 同上 |
| FIT 区分の generator メンバーへの待機指令以外の指令（市場応札 SKU、`sku: null` の運用指令）| `skipped_incompatible` | FIT 電源は指令の対象外（`site_capability.marketable: []`、物理 EMS [§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power) と整合）。待機指令は配信する |
| 上げ指令で、変動電源（`generator_kind` が `pv` / `wind`）の generator 単機メンバー、または `dr_capable: false` の consumer 単機メンバー | `skipped_incompatible` | 物理 EMS では 400 `not_supported`（物理 EMS [§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)）。残メンバーで再按分 |
| `consumer` 単機メンバーへ `jepx-da` / `jepx-ttv` 等の送電系SKU | `skipped_incompatible` | 逆潮流不可（物理 EMS [§9.4 逆潮流規制](ems-openapi-v2.md#逆潮流規制送電上限) と整合）|

> **skip 理由の優先順位**: 1 つのメンバーが複数のスキップ理由に該当する場合は、`skipped_out_of_service` > `skipped_weight_zero` > `skipped_incompatible` > `skipped_baseline_missing` の順で 1 つを返す。

> **配下メンバー単位の物理 EMS API バリデーション結果**: 各メンバーへの配信時、物理 EMS API の `/control/active_power` 側のバリデーション（`sku_not_marketable`、`reverse_power_flow_forbidden` 等）に該当した場合、VPP は当該メンバーを `skipped_incompatible` として扱い、`skip_reason` に物理 EMS側の `error_type` を格納した上で `uncovered_kw` に積算する（待機指令を除く。[待機指令の配信](#待機指令の配信)）。VPP リクエスト全体は 200 OK で受理される。

#### 待機指令の配信

待機指令（`sku` が `null` または省略、かつ `delta_kw` が 0）は、`in_service` 状態・`allocation_weight`・メンバー種別にかかわらず**全登録メンバーへ配信**する（`skipped_out_of_service` / `skipped_weight_zero` / `skipped_incompatible` / `skipped_baseline_missing` にしない）。停止中のメンバーにも配信することで、復帰後に古い指令が実行されることを防ぐ（物理 EMS は `status: 9` でもスケジュール登録を受理する）。停止中のメンバーへの待機指令の `dispatch_status` は、実行時刻に停止中のままでも `dispatched` とする（`skipped_out_of_service` にしない）。全メンバーが配信対象外の状態でも 503 にしない。待機指令では `member_baselines[]` を省略・空配列・一部のメンバーのみの指定にでき、含まれないメンバーへは `baseline_kw` なしで配信する（物理 EMS 上では `baseline_kw` 0 として扱われる。consumer 単機メンバーは `/baseline` の登録値。物理 EMS API [§9.5.2](ems-openapi-v2.md#952-スケジュール取得-get-controlactive_powerschedules)）。待機中もベースラインを維持するメンバー（generator を含むメンバー、consumer を含む `multi_component` メンバー等）は、`member_baselines[]` に元の指令と同じ値を必ず含める（省略すると 0 kW を基準に運転し、generator では発電停止に相当する）。待機指令は物理 EMS 側でも DR 指示のバリデーションの対象外（物理 EMS API [§9.4](ems-openapi-v2.md#dr-指示の追加バリデーション)）。物理 EMS が待機指令を拒否した場合は、当該メンバーを `failed` とし、`skip_reason` に物理 EMS の `error_type` を格納する。待機指令は、ベースラインを保持して待機させる指令で、指令をなくして自律運転に戻す場合は DELETE で取り消す（[§7.2](#72-delete-controlactive_powerschedules削除)）。実行中の指令を待機に切り替える例は [サンプル集 B.3.1](vpp-api-v1-samples.md#b31-待機指令実行中の指令を待機に切り替える)、上書き後の一覧は [B.4.3](vpp-api-v1-samples.md#b43-待機指令による上書き後の一覧)。

#### 物理 EMS 側エラー・実行時の扱い

| 物理 EMS応答 | VPP側の扱い |
|---|---|
| 400 / 422 系バリデーション（待機指令を除く。`sku_not_marketable` / `dr_cooldown_active` / `baseline_not_configured` / `reverse_power_flow_forbidden` 等）| `dispatch_status: skipped_incompatible` + `skip_reason` に当該 `error_type` を格納、`uncovered_kw` に積算 |
| 通信断・タイムアウト・5xx | 派生 `Idempotency-Key` で最大 3 回再試行 → 失敗確定で `dispatch_status: failed` + `skip_reason` に `delivery_failed` を格納、`uncovered_kw` に積算 |
| （配信の遅れで）配信時点で `end_time` までの残りが 1 分未満 | 登録せず `dispatch_status: failed` + `skip_reason` に `delivery_failed` を格納、`uncovered_kw` に積算（待機指令以外）|
| 按分・能力によるクリップ・実行時の再評価の結果、`fcr_response_kw` の配分が 0（`sku: "fcr"`。小数第 1 位への丸めで 0 になった場合を含む）| 配信せず `dispatch_status: skipped_incompatible`（`skip_reason` は `null`。下記「配分が 0 のメンバー」）|

**按分計算式**:

```
// delta_kw: リクエストパラメータ（VPP全体）、delta_kw(i): 各メンバーへの分配値
delta_kw(i)        = delta_kw × (weight_i / Σweight_in_service_weight_gt0)
dispatched_kw(i)   = baseline_kw(i) + delta_kw(i)
```

**按分例：3台構成、需要家B停止の場合（delta_kw=-49.0）**:

| EMS | resource_type | weight | 状態 | 実分配比率 | 指令値 |
|-----|--------------|--------|------|----------|--------|
| 蓄電所A | battery | 100 | in_service | 100/200=50% | **-24.5 kW** |
| 需要家B | consumer | 100 | out_of_service | スキップ | **指令なし** |
| 蓄電所C | battery | 100 | in_service | 100/200=50% | **-24.5 kW** |

> in_service Σweight = 100+100 = 200  
> 蓄電所A: -49.0×(100/200) = -24.5 kW  
> 蓄電所C: -49.0×(100/200) = -24.5 kW  
> uncovered_kw = 0.0

**指令の向き別の generator・consumer・`multi_component` の扱い**:

| `delta_kw` の符号 | `generator` / `consumer` への扱い | `multi_component` への扱い | `dispatch_status` |
|------------------|----------------------------------|-------------------|-------------------|
| 負（上げ：放電・発電・削減） | 通常通り分配（変動電源（`pv` / `wind`）・FIT 区分の generator と `dr_capable: false` の consumer はスキップ） | 通常通り分配（サイト合計として処理） | `pending` または `skipped_*` |
| 正（下げ） | generator: 発電抑制として分配（抑制できるのは計画発電量まで。連系点目標 `baseline_kw + delta_kw` が 0 を超える分はクリップし、ほかのメンバーへ再按分（最終残余は `uncovered_kw` に積算）。`baseline_kw` が 0 以上のメンバーと FIT 区分のメンバーは分配スキップ）。consumer: 分配スキップ。スキップ分は残メンバーで再按分 | `site_import_max_kw>0` の場合は受電可として扱う。`site_import_max_kw=0` のサイトは、`baseline_kw` が 0 以上なら分配スキップ。負なら連系点目標 `baseline_kw + delta_kw` が 0 を超える分をクリップし、ほかのメンバーへ再按分。consumer component のみのサイトは分配スキップ | スキップ時は `skipped_incompatible` |

> **`multi_component` の下げ指令対応**: 下げ指令（`delta_kw > 0` = 受電方向へのΔ。generator では発電抑制）の可否は **`site_import_max_kw`** で判定する（`site_export_max_kw` は送電＝逆潮流側の制約であり、下げ指令の可否判定には用いない。物理 EMS API [§3.4](ems-openapi-v2.md#34-逆潮流可否の判定) 参照）。`site_import_max_kw > 0` のサイトには分配する。`site_import_max_kw = 0` のサイトは、`baseline_kw` が負（送電中）なら連系点目標（`baseline_kw + delta_kw`）が 0 になるまで分配し（generator component の発電抑制など。0 を超える分はクリップしてほかのメンバーへ再按分）、`baseline_kw` が 0 以上なら分配をスキップする（`skipped_incompatible`）。consumer component のみで構成されたサイトは下げ指令の分配対象外（`skipped_incompatible`）。詳細は物理 EMS API（[ems-openapi-v2.md §3.1](ems-openapi-v2.md#31-統一リソースモデルcomponents-ベース)）参照。

**下げ指令時の再按分式**:

上表で分配をスキップするメンバー（consumer 単機メンバー、`baseline_kw` が 0 以上の generator メンバー、FIT 区分の generator メンバー、`baseline_kw` が 0 以上の `site_import_max_kw=0` の `multi_component` メンバー、consumer component のみの `multi_component` メンバー）を除いた、`in_service` かつ `weight>0` のメンバーで再按分する。generator メンバーへの配分のうち、計画発電量（`-baseline_kw`）を超える分はクリップし、ほかの能力超過と同じく余裕のあるメンバーへ再按分する（最終残余は `uncovered_kw` に積算。§6 の注意事項）。`site_import_max_kw=0` の `multi_component` メンバーへの配分のうち、連系点目標が 0 を超える分も同様にクリップする。

```
再按分比率(i) = weight_i / Σweight（分配対象の in_service かつ weight>0 のメンバーのみ）
各メンバー delta_kw(i) = delta_kw × 再按分比率(i)
```

例: battery 2台（weight=100, 100）、発電計画のある generator（FIT 区分以外）1台（weight=100）、consumer 単機 1台（weight=100）で下げ指令の場合
```
consumer をスキップ → Σweight = 100 + 100 + 100 = 300
battery A delta_kw(i) = delta_kw × (100 / 300)
battery B delta_kw(i) = delta_kw × (100 / 300)
generator delta_kw(i) = delta_kw × (100 / 300)（計画発電量を超える分はクリップし battery A・B へ再按分）
```

**FCR応動量の按分と能力超過時の挙動**:

`fcr_response_kw` を `fcr_capable: true` メンバーへ `allocation_weight` で按分する際、各メンバーの能力上限（双方向応動可能幅）を超える場合のクリップ・補完ロジックは以下の通り。

```
按分初期値:
fcr_response_kw(i) = fcr_response_kw × (weight_i / Σweight_fcr_capable_in_service)

メンバーiの能力上限:
fcr_capacity_max(i) = min(
  baseline_kw(i) - max_export_floor(i),    // 送電方向（上げ側）の応動可能幅（送電側上限まで）
  max_import_ceiling(i) - baseline_kw(i)   // 受電方向（下げ側）の応動可能幅（受電側上限まで）
)
  ※ battery: max_import_ceiling = import_power_available（連系点の受電可能電力）
            max_export_floor   = -export_power_available（連系点の送電可能電力）
            （下げ・上げの応動可能量 import_power_available − baseline_kw / export_power_available + baseline_kw と同じ読み方）
  ※ generator (thermal/pumped_storage 等): rated_output_kw / min_output_kw との差
  ※ consumer (高速応答DR): contract_kw / max_dr_reduction_kw との差

クリップ判定:
if fcr_response_kw(i) > fcr_capacity_max(i):
    overflow(i)        = fcr_response_kw(i) - fcr_capacity_max(i)
    fcr_response_kw(i) = fcr_capacity_max(i)
    残余を他の余裕メンバーで再按分（上限到達まで反復）
    最終残余は uncovered_kw に積算（sku: "fcr" の場合。FCR を含む compound は下記の注意事項）
```

**例: 3台構成、能力超過ケース（fcr_response_kw=3000）**:

| EMS | weight | 初期按分 | 能力上限 | クリップ後 | 備考 |
|-----|:------:|:--------:|:--------:|:----------:|------|
| 蓄電所P | 100 | 1000 | 800 | **800** | 200 オーバー → 残余按分対象 |
| 蓄電所Q | 100 | 1000 | 1500 | **1100** | 余裕 500。P の超過 200 のうち weight 比で 100 を吸収 |
| 蓄電所R | 100 | 1000 | 1100 | **1100** | 余裕 100。P の超過 200 のうち weight 比で 100 を吸収（ちょうど上限到達）|

```
uncovered_kw = 3000 - (800 + 1100 + 1100) = 0  // 完全補完
※ もし全メンバーが上限到達した場合、uncovered_kw に正値として積算（sku: "fcr" の場合）
```

**注意事項**:
- 未補完の電力量はレスポンスの`uncovered_kw`に返す（0.0の場合は完全補完）。`uncovered_kw`は`delta_kw`と同じ符号（上げ指令なら負値）で返す
- **応動量 0 の指令**: 市場応札 SKU（`sku` が `null` 以外）の `delta_kw: 0` は、その SKU のまま応動量 0 で保持する指令として受け付ける（約定中で指令量が 0 の時間帯の登録などに使う。取り消しではない。取り消しは DELETE、[§7.2](#72-delete-controlactive_powerschedules削除)）。通常の指令と同じ扱いとし（`member_baselines[]` は必須、分配可能メンバーが 0 なら 503）、上げ指令・下げ指令の向きによるスキップ（上表）は適用せず、分配対象の全メンバーへ `delta_kw: 0` を配信する（`uncovered_kw` は 0）。各メンバーは期間中 `baseline_kw` を目標に運転し（consumer 単機メンバーと、`multi_component` メンバーへの `negawatt-spot` では、物理 EMS は各 component に指令を与えず、`dr_active` は 0。物理 EMS API [§9.4](ems-openapi-v2.md#バリデーション)）、`active_sku` は指令の `sku`、`dispatched_delta_kw` は 0 となる（物理 EMS API [§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)。consumer 単機メンバーと、`multi_component` メンバーへの `negawatt-spot` では DR とみなされない）。待機指令（`sku: null`）とは、停止中・`allocation_weight: 0` のメンバーへ配信しない点と、`member_baselines[]` を省略できない点が異なる。向きに関係しないスキップ（FIT 区分の generator、consumer 単機メンバーへの `jepx-da` / `jepx-ttv` など）は、応動量 0 の指令にも適用する。`dr_capable: false` の consumer 単機メンバーは、物理 EMS が 400 `not_supported` で拒否するため `skipped_incompatible` となる。FCR を含む `compound` では `delta_kw: 0` を指定できない（`fcr_response_kw` は 0 より大きく `|delta_kw|` 以下のため、400 `compound_breakdown_value_exceeds_total`。FCR を含めずに指定する）
- **配分が 0 のメンバー**: 按分・能力によるクリップ・実行時の再評価の結果、`delta_kw` の配分が 0 となったメンバーには、`delta_kw: 0` のまま配信する（スキップしない。小数第 1 位への丸めで 0 になった場合を含む）。`sku: "fcr"` で `fcr_response_kw` の配分が 0 となったメンバーには配信しない（物理 EMS API が 0 以下の `fcr_response_kw` を 400 とするため）。当該メンバーは `skipped_incompatible`（`skip_reason` は `null`、`fcr_response_kw` は `null`）とし、実行時の再評価で 0 になった場合は、物理 EMS 上に配信済みの当該スケジュールの残りの時間帯を、再評価の時刻（分単位に切り上げ）から物理 EMS API の DELETE（時間帯指定）で取り消す（再評価に伴う処理で、物理 EMS は VPP が指定した時刻から取り消す。下記「配信されないメンバーの既存スケジュール」）。FCR を含む `compound` で `fcr_response_kw` の配分だけが 0 となったメンバーには、`fcr_response_kw` を省いて `delta_kw` だけを配信する（当該メンバーの `members[].fcr_response_kw` は `null`。`compound_breakdown` は参考情報のため、このメンバーへは付けずに配信し、`members[].compound_breakdown` も `null` とする）
- **FCR の場合の `uncovered_kw`**: FCR は双方向幅（絶対値）のため、`uncovered_kw` も 0 以上で返す（不足量の絶対値）。FCR を含む `compound` では、`uncovered_kw` は ΔkW 部分の不足量（`delta_kw` と同じ符号）とし、FCR 部分の不足は、`dispatch_status` が `skipped_*` / `failed` 以外のメンバーの `members[].fcr_response_kw` の合計とリクエストの `fcr_response_kw` の差で確認する（物理 EMS が拒否したメンバーと `failed` のメンバーも配分値を返すため、合計から除く）。この確認は POST 時点の配分に対するもので、§7.1 の一覧の `fcr_response_kw` は実行時の再按分を反映しない。実行中の配分は `/status/details` の `members[].fcr_response_kw` で確認する
- **分配可能メンバーが存在しない場合（全員`out_of_service`または`allocation_weight=0`、FCR・FCR を含む compound の時は `fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが0台）は503エラー**（待機指令を除く）。判定は POST 時点のメンバーの状態で行う（全員が一時的に停止中の場合は、復帰後に再送する）。POST 後、実行時の再評価で全メンバーがスキップとなった場合は、エラーにせず、指令値の全量を `uncovered_kw`（§7.1 の一覧）に積算する。POST 時点で、分配対象（`in_service` かつ `allocation_weight>0`）のメンバーが VPP の判定により全員 `skipped_incompatible` となる場合（下げ指令で分配できるメンバーがない等。`fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが 0 で 503 となる FCR・FCR を含む `compound` を除く）も、503 にせず全量を `uncovered_kw` に積算する
- **物理 EMS への配信時刻**: VPP から物理 EMS への配信には、物理 EMS 側の `start_time` の下限（現在時刻+1分）を適用しない。再試行などで配信時点が `start_time` を過ぎた場合は、配信時点を分単位に切り上げた時刻から `end_time` までを登録する（残りが 1 分未満の場合は登録しない。物理 EMS API [§8.2](ems-openapi-v2.md#82-スケジュール登録パラメータ未来時刻)）。登録しなかったメンバーは `failed`（`skip_reason: delivery_failed`）とし、待機指令以外では配分量を再按分せず `uncovered_kw` に積算する
- 配分値が各メンバーの応動可能量（`baseline_kw` を基準とした Δ の上限）を超える場合は、超過分をクリップし、余裕のあるほかの分配対象メンバーへ `allocation_weight` で再按分する（上限到達まで反復。FCR と同じ）。最終残余は `uncovered_kw` に積算。応動可能量は、下げ指令（正）では `import_power_available − baseline_kw`、上げ指令（負）では `export_power_available + baseline_kw` の大きさとする（§5 の値。generator 単機では下げ指令の上限が計画発電量 `−baseline_kw`、consumer 単機では上げ指令の上限が `baseline_kw` になる）。consumer 単機メンバーの削減は `max_dr_reduction_kw` も上限とする。`multi_component` メンバーへの `negawatt-spot` の指令では、実際の削減の上限は物理 EMS の中で決まり（consumer component の `max_dr_reduction_kw` と battery の負荷補填の範囲）、超える分は VPP の `uncovered_kw` に反映しない（物理 EMS API [§9.4](ems-openapi-v2.md#dr-指示の追加バリデーション)）
- POST の後に登録したメンバーは、登録済みのスケジュールの配分と `members[]` に含めない（次の指令から分配対象）
- スケジュール実行中に`/members/{ems_id}`でパラメータ変更を行っても、**実行中スケジュールへの影響はない**（次回指令から反映）。メンバーを削除した場合は、当該メンバーに配信済みのスケジュールを物理 EMS 上から取り消し（未実行は削除、実行中は打ち切り）、当該メンバーへの配分は実行時に残りのメンバーへ再按分する（§4.4）
- **スケジュール実行終了後**: スケジュールの実行が終わると（`end_time` 到達）、当該物理 EMS 上でその時刻から実行されるスケジュール（SKU を問わない）がなければ、各物理 EMS は指令のない状態（battery: 自律運転、generator: 発電抑制の指令を解除、consumer: DR 解除）に移行する。VPP API からの明示的な待機指令は不要（物理 EMS API [§9.4 指令終了後の挙動](ems-openapi-v2.md#指令終了後の挙動) と同方針）
- **実行時の baseline 欠落**: 実行時再評価で `in_service` となったメンバーに `member_baselines[]` の該当エントリが無い場合、当該メンバーは **`skipped_baseline_missing`** としてスキップし、残メンバーで自動再按分する（VPP は baseline を保管・補完しない）。待機指令は対象外で、`member_baselines[]` に含まれないメンバーへも `baseline_kw` なしで配信する（[待機指令の配信](#待機指令の配信)）
- **同一時間帯のスケジュール重複**: 同一時間帯に再登録した場合、既存スケジュールは SKU を問わず後勝ちルールで上書き（下記「後勝ちルールの適用範囲」）。同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合は `schedule_id` を引き継ぐ（新ID発番なし）。それ以外は今回登録された区間に新規 `schedule_id` を発番し、中間部分重複では分割で生じた後ろの部分にも新規 `schedule_id` を発番する。レスポンスの `affected_schedules` 配列で全 ID と動作（`created` / `inherited` / `split` / `deleted`）を返却する
- **配信されないメンバーの既存スケジュール**: 新しい指令で `skipped_*` となったメンバーについても、上書きされた VPP スケジュールの当該メンバーの部分は、後勝ちルールで削除・分割する（上書きは VPP スケジュールの全メンバーに及ぶ）。当該メンバーの物理 EMS 上の対応するスケジュールも、実行中のものを含めて、上書きされた時間帯を物理 EMS API の DELETE（時間帯指定）で削除・打ち切り・分割する（当該メンバーは、その時間帯は指令のない状態になる）。これは取り消し（[§7.2](#72-delete-controlactive_powerschedules削除)）ではなく上書きに伴う処理で、取り消す時間帯の開始時刻は新しい指令の `start_time` とする。物理 EMS は VPP が指定した時刻から取り消す（VPP API から配信される取り消しには、物理 EMS 側の取り消しの時刻の下限を適用しない。配信時点で過ぎている場合は、配信時点を分単位に切り上げた時刻から。物理 EMS API [§9.5.3](ems-openapi-v2.md#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）ため、旧指令は新しい指令の開始時刻以降に残らない
- **実行中スケジュールへの上書き POST**: 後勝ち上書きは実行中のスケジュールにも適用可能。新規 `start_time` は現在時刻+1分以降（物理 EMS API §8.2）のため、実行中スケジュールは interval splitting により**新規 `start_time` までの部分（既存 ID 継承、実行済みの実績を含む）と置換部分**に分割される。GC 指令の当日変更はこの上書きで行う。実行中の指令の取り消し（指令をなくす）は DELETE で行う（§7.2）
- **後勝ちルールの適用範囲**: SKU を問わず適用する（`sku: null` を含む）。期間が重なるスケジュールは後に登録したものが上書きし、同じ時刻に実行されるスケジュールは常に 1 つだけとなる
  - 同一期間 + **同一 SKU**（`jepx-da` ⇄ `jepx-ttv` を含む。同一の kWh ディスパッチカテゴリとして扱う、物理 EMS API [§10.3](ems-openapi-v2.md#103-jepx-時間前市場jepx-ttv) と整合）→ **上書き**（5 ケース処理。時間帯が完全一致する場合は `schedule_id` を継承）
  - 同一期間 + **異なる SKU**（`null` ⇄ 市場応札 SKU を含む。例: `frr` ⇄ `rr`、`compound` ⇄ `frr`、`fcr` ⇄ `jepx-da`）→ **上書き**（5 ケース処理。時間帯が完全一致する場合も `deleted` + `created`）
  - 1 つの VPP で同じ時間帯に複数の約定（例: 単独 `frr` と `compound`、`rr` と `frr`、`fcr` と `jepx-da`）を並行実行することはできない。FCR は `member_baselines[]` にほかの運転計画を含めて指定できる（応動レンジ `baseline_kw ± fcr_response_kw`）。複数の約定に同時に応動させる場合は、約定ごとに別の VPP（別のメンバー）で登録する
  - 詳細は物理 EMS API [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール) 参照

**`uncovered_kw != 0.0` 時の処理方針**:

`uncovered_kw != 0.0` の場合、VPP APIは部分補完を受理した上で200 OKを返す。残余分の処理はアグリゲーター側の責務とする。

| 発生原因 | 説明 |
|---------|------|
| 残メンバーの能力上限到達 | 再按分後の指令値が各メンバーの応動可能量（§6 の注意事項）を超え、クリップされた |
| 再按分先の不足 | VPP が事前に判定してスキップしたメンバー（`skipped_out_of_service` / `skipped_weight_zero` / VPP の種別判定による `skipped_incompatible` / `skipped_baseline_missing`）を除いて再按分した結果、残メンバー全員が能力上限に到達した |
| 物理 EMS の拒否・配信失敗 | 物理 EMS のバリデーションで拒否されたメンバー（`skipped_incompatible`、`skip_reason` に物理 EMS の `error_type`）と `failed` のメンバーへの配分量。配信後に判明するため再按分しない |

> VPP が事前に判定してスキップしたメンバーは自動再按分するため、スキップ**そのもの**では未補完は発生しない（残メンバーに十分な能力がある限り `uncovered_kw = 0.0`）。物理 EMS の拒否・配信失敗の分は再按分せず、そのまま `uncovered_kw` に積算する。

アグリゲーター側の対応例（VPP APIは関与しない）:
- `uncovered_kw` を計量・精算システムへ記録
- 別途VPP外リソース（他アグリゲーター等）で補完
- 上位システムへ補完不足をアラート通知

### 冪等性（Idempotency-Key）

物理 EMS API [§9.4 冪等性](ems-openapi-v2.md#冪等性) と同形式で `Idempotency-Key` ヘッダーをサポート。クライアント側のリトライ処理によって同一指令が重複配信されることを防ぐ。

#### スコープ
- **VPP ID 単位** で管理（同一キーでも別 VPP なら独立）
- **24 時間** で自動失効（同一キーが期限後再利用可能）
- 最大 **128 文字**（ASCII 印刷可能文字、`-` `_` `.` を含む）

#### 動作

| 条件 | 動作 |
|------|------|
| 初回リクエスト | 通常処理し、配下メンバーへ配信、レスポンスをキャッシュ |
| 同一キー＋同一リクエスト本文の再送 | キャッシュ済レスポンスを返却（**配下メンバーへの再配信は行われない**）|
| 同一キー＋**異なる**リクエスト本文 | **409 Conflict**（`error_type: idempotency_conflict`）|
| 24 時間経過後の再送 | 新規リクエストとして処理（再配信される）|

> **VPP配下メンバーへの伝播**: VPP `/control/active_power` の冪等性キーは VPP API レイヤーで管理される。物理 EMS API への配信時、VPP は各メンバーにも独立した `Idempotency-Key`（VPPキーから派生した値）を付与し、メンバー側の重複配信も防ぐ。アグリゲーターがこのキー設計を意識する必要はない。

### レスポンス例

→ **[サンプル集 B.3](vpp-api-v1-samples.md#b3-controlactive_power)**

### レスポンス項目定義

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `vpp_id` | string | - | VPP識別子 |
| `message` | string | - | 処理結果メッセージ |
| `control_type` | string | - | `schedule`（固定）|
| `delta_kw` | number\|null | kW | 指示したVPP全体の電力変化量（FCR以外）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。FCR 時は `null` |
| `fcr_response_kw` | number\|null | kW | VPP全体の FCR 応動可能量（双方向幅、絶対値）。`sku: "fcr"` または `sku: "compound"` で FCR を含む場合に非null |
| `compound_breakdown` | object\|null | kW | VPP 全体の複合商品容量内訳（参考情報）。`sku: "compound"` でクライアントが指定した場合のみ非 null。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`（[§6 リクエストパラメータ](#リクエストパラメータ定義) と同形式）|
| `uncovered_kw` | number | kW | 能力超過等で配分できなかった電力量。`delta_kw`と同じ符号（`sku: "fcr"` では 0 以上、FCR を含む `compound` では ΔkW 部分の不足量。§6 の注意事項）。0.0 = 完全補完。**POST 時点の各メンバーの状態・応動可能量（§6 の注意事項）で試算した予定値**（実行時の値は §7.1 の一覧で確認）|
| `sku` | string\|null | - | 応札商品SKU（市場応札を伴わない運用指令は `null`）|
| `schedule_id` | string | - | VPPスケジュール識別子。§7.2 の削除・§7.1 の一覧で使用する。既存スケジュールと重複する場合は、今回登録された区間の ID（同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合は継承した既存 ID、それ以外は新規 ID。物理 EMS API [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール) と同じ）。分割・削除された既存スケジュールは `affected_schedules` を参照 |
| `start_time` | string | - | 開始時刻 |
| `end_time` | string | - | 終了時刻 |
| `affected_schedules` | array | - | スケジュール重複解決の影響を受けた全スケジュール一覧。`schedule_id` / `action`（`created`/`inherited`/`split`/`deleted`）/ `start_time` / `end_time` を返却（後勝ちルール適用時）|
| `members` | array | - | 各物理 EMSへの分配結果 |
| `timestamp` | string | - | API応答時刻（ISO 8601形式） |

**members配列要素**:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `ems_id` | string | - | 物理 EMS識別子 |
| `label` | string | - | 識別用ラベル |
| `allocation_weight` | number | - | 指令時点の分配重み（監査証跡用） |
| `fcr_response_kw` | number\|null | kW | その物理 EMS への FCR 応動可能量配分（双方向幅、絶対値）。**`sku: "fcr"` または `sku: "compound"` で FCR を含む場合に非 null、それ以外は `null`**。VPP が POST 時点の判定でスキップしたメンバー（`fcr_capable: false`、停止中、FCR の配分が 0 など）と、FCR を含む `compound` で FCR の配分だけが 0 のため `fcr_response_kw` を省いて配信したメンバーは `null`。物理 EMS が拒否したメンバーと `failed` のメンバーは配分値 |
| `baseline_kw` | number\|null | kW | リクエストの `member_baselines[]` で指定された値（consumer 単機メンバーと `multi_component` メンバーへの `negawatt-spot` の指令の物理 EMS 上の値は `/baseline` の登録値）。**スキップ時も返す**（決済・計量用途のため）。`member_baselines[]` に含まれないメンバー（省略した `out_of_service` メンバー、待機指令で含まれないメンバー）は `null` |
| `delta_kw` | number\|null | kW | ベースラインからの変化量（ΔkW、連系点目標電力 = `baseline_kw + delta_kw` で派生）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。**FCR 以外で値あり**。**VPP の判定でスキップしたメンバーは `null`**（指令なし。物理 EMS が拒否したメンバーと `failed` のメンバーは配分値を返し、その値を `uncovered_kw` に積算）。**`pending` の場合は登録時計算値（予定値）**。`sku: "compound"` 時は複合 ΔkW 約定量の配分 |
| `compound_breakdown` | object\|null | kW | 当該メンバーへの複合商品容量内訳（**リクエストの top-level `compound_breakdown` を `allocation_weight` で按分した結果**、参考情報）。**`sku: "compound"` でクライアント指定時のみ非 null、それ以外は `null`**。VPP が POST 時点の判定でスキップしたメンバーは `null`（物理 EMS が拒否したメンバーと `failed` のメンバーは按分値）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`（[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `dispatch_status` | string | - | `dispatched`（実行時刻を迎え、物理 EMS で実行対象となった。停止中のメンバーへの待機指令も含む、[§6 待機指令の配信](#待機指令の配信)）/ `skipped_out_of_service`（停止中のためスキップ）/ `skipped_incompatible`（指令種別非対応でスキップ。FCR で `fcr_capable: false` のメンバー、`sku: "fcr"` で FCR の配分が 0 のメンバーを含む）/ `skipped_weight_zero`（`allocation_weight=0`のためスキップ）/ `skipped_baseline_missing`（実行時再評価で baseline 未指定）/ `failed`（物理 EMSへの配信失敗: 通信断・5xx・リトライ上限到達、配信時点で残り 1 分未満のため登録しなかった場合、または物理 EMS が待機指令を拒否。失敗分は `uncovered_kw` に積算）/ `pending`（物理 EMS に登録済み・実行時刻前）。POST のレスポンスでは `pending` / `skipped_*` / `failed` のいずれか |
| `skip_reason` | string\|null | - | `skipped_incompatible` / `failed` 時の詳細。物理 EMS API の `error_type`（`sku_not_marketable` / `dr_cooldown_active` / `baseline_not_configured` / `reverse_power_flow_forbidden` 等）または `delivery_failed` を格納。VPP の判定による `skipped_incompatible`（FCR で `fcr_capable: false`、下げ指令で分配できない等）とそれ以外は `null` |

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | パラメータ不正（範囲外、必須項目欠落など） |
| **404** | 指定した`vpp_id`が存在しない |
| **409** | `Idempotency-Key` の内容不一致（`idempotency_conflict`）|
| **503** | 分配可能メンバーなし（POST 時点で、全員`out_of_service`または`allocation_weight=0`。FCR・FCR を含む `compound` の時は `fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが0台。待機指令を除く） |

> 同一時間帯のスケジュールが既に存在する場合は**上書き**（DELETE不要）。`schedule_id` は同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合のみ既存のものを引き継ぐ。それ以外は分割・新規発番の結果を `affected_schedules` で返す。

**全台停止エラー（503）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 503,
    "message": "No dispatchable members available",
    "details": "Cannot dispatch power control. All 3 member(s) are out of service or have allocation_weight=0.",
    "error_type": "no_dispatchable_members"
  },
  "timestamp": "2026-04-04T10:30:00Z"
}
```

---

## 7. スケジュール管理 API

VPP スケジュールの一覧取得・取り消しを行う API 群。

### 7.1 GET `/control/active_power/schedules`（一覧取得）

```
GET /v1/vpp/{vpp_id}/control/active_power/schedules
```

**概要**: VPP全体（配下の物理 EMS含む）のスケジュール一覧を取得

### 取得範囲

スケジュールの取得対象は **過去 30 日 〜 未来 90 日**（`start_time` 基準）。それ以外（30 日超過の過去・90 日超過の未来）は取得不可。

| 範囲 | 値 | 備考 |
|------|----|----|
| 過去側 | 現在時刻 - 30 日 | 完了済みスケジュールも 30 日以内なら取得可。30 日以上前は履歴系 API（§8.1 / §8.2）で実績取得 |
| 未来側 | 現在時刻 + 90 日 | 登録可能範囲（最大 90 日先）と一致 |

### クエリパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `start_time_from` | string | 任意 | 取得対象スケジュールの最早 `start_time`（ISO 8601、現在時刻 - 30 日 以降）|
| `start_time_to` | string | 任意 | 取得対象スケジュールの最遅 `start_time`（ISO 8601、現在時刻 + 90 日 以前）|

> 取得範囲外を指定した場合は 400 エラー（`schedule_query_out_of_range`）。
>
> **ページネーション非対応**: 物理 EMS API [§9.5.2](ems-openapi-v2.md#952-スケジュール取得-get-controlactive_powerschedules) と同じく、本 API もページネーションをサポートしない。取得範囲を最大 120 日（過去30日 + 未来90日）に制限することで、単一レスポンスで完結する設計。1 VPP あたりのスケジュール件数は実運用上数百件以下を想定。

### レスポンス例

→ **[サンプル集 B.4.1](vpp-api-v1-samples.md#b41-controlactive_powerschedules一覧取得)**

### レスポンス項目定義

| 項目名 | 型 | 説明 |
|--------|------|------|
| `vpp_id` | string | VPP識別子 |
| `schedules` | array | VPP単位スケジュール一覧 |
| `timestamp` | string | API応答時刻（ISO 8601形式） |

**schedules配列要素**:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `schedule_id` | string | - | VPPスケジュール識別子 |
| `control_type` | string | - | `schedule`（固定） |
| `delta_kw` | number\|null | kW | VPP全体への電力変化量（FCR以外）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。FCR 時は `null` |
| `fcr_response_kw` | number\|null | kW | VPP全体の FCR 応動可能量（双方向幅、絶対値）。`sku: "fcr"` または `sku: "compound"` で FCR を含む場合に非null |
| `compound_breakdown` | object\|null | kW | VPP 全体の複合商品容量内訳（参考情報、クライアント指定時のみ非 null）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr` |
| `sku` | string\|null | - | 応札商品SKU（市場応札を伴わない運用指令は `null`）|
| `start_time` | string | - | 開始時刻（ISO 8601形式） |
| `end_time` | string | - | 終了時刻（ISO 8601形式） |
| `created_at` | string | - | 登録時刻（ISO 8601形式）。後勝ちルールで `schedule_id` を継承した場合は上書きの POST の時刻、分割で残った部分は元の値（物理 EMS API [§9.5.2](ems-openapi-v2.md#952-スケジュール取得-get-controlactive_powerschedules) と同じ）|
| `cancelled_at` | string\|null | - | 取り消しの受付時刻（ISO 8601形式）。DELETE（§7.2）で `end_time` が短縮されたスケジュールに設定する（再度打ち切った場合は、最後の取り消しの受付時刻）。それ以外は `null` |
| `uncovered_kw` | number | kW | 能力超過等で配分できなかった電力量。`delta_kw`と同じ符号（`sku: "fcr"` では 0 以上、FCR を含む `compound` では ΔkW 部分の不足量。§6 の注意事項）。0.0 = 完全補完。実行時刻前は POST 時点の試算値（予定値）、実行時刻以降は実行時の再評価の結果（実行中は 60 秒周期の再按分で更新し、終了後は終了時点の値）。`members[].delta_kw` は POST 時点の按分値のままで、実行中の配分は `/status/details` の `members[].active_power.dispatched_delta_kw` で確認する |
| `members` | array | - | 各物理 EMSへの分配情報。削除したメンバーは、削除の時点で、未実行のスケジュールから除く（実行中・完了済みには残る。[§4.4](#44-delete-membersems_id削除)）|

**members配列要素**:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `ems_id` | string | - | 物理 EMS識別子 |
| `label` | string | - | 識別用ラベル |
| `allocation_weight` | number | - | 指令時点の分配重み（監査証跡用） |
| `fcr_response_kw` | number\|null | kW | その物理 EMS への FCR 応動可能量配分（双方向幅、絶対値）。**`sku: "fcr"` または `sku: "compound"` で FCR を含む場合に非 null、それ以外は `null`**。VPP が POST 時点の判定でスキップしたメンバー（`fcr_capable: false`、停止中、FCR の配分が 0 など）と、FCR を含む `compound` で FCR の配分だけが 0 のため `fcr_response_kw` を省いて配信したメンバーは `null`。物理 EMS が拒否したメンバーと `failed` のメンバーは配分値 |
| `baseline_kw` | number\|null | kW | リクエストの `member_baselines[]` で指定された値（consumer 単機メンバーと `multi_component` メンバーへの `negawatt-spot` の指令の物理 EMS 上の値は `/baseline` の登録値）。**スキップ時も返す**（決済・計量用途のため）。`member_baselines[]` に含まれないメンバー（省略した `out_of_service` メンバー、待機指令で含まれないメンバー）は `null` |
| `delta_kw` | number\|null | kW | ベースラインからの変化量（ΔkW、連系点目標電力 = `baseline_kw + delta_kw` で派生）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。**FCR 以外で値あり、FCR 時は `null`**。**VPP が POST 時点の判定でスキップしたメンバーは `null`**（指令なし。物理 EMS が拒否したメンバーと `failed` のメンバーは配分値）。**`pending` の場合は登録時計算値（予定値）**。`sku: "compound"` 時は複合 ΔkW 約定量の配分 |
| `compound_breakdown` | object\|null | kW | 当該メンバーへの複合商品容量内訳（参考情報）。**`sku: "compound"` でクライアント指定時のみ非 null**、それ以外は `null`。VPP が POST 時点の判定でスキップしたメンバーは `null`（物理 EMS が拒否したメンバーと `failed` のメンバーは按分値。POST 時点の値のまま）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`（[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `dispatch_status` | string | - | `dispatched`（実行時刻を迎え、物理 EMS で実行対象となった。停止中のメンバーへの待機指令も含む、[§6 待機指令の配信](#待機指令の配信)）/ `skipped_out_of_service`（停止中のためスキップ）/ `skipped_incompatible`（指令種別非対応でスキップ。FCR で `fcr_capable: false` のメンバー、`sku: "fcr"` で FCR の配分が 0 のメンバーを含む）/ `skipped_weight_zero`（`allocation_weight=0`のためスキップ）/ `skipped_baseline_missing`（実行時再評価で baseline 未指定）/ `failed`（物理 EMSへの配信失敗（残り 1 分未満のため登録しなかった場合を含む）、または物理 EMS が待機指令を拒否）/ `pending`（物理 EMS に登録済み・実行時刻前）。POST のレスポンスでは `pending` / `skipped_*` / `failed` のいずれか。一覧では、実行時刻以降は実行時の再評価の結果（停止中によるスキップなど）に更新する（実行中は 60 秒周期で更新し、終了後は終了時点の値。`uncovered_kw` と同じ）。このとき `delta_kw` / `fcr_response_kw` は POST 時点の値のまま（`null` は、VPP が POST 時点でスキップと判定したメンバーに限る）。削除したメンバーの扱いは [§4.4](#44-delete-membersems_id削除)|
| `skip_reason` | string\|null | - | `skipped_incompatible` / `failed` 時の詳細（物理 EMS API の `error_type` または `delivery_failed`）。VPP の判定による `skipped_incompatible` とそれ以外は `null` |
| `cancel_status` | string\|null | - | DELETE（§7.2）で打ち切られたスケジュール（`cancelled_at` が非 null）での、当該メンバーの物理 EMS 上の個別スケジュールの取り消し結果。`cancelled`（取り消し済み。その時間帯に新しい指令が配信されて上書きされた場合と、メンバーの削除で再試行を終えた場合を含む）/ `pending`（物理 EMS へ未達で、VPP が再試行中）/ `failed`（取り消しが届かないまま、取り消す時間帯の終了時刻を過ぎた。当該メンバーは元の指令を最後まで実行した）。取り消されていないスケジュールと、POST 時点でスキップされ物理 EMS に登録していないメンバーは `null` |

---

### 7.2 DELETE `/control/active_power/schedules`（削除）

```
DELETE /v1/vpp/{vpp_id}/control/active_power/schedules?schedule_id={schedule_id}
DELETE /v1/vpp/{vpp_id}/control/active_power/schedules?start_time={start_time}&end_time={end_time}
```

**概要**: VPPスケジュールを取り消す（配下メンバーの物理 EMS に配信した個別スケジュールも連動して取り消す）。開始前のスケジュールは削除し、実行中のスケジュールは打ち切る。取り消した後、各物理 EMS は指令のない状態（自律運転）に移行する（§6「スケジュール実行終了後」と同じ）。物理 EMS API [§9.5.3](ems-openapi-v2.md#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id) と同じ仕様（取り消しの時刻は、どちらも受付時刻の 1 分先。配下メンバーへの連動と `members[]` は VPP API 固有。下記）

> **取り消し・待機・変更の使い分け**: 指令をなくして自律運転に戻す場合は本 API（DELETE）で取り消す。ベースラインを保持して待機させる場合は待機指令（`sku: null`、`delta_kw: 0`）を POST する（[§6 待機指令の配信](#待機指令の配信)）。別の指令に差し替える場合は、同じ時間帯に POST して後勝ちルールで上書きする（§6）。

### クエリパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `schedule_id` | string | △ | VPPスケジュール識別子（スケジュール指定）。`start_time` / `end_time` と同時に指定できない |
| `start_time` | string | - | 取り消す時間帯の開始時刻（時間帯指定。ISO 8601形式、1 分単位）。省略時、または取り消しの時刻より前の場合は、取り消しの時刻から |
| `end_time` | string | △ | 取り消す時間帯の終了時刻（時間帯指定。ISO 8601形式、1 分単位。取り消しの時刻より後、現在時刻 + 90 日 以前）|

`schedule_id` と `end_time` のどちらか一方が必須（両方を指定した場合、どちらも指定しない場合は 400 `invalid_parameter`）。

### 取り消しの動作

**取り消しの時刻**は、受付時刻+1分を分単位に切り上げた時刻とする（受付から 1 分以上 2 分以内の先。§6 の POST の `start_time` の下限と同じ決め方で、物理 EMS API も同じ。例: 14:40:30 に受け付けた場合は 14:42）。取り消しの時刻までの部分は、元の指令のまま実行される。VPP は、この時刻を開始時刻とする時間帯指定の DELETE を各メンバーの物理 EMS へ配信し、物理 EMS は VPP が指定した時刻で打ち切る（VPP API から配信される取り消しには、物理 EMS 側の取り消しの時刻の下限を適用しない。物理 EMS API [§9.5.3](ems-openapi-v2.md#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）。そのため、全メンバーが同じ時刻に打ち切られる。再試行などで配信が遅れ、届いた時点でこの時刻を過ぎている場合、当該メンバーは届いた時点を分単位に切り上げた時刻から打ち切られる（VPP スケジュールの `end_time` より遅れる）。メンバーの登録・削除に伴う取り消し（[§4.2](#42-post-members登録) / [§4.4](#44-delete-membersems_id削除)）も同じ時刻の決め方とする。上書き POST や実行時の再評価に伴う打ち切り（[§6 注意事項](#6-有効電力制御-controlactive_power)）は取り消しではなく、開始時刻は VPP が指定する（新しい指令の `start_time`、再評価の時刻）。

**スケジュール指定**（`schedule_id`）:

| 対象のスケジュール | 動作 | `affected_schedules[].action` |
|------|------|------|
| `start_time` が取り消しの時刻以降（開始前）| スケジュールごと削除 | `deleted` |
| 取り消しの時刻が `start_time` より後で `end_time` より前（実行中・開始直前）| 打ち切り。`end_time` を取り消しの時刻に短縮し、`schedule_id` は継承する（実行済みの部分は残る）。`cancelled_at` に取り消しの受付時刻を設定する（打ち切り済みのスケジュールを再度打ち切った場合は、最後の取り消しの受付時刻） | `split` |
| `end_time` が取り消しの時刻以前（取り消しの時刻までに終了する。完了済みを含む）で、取り消しをしていない | 409 `schedule_not_deletable` | - |
| 取り消してから 24 時間以内の再送（DELETE で打ち切られ（`cancelled_at` が非 null）、`end_time` が取り消しの時刻以前のスケジュール。または DELETE で削除した `schedule_id`）| **再送**として 200 を返す（何も変更しない）。`affected_schedules` と `members` は空配列。24 時間（`Idempotency-Key` の保持期間と同じ）を過ぎた後は、打ち切り済みのスケジュールは 409、削除した `schedule_id` は 404 | -（空配列）|

**時間帯指定**（`start_time` / `end_time`）: 指定した時間帯にかかる VPP スケジュールを、後勝ちルールの分割（§6、物理 EMS API [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール)）と同じ切り出しで削除・短縮・分割する。後勝ちルールで分割され複数の `schedule_id` にまたがった指令をまとめて取り消す場合に使う。

| 対象のスケジュール | 動作 | `affected_schedules[].action` |
|------|------|------|
| 時間帯に完全に含まれる | 削除 | `deleted` |
| 前の部分だけが残る | `end_time` を短縮（`schedule_id` を継承、`cancelled_at` を設定）| `split` |
| 後ろの部分だけが残る | `start_time` を後ろへ移動（`schedule_id` を継承）| `split` |
| 時間帯が中間をくり抜く | 前の部分は `schedule_id` を継承（`cancelled_at` を設定）、後ろの部分は新規 `schedule_id` を発番 | `split` + `created` |

時間帯にかかる VPP スケジュールがない場合は、200 で `affected_schedules` は空配列とする（404 にしない）。

**配下メンバーへの連動**:

- VPP は、取り消した VPP スケジュール（の取り消した部分）から配信した配下メンバーの物理 EMS 上の個別スケジュールを、物理 EMS API の DELETE（取り消した時間帯を指定した時間帯指定）で取り消す（開始前は削除、実行中は打ち切り）。メンバーの物理 EMS 上のスケジュールは VPP が配信したものだけのため（[§1](#1-概要)）、ほかのスケジュールを巻き込むことはない
- 対象は、当該 VPP スケジュールから配信したスケジュールが物理 EMS 上にある全メンバー。`in_service` 状態・`allocation_weight`・メンバー種別を問わない。POST 時点でスキップされ、物理 EMS に登録していないメンバーは対象外（レスポンスの `members[]` にも含めない）
- **実行済みの部分は削除できない。** 完了済みのスケジュールと、打ち切り済みのスケジュール（打ち切りまでの部分）は、DELETE でも上書き POST でも削除・変更されず、履歴として §7.1 の一覧で取得できる（過去 30 日）。削除されるのは、未実行のスケジュール（実行中のスケジュールは未実行の部分）だけである
- 取り消した後、各物理 EMS は、その時刻から実行されるスケジュールがなければ指令のない状態に移行する。consumer 単機メンバーの DR 指示、`multi_component` メンバーへの `negawatt-spot` の指令も同じ方法で取り消す（`member_baselines[]` の指定は不要）
- メンバーの物理 EMS へ取り消しが届かなくても（通信断・タイムアウト・5xx）、VPP の DELETE は 200 とし、VPP スケジュールは取り消し済みとする。当該メンバーはレスポンスで `members[].cancel_status: pending` とし、**VPP が、最初に決めた時間帯（取り消しの時刻から）のまま、取り消しが届くまで 60 秒周期で再試行する**（クライアントは DELETE を再送しない）。再試行で届いた時点で取り消しの時刻を過ぎている場合、当該メンバーは届いた時点を分単位に切り上げた時刻から打ち切られる（上記「取り消しの時刻」）。再試行は、取り消しが届いた時点、取り消す時間帯の全体が、当該メンバーへ配信された新しい指令で覆われた時点（新しい指令が後勝ちルールで上書き済みのため。一部だけ覆われた場合は、覆われていない部分の再試行を続ける）、取り消す時間帯の終了時刻を過ぎた時点（取り消す対象が残っていないため。届いた時点で残りが 1 分未満の場合も同じ）、当該メンバーが VPP から削除された時点（削除時の取り消しが同じ範囲を取り消すため。[§4.4](#44-delete-membersems_id削除)）で終える
- 再試行の結果は、打ち切られたスケジュールでは §7.1 の一覧の `members[].cancel_status` で確認する。スケジュールごと削除された場合（一覧に残らない）は、VPP `/status/details` の当該メンバーの `active_sku` / `active_power.dispatched_delta_kw`、または物理 EMS API の `GET /control/active_power/schedules`（スケジュールの参照）で確認する

### レスポンスボディ

| 項目名 | 型 | 説明 |
|--------|------|------|
| `vpp_id` | string | VPP識別子 |
| `message` | string | 結果メッセージ |
| `schedule_id` | string | 取り消した VPP スケジュール識別子（スケジュール指定の場合のみ）|
| `affected_schedules` | array | 取り消しの影響を受けた VPP スケジュールの一覧。`schedule_id` / `action`（`deleted` / `split` / `created`）/ `start_time` / `end_time`（取り消し後の値。`deleted` は削除前の値）。§6 のレスポンスと同じ形式 |
| `members` | array | 物理 EMS 上の個別スケジュールを取り消したメンバーの一覧（対象のメンバーがなければ空配列）|
| `members[].ems_id` | string | 物理 EMS識別子 |
| `members[].label` | string | 識別用ラベル |
| `members[].cancel_status` | string | `cancelled`（物理 EMS 上のスケジュールを取り消し済み）/ `pending`（物理 EMS へ未達で、VPP が 60 秒周期で再試行中。「配下メンバーへの連動」参照）|
| `timestamp` | string | API応答時刻（取り消しの受付時刻。ISO 8601形式）|

### レスポンス例

→ **[サンプル集 B.4.2](vpp-api-v1-samples.md#b42-controlactive_powerschedules削除)**

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | `schedule_id` と `start_time` / `end_time` の同時指定、どちらも未指定、時刻の形式・範囲の不正（`invalid_parameter`）|
| **404** | 指定したスケジュールIDが存在しない（DELETE で削除してから 24 時間以内の `schedule_id` の再送は 200）|
| **409** | 実行済みのスケジュール（完了済みと、打ち切りから 24 時間を過ぎた打ち切り済み）は取り消し不可（`schedule_not_deletable`。履歴として残す。取り消してから 24 時間以内の再送は 200）|

---

## 8. 履歴 API

VPP 配下メンバーの時系列データ・累積電力量を取得する API 群。

### 8.1 POST `/measurements/active_power`（瞬時電力履歴）

```
POST /v1/vpp/{vpp_id}/measurements/active_power
```

**概要**: VPP配下の各物理 EMSの電力値（kW）時系列データをメンバー別に一括取得する。

**保管期間**: **60 日**（それ以前のデータは取得不可、404）。**サンプリング間隔**: `1` / `60` / `1800` / `3600` / `86400` 秒の 5 値。

### リクエストパラメータ

```json
{
  "request_id": "vpp_report_req_001",
  "start_time": "2026-04-04T00:00:00Z",
  "end_time": "2026-04-05T00:00:00Z",
  "interval_seconds": 60
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `request_id` | string | 任意 | リクエスト識別子（レスポンスにそのまま返す） |
| `start_time` | string | 必須 | 取得開始時刻（ISO 8601形式、**過去 60 日以内**。それ以前は 404） |
| `end_time` | string | 必須 | 取得終了時刻（ISO 8601形式）。取得期間は最大31日 |
| `interval_seconds` | integer | 任意 | サンプリング間隔（秒）。**`1`（高頻度）/ `60` / `1800` / `3600` / `86400` の 5 値のみ**指定可（それ以外は 400 `invalid_parameter`）。省略時は 60。期間との組み合わせで時系列ポイント数が44,640以下になること。物理 EMS API [§9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) と同一 |
| `ems_ids` | array | 任意 | 取得対象メンバー（物理 EMS ID）の絞り込み。省略時は取得期間中に登録されていた全メンバー（削除済みのメンバーも指定できる）。複合上限（下記）の評価も指定メンバー数で行う |
| `include_components` | boolean | 任意 | `true` 指定時、`multi_component` メンバーの `members[]` 要素に `components[]`（component 個別値）を含めて返却。デフォルト `false`（従来動作）。レスポンスサイズが component 数に比例して増加するため、`ems_ids` での絞り込み併用を推奨 |

### レスポンス例

→ **[サンプル集 B.5](vpp-api-v1-samples.md#b5-measurementsactive_power)**

### レスポンス項目定義

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `vpp_id` | string | - | VPP識別子 |
| `request_id` | string | - | リクエスト識別子（リクエストで省略時はnull） |
| `start_time` | string | - | 取得開始時刻（ISO 8601形式） |
| `end_time` | string | - | 取得終了時刻（ISO 8601形式） |
| `interval_seconds` | integer | 秒 | データ間隔 |
| `data` | array | - | 履歴データ配列 |
| `timestamp` | string | - | API応答時刻（ISO 8601形式） |

**data配列要素**（top-level 集計値 + `members[]` 構造、物理 EMS API [§9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) と同一フィールド名）:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `timestamp` | string | - | レコード時刻（ISO 8601形式） |
| `current_kw` | number | kW | 配下 `in_service` メンバーの `current_kw` 稼働中合算 |
| `baseline_kw` | number | kW | 配下 `in_service` メンバーの `baseline_kw` 稼働中合算 |
| `delta_kw` | number\|null | kW | 配下 `in_service` メンバーの `delta_kw` 稼働中合算（`null` は除外）|
| `dispatched_delta_kw` | number\|null | kW | 配下 `in_service` メンバーの `dispatched_delta_kw` 合算（`null` は除外、全 `null` なら本フィールドも `null`、FCR のみ実行中 / 実行中のスケジュールがない時は `null`）。各メンバーの値は、待機指令と、応動量 0 の指令（`delta_kw: 0`）の実行中は `0` |
| `fcr_response_kw` | number\|null | kW | 配下 `in_service` メンバーの `fcr_response_kw` 合算（`null` は除外。全稼働中メンバーが `null` なら `null`。いずれかの稼働中メンバーで FCR を含む指令の実行中は `active_sku` によらず非null）|
| `compound_breakdown` | object\|null | kW | VPP レベルの複合商品容量内訳（メンバーの `compound_breakdown` 合算、いずれかのメンバーで `compound` の指令の実行中のみ非null（`active_sku` によらない）、参考情報）|
| `active_sku` | string\|null | - | VPP レベル応動 SKU（全 `in_service` メンバーで一致時のみ当該値、不一致時は `"mixed"`、非応動時 `null`、**複合応動中は `"compound"`**）|
| `members` | array | - | メンバー別データ（`actual_frequency` 等の系統状態フィールドはメンバー側のみ）|

**data[].members配列要素**:

凡例: **✓** = 必ず返却 / **–** = 返却しない（または常に `null`）/ **△** = 条件付き返却（説明欄参照）。`multi_component` 列はサイトレベル値（component 個別値はデフォルトでは返却せず、リクエストで `include_components: true` を指定した場合のみ `members[].components[]` に格納して返却）

| 項目名 | 型 | 単位 | battery | generator | consumer | multi_component | 説明 |
|--------|------|------|:-:|:-:|:-:|:-:|------|
| `ems_id` | string | - | ✓ | ✓ | ✓ | ✓ | 物理 EMS識別子 |
| `current_kw` | number | kW | ✓ | ✓ | ✓ | ✓ | **連系点絶対電力**（実測、受電+/送電-）。物理 EMS API の `current_kw` と同義 |
| `baseline_kw` | number | kW | ✓ | ✓ | ✓ | ✓ | ベースライン電力値（存在しない場合は0.0として扱う）|
| `delta_kw` | number\|null | kW | ✓ | ✓ | ✓ | ✓ | **実測差分** = `current_kw - baseline_kw`（FCR 応動中も値を返す。計測欠損時は `null`）。物理 EMS API [§4.2](ems-openapi-v2.md#42-電力フィールドの関係式) の `delta_kw` と同義 |
| `dispatched_delta_kw` | number\|null | kW | ✓ | ✓ | ✓ | ✓ | **その時点で実行中のスケジュールから配信されていた指令Δ電力**（時系列達成度分析用）。実行中のスケジュールがない時刻・FCR のみ実行中は `null`、待機指令と、応動量 0 の指令（`delta_kw: 0`）の実行中は `0`、`status: 9`（out of service）の間は、待機指令の実行中でも `null`。`delta_kw / dispatched_delta_kw` で時系列達成度を算出可能。物理 EMS API [§9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) と同値 |
| `fcr_response_kw` | number\|null | kW | △ | △ | △ | △ | FCR 応動可能量（双方向幅、絶対値）。FCR を含む指令の実行中に非null（`status: 9` の間は `null`。物理 EMS API [§9.2.2](ems-openapi-v2.md#922-statusdetails-詳細)）、`/specifications.fcr_capable: true` のみ意味を持つ |
| `compound_breakdown` | object\|null | kW | △ | △ | △ | △ | その時点で当該メンバーに配信されていた複合商品容量内訳（参考情報、登録時にクライアント指定があった場合のみ）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`。`compound` の指令の実行中のみ非 null（[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `output_control_limit` | integer\|null | % | ✓ | ✓ | – | ✓ | 出力制御上限。consumer は `null` |
| `soc` | number\|null | % | ✓ | – | – | – | 現在 SOC（`multi_component` サイトレベルでは集約値を返さず、必要なら `include_components: true` で battery component の `soc` を取得）|
| `active_sku` | string\|null | - | ✓ | ✓ | ✓ | ✓ | 応動中SKU。非応動時・`status: 9` の間は `null`、**複合応動中は `"compound"`**|
| `dr_active` | integer\|null | - | – | – | ✓ | △ | DR削減モード実行状態（0/1）。`multi_component`: consumer component を含む場合のみ意味を持つ |
| `dr_target_reduction_kw` | number\|null | kW | – | – | △ | △ | DR指令削減量。非応動時 `null`、`multi_component`: 同上 |
| `dr_actual_reduction_kw` | number\|null | kW | – | – | △ | △ | DR実履行量 = `baseline_kw - current_kw`。非応動時 `null`、`multi_component`: 同上 |
| `irradiance_w_m2` | number\|null | W/m² | – | △ | – | △ | 日射強度（PV のみ、任意。`multi_component` では generator component が PV の場合に集約値）|
| `actual_frequency` | number | Hz | ✓ | ✓ | ✓ | ✓ | 系統周波数 |
| `components` | array | - | – | – | – | △ | **`include_components: true` 指定時のみ**返却。各要素は物理 EMS API [§9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) の `components[]` と同一定義（`component_id` / `component_type` / `current_kw` / `delta_kw` / `baseline_kw` / `soc` / `irradiance_w_m2` / `output_control_limit` 等のサブセット）。蓄電池の充放電電力・PV の発電電力の監視は本フィールドの `current_kw`（受電+/送電-）で取得できる |

> **静的属性は本 API で返却しない**: `resource_type` / `label` 等のメンバー登録情報や `/specifications` 由来の静的属性（`fcr_capable` / `dr_capable` / `voltage_class` / `measurement_point` 等）はメンバーごとの**履歴サンプル**には含めない（時系列の各サンプルで同じ値を繰り返さないため）。クライアントは VPP `/members` または物理 EMS API [`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications) で取得・キャッシュし、`ems_id` で突合する運用前提。

**データ取得ルール**:

- データが存在しないタイムスタンプは `data[]` に含まれない（null 埋め・0 埋めなし）
- 当該時間帯にVPPに未登録だったEMSは `members` に含まれない
- 計測欠損（通信断等）のタイムスタンプも `data[]` に含まれない
- `out_of_service` だったメンバーも、計測値が存在する場合は `members` に含まれる

> **アグリゲーター側の実装注意**: `data[]` のタイムスタンプは連続することが保証されない。返却されたタイムスタンプが `interval_seconds` 間隔で飛んでいる場合は、その区間のデータが欠損していると判断すること。欠損補完（前値保持・線形補間など）が必要な場合はアグリゲーター側で実施する。

**時系列ポイント数上限**: 44,640（`data[]` の長さ = `ceil((end_time - start_time) / interval_seconds)`）

> 44,640 = 31日 × 24時間 × 60ポイント/時（60秒間隔）を基準として設定。

**複合上限（レスポンスサイズ抑制）**: 時系列ポイント数 × 取得対象メンバー数 ≤ **446,400**。超過時は 410 エラー（`data_points_exceeded`）。例: 100 メンバーの VPP ではポイント数 4,464 まで（31 日取得なら `interval_seconds: 1800` 以上）。`ems_ids` で取得対象を絞り込むことで上限内に収められる。`include_components: true` 指定時も上限評価は同一（component 数は乗算しない）だが、レスポンスサイズは component 数に比例して増加するため `ems_ids` 絞り込みの併用を推奨。

**主要な組み合わせ例**:

| 期間 | interval_seconds | 時系列ポイント数 | 可否 |
|------|-----------------|----------------|------|
| 31日 | 60（デフォルト） | 44,640 | ✅ |
| 31日 | 1800 | 1,488 | ✅ |
| 31日 | 86400 | 31 | ✅ |
| 12時間 | 1 | 43,200 | ✅ |
| 1日 | 1 | 86,400 | ❌ 410エラー |
| 31日 | 1 | 2,678,400 | ❌ 410エラー |

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | パラメータ不正（`start_time` > `end_time`、`interval_seconds` が `1` / `60` / `1800` / `3600` / `86400` 以外 等） |
| **410** | 取得期間が31日を超過 |
| **410** | 時系列ポイント数が44,640を超過、または複合上限（ポイント数 × 取得対象メンバー数 > 446,400）を超過 |
| **404** | 指定した`vpp_id`が存在しない |
| **404** | 指定した`start_time`以前のデータが保管期間（60日）外で存在しない |

---

### 8.2 POST `/measurements/energy`（電力量履歴）

```
POST /v1/vpp/{vpp_id}/measurements/energy
```

**概要**: VPP配下の各物理 EMSの期間内累積電力量（kWh）をメンバー別に取得し、VPP全体の合計値も併せて返却する。精算・履行評価・運用レポート用途。

**保管期間**: **12 か月（365 日）**（それ以前のデータは取得不可、404）。**最小取得期間**: 60 秒。

### リクエストパラメータ

```json
{
  "request_id": "vpp_energy_req_001",
  "start_time": "2026-04-01T00:00:00Z",
  "end_time": "2026-04-30T23:59:59Z"
}
```

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `request_id` | string | 任意 | リクエスト識別子（レスポンスにそのまま返す） |
| `start_time` | string | 必須 | 取得開始時刻（ISO 8601形式、**過去 12 か月（365 日）以内**。それ以前は 404） |
| `end_time` | string | 必須 | 取得終了時刻（ISO 8601形式）。取得期間は最大31日。`start_time` から **最小 60 秒以降** |
| `interval_seconds` | integer | 任意 | 集計粒度（秒）。**`1800`（30 分コマ）/ `3600`（1 時間）/ `86400`（日次）の 3 値のみ**指定可（それ以外は 400 `invalid_parameter`）。**省略時は期間全体を 1 レコードとして返却**。レスポンスは指定有無によらず常に `data[]` 形式（[後述](#レスポンス構造data-統一)）。物理 EMS API [§9.8 レスポンス構造](ems-openapi-v2.md#レスポンス構造data-統一) と同一の区切り方（`start_time` 起点、最終レコードは `end_time` 打ち切り。精算コマ突合時は 30 分境界起点を推奨）|
| `ems_ids` | array | 任意 | 取得対象メンバー（物理 EMS ID）の絞り込み。省略時は取得期間中に登録されていた全メンバー（削除済みのメンバーも指定できる）。複合上限（下記）の評価も指定メンバー数で行う（§8.1 と同仕様）|
| `include_components` | boolean | 任意 | `true` 指定時、`multi_component` メンバーの `members[]` 要素に `components[]`（経路追跡フィールドを含む component 個別値）を含めて返却。デフォルト `false`（従来動作）|

### レスポンス例

→ **[サンプル集 B.6](vpp-api-v1-samples.md#b6-measurementsenergy)**

### レスポンス構造（data[] 統一）

`/measurements/energy` のレスポンスは、`interval_seconds` の指定有無によらず**常に `data[]` 配列**で返却する（`/measurements/active_power` §8.1・物理 EMS API [§9.8](ems-openapi-v2.md#レスポンス構造data-統一) と同じ考え方。クライアントは常に `data[]` を読めばよい）:

| `interval_seconds` | `data[]` の内容 |
|---|---|
| 省略時 | **期間全体を 1 レコード**（レコードの `start_time` / `end_time` = リクエスト指定値）|
| `1800` / `3600` / `86400` | 期間を集計粒度ごとに区切った複数レコード（30 分コマ別 / 1 時間別 / 日次）|

> **v1.2 からの非互換変更**: v1.2 以前は kWh 系集計値と `members[]` を top-level に直接配置していたが、v1.3 で常に `data[]` 配列内に統一した（[§12 変更履歴](#12-変更履歴) v1.3 参照）。

30 分コマ単位の精算検証（インバランス明細確認・JEPX コマ別約定量との突合・FIP プレミアム対象量の 30 分区分算定）や日次レポートを、**VPP API のみで完結**して行える（物理 EMS API の直接呼び出しは不要）。

**data[] 各レコードの構成**（§8.1 と同型の「集計区間 + 集計値 + `members[]`」構造）:

| 項目名 | 説明 |
|--------|------|
| `start_time` / `end_time` | 当該レコードの集計区間（ISO 8601 UTC。最終レコードのみ端数期間になり得る）|
| 集計値 | kWh 系フィールド（`import_kwh` / `export_kwh` / `self_consumed_kwh` / `dr_delivered_kwh` / `curtailed_kwh` / `imbalance_kwh`）。値は**当該区間の配下メンバー合算** |
| `members[]` | メンバー別の当該区間集計値（後述の members 配列要素表と同一フィールド定義。`include_components: true` 時は `components[]` を含む）|

**イベント系フィールドの扱い**: `dr_dispatched_count` / `dr_total_dispatched_minutes` は**期間サマリとしてトップレベルのみ**に返却し、`data[]` 各レコード・`members[]` には含めない（発動がコマを跨いだ場合の計上ルールの曖昧さを持ち込まないため。物理 EMS API §9.8 と同方針）。

**集計整合性**: 省略時（期間全体 1 レコード）の各 kWh フィールド値 = `interval_seconds` 指定時の `Σ data[]`（イベント系を除く）。計測欠損・`out_of_service` 時間帯は 0 として集計されるため、`data[]` は欠損レコードのスキップなく全区間分を返却する（§8.1 の欠損スキップ方式とは異なる）。

**複合上限（レスポンスサイズ抑制）**: 時系列レコード数（`ceil(期間 / interval_seconds)`）× 取得対象メンバー数 ≤ **44,640**。超過時は 410 エラー（`data_points_exceeded`）。`include_components: true` 時も上限評価は同一（component 数は乗算しない）。

**主要な組み合わせ例**:

| 期間 | interval_seconds | レコード数 | メンバー数 | レコード数 × メンバー数 | 可否 |
|------|-----------------|----------|----------|---------------------|------|
| 31日 | 1800（30分コマ）| 1,488 | 30 | 44,640 | ✅ |
| 31日 | 1800 | 1,488 | 100 | 148,800 | ❌ 410（`ems_ids` で 30 台以下に分割）|
| 31日 | 86400（日次）| 31 | 100 | 3,100 | ✅ |
| 7日 | 1800 | 336 | 100 | 33,600 | ✅ |

**`interval_seconds` 指定時のレスポンス例**（`interval_seconds: 1800`、`ems_ids` で 2 メンバーに絞り込み）:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "request_id": "vpp_energy_req_002",
  "start_time": "2026-04-01T00:00:00Z",
  "end_time": "2026-04-01T01:00:00Z",
  "interval_seconds": 1800,
  "dr_dispatched_count": 0,
  "dr_total_dispatched_minutes": 0,
  "data": [
    {
      "start_time": "2026-04-01T00:00:00Z",
      "end_time": "2026-04-01T00:30:00Z",
      "import_kwh": 12.0,
      "export_kwh": 60.5,
      "curtailed_kwh": 0.0,
      "imbalance_kwh": -1.2,
      "members": [
        {
          "ems_id": "a1b2c3d4e5f6789012345678901234ab",
          "import_kwh": 12.0,
          "export_kwh": 0.0
        },
        {
          "ems_id": "e5f6789012345678901234abcdef0123",
          "import_kwh": 0.0,
          "export_kwh": 60.5,
          "baseline_kwh": 61.7,
          "fip_export_kwh": 60.5,
          "curtailed_kwh": 0.0,
          "manual_curtailed_kwh": 0.0,
          "imbalance_kwh": -1.2
        }
      ]
    },
    {
      "start_time": "2026-04-01T00:30:00Z",
      "end_time": "2026-04-01T01:00:00Z",
      "import_kwh": 10.5,
      "export_kwh": 72.0,
      "curtailed_kwh": 0.0,
      "imbalance_kwh": 0.8,
      "members": [
        {
          "ems_id": "a1b2c3d4e5f6789012345678901234ab",
          "import_kwh": 10.5,
          "export_kwh": 0.0
        },
        {
          "ems_id": "e5f6789012345678901234abcdef0123",
          "import_kwh": 0.0,
          "export_kwh": 72.0,
          "baseline_kwh": 71.2,
          "fip_export_kwh": 72.0,
          "curtailed_kwh": 0.0,
          "manual_curtailed_kwh": 0.0,
          "imbalance_kwh": 0.8
        }
      ]
    }
  ],
  "timestamp": "2026-05-01T10:30:00Z"
}
```

### レスポンス項目定義

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `vpp_id` | string | - | VPP識別子 |
| `request_id` | string | - | リクエスト識別子（リクエストで省略時はnull） |
| `start_time` | string | - | 取得開始時刻（ISO 8601形式） |
| `end_time` | string | - | 取得終了時刻（ISO 8601形式） |
| `interval_seconds` | integer | 秒 | リクエストで指定した場合のみ返却（指定値のエコーバック。省略時は非返却）|
| イベント系サマリ | - | - | `dr_dispatched_count` / `dr_total_dispatched_minutes` を top-level に直接配置（期間サマリ、下表参照）|
| `data` | array | - | **常に返却**。省略時は期間全体 1 レコード、`interval_seconds` 指定時は集計粒度別の複数レコード（各要素 = 集計区間 + kWh 系集計値 + `members[]`、[前述](#レスポンス構造data-統一) 参照）|
| `members` | array | - | `data[]` 各レコード内に配置（メンバー別の当該区間集計値）|
| `timestamp` | string | - | API応答時刻（ISO 8601形式） |

**集計値フィールド**（配下メンバーの稼働中合算、物理 EMS API [§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) と同一フィールド名。kWh 系は `data[]` 各レコード内、イベント系 2 フィールド（`dr_dispatched_count` / `dr_total_dispatched_minutes`）のみ top-level に配置）:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `import_kwh` | number | kWh | 全メンバーの受電量合計 |
| `export_kwh` | number | kWh | 全メンバーの送電量合計 |
| `self_consumed_kwh` | number | kWh | 全メンバーの自家消費量合計（`multi_component` メンバーの値を加算）|
| `dr_delivered_kwh` | number | kWh | 全メンバーの DR 履行量合計（consumer / consumer component を含む `multi_component` のみ加算）|
| `dr_dispatched_count` | integer | - | VPP全体の DR 発動回数（メンバー別の和ではなく、**VPP指令の発動回数**。打ち切った指令も 1 回と数え、開始前に取り消した指令と応動量 0 の指令（`delta_kw: 0`）は数えない）|
| `dr_total_dispatched_minutes` | integer | 分 | 全メンバーの DR 発動合計時間の合計（打ち切った指令は実行した時間。consumer / consumer component を含む `multi_component` のみ加算。複数メンバー同時応動時はそれぞれ加算）|
| `curtailed_kwh` | number | kWh | 全メンバーの出力制御抑制量合計（generator / generator component を含む `multi_component` のみ加算）|
| `imbalance_kwh` | number | kWh | 計画値同時同量のVPP全体インバランス（`imbalance_kwh` を返すメンバー（`balancing_responsible: true` の generator / `multi_component` メンバー）のみ加算）|

**members 配列要素**:

`data[]` 各レコード内に、メンバーごとに種別に応じたフィールドを返却（[ems-openapi-v2.md §9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) のフィールド定義に準拠）。凡例: **✓** = 必ず返却 / **–** = 返却しない / **△** = 条件付き返却（説明欄参照）。

> **メンバー別のイベント系フィールドは返却しない**: v1.2 以前は members に `dr_dispatched_count` / `dr_total_dispatched_minutes` を含めていたが、v1.3 のレスポンス構造統一（イベント系は期間サマリとして top-level のみ）に伴い廃止。VPP 全体の発動回数・合計時間は top-level で返却する。メンバー別の発動統計が必要な場合は、アグリゲーター自身の指令履歴（`/control/active_power` の発行記録）から導出する。

| 項目名 | 型 | 単位 | battery | generator | consumer | multi_component | 説明 |
|--------|------|------|:-:|:-:|:-:|:-:|------|
| `ems_id` | string | - | ✓ | ✓ | ✓ | ✓ | 物理 EMS識別子 |
| `import_kwh` | number | kWh | ✓ | ✓ | ✓ | ✓ | 連系点での受電累積 |
| `export_kwh` | number | kWh | ✓ | ✓ | ✓ | ✓ | 連系点での送電累積 |
| `baseline_kwh` | number | kWh | – | ✓ | ✓ | ✓ | 期間内ベースライン累積（精算用、未設定なら 0）。consumer は CBL の積分、generator 単機は計画発電量の積分で正値、`multi_component` はサイトの `baseline_kw` の符号付きの積分（物理 EMS API §9.8）|
| `self_consumed_kwh` | number | kWh | – | – | – | ✓ | 自家消費量（PV 由来 + battery 由来）|
| `grid_to_load_kwh` | number | kWh | – | – | ✓ | △ | 系統 → サイト内負荷への直接供給量（`import_kwh` − battery の系統由来充電量）。`multi_component`: consumer component を含む場合のみ |
| `consumption_kwh` | number | kWh | – | – | ✓ | △ | サイト内負荷の消費量（= `grid_to_load_kwh` + `self_consumed_kwh`）。`multi_component`: consumer component を含む場合のみ |
| `imbalance_kwh` | number | kWh | – | △ | – | △ | 計画値同時同量のインバランス（generator: `/specifications.balancing_responsible: true` のみ。`multi_component`: `site_capability.balancing_responsible: true` のサイトのみ。物理 EMS API と同じ）|
| `fit_export_kwh` | number | kWh | – | △ | – | △ | FIT 対象の送電量（FIT 区分の generator / FIT 区分 generator component を含むサイトのみ。サイトレベル値、物理 EMS API §9.8 と同一定義）|
| `fip_export_kwh` | number | kWh | – | △ | – | △ | FIP 対象の送電量（FIP 区分の generator / FIP 区分 generator component を含むサイトのみ。generator → 連系点直接送電分。battery 経由送電と合わせた FIP 精算の内訳が必要な場合は `include_components: true` で経路追跡フィールドを取得）|
| `non_subsidized_export_kwh` | number | kWh | – | △ | – | △ | 助成なしの送電量（non_subsidized 区分の generator / 同区分 generator component を含むサイトのみ）|
| `curtailed_kwh` | number | kWh | – | ✓ | – | △ | 出力制御抑制量合計。`multi_component`: generator component を含む場合のみ |
| `fit_curtailed_kwh` | number | kWh | – | △ | – | △ | FIT 制度抑制量（FIT 区分の generator / FIT 区分 generator component を含むサイトのみ）|
| `non_firm_curtailed_kwh` | number | kWh | – | △ | – | △ | ノンファーム抑制量（`site_capability.non_firm_connection: true` のサイトのみ）|
| `manual_curtailed_kwh` | number | kWh | – | ✓ | – | △ | EMS運用担当による手動制御の抑制量。`multi_component`: generator component を含む場合のみ |
| `dr_delivered_kwh` | number | kWh | – | – | ✓ | △ | DR 履行量（物理 EMS API と同じく連系点で評価）。`multi_component`: consumer component を含む場合のみ（battery の放電による負荷補填で受電が減った分を含む）|
| `components` | array | - | – | – | – | △ | **`include_components: true` 指定時のみ**返却。各要素は物理 EMS API [§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) の `components[]` と同一定義（`component_id` / `component_type` + kWh 系フィールドサブセット + battery の経路追跡フィールド `from_generator_kwh` / `from_grid_kwh` / `to_grid_kwh` / `to_load_kwh` + generator の `to_battery_kwh` / `to_load_kwh` / 助成区分別送電量。consumer component の `dr_delivered_kwh`・`baseline_kwh` は返さず、メンバーの値として返す）|

> **静的属性は本 API で返却しない**: `resource_type` / `label` 等のメンバー登録情報や `/specifications` 由来の静的属性（`site_capability` / `site_constraints` / `components[]` 仕様）は履歴レスポンスには含めない（精算期間ごとに同じ値を繰り返さないため）。クライアントは VPP `/members` または物理 EMS API [`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications) で取得・キャッシュし、`ems_id` で突合する運用前提。

> **components 詳細**: `multi_component` メンバーの component レベル内訳（経路追跡フィールド：`from_generator_kwh` / `to_battery_kwh` / `to_load_kwh` 等）は、リクエストで **`include_components: true`** を指定した場合のみ `members[].components[]` に格納して返却します（フィールド定義は物理 EMS API [§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) と同一）。省略時（デフォルト）は従来どおり返却しません。

**データ取得ルール**:

- 取得期間中に VPP に登録されていなかったメンバーは `members[]` に含まれない
- 期間内一部だけ登録されていたメンバーも、その期間内の累積値のみ返却（途中加入後の累積、または途中退出までの累積）
- 期間中に `status: 9`（out_of_service）だった時間帯の電力量は **0 として集計**（停止中は計測なしとみなす）
- `data[]` レコード内集計値・top-level イベント系サマリの各フィールドは当該フィールドが存在するメンバーのみを合算（例：`dr_delivered_kwh` は consumer / consumer component を含む `multi_component` のみ）

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | パラメータ不正（`start_time` > `end_time`、`interval_seconds` が `1800` / `3600` / `86400` 以外 等）|
| **410** | 取得期間が31日を超過 |
| **410** | 複合上限超過（時系列レコード数 × 取得対象メンバー数 > 44,640。省略時はレコード数 1 のため実質 `interval_seconds` 指定時のみ発生）|
| **404** | 指定した`vpp_id`が存在しない |
| **404** | 指定した`start_time`以前のデータが保管期間（12か月）外で存在しない |

---

## 9. エラーコード体系

> 同一時間帯のスケジュールが既に存在する場合は**上書き**（200 OK。エラーにならない）。`schedule_id` は同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合のみ既存のものを引き継ぐ（それ以外は `affected_schedules` 参照、§6）

> **VPP / 物理 EMS の error_type 統一**: VPP API の error_type は物理 EMS API ([EMS §11](ems-openapi-v2.md#11-エラーコード体系)) と完全に同じ名前を使用する（例: `delta_kw_required` / `fcr_response_kw_required` / `compound_breakdown_max_mismatch` 等）。**呼び出した URL の `/v1/vpp/...` か `/v2/ems/...` でコンテキストを判別**すること（VPP 由来エラーは VPP リクエストパラメータに対する違反、EMS 由来エラーは個別 EMS への配信時違反）。クライアントは両 API のエラーハンドラを共通化できる。

### HTTPコード一覧

| コード | 説明 | 対象API | error_type |
|--------|------|---------|-----------|
| **400** | パラメータ不正（形式・範囲・バリデーション。例: `type: "immediate"`・`duration_minutes` の指定、`start_time` / `end_time` の範囲外・秒以下が 0 でない時刻、DELETE で `schedule_id` と時間帯を両方指定または両方省略） | 4.2, 4.3, 6, 7.1, 7.2, 8.1, 8.2 | `invalid_parameter` |
| **400** | 登録上限（100台）を超過 | 4.2 | `member_limit_exceeded` |
| **410** | 取得期間が31日を超過 | 8.1, 8.2 | `period_too_long` |
| **410** | 時系列ポイント数が44,640を超過、または複合上限（ポイント数 × 取得対象メンバー数 > 446,400）を超過 | 8.1 | `data_points_exceeded` |
| **410** | 複合上限（時系列レコード数 × 取得対象メンバー数 > 44,640）を超過 | 8.2 | `data_points_exceeded` |
| **400** | スケジュール取得範囲超過（過去30日〜未来90日） | 7.1 | `schedule_query_out_of_range` |
| **400** | `sku: "fcr"` で `fcr_response_kw` 未指定 | 6 | `fcr_response_kw_required` |
| **400** | `sku: "fcr"` で `delta_kw` 指定 | 6 | `delta_kw_not_allowed_for_fcr` |
| **400** | `sku: "compound"` で `delta_kw` 未指定 / `sku != "fcr"` かつ `sku != "compound"` で `delta_kw` 未指定 | 6 | `delta_kw_required` |
| **400** | `sku != "fcr"` かつ `sku != "compound"` で `fcr_response_kw` 指定 | 6 | `fcr_response_kw_not_allowed` |
| **400** | `fcr_response_kw ≤ 0` | 6 | `fcr_response_kw_must_be_positive` |
| **400** | `sku != "compound"` で `compound_breakdown` 指定 | 6 | `compound_breakdown_not_allowed` |
| **400** | `compound_breakdown` の `s-frr` / `frr` / `rr` の最大値（絶対値）が `\|delta_kw\|` と不一致 | 6 | `compound_breakdown_max_mismatch` |
| **400** | `compound_breakdown` のいずれかの値の絶対値が `\|delta_kw\|` を超過 | 6 | `compound_breakdown_value_exceeds_total` |
| **400** | `compound_breakdown` のキーが `fcr_response_kw` / `s-frr` / `frr` / `rr` 以外、またはキー数 < 2 | 6 | `compound_breakdown_invalid_key` |
| **400** | `compound_breakdown.fcr_response_kw` が 0 以下、または `compound_breakdown.{s-frr, frr, rr}` の符号が `delta_kw` と不一致 | 6 | `compound_breakdown_sign_mismatch` |
| **400** | `compound_breakdown.fcr_response_kw` がトップレベル `fcr_response_kw` と不一致 | 6 | `compound_breakdown_max_mismatch` |
| **400** | `sku: "compound"` かつ FCR を含み `fcr_response_kw > \|delta_kw\|` | 6 | `compound_breakdown_value_exceeds_total` |
| **400** | 指定した `ems_id` の物理 EMSが存在しない（VPP登録時） | 4.2 | `ems_not_found` |
| **400** | `resource_type` の値不正 | 4.2 | `invalid_resource_type` |
| **400** | `resource_type` が物理 EMSの `components` 構成と不一致 | 4.2 | `resource_type_mismatch` |
| **400** | `member_baselines` 未指定または空配列（待機指令を除く）| 6 | `member_baselines_required` |
| **400** | `member_baselines[]` に `in_service` メンバーの一部が欠落（待機指令を除く）| 6 | `member_baselines_incomplete` |
| **400** | `member_baselines[]` に同一 `ems_id` が重複 | 6 | `member_baselines_duplicate` |
| **400** | `member_baselines[].ems_id` がVPPに未登録| 6 | `member_baselines_unknown_ems` |
| **400** | VPP リクエストの按分・interval splitting 結果、いずれかのメンバーで生存ピース < 1 分が発生（時刻は 1 分単位のため通常は発生しない）| 6 | `schedule_split_too_narrow`（物理 EMS [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール) 参照）|
| **401** | 認証失敗（Refresh Token 不正、JWT 不正） | 全般 | `authentication_error` |
| **403** | アクセス権限不足（VPP IDへのアクセス権なし） | 全般 | `permission_denied` |
| **404** | VPP IDが存在しない | 全般 | `vpp_not_found` |
| **404** | 指定 `ems_id` がこのVPPに登録されていない | 4.3, 4.4 | `member_not_found` |
| **404** | 指定したスケジュールIDが存在しない（DELETE で削除してから 24 時間以内の再送は 200） | 7.2 | `schedule_not_found` |
| **404** | 指定 `start_time` 以前のデータが保管期間外で存在しない | 8.1, 8.2 | `data_not_available` |
| **409** | 既登録EMS（同一 `ems_id` 重複登録） | 4.2 | `ems_already_registered` |
| **409** | 他のVPPに登録済みの `ems_id` を指定 | 4.2 | `ems_registered_to_other_vpp` |
| **409** | 実行済みのスケジュール（完了済みと、打ち切りから 24 時間を過ぎた打ち切り済み）は取り消し不可（履歴として残す。取り消してから 24 時間以内の再送は 200） | 7.2 | `schedule_not_deletable` |
| **409** | `Idempotency-Key` 内容不一致（同一キー＋異なるリクエスト本文）| 6 | `idempotency_conflict` |
| **429** | レートリミット超過（参照系 1000回 / 制御系 200回 / 時間） | 全般 | `rate_limit_exceeded` |
| **498** | Access Token 期限切れ | 全般（/auth/refresh 除く） | `token_expired` |
| **503** | 分配可能メンバーなし（POST 時点で、全員`out_of_service`または`allocation_weight=0`。FCR・FCR を含む `compound` の時は `fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが0台。待機指令を除く） | 6 | `no_dispatchable_members` |
| **503** | メンバーの登録・削除時、物理 EMS 上のスケジュールの取り消しに失敗（メンバーは登録・削除されない）| 4.2, 4.4 | `member_cancel_failed` |

### エラーオブジェクト共通項目

物理 EMS API [§11 エラーオブジェクト共通項目](ems-openapi-v2.md#11-エラーコード体系) と同形式。`ems_id` の代わりに `vpp_id` を使用。

| 項目名 | 型 | 必須 | 説明 |
|--------|------|:----:|------|
| `code` | integer | ○ | HTTP エラーコード |
| `message` | string | ○ | エラーメッセージ（人間可読、英語）|
| `details` | string | ○ | 詳細情報（人間可読、英語）|
| `error_type` | string | 任意 | エラー種別識別子（上記 HTTP コード一覧の `error_type` 列参照）|
| `parameter` | string | 任意 | エラー対象パラメータ名（バリデーションエラー時、例: `delta_kw`）|
| `received_value` | any | 任意 | 受信した値（バリデーションエラー時）|
| `valid_range` | string | 任意 | 有効範囲（バリデーションエラー時）|
| `required_action` | string | 任意 | 推奨対処（API URL や対処手順を記載）|

### コード別追加フィールド

| 項目名 | 型 | 適用コード | 説明 |
|--------|------|:---------:|------|
| `ems_id` | string | 400, 404, 409, 503（メンバー系）| 対象物理 EMS識別子 |
| `schedule_id` | string | 404, 409（スケジュール系）| 対象スケジュール識別子 |
| `start_time` / `end_time` / `current_time` | string | 409（`schedule_not_deletable`）| 対象スケジュールの開始・終了時刻と、判定に用いたサーバー時刻 |
| `idempotency_key` | string | 409（冪等性競合）| 競合した冪等性キー |
| `expires_at` | string | 401, 498 | トークン有効期限 |
| `limit` | integer | 429 | レートリミット上限値（参照系 1000 / 制御系 200）|
| `remaining` | integer | 429 | 残りリクエスト数 |
| `reset_time` | string | 429 | レートリミットリセット時刻（ISO 8601）|
| `retry_after` | integer | 429, 503 | 再試行までの推奨待機秒数 |

### VPP共通エラーレスポンス形式

物理 EMS APIと同形式。`ems_id`の代わりに`vpp_id`を使用:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 404,
    "message": "VPP not found",
    "details": "vpp_id f1b2c3d4e5f6789012345678901234ab does not exist",
    "error_type": "vpp_not_found"
  },
  "timestamp": "2026-04-04T10:30:00Z"
}
```

### バリデーションエラー例（パラメータ範囲外）

→ **[サンプル集 B.7.1](vpp-api-v1-samples.md#b71-バリデーションエラーパラメータ範囲外)**

### レートリミット超過例（429）

→ **[サンプル集 B.7.2](vpp-api-v1-samples.md#b72-レートリミット超過429)**

## 10. パラメータ範囲仕様

### 有効電力制御パラメータ（§6）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| `delta_kw` | -999999.9 | 999999.9 | kW | 配下 EMS 合計の利用可能電力は登録時にチェックしない（応動可能量を超える分は余裕のあるメンバーへ再按分し、最終残余を `uncovered_kw` に積算。§6）。0 も指定できる（市場応札 SKU では応動量 0 の指令、`sku: null` では待機指令。§6）。**小数第 1 位まで指定可** |
| `fcr_response_kw` | 0 より大きい | 999999.9 | kW | 双方向幅、絶対値（0 以下は 400 `fcr_response_kw_must_be_positive`）。配下 `fcr_capable: true` メンバー合計の応動可能量を超過した分はクリップされ、`sku: "fcr"` では `uncovered_kw`（正値）に積算（FCR を含む `compound` の `uncovered_kw` は ΔkW 部分の不足量、§6。分配できる `fcr_capable: true` メンバーが 0 台の場合は 503、§6）。**小数第 1 位まで指定可** |
| `compound_breakdown` | - | - | - | 任意（参考情報、`sku: "compound"` 時のみ）。オブジェクト、キーは `fcr_response_kw` / `s-frr` / `frr` / `rr` の 2 つ以上の組み合わせ。`fcr_response_kw` は 0 より大きい値、その他は `delta_kw` 同符号、`s-frr` / `frr` / `rr` の最大値（絶対値） = `\|delta_kw\|`（内数ロジック。`fcr_response_kw` は含めない）|
| `start_time` / `end_time` | - | - | - | `start_time` は現在時刻+1分〜+90日、`end_time` は `start_time`+1分〜+24時間。1 分単位 |
| `member_baselines[].baseline_kw` | -999999.9 | 999999.9 | kW | **指令時必須**（全 `in_service` メンバー分。待機指令を除く）。`consumer` 単機メンバーは物理 EMS `/baseline` の開始時刻を含む 30 分スロット値（物理 EMS では使われず、各スロットの `/baseline` 登録値が使われる。`multi_component` メンバーへの `negawatt-spot` の指令も同様）、`generator` / `battery` はアグリの運転計画値。**小数第 1 位まで指定可** |

### 瞬時電力履歴パラメータ（§8.1）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| `interval_seconds` | 1 | 86400 | 秒 | **`1` / `60` / `1800` / `3600` / `86400` の 5 値のみ**（それ以外は 400 `invalid_parameter`）。省略時は60 |
| 取得期間（`end_time - start_time`） | - | 31日 | - | 超過時は410エラー（`period_too_long`）|
| 時系列ポイント数（`ceil(期間 / interval_seconds)`） | - | 44,640 | - | 超過時は410エラー（`data_points_exceeded`）|
| 複合上限（時系列ポイント数 × 取得対象メンバー数） | - | 446,400 | - | 超過時は410エラー（`data_points_exceeded`）。`ems_ids` 絞り込みで上限内に収める |
| `include_components` | - | - | - | boolean、省略時 `false`。`true` で `multi_component` メンバーの `components[]` を返却（複合上限の評価に component 数は乗算しない）|

### 電力量履歴パラメータ（§8.2）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| 取得期間（`end_time - start_time`） | 60秒 | 31日 | - | 超過時は410エラー（`period_too_long`）|
| `interval_seconds` | 1800 | 86400 | 秒 | 任意。**`1800` / `3600` / `86400` の 3 値のみ**（それ以外は 400 `invalid_parameter`）。省略時は期間全体 1 レコード（レスポンスは常に `data[]` 形式）|
| 複合上限（時系列レコード数 × 取得対象メンバー数） | - | 44,640 | - | 超過時は410エラー（`data_points_exceeded`）。省略時はレコード数 1 のため実質 `interval_seconds` 指定時のみ発生。`ems_ids` 絞り込みで上限内に収める |
| `include_components` | - | - | - | boolean、省略時 `false`。`true` で `multi_component` メンバーの `components[]`（経路追跡フィールド含む）を返却（複合上限の評価に component 数は乗算しない）|

### メンバー登録・更新パラメータ（§4.2・§4.3）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| `ems_id` | - | - | - | 16バイトUUID = 32文字hex（ハイフン無し）形式 |
| `label` | - | - | - | 最大64文字 |
| `resource_type` | - | - | - | `battery` / `generator` / `consumer` / `multi_component` |
| `allocation_weight` | 0 | 999999.9 | - | 合計制約なし。`0` = 登録維持のまま分配除外（一時停止）。実分配比率はサーバーが自動計算 |
| メンバー数（VPP全体） | 1 | 100 | 台 | 上限 |

---

## 11. 市場別利用フロー（参考）

### A. JEPX利用フロー（スポット市場・時間前市場）

```mermaid
sequenceDiagram
    participant J as JEPX
    participant A as アグリゲーター
    participant V as VPP API
    participant E as 各物理 EMS

    Note over J,A: 前日（スポット市場）
    A->>J: 入札（売り/買い）
    J-->>A: 約定（コマ・kW・価格）

    Note over A,V: 前日〜当日
    A->>V: POST /control/active_power<br/>type=schedule, sku=jepx-da<br/>delta_kw=約定量<br/>start_time/end_time=該当コマ
    V-->>A: 200 OK（members）

    Note over J,A: 当日（時間前市場・1時間前まで）
    A->>J: 追加入札・修正
    J-->>A: 約定更新

    A->>V: POST /control/active_power（上書き）<br/>type=schedule, sku=jepx-ttv<br/>delta_kw=修正後の量
    V-->>A: 200 OK

    Note over V,E: 実行時刻
    V->>E: 各EMSへ按分指示

    Note over A,V: 実績収集（精算用）
    A->>V: POST /measurements/active_power<br/>start_time/end_time=該当コマ
    V-->>A: 各EMSの current_kw / baseline_kw / delta_kw
```

**API対応まとめ**:

| フェーズ | API | `sku` | 備考 |
|---------|-----|-------|------|
| スポット約定登録 | `POST /control/active_power` | `jepx-da` | 翌日コマをスケジュール登録 |
| 時間前修正 | `POST /control/active_power`（上書き） | `jepx-ttv` | 同一時間帯を再POSTで上書き |
| 時系列実績収集 | `POST /measurements/active_power` | - | コマ別 kW 実績、応動評価用 |
| 累積実績収集 | `POST /measurements/energy` | - | 期間累積 kWh（`interval_seconds: 1800` でコマ別）、月次精算・インバランス検証・レポート用 |

---

### B. 需給調整市場利用フロー

#### B-1. 一次調整力（FCR）

落札後、約定結果をVPP APIへ登録する必要がある。  
当日の応動は周波数偏差に対する**自動応動**のため、リアルタイム指令は不要。

```mermaid
sequenceDiagram
    participant O as 需給調整市場
    participant A as アグリゲーター
    participant V as VPP API
    participant E as 各物理 EMS
    participant G as 電力系統

    Note over O,A: 前日（応札・落札）
    A->>O: 応札（FCR・kW・時間帯）
    O-->>A: 落札通知

    Note over A,V: 落札後（約定登録）
    A->>V: POST /control/active_power<br/>type=schedule, sku=fcr<br/>fcr_response_kw=応動可能量（双方向幅）
    V-->>A: 200 OK

    Note over E,G: 当日（自動応動）
    G-->>E: 系統周波数（物理信号）
    E->>E: 周波数偏差を検知し自動応動（リアルタイム指令不要）

    Note over A,V: 事後報告（精算用）
    A->>V: POST /measurements/active_power
    V-->>A: 応動実績データ
```

#### B-2. 二次〜三次調整力（s-frr / frr / rr / rr-fit）

GC（給電指令）に基づく**計画調整型**。落札後に暫定スケジュールを登録し、  
当日GC指令確定後にschedule上書きして最終量を確定する。

```mermaid
sequenceDiagram
    participant O as 需給調整市場
    participant A as アグリゲーター
    participant V as VPP API
    participant E as 各物理 EMS

    Note over O,A: 前日（応札・落札）
    A->>O: 応札（商品・kW・時間帯）
    O-->>A: 落札通知

    Note over A,V: 落札後（暫定登録）
    A->>V: POST /control/active_power<br/>type=schedule, sku=s-frr|frr|rr|rr-fit<br/>delta_kw=落札量（暫定）
    V-->>A: 200 OK

    Note over O,A: 当日（GC指令確定）
    O->>A: GC指令（最終指令量・時間帯確定）
    A->>V: POST /control/active_power（上書き）<br/>type=schedule, sku=s-frr|frr|rr|rr-fit<br/>delta_kw=最終指令量
    V-->>A: 200 OK

    Note over V,E: 実行時刻
    V->>E: 各EMSへ按分指示

    Note over A,V: 事後報告（精算用）
    A->>V: POST /measurements/active_power
    V-->>A: 応動実績データ
```

**商品別API対応まとめ**:

| 商品 | `sku` | `type` | 当日更新 |
|------|-------|--------|---------|
| 一次調整力 | `fcr` | `schedule` | 落札後に約定量を schedule 登録。当日応動は自動（リアルタイム指令不要）|
| 二次調整力① | `s-frr` | `schedule` | 当日 GC 指令確定後に schedule 上書き |
| 二次調整力② | `frr` | `schedule` | 当日 GC 指令確定後に schedule 上書き |
| 三次調整力① | `rr` | `schedule` | 当日 GC 指令確定後に schedule 上書き |
| 三次調整力② | `rr-fit` | `schedule` | 当日 GC 指令確定後に schedule 上書き |
| **複合商品**（一次〜三次① の 2 商品以上を 1 約定で兼ねる前日商品）| `compound` | `schedule` | 落札後に複合 ΔkW 約定量（`delta_kw`）+ FCR 双方向幅（`fcr_response_kw`）+ 内訳（`compound_breakdown`）を schedule 登録。**`rr-fit` は対象外**。各商品の応動タイミングは内数ロジックで自律処理（[EMS §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|

---

## 12. 変更履歴

> **互換性方針**: クライアント実装は常に最新版（現行 **v1.5**）ベースで開発すること。物理 EMS API **v2.3** と一体で運用する前提。

> **物理 EMS API との改版タイミング**: 両 API にまたがる変更は同時改版し（v1.2・v1.3・v1.5）、**VPP API 側のみで完結する変更は VPP API 単独で改版**します（v1.4 がこれに該当）。v1.5 は物理 EMS API v2.3 と同時改版です。

### v1.5 (2026-11-23) — 正式版

`type: "immediate"`（即座指示）の廃止（物理 EMS API v2.3 と同時改版、**VPP v1.5 ↔ 物理 EMS v2.3**）。有効電力指令を schedule に一本化します。後勝ちルールを SKU を問わず適用し、異なる市場応札 SKU のスケジュールの併存を廃止します（非互換、物理 EMS API v2.3 に追随）。取り消しは DELETE（実行中のスケジュールは打ち切り、時間帯指定も可）、待機は待機指令に整理します（実行中のスケジュールの DELETE は 409 から 200 に変わります）。メンバーの削除時には、当該メンバーに配信済みのスケジュールを取り消します（実行中の指令は打ち切り）。VPP に登録中のメンバーへの物理 EMS API の直接の指令・取り消しは、物理 EMS が 409 `managed_by_vpp` で拒否します（非互換）。メンバーの登録時には、物理 EMS 上に残っているスケジュールを取り消します。`fcr_response_kw` は 0 より大きい値のみとし、0 以下は登録できなくなります（非互換、物理 EMS API v2.3 に追随）。`delta_kw: 0` は引き続き受け付け、市場応札 SKU では応動量 0 の指令として配信します。あわせて、記載の誤り・不整合・不明確な点を修正します。物理 EMS API v2.3 で `component_id` 指定の指令が廃止されたこと、`components.length ≥ 2` のサイトの `negawatt-spot` で battery による負荷補填が可能になり DR 履行量を連系点で評価するようになったこと（いずれも非互換）に合わせ、`multi_component` メンバーの記載を更新します。**上げ指令・下げ指令の呼び方を需給調整市場の定義に合わせて変更しました（`delta_kw` の負が上げ指令、正が下げ指令。v1.4 とは呼び方が逆になるが、`delta_kw` の符号の意味は変わらない）**。経緯は物理 EMS API [§12 v2.3](ems-openapi-v2.md#v23-2026-11-23) を参照。

明確化のうち、待機指令の配信（#10）、メンバー削除後の扱い（#29）、generator・FIT・変動電源などへの配分とスキップ（#30 / #33 / #38）、能力超過の再按分（#35）、FCR・FCR を含む `compound` の按分・能力上限・503（#28 / #37 / #40）、`compound_breakdown` の内数チェック（#39）は、v1.4 の記載と比べて配分結果やエラー条件が変わる場合があります。generator 単機メンバーの `baseline_kwh` の符号の変更（#44）、`dispatched_delta_kw` の定義（#7）、top-level の `fcr_response_kw` の非 null 条件と合算（#43）、§8.1 の `delta_kw` と `multi_component` の `imbalance_kwh` の返却条件（#45）、OpenAPI YAML のスキーマの変更（#8 / #24 / #26 / #27）は、v1.4 に準拠したクライアントの一部のリクエストやレスポンスの解析に影響する場合があります。指令終了後の動作の変更（#6、物理 EMS API v2.3 に追随）は、指令終了後のリソースの運転に影響します。

#### 非互換変更（v1.4 → v1.5）

| # | 変更 | 影響 |
|---|------|------|
| 1 | §6 / OpenAPI YAML: `type: "immediate"`（即座指示）と `duration_minutes` を**廃止**。指定時は 400 `invalid_parameter`。`type` は `"schedule"` のみ、`start_time` / `end_time` は常に必須。レスポンスの `control_type` は `"schedule"` 固定、`duration_minutes` は返却しない。immediate のみに適用していた `delta_kw` の容量超過チェック（400）も廃止（合計利用可能電力は登録時にチェックしない）| **クライアント修正必要**（immediate を使用していた場合は schedule へ移行）|
| 2 | §3 / §6 / §9 / §10 / README / 付録 B.3 / B.7.1: API 一覧・パラメータ定義・レスポンス項目・エラーコード・パラメータ範囲を更新。§6 エラーレスポンスの容量超過（400）の行とエラー例を削除。付録 B.3 の即座指示サンプルを削除し、廃止の注記を追加。付録 B.7.1 の容量超過の例を別のパラメータ範囲外の例に差し替え | 追随 |
| 3 | §6: `multi_component` メンバーへの配信を物理 EMS API のサイトレベル制御（サイト全体の `delta_kw` / `fcr_response_kw`）と明記。物理 EMS API v2.3 で `component_id` 指定の指令が廃止されたため、「component 個別指令は物理 EMS API を直接呼び出す」の記載を削除 | **クライアント確認必要**（メンバーの物理 EMS API に `component_id` 指定の指令を直接登録していた場合）|
| 4 | §1.2 / §4.1 / §5 / §6 / §6.1 / §7.1 / §8.2 / §10 / OpenAPI YAML: 物理 EMS API v2.3 の非互換変更（`components.length ≥ 2` のサイトへの `negawatt-spot` の指令を battery（放電による負荷補填）にも配分し、DR 履行量を連系点で評価する）に追随。`multi_component` メンバーへの `negawatt-spot` の指令では `member_baselines[].baseline_kw` が使われず、物理 EMS `/baseline` の登録値（連系点の受電の基準値）が使われること、`dr_delivered_kwh` は連系点で評価した値であること、電力量履歴の `components[]` の consumer component には `dr_delivered_kwh`・`baseline_kwh` を返さないことを明記。この指令の削減の上限は物理 EMS の中で決まり、VPP の `uncovered_kw` に反映しないことを明記 | **クライアント確認必要**（`multi_component` メンバーで DR を行う場合は、物理 EMS API `/baseline` に連系点の受電の基準値を登録する）|
| 46 | §5 / §6 / §6.1 / §7.1 / §7.2 / §8.1 / OpenAPI YAML: 後勝ちルールを SKU を問わず適用するよう変更し、異なる市場応札 SKU のスケジュールの併存を廃止（物理 EMS API v2.3 に追随）。同じ時間帯に登録した指令は SKU（`null` を含む）を問わず後勝ちで上書きし、同じ時刻に実行されるスケジュールは常に 1 つとなる（1 つの VPP で同じ時間帯に複数の約定を並行実行することはできない。FCR は `member_baselines[]` にほかの運転計画を含めて指定できる）。並行時の代表のスケジュール・合計の扱いと、並行する SKU の 1 つだけを同じ SKU の `delta_kw: 0.0` で取り消す方法の記載を削除。物理 EMS が `dr_duplicate_dispatch` を返さなくなったため、`skip_reason` の例から削除 | **クライアント修正必要**（同じ時間帯に異なる SKU の指令を登録していた場合）|
| 47 | §3 / §4.4 / §6 / §7.1 / §7.2 / §9 / OpenAPI YAML / 付録 B.3 / B.4: 取り消しを DELETE に、待機を待機指令に整理（物理 EMS API v2.3 に追随）。DELETE を実行中のスケジュールにも適用し、打ち切りとする（`end_time` を取り消しの時刻（受付時刻+1分を分単位に切り上げた時刻。POST の `start_time` の下限と同じ決め方で、物理 EMS API も同じ）に短縮、`schedule_id` は継承。409 `schedule_not_deletable` は取り消しの時刻までに終了するスケジュールのみ）。時間帯指定の DELETE（`start_time` / `end_time`）を追加し、分割された指令をまとめて取り消せるようにした。DELETE のレスポンスに `affected_schedules` と `members[]`（`cancel_status`: `cancelled` / `pending`）を、§7.1 の一覧に `cancelled_at` と `members[].cancel_status` を追加。メンバーの物理 EMS へ取り消しが届かない場合は、VPP が 60 秒周期で再試行する（クライアントは再送しない）。実行済みの部分（完了済み・打ち切り済みのスケジュール）は削除できず、履歴として残る（それらへの DELETE は 409）。取り消してから 24 時間以内の `schedule_id` 指定の DELETE の再送は 200（`affected_schedules` と `members` は空配列。削除した `schedule_id` は 24 時間保持）。DELETE は、当該 VPP スケジュールから配信した物理 EMS 上のスケジュールを、停止中・`allocation_weight: 0` のメンバーを含めて、物理 EMS API の DELETE（時間帯指定）で取り消す。取り消した後は指令のない状態（自律運転）に移行する。「待機指令による上書きで取り消す」という記載を削除（待機指令は、ベースラインを保持して待機させる指令）。新しい指令で `skipped_*` となったメンバーの実行中のスケジュールも、上書きされた時間帯を物理 EMS API の DELETE で打ち切る（§6）。付録 B.3.1 / B.4.3 を待機指令の例とし、B.4.2 に実行中のスケジュールの取り消し・時間帯指定の例を追加。B.3 の FCR の例の時間帯を 16:00〜20:00 に変更（`vsch_001` と重ならないようにするため）。VPP が配信する取り消しは、物理 EMS が VPP の指定した時刻で打ち切る（物理 EMS 側の下限を適用しない）。上書き POST・実行時の再評価に伴う打ち切りは、取り消しではなく、開始時刻は VPP が指定する | 実行中のスケジュールの DELETE が 409 から 200（打ち切り）に変わる。待機指令で取り消していたクライアントはそのままでも動くが、待機指令の期間は `baseline_kw` を目標に運転し、自律運転には戻らない |
| 48 | §1.3 / §4.2 / §4.4 / §6 / §7.1 / §7.2 / §9 / OpenAPI YAML / 付録 B.3: メンバー削除時に、当該メンバーに配信済みの VPP スケジュールを物理 EMS 上から取り消す（未実行は削除、実行中は取り消しの時刻で打ち切り。従来は実行中・開始 1 分前以内のスケジュールを完了まで実行）。取り消しに失敗した場合はメンバーを削除せず 503 `member_cancel_failed`（新設。取り消しが届いたか不明の場合で、取り消し済みの分は元に戻さない。再送すると、取り消し済みであれば何も取り消さずに完了する。メンバー登録時の取り消し（#49）も同じ）。これに伴い、削除済みのメンバーへの待機指令の配信・`member_baselines[]` への指定と、残したスケジュールが完了するまでの他 VPP への登録の 409 を廃止（削除の直後から登録できる）。実行中のスケジュールの再按分は、取り消しの時刻から行う | メンバーを削除すると、当該メンバーで実行中の指令が打ち切られる。実行中の指令を完了させる場合は、完了後に削除する |
| 49 | §1 / §4.2 / §4.4 / §6 / §7.2 / §9 / OpenAPI YAML: VPP で登録するスケジュールと、物理 EMS API へ直接登録するスケジュールは併存できないものとした。VPP に登録中のメンバーへの、物理 EMS API の直接の `POST /control/active_power` と `DELETE /control/active_power/schedules` は、物理 EMS が 409 `managed_by_vpp` で拒否する（物理 EMS API v2.3 に追随。従来は受け付け、VPP 配信済みスケジュールを上書きし、VPP は検知しなかった）。メンバー登録の時点で物理 EMS 上に残っている未完了のスケジュールは、VPP が取り消す（未実行は削除、実行中は取り消しの時刻で打ち切り。失敗時は登録せず 503 `member_cancel_failed`）。これに伴い、直接登録されたスケジュールに関する記載（後勝ちルールの適用順序、VPP が検知しない、VPP の DELETE・メンバー削除で取り消さない等）を削除し、VPP から物理 EMS への取り消しは時間帯指定の DELETE で行うことを明記 | VPP 配下メンバーへ物理 EMS API で直接指令していたクライアントは、VPP API 経由に修正が必要。メンバーを登録すると、当該物理 EMS で実行中の指令が打ち切られる |
| 50 | §5 / §6 / §7.1 / §8.1 / §9 / §10 / OpenAPI YAML: `fcr_response_kw` は 0 より大きい値のみとし、0 以下は 400 `fcr_response_kw_must_be_positive`（`compound` で指定する場合も同じ。`compound_breakdown.fcr_response_kw` の 0 以下は `compound_breakdown_sign_mismatch`。物理 EMS API v2.3 に追随）。`delta_kw: 0` は SKU を問わず受け付ける（エラーにしない。FCR を含む `compound` を除く。実行中の `dispatched_delta_kw` は 0）: `sku: null` は待機指令、市場応札 SKU は応動量 0 の指令（その SKU のまま `baseline_kw` を目標に運転。通常の指令と同じく `member_baselines[]` は必須で、向きによるスキップは適用せず分配対象の全メンバーへ配信）。按分・クリップ・実行時の再評価で `delta_kw` の配分が 0 となったメンバーには 0 のまま配信し、`sku: "fcr"` で `fcr_response_kw` の配分が 0 となったメンバーには配信しない（`skipped_incompatible`）。FCR を含む `compound` で `fcr_response_kw` の配分だけが 0 のメンバーには `delta_kw` だけを配信 | `fcr_response_kw: 0` を送っていたクライアントは修正が必要（取り消しは DELETE、待機は待機指令）|

#### 明確化

| # | 変更 |
|---|------|
| 5 | §6 / §7.2 / 付録 B.3.1 / B.4.2 / B.4.3: 取り消し（DELETE）・待機（待機指令）・変更（上書き POST）の使い分けを §7.2 に追記（実行中の指令の取り消し方法は #47）。待機中もベースラインを維持するメンバー（generator、consumer を含む `multi_component` など）には、待機指令の `member_baselines[]` に元の指令と同じ値を必ず指定する（含まれないメンバーは物理 EMS 上で `baseline_kw` 0。consumer 単機メンバーは `/baseline` の登録値）。付録に、実行中の指令を待機に切り替える例（B.3.1）とその後の一覧の例（B.4.3）を追加し、B.4.2 の削除対象を開始前の `vsch_fcr_001` に変更 |
| 6 | §6: スケジュールの実行が終わると（`end_time` 到達）、当該物理 EMS 上でその時刻から実行されるスケジュールがなければ、各物理 EMS が指令のない状態（battery: 自律運転、generator: 発電抑制の指令を解除、consumer: DR 解除）に移行することを明記（物理 EMS API v2.3 の変更に追随） |
| 7 | §5 / §8.1（top-level・メンバー）/ 付録 B.2: `dispatched_delta_kw` を実行中のスケジュールの指令Δ電力と定義し直し、実行中のスケジュールがない時に `null`、待機指令の実行中は `0` となることを明記。メンバーの値は `status: 9` の間（待機指令の実行中を含む）`null` であること、top-level の合算の扱いを §5 / §8.1 で揃えた。付録 B.2 に、運用指令の実行中の時点の例であることを注記 |
| 8 | §6 / §7.1 / OpenAPI YAML: `sku` の型を `string\|null` とし、`Sku` スキーマで `null` を許容（`sku` 省略時 `null`（運用指令）・待機指令とスキーマを一致）。OpenAPI YAML の `VppControlActivePowerResponse` の `schedule_id` / `start_time` / `end_time` を必須・非 null に修正（すべての指令がスケジュールのため）。「v1.4 現在」の記載を「現行版では」に修正 |
| 9 | §6 / §9: 上書き時の `schedule_id` は同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合のみ継承し、それ以外は `affected_schedules` を参照することに訂正（旧記載「既存のものを引き継ぐ」）。新規 `schedule_id` が 2 つ発番されるのは中間部分重複のみであることに訂正。§6 のレスポンスの `schedule_id` の説明にも反映 |
| 10 | §5 / §6 / §7.1 / §9 / OpenAPI YAML: 待機指令（`sku: null` かつ `delta_kw: 0`）は、`in_service` 状態・`allocation_weight`・メンバー種別にかかわらず全登録メンバーへ配信し（`skipped_*` にしない）、全メンバーが配信対象外でも 503 にしないことを明記。物理 EMS が待機指令を拒否した場合は `failed` とすることを明記（`failed` の定義を更新）。待機指令は `skipped_baseline_missing` の対象外とすることを明記。待機指令は物理 EMS 側でも DR 指示のバリデーションの対象外であることを明記。「待機指令の配信」の小見出しを新設し、各所からリンク |
| 11 | §6: 新しい指令で `skipped_*` となったメンバーでも、上書きされた VPP スケジュールの当該メンバーの部分は削除・分割すること（当該メンバーの物理 EMS 上のスケジュールも、実行中のものを含めて物理 EMS API の DELETE（時間帯指定）で削除・打ち切り・分割する）を明記 |
| 12 | §6 / §10 / OpenAPI YAML: `start_time` / `end_time` の範囲（現在時刻+1分〜+90日、`start_time`+1分〜+24時間、1 分単位）を明記 |
| 13 | §1: 配信結果の確認方法に、メンバーの物理 EMS API `GET /control/active_power/schedules` を追加 |
| 14 | §6: 「`type: schedule` では」等、即座指示の廃止で不要になった限定を削除 |
| 15 | 付録 B.3: `pending` メンバーの実行時の再評価の対象を `in_service` 状態のみに訂正し（`allocation_weight` の変更は次回指令から反映、§1.3 と一致）、§7.1 の一覧の値の扱いを注記 |
| 16 | §1.4 / §3 / §4.1 / §4.2 / §6 / §6.1 / §9 / §10 / OpenAPI YAML: `member_baselines[]` の必須指定に待機指令の例外（省略・空配列・一部のみの指定も可）を反映。§3 の「全メンバー分必須」を「全 `in_service` メンバー分」に訂正。`member_baselines[].ems_id` に `out_of_service` メンバーも指定できることを明記 |
| 17 | §6: 実行中スケジュールへの上書き時、既存 ID を継承する部分を「実行済み部分」から「新規 `start_time` までの部分」に訂正（物理 EMS API §9.5.1 と一致） |
| 18 | §1 / §6.1 / OpenAPI YAML / README / トップページ: 物理 EMS API の直接呼び出しの範囲を「`/baseline` 登録・取得・`/specifications` 参照・スケジュール参照・保守診断」と表記し（スケジュール参照はアグリゲーターも行う）、§1 の 2 か所の記載を揃えた。`/serviceplan` の直接参照は保守診断の一環であることを明記 |
| 19 | §5: メンバー表の `active_power.baseline_kw` / `delta_kw` / `dispatched_delta_kw` の階層を「概要」に訂正（§5 の比較表・OpenAPI YAML・付録 B.2 と一致） |
| 20 | §6: POST `/control/active_power` のエラーレスポンスに 409（`idempotency_conflict`）を追加（§9 と一致） |
| 21 | §6: `multi_component` メンバーの物理 EMS 内の component への配分結果（全 component が `skipped_incompatible`、実行時のクリップ）は VPP の `dispatch_status`・`uncovered_kw` に反映しないことを明記 |
| 22 | §6 / §9: バリデーション一覧・`invalid_parameter` の例に、`start_time` / `end_time` の範囲外・秒以下が 0 でない時刻を追加。§6 のバリデーション一覧に、`compound` の内数チェックと `schedule_split_too_narrow` は §9 を参照する旨を追記 |
| 23 | §6: 待機指令の判定条件（`sku` が `null` または省略、かつ `delta_kw` が 0）を明記。§6 冒頭の形式の説明を物理 EMS API v2 基準に修正。`allocation_weight` による按分はメンバー単位で行うことを明記し、`multi_component` メンバーの扱いの「按分はサイト合計 `current_kw` ベース」の記載を削除 |
| 24 | OpenAPI YAML: `VppStatusDetailsBlocks` から、本文にない `active_power.compound_breakdown` と、top-level と重複する `active_power.active_sku` を削除。info に v1.5 の主要変更を追加。409 の説明から VPP API にない「重複応動」を削除。`VppMemberStatusDetails` から本文にない `actual_frequency` を削除 |
| 25 | §5 / §6.1 / §6 / OpenAPI YAML: `baseline_kw` の引き当て元を「直近 schedule」から「実行中の schedule（未指定、または実行中の schedule がなければ 0）」に、`/baseline` の登録値を使うメンバーを consumer 単機メンバー（未登録のスロットは 0）に訂正。リクエストの `compound_breakdown: null` は未指定と同じ扱いであることを明記。物理 EMS API へのリンク先（バリデーション・逆潮流規制・冪等性）を修正 |
| 26 | §6.1 / §6 / §7.1 / §10 / OpenAPI YAML: consumer 単機メンバーの `member_baselines[].baseline_kw` は物理 EMS では使われず、各スロットの `/baseline` の登録値が使われることを明記（物理 EMS API v2.3 に追随）。「期間の代表値を指定する」「按分配分にのみ影響する」の記載を削除し、`allocation_weight` による按分の比率には使わない（下げ指令で generator・`multi_component` に分配するかどうか、発電抑制のクリップ、応動可能量の算出には使う）ことを明記。レスポンスの `members[].baseline_kw` を、リクエストで指定された値（`number\|null`。`member_baselines[]` に含まれないメンバーは `null`）と定義 |
| 27 | §1.4 / §5 / §6 / §7.1 / OpenAPI YAML: `dispatched` を「実行時刻を迎え物理 EMS で実行対象となった（停止中のメンバーへの待機指令を含む）」、`pending` を「物理 EMS に登録済み・実行時刻前」と定義し、POST のレスポンスは `pending` / `skipped_*` / `failed` となること、§7.1 の一覧では実行時刻以降に実行時の再評価の結果に更新すること（実行中は 60 秒周期、終了後は終了時点の値。`members[].delta_kw` / `fcr_response_kw` は POST 時点の値のまま）を明記。`last_dispatch_status` を「当該メンバーの、実行期間中の VPP スケジュールの `members[].dispatch_status`（なければ `null`）」と定義し（物理 EMS API の値と異なる場合がある）、YAML の enum から `pending` を削除。§7.1 の `created_at` の扱い（継承時は上書きの POST の時刻、分割で残った部分は元の値）は物理 EMS API と同じであることを明記 |
| 28 | §1.3 / §5 / §6 / §7.1 / §9 / §10 / OpenAPI YAML: 複数のスキップ理由に該当する場合の優先順位を追加。VPP が事前に判定したスキップは再按分し、物理 EMS の拒否・配信失敗は再按分せず `uncovered_kw` に積算することを明記（記載の矛盾を解消）。このようなメンバーの `members[].delta_kw` / `fcr_response_kw` / `compound_breakdown` には配分値（按分値）を返し、`null` は VPP が POST 時点の判定でスキップしたメンバーに限ることを明記。VPP の判定による `skipped_incompatible` の `skip_reason` は `null` であることを明記。503（`no_dispatchable_members`）は POST 時点で判定し、FCR では `fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが 0 の場合であることを明記。POST 時点で分配対象のメンバーが VPP の判定により全員 `skipped_incompatible` となる場合（FCR・FCR を含む `compound` を除く）と、実行時に全メンバーがスキップとなった場合は、503 にせず全量を `uncovered_kw` に積算することを明記。`uncovered_kw` は POST 時点では試算値（予定値。§1.3 の「配信時点のスナップショット」を訂正）で、§7.1 の一覧では実行時の結果となることを明記 |
| 29 | §4.4 / §6 / §7.1: メンバー削除時、当該メンバーへの配分（POST 時点でスキップして物理 EMS に登録していないスケジュールを含む）は実行時に残りのメンバーへ再按分すること、§7.1 の一覧では未実行のスケジュールの `members[]` から除くこと（実行中・完了済みには残り、`dispatch_status` は削除時点の値のまま更新しない）、削除したメンバーは削除の時点で `/members` から除かれることを明記（§4.4 に注記を新設し、項目別に記載。配信済みのスケジュールの取り消しは #48）|
| 30 | §4.2 / §6: generator への正の `delta_kw` は発電抑制として計画発電量の範囲で分配し（揚水のポンプ運転は分配しない）、generator をスキップするのは発電計画のない（`baseline_kw` が 0 以上の）場合に訂正（§6.1 の例と矛盾していたため）。下げ指令の再按分式を、battery だけでなく分配対象のメンバー全体で按分する式に訂正。`multi_component` の下げ指令の可否は `site_import_max_kw` と連系点目標で判定し（`site_import_max_kw=0` のサイトは `baseline_kw` が 0 以上の場合にスキップし、それ以外は連系点目標が 0 を超える分をクリップして再按分）、記載を `site_kw > 0` から `delta_kw > 0` に訂正 |
| 31 | §6 / §7.1 / OpenAPI YAML: VPP から物理 EMS への配信には物理 EMS 側の `start_time` の下限を適用せず、配信時点で `start_time` を過ぎた場合は分単位に切り上げた時刻から登録する（残りが 1 分未満なら登録しない）ことを明記（物理 EMS API v2.3 §8.2 と同時改訂）。登録しなかったメンバーは `failed`（`skip_reason: delivery_failed`）とし、配分量を `uncovered_kw` に積算することを明記（§6 の物理 EMS 側エラーの表・`failed` の定義・OpenAPI YAML にも反映）|
| 32 | §4.2 / §4.3 / §6 / §8.2 / 付録 B: B.1.2〜B.1.4 を、B.2 以降の時系列・B.6 の電力量履歴と矛盾しない別メンバー（蓄電所D、5 月）の例に変更（§4.2 / §4.3 のリクエスト例も同様）。B.2.2 の需要家B に `export_power_available` を追加。B.3 の FCR の例で、停止中の需要家B の `dispatch_status` を `skipped_out_of_service` に訂正（B.2 と一致）し、`baseline_kw` を `vsch_001` の例と同じ 25.0 に揃え、ラベルを登録名に合わせた（§6 の FCR スケジュール設定パラメータの例の `baseline_kw` も同様）。B.3 の FCR の指令量を、B.2 の可用電力の範囲で配分できる値（60 kW、各 30 kW）に訂正（§6 の例も同様）。B.4.1 に取得範囲（`start_time_from`）を明記し、応答時刻を B.4.2 の削除後に変更。B.6 に、B.1.1 の一覧にないメンバーが含まれる理由を注記し、各メンバーの電力量を登録期間と B.2 の規模に合わせて修正（合計値も同様）。B.2 の蓄電所C の可用電力量を SOC と整合する値に訂正（VPP 全体の合計も同様）。§8.2 の 30 分ごとの例の蓄電所A の電力量を B.2 の規模に合わせて訂正 |
| 33 | §4.2 / §6: 下げ指令でスキップするメンバーに、consumer component のみの `multi_component` メンバーを加え、§6 の 2 つの表と再按分式を揃えた。§4.2 の consumer の下げ指令を「不可（分配スキップ）」に訂正。FIT 区分の generator メンバーは、市場応札 SKU に加えて `sku: null` の運用指令もスキップすることを明記し（物理 EMS API v2.3 に追随）、§4.2・下げ指令の表・再按分式にも反映 |
| 34 | （#48 に統合。削除したメンバーへの待機指令の配信と、物理 EMS 上に残したスケジュールが完了するまでの他 VPP への登録の 409 は、メンバー削除時にスケジュールを取り消すことにしたため削除）|
| 35 | §5 / §6 / §10 / OpenAPI YAML: 配分値がメンバーの能力を超える場合、クリップして `uncovered_kw` に積算するとしていた記載を、超過分を余裕のあるほかのメンバーへ再按分し（上限到達まで反復。FCR と同じ）、最終残余を `uncovered_kw` に積算するよう訂正（`uncovered_kw` の発生原因「再按分先の不足」と整合）。能力の基準を、`baseline_kw` を基準とした応動可能量（下げ指令は `import_power_available − baseline_kw`、上げ指令は `export_power_available + baseline_kw`、consumer 単機の削減は `max_dr_reduction_kw` も上限）と明記。§5 の consumer の受電可能電力を物理 EMS API と同じ契約電力ベースに訂正 |
| 36 | §4.2 / §6 / §7.1 / OpenAPI YAML: 上げ指令・下げ指令の向きを需給調整市場の定義（上げ = 発電増・需要減、下げ = 発電減・需要増）に合わせ、`delta_kw` の正を下げ指令、負を上げ指令と呼ぶよう変更（`delta_kw` の符号の意味は変わらない）。YAML の info と `VppControlActivePowerRequest.delta_kw` の説明に符号の意味を追記 |
| 37 | §5 / §6 / §9: FCR を含む `compound` は、`delta_kw` と `fcr_response_kw` をともに `fcr_capable: true` のメンバーだけに同じ比率で按分し（`fcr_capable: false` のメンバーは `skipped_incompatible`）、503 も FCR と同じ条件で判定することを明記 |
| 38 | §4.2 / §6: 上げ指令で、変動電源（`pv` / `wind`）の generator 単機メンバーと `dr_capable: false` の consumer 単機メンバーをスキップすることを明記（物理 EMS API v2.3 に追随）。POST の後に登録したメンバーは、登録済みのスケジュールの配分と `members[]` に含めないことを明記 |
| 39 | §6 / §9 / §10 / OpenAPI YAML: `compound_breakdown` の内数ロジックの最大値の判定を `s-frr` / `frr` / `rr` で行う（`fcr_response_kw` は含めない）ことに訂正し、`fcr_response_kw` を `compound` でも指定できることを明記（物理 EMS API v2.3 に追随。値の範囲は #50） |
| 40 | §6 / §7.1 / §10 / OpenAPI YAML: FCR を含む `compound` の `uncovered_kw` は ΔkW 部分の不足量とし、FCR 部分の不足は `skipped_*` / `failed` 以外のメンバーの `members[].fcr_response_kw` の合計とリクエストの `fcr_response_kw` の差で確認すること（POST 時点の配分に対する確認であり、実行中は `/status/details` で確認する）を明記（FCR の超過分を `uncovered_kw` に積算するのは `sku: "fcr"` の場合）。FCR の能力上限の式の `import/export_power_available` を、連系点の値として読む式に訂正（応動可能量の式と一致） |
| 41 | §6: 503（`no_dispatchable_members`）のエラー例に `error_type` を追加。§6 の FCR の能力超過の例のメンバー名を、ほかの例と重ならない名前に変更 |
| 42 | §9: `schedule_split_too_narrow` は、時刻が 1 分単位のため通常は発生しないことを明記（物理 EMS API v2.3 に追随） |
| 43 | §4.2 / §5 / §8.1 / OpenAPI YAML / 付録 B: §4.2 の 409 のエラー表・エラー例に `error_type` を追加し、エラー例の `details` の表記を修正。YAML の応答コードを §9 の「全般」と一致させた（認証以外の全エンドポイントで不足していた 403 / 404 / 429 を追加）。§5 / §8.1 の top-level・メンバーの `fcr_response_kw` と §8.1 の `compound_breakdown` が非 null となる条件を、`active_sku` ではなく FCR を含む指令・`compound` の指令の実行中とし（`fcr_response_kw` は `status: 9` の間 `null`、top-level は稼働中のメンバーの合算で全員 `null` なら `null`。物理 EMS API v2.3 に追随）、メンバーの `active_sku` は `status: 9` の間は `null` であることを明記（YAML も同様） |
| 44 | §5 / §8.2 / OpenAPI YAML / 付録 B.6: generator 単機メンバーの `baseline_kwh` を物理 EMS API v2.3 と同じく計画発電量の積分（正値）とし、§8.2 の例と付録 B.6 の値を訂正、§8.2 の `baseline_kwh` の説明に符号の規則を追記（YAML も同様）。§5 の `import_power_available` で generator 単機メンバーを 0、`export_power_available` で consumer 単機メンバーを 0 とするのは、物理 EMS API が返却しないため VPP が補う値であることを明記（物理 EMS API v2.3 に追随） |
| 45 | §5 / §7.1 / §8.1 / §8.2 / §9 / OpenAPI YAML / 付録 B.2.1 / B.5 / B.6: §8.1 の実測の `delta_kw` は FCR 応動中も値を返すことを明記し（「FCR 時は `null`」を訂正。物理 EMS API と同じ）、付録 B.5 の注記も同様に訂正。§5 の達成度分析の対象から FCR・待機指令を除外。§7.1 の `compound` 時のメンバーの `delta_kw` を複合 ΔkW 約定量の配分に訂正。§9 のコード別追加フィールドに 409 `schedule_not_deletable` の `start_time` / `end_time` / `current_time` を追加。§8.2 の例と付録 B.6 の generator 単機メンバーに `manual_curtailed_kwh`、付録 B.6 の consumer 単機メンバーに `grid_to_load_kwh` / `consumption_kwh` を追加し、複合サイトのメンバーの構成（`imbalance_kwh` を返さない理由を含む）を注記して不足していたフィールドを追加。付録 B.2.1 の注記と YAML の、メンバーごとに有無が変わる項目の例を訂正。§8.1 / §8.2 / YAML の `ems_ids` の省略時を「取得期間中に登録されていた全メンバー」とし、削除済みのメンバーも指定できることを明記。§8.2 の `multi_component` の `imbalance_kwh` の返却条件を物理 EMS API と同じ `balancing_responsible: true` のサイトに訂正（top-level の加算対象も同様）|

---

### v1.4 (2026-09-10) — 正式版

**後方互換の追加のみ**（非互換変更なし）。v1.3 の設計原則「アグリゲーターのデータ取得（監視・精算）は VPP API のみで完結する」の適用範囲を、**需要家メンバーの消費実績**まで広げるもの。物理 EMS API は v2.2 のまま変更ありません（**VPP v1.4 ↔ 物理 EMS v2.2**）。

#### 追加

| # | 変更 | 影響 |
|---|------|------|
| 1 | §8.2: `/measurements/energy` の `members[]` に **`grid_to_load_kwh`**（系統 → サイト内負荷への直接供給量）を追加。`consumer` / consumer component を含む `multi_component` メンバーで返却。定義は物理 EMS API [§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) のサイトレベル同名フィールドと同一 | 追加（既存クライアントへの影響なし）|
| 2 | §8.2: `/measurements/energy` の `members[]` に **`consumption_kwh`**（サイト内負荷の消費量 = `grid_to_load_kwh` + `self_consumed_kwh`）を追加。返却条件・定義は #1 と同じ | 同上 |

> v1.3 までは、メンバー単位の消費実績を得るために物理 EMS API `/measurements/energy` の直接呼び出しが必要でした。v1.4 以降は VPP API のみで取得できます。`data[]` レコードの top-level 集計値は従来どおり精算主要 6 項目（`import_kwh` / `export_kwh` / `self_consumed_kwh` / `dr_delivered_kwh` / `curtailed_kwh` / `imbalance_kwh`）のままで、本 2 フィールドは**メンバー粒度のみ**の追加です。

---

### v1.3 (2026-07-25) — 正式版

**「アグリゲーターは VPP API のみでデータ取得が完結する（物理 EMS API の直接呼び出しを不要とする）」** を設計原則として履歴 API を拡張し、`/measurements/energy` のレスポンス構造を `/measurements/active_power` と統一（物理 EMS API v2.2 と同時改版）。

#### 非互換変更（v1.2 → v1.3）

| # | 変更 | 影響 |
|---|------|------|
| 1 | §8.2: レスポンスを**常に `data[]` 配列**に統一（§8.1・物理 EMS API §9.8 と同じ考え方）。v1.2 以前の「kWh 系集計値と `members[]` の top-level 直接配置」を廃止し、`interval_seconds` 省略時は期間全体を 1 レコードとして `data[]` に格納。イベント系（`dr_dispatched_count` / `dr_total_dispatched_minutes`）と `timestamp`・識別子系のみ top-level | **クライアント修正必要**（集計値・members の参照パスが top-level → `data[0].*` に変更）|
| 2 | §8.2: members のメンバー別イベント系フィールド（`dr_dispatched_count` / `dr_total_dispatched_minutes`）を**廃止**（イベント系は期間サマリとして top-level のみの原則に統一）。VPP 全体の発動回数・合計時間は top-level で引き続き返却。メンバー別の発動統計はアグリゲーター自身の指令履歴から導出する | **クライアント修正必要**（参照していた場合）|
| 3 | §8.1: `interval_seconds` の許容値を **`1` / `60` / `1800` / `3600` / `86400` の 5 値に離散化**（v1.2 以前は 1〜3600 の自由値。デフォルト 60 は不変）。`86400`（日次）を新規許容、それ以外の中間値（120・15 等）は 400 `invalid_parameter`。物理 EMS API §9.7 と同時変更 | **クライアント修正必要**（5 値以外を指定していた場合）|

#### 追加

| # | 変更 | 影響 |
|---|------|------|
| 4 | §8.2: `interval_seconds`（`1800` / `3600` / `86400` の 3 値、任意）を追加。指定時は集計粒度別の複数レコード（各レコード = 集計区間 + 集計値 + `members[]`）。30 分コマ単位の精算検証（インバランス明細・JEPX 突合・FIP プレミアム算定）が VPP API 単独で可能に。省略時（期間全体 1 レコード）と `Σ data[]` の集計整合性を保証 | 追加 |
| 5 | §8.2: `ems_ids` フィルタを追加（§8.1 と同仕様、従来は §8.2 のみ非対応の非対称）| 追加 |
| 6 | §5（`/status/details`）/ §8.1 / §8.2: `include_components`（デフォルト `false`）を追加。`true` 指定時、`multi_component` メンバーの `members[]` 要素に `components[]`（component 個別値）を返却。`/status/details` は現在状態ブロックのサブセット（リアルタイム監視用）、§8.1 は kW 系サブセット（PV 発電電力・蓄電池充放電電力の時系列監視用）、§8.2 は経路追跡フィールド含む kWh 系サブセット。フィールド定義は物理 EMS API §9.2.2 / §9.7 / §9.8 と同一 | 追加（省略時は非返却）|
| 7 | §8.2: `multi_component` メンバーのサイトレベル精算フィールド（`fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh` / `fit_curtailed_kwh`）を返却対象に追加（従来「–」で、FIP 併設サイトの精算量が VPP API から取得不可だったギャップを解消）| 追加フィールド（無視可）|
| 8 | §8.2: 複合上限（レコード数 × 取得対象メンバー数 ≤ 44,640、410 `data_points_exceeded`）を新設 | 省略時はレコード数 1 のため実質 `interval_seconds` 指定時のみ |

#### 訂正

| # | 変更 |
|---|------|
| 9 | §10: 瞬時電力履歴パラメータ表の「超過時は 400 エラー」を **410** に訂正（v1.2 #1 の 410 統一時の修正漏れ）。複合上限行・`include_components` 行を追記、電力量履歴パラメータ表（§8.2）を新設 |
| 10 | §8.2: components 詳細注記の残存旧フィールド名 `discharge_to_load_kwh` を `to_load_kwh` に訂正（v2.0 命名規約）|

---

### v1.2 (2026-06-11) — 正式版

整合性レビュー（物理 EMS API v2.1 と同期）に基づく修正版。

#### 非互換変更（v1.1 → v1.2）

| # | 変更 | 影響 |
|---|------|------|
| 1 | 履歴 API の期間超過・ポイント数超過エラーを 400 → **410** に変更（物理 EMS API と統一）。保管期間外エラーは 404 `data_not_available` に一本化（400 `start_time_out_of_retention` 廃止）| エラーハンドラ修正 |
| 2 | メンバー登録時の存在しない `ems_id` を 404 → **400 `ems_not_found`** に統一 | 同上 |
| 3 | `member_baselines[].ems_id` 未登録時の error_type を `member_not_found` → **`member_baselines_unknown_ems`** に改名（404 `member_not_found` は §4.3 / §4.4 専用）| 同上 |
| 4 | `/status` 概要 top-level に `baseline_kw` / `delta_kw` / `dispatched_delta_kw` を追加（物理 EMS API `/status` 概要と整合）| 追加フィールド（無視可）|
| 5 | `active_sku` の VPP 集約規則を「最頻値」から決定的規則（全 `in_service` メンバー一致時のみ当該値、不一致時 `"mixed"`）に変更 | `"mixed"` の処理追加 |
| 6 | `delta_kw` の合計利用可能電力超過チェック（400）を `type: immediate` のみに限定（schedule は実行時クリップ + `uncovered_kw` 積算）。FCR の合計超過もクリップ + `uncovered_kw`（正値）に統一 | バリデーション挙動変更 |
| 7 | レートリミットを参照系（1000回/h）・制御系（200回/h）の独立バケットに分離 | 制御系の上限変更 |
| 8 | `/measurements/active_power` に複合上限（ポイント数 × 取得対象メンバー数 ≤ 446,400）と `ems_ids` フィルタを追加 | 大規模 VPP では取得分割が必要 |
| 9 | `jepx-da` ⇄ `jepx-ttv` を同一 kWh ディスパッチカテゴリとして後勝ち上書き対象に変更（物理 EMS API §9.5.1 / §10.3 と同期、二重ディスパッチ防止）| スケジュール重複挙動変更 |

#### 追加・明確化（非破壊）

| # | 変更 |
|---|------|
| 10 | `dispatch_status` に `skipped_baseline_missing`（schedule 実行時再評価で baseline 未指定）/ `failed`（配信失敗）を追加、`skip_reason` フィールド新設。物理 EMS 側エラーの写像規則（バリデーション → `skipped_incompatible`、通信障害 → リトライ後 `failed`）を §6 に明文化 |
| 11 | 同一 `ems_id` の複数 VPP 重複登録を禁止（409 `ems_registered_to_other_vpp`）。登録時に `resource_type` を物理 EMS `/specifications` と突合（400 `resource_type_mismatch`）|
| 12 | 実行中スケジュールへの上書き POST を可能と明記（DELETE の 409 制約とは独立）。`immediate` ⇄ `schedule` 競合を「schedule 優先」に訂正（旧記載「あと勝ち」は誤り）|
| 13 | スケジュール取得範囲の未来側を 30 日 → 90 日に拡大（登録可能範囲と一致）|
| 14 | 60 秒周期再按分の適用範囲（`status` 変化のみ）を明確化、VPP 配下メンバーへの直接指令の制限を明記、`uncovered_kw` 発生原因表・FCR クリップ例の訂正、`measurement_point` 参照先の訂正、`/measurements/energy` 例の `imbalance_kwh` 符号訂正、各種誤記・アンカー修正 |

---

### v1.1 (2026-05-14) — 正式版

**設計原則**: VPP API は物理 EMS API と**同じ JSON 構造・同じフィールド名**を採用する。差分は members 関連フィールド（`vpp_id` / `members[]` / `member_baselines[]` / `uncovered_kw`）の有無のみ。

#### 主要変更点

| # | 変更 | 影響 |
|---|------|------|
| 1 | **物理 EMS API v2.0 と同期**: `/control/power` → `/control/active_power`、`/control/schedules` → `/control/active_power/schedules`、`/measurements/power` → `/measurements/active_power`、`power_kw` → `delta_kw` 等 | 全エンドポイント名・主要フィールド名を v2.0 EMS と統一 |
| 2 | **`/status` を 2 階層化**: 概要 (`/status`) と詳細 (`/status/details`) に分離。詳細レスポンスは `active_power` / `capacity` / `resource_state` ブロック構造 | EMS v2.0 §9.2 と整合 |
| 3 | **`total_*` プレフィックス全廃**: VPP top-level の集計値フィールドは EMS top-level と同名（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `fcr_response_kw` / `compound_breakdown` / `import_*_available` / `export_*_available`）| `total_*` 表記の旧クライアントは破壊的変更 |
| 4 | **ベースライン保管の全廃**: `default_baseline_kw` 削除、`/control/active_power` の `member_baselines[]` を**全 `in_service` メンバー分必須**指定。VPP はベースライン値を一切保管せず、物理 EMS `/baseline`（[EMS §9.6](ems-openapi-v2.md#96-ベースライン管理-baseline) の 30 分粒度値ストア）を権威ある源泉とする | DR 履行精算は物理 EMS 側で完結 |
| 5 | **メンバー配列名統一**: `dispatched_members[]` → `members[]`、`vpp_total` ラッパー解消、`member_summary` 削除。VPP / EMS 全 API でメンバー配列名は `members[]` 統一 | レスポンス構造の破壊的変更 |
| 6 | **集計値の派生値化**: `/measurements/active_power.data[]` に top-level 集計値追加、`/measurements/energy` の集計を top-level に平坦化（energy の top-level 平坦化は v1.3 の `data[]` 統一により廃止）。VPP は集計値を保管せず、要求時に物理 EMS から引き当てて合算 | `actual_frequency` は合算対象外（メンバー側のみ）|
| 7 | **複合商品（`compound`）対応**: `compound_breakdown` フィールド追加、内数ロジックバリデーション（取引規程別冊「複合約定」準拠）| EMS v2.0 §7.4 と整合 |
| 8 | **エラーコード EMS と同名化**: `delta_kw_required` / `fcr_response_kw_required` / `compound_breakdown_*` 等、両 API で同じ `error_type` 名を使用。新規 `member_baselines_required` / `member_baselines_incomplete` / `member_baselines_duplicate` 追加 | クライアントのエラーハンドラ共通化可能 |
| 9 | **冪等性（`Idempotency-Key`）サポート**: VPP `/control/active_power` で 24 時間保持・最大 128 文字、競合時 409 `idempotency_conflict` | EMS §9.4 と同形式 |
