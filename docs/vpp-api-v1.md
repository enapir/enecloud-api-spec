# ENECloud EMS VPP API 説明書

**バージョン**: 1.6
**ステータス**: **正式版（Released）**
**最終更新日**: 2026年12月4日
**作成者**: 株式会社ナピル ソリューション事業部 EMS開発担当
**ライセンス**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — 出典表示のもと、引用・再配布・本仕様に準拠した実装が可能です。
**OpenAPI 定義**: <a href="../openapi/vpp-openapi-v1.yaml" download="vpp-openapi-v1.yaml"><code>vpp-openapi-v1.yaml</code></a>（ダウンロード）

> ### 本書の位置づけ
>
> 本書は **VPP API v1**（パスプレフィックス `/v1/vpp/{vpp_id}/`）の仕様です。
> 本 API は、複数の物理 EMS（1 VPP あたり最大 100 メンバー）を **1 つの VPP（仮想発電所）** として束ね、アグリゲーターが単一インターフェースで一括制御・計測できるようにします。
> 物理 EMS API [v2](ems-openapi-v2.md) と一体で運用する前提です（**VPP v1.6 ↔ 物理 EMS v2.4**）。
>
> アグリゲーターの実績の取得（監視・精算）は **VPP API のみで完結** します（v1.3 原則）。`/baseline` の登録・取得と `/specifications` の参照は、物理 EMS API を直接呼びます（[§1.2](#12-アグリゲーター向け推奨パターン)）。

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
    - 6.2 [リクエスト例](#62-リクエスト例)
    - 6.3 [リクエストパラメータ定義](#63-リクエストパラメータ定義)
    - 6.4 [バリデーション](#64-バリデーション)
    - 6.5 [待機指令の配信](#65-待機指令の配信)
    - 6.6 [物理 EMS への配信](#66-物理-ems-への配信)
    - 6.7 [按分](#67-按分)
    - 6.8 [応動量 0 の指令](#68-応動量-0-の指令)
    - 6.9 [配分が 0 のメンバー](#69-配分が-0-のメンバー)
    - 6.10 [約定量の按分](#610-約定量の按分)
    - 6.11 [`uncovered_kw`](#611-uncovered_kw)
    - 6.12 [実行時の再評価](#612-実行時の再評価)
    - 6.13 [スケジュール実行終了後](#613-スケジュール実行終了後)
    - 6.14 [上書き（後勝ちルール）](#614-上書き後勝ちルール)
    - 6.15 [冪等性（Idempotency-Key）](#615-冪等性idempotency-key)
    - 6.16 [レスポンス例](#616-レスポンス例)
    - 6.17 [レスポンス項目定義](#617-レスポンス項目定義)
    - 6.18 [エラーレスポンス](#618-エラーレスポンス)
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

本 API はアグリゲーター向けの API で、主な用途は次の 3 つです。(1) アグリゲーターからの指令の受け渡し（需給調整市場の指令値、JEPX の約定に基づく充放電・発電の計画、DR 指示）、(2) 需給調整市場の約定量の受け渡し、(3) アセスメント・精算に必要な実績の提供（瞬時電力、電力量、DR 履行量）。TSO からアグリゲーターや設備への指令の伝達方法は、本 API の範囲外とします。

> **VPP は API 上で物理 EMS と同じ形をしています**: VPP API は物理 EMS API と**同じ JSON 構造・同じフィールド名**を採用するため（[§1.4 用語・フィールド対応表](#14-用語フィールド対応表vpp-api--物理-ems-api)）、クライアントは VPP を 1 台の EMS と同じ要領で扱えます。差分は、メンバーに関するフィールド（`vpp_id` / `members[]` / `member_baselines[]` / `uncovered_kw` と、`members[]` の中の `label` / `allocation_weight` / `skip_reason` / `cancel_status` など）が VPP API だけにあることと、連系点の絶対値で指令する `site_kw` が VPP API にはないことです。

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
>
> - **API 表面の統一**: VPP API は EMS API と**同じ JSON 構造・同じフィールド名**を採用する。差分は、**メンバーに関するフィールド**（`vpp_id` / `members[]` / `member_baselines[]` / `uncovered_kw` と、`members[]` の中の `label` / `allocation_weight` / `skip_reason` / `cancel_status` など）が VPP API だけにあることと、`site_kw` が VPP API にはないこと。電力系の値フィールド（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `fcr_response_kw` / `compound_breakdown` / `import_*_available` / `export_*_available` 等）は両 API で完全同名（[§1.4 用語・フィールド対応表](#14-用語フィールド対応表vpp-api--物理-ems-api)参照）
> - **将来の拡張性**: 1 台 → 複数台への移行時、クライアント実装の変更不要（VPP にメンバー追加するのみ）
> - **役割分離の明確化**: VPP = アグリゲーターの境界 / 物理 EMS = 個別リソースの境界
>
> 物理 EMS API（[`ems-openapi-v2.md`](ems-openapi-v2.md)）はリソース側（EMS制御装置）から見たインターフェースで、**`consumer` メンバーと consumer component を含む `multi_component` メンバーの DR ベースライン値（30 分粒度、連系点の受電の基準値）を `/baseline` で登録・取得する場合**（[EMS §9.6](ems-openapi-v2.md#96-ベースライン管理-baseline)）、**`/specifications` で仕様情報を参照する場合**、および **VPP 配信済みのスケジュールを参照する場合**（`GET /control/active_power/schedules`）にアグリゲーターが直接呼び出す。EMS運用担当による保守・診断でも直接呼び出す。VPP 配下メンバーへの市場応動・運用指令は、VPP API 経由でのみ行う（下記）。
>
> **VPP 配下メンバーへの直接指令の禁止**: VPP で登録するスケジュールと、物理 EMS API へ直接登録するスケジュールは併存できない。VPP に登録中のメンバーの物理 EMS API へ直接 `/control/active_power` を POST した場合と、`/control/active_power/schedules` を DELETE した場合は、物理 EMS が 409 `managed_by_vpp` で拒否する（物理 EMS API [§9.4](ems-openapi-v2.md#vpp-に登録中の-ems-への直接の指令)。VPP API からの配信・取り消しだけを受け付ける）。メンバーの物理 EMS 上のスケジュールは、VPP が配信したものだけになる。VPP 配下メンバーへの直接呼び出しは `/baseline` 登録・取得・`/specifications` 参照・スケジュール参照・保守診断に限定すること。メンバー登録の時点で物理 EMS 上に残っているスケジュールは、VPP が取り消す（[§4.2](#42-post-members登録)）。VPP から削除した後の物理 EMS には、直接登録できる。配信結果の確認は、VPP `/status/details` の `members[].active_power.dispatched_delta_kw` と指令値の照合、または当該メンバーの物理 EMS API `GET /control/active_power/schedules` で行う。

**EMS が 1 台のみの場合の VPP 登録例**（VPP ID `f1b2c3d4e5f6789012345678901234ab` に 1 メンバーを登録。[§4.2 POST `/members`](#42-post-members登録)）:

```
POST /v1/vpp/f1b2c3d4e5f6789012345678901234ab/members
```

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "label": "蓄電所1号",
  "resource_type": "battery",
  "allocation_weight": 100.0
}
```

VPP ID は EMS運用担当が払い出し（[§2.1](#21-base-url)）、メンバーはアグリゲーターが `/members` で登録する。アグリゲーターはこの VPP を介して FCR・調整力・JEPX 応動を実施。`allocation_weight: 100.0` で唯一のメンバーに全量配分される。

### 1.3 電力分配の基本動作

VPP は、VPP 全体への指令を、登録されたメンバーのうち `in_service` かつ `allocation_weight>0` のメンバーへ按分する（待機指令は全登録メンバーへ配信する。[§6.5](#65-待機指令の配信)）。

```
各EMSへの delta_kw(i) = delta_kw × (weight_i / Σweight_in_service_weight_gt0)
```

- `in_service` かつ `allocation_weight>0` のメンバーを `allocation_weight` に従って自動按分
- メンバーが `out_of_service` になった場合、残りの `in_service` かつ `weight>0` のメンバーで自動再按分
- `start_time` の時点で配分を必ず計算し直し、実行中は 60 秒周期でメンバーの `status` を確認して、`status` の変化またはメンバーの削除があったときだけ計算し直す（[§6.12 実行時の再評価](#612-実行時の再評価)）

> VPP API は運転計画のエンドポイントを持たない。実行時の再評価は、メンバーの物理 EMS API の `/status` の `status`（in/out_of_service）だけを見る（[§6.12.1](#6121-周期ときっかけ)）。`baseline_kw` は、指令のたびに `member_baselines[]` で指定する（[§6.1](#61-baseline_kw-について)）。
>
> **実行時の再評価の適用範囲**: 実行中に計算し直すきっかけは**メンバーの `status`（in/out_of_service）の変化と、メンバーの削除**だけで、応動可能量（SOC など）の変化だけでは計算し直さない（超えた分は物理 EMS が実行時にクリップする）。`allocation_weight`・`label` の変更は実行中の指令には反映されない（次回指令から）。POST 時の配信を物理 EMS が拒否したメンバー・POST 時の配信が `failed` のメンバー・再配信が通らなかったメンバーの配分は固定し（固定したメンバーが停止中の間は固定を外す）、残りを分配対象のメンバーへ配分する。再評価での最初の配信が通らなかったメンバーは、分配対象から外す（[§6.12.4](#6124-拒否失敗したメンバー) の (c)）。周期・使う値・再配信の方法・結果の確認方法は [§6.12 実行時の再評価](#612-実行時の再評価) にまとめる。

### 1.4 用語・フィールド対応表（VPP API ⇔ 物理 EMS API）

**設計原則**: VPP API は物理 EMS API と**同じ JSON 構造・同じフィールド名**を採用する。差分は、メンバーに関するフィールド（`vpp_id` / `members[]` / `member_baselines[]` / `uncovered_kw` と、`members[]` の中の `label` / `allocation_weight` / `skip_reason` / `cancel_status` など）が VPP API だけにあることと、`site_kw` が VPP API にはないこと。同一フィールド名でも出現場所により意味が変わる点を下表で一覧化する。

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
| `delta_kw` | 単機 Δ | リクエスト・`/control/*` のレスポンス = 指令値 / `/status`・`/measurements/active_power` = 実測差分の合算 | `/control/*` = 按分結果、ほかは個別 | – |
| `site_kw` | リクエスト = 連系点の絶対値による指令（`delta_kw` の代わり）| – | – | **VPP API は受け付けない**（指定時は 400 `invalid_parameter`。VPP 全体の指令は `delta_kw` で指定する。[§6.3](#63-リクエストパラメータ定義)）|
| `dispatched_delta_kw` | 単機配信値 | 集計 | 個別 | – |
| `fcr_response_kw` | 単機応動量 | リクエスト・`/control/*` のレスポンス = 指令値 / `/status/details`・`/measurements/active_power` = メンバーの配分値の合算 | `/control/*` = 按分結果、ほかは個別 | – |
| `compound_breakdown` | 単機内訳 | リクエスト・`/control/*` のレスポンス = VPP 全体の約定量の内訳（指定値）/ `/measurements/active_power` = メンバーの合算 | 按分結果 | – |
| `contracted_kw` | 単機の約定量 | リクエスト・レスポンス = VPP 全体の約定量（指定値。`/control/*` のみ）| 按分結果（`/control/*` のみ）| – |
| `import_power_available` / `export_power_available` | 単機能力 | 集計 | 個別 | – |
| `import_energy_available` / `export_energy_available` | 単機能力（battery）| 集計（battery メンバーと、battery component を含む `multi_component` メンバー（値が `null` でないメンバー）を合算。`in_service` のメンバーに該当がない場合は `null`）| 個別（battery、battery component を含む `multi_component`）| – |
| `output_control_limit` | 単機 % | – | 個別 | – |
| `output_control_reason` | 単機理由 | – | 個別 | – |
| `fcr_active` | 単機 0/1 | OR集約（`in_service` のメンバーで集約）| 個別 | – |
| `dr_active` | 単機 0/1 | OR集約（`in_service` のメンバーに、consumer または consumer component を含む `multi_component` がない場合は `null`。[§5](#5-リアルタイム状態取得-status-statusdetails)）| 個別 | – |
| `dr_target_reduction_kw` / `dr_actual_reduction_kw` | 単機 kW | – | 個別（consumer）| – |
| `active_sku` | 単機 SKU | 集約（`null` のメンバーを除いて判定。[§5](#5-リアルタイム状態取得-status-statusdetails)）| 個別 | – |
| `has_warning` | 単機 0/1 | OR集約（停止中のメンバーも含めて集約）| 個別 | – |
| `soc` | 単機 % | – | 個別（battery）| – |
| `irradiance_w_m2` | 単機 W/m² | – | 個別（PV）| – |
| `actual_frequency` | 単機 Hz | – | 個別（メンバー間で同一）| 系統周波数は合算対象外。クライアントは `null` でない任意のメンバーの値を参照 |
| `members[]` | – | ✓ | – | `/status` / `/status/details` / `/measurements/*` / `/control/*` レスポンス共通、配下メンバー個別データ配列 |
| `members[].label` | – | – | ✓ | メンバー登録時のラベル |
| `members[].allocation_weight` | – | – | ✓ | 按分重み（[§4 メンバー管理 API](#4-メンバー管理-api) 由来）|
| `members[].dispatch_status` | (EMS の `dispatch_status` の拡張。VPP 独自値 `skipped_weight_zero` / `skipped_baseline_missing` / `failed` を追加) | – | ✓（`/control/*` のみ）| 指令配信結果（`dispatched` / `skipped_*` / `failed` / `pending`）|
| `members[].last_dispatch_status` | (EMS の `/status/details` の `last_dispatch_status` に対応。VPP の判定結果のため、値が異なる場合がある。VPP 独自値 `skipped_weight_zero` / `skipped_baseline_missing` / `failed` を追加) | – | ✓（`/status/details` のみ）| 実行期間中のスケジュールの指令結果（なければ `null`。`skipped_weight_zero` 等 VPP 独自値を含む）|
| `members[].skip_reason` | – | – | ✓（`/control/*` のみ）| `skipped_incompatible` / `failed` の詳細（物理 EMS API の `error_type` または `delivery_failed`。[§6.17](#617-レスポンス項目定義)）|
| `members[].cancel_status` | – | – | ✓（`/control/active_power/schedules` のみ）| 取り消しの、メンバーごとの結果（[§7.2](#72-delete-controlactive_powerschedules削除)）|
| `member_baselines[]` | – | – | – | VPP `/control/active_power` **リクエスト必須**（待機指令を除く。[§6.3](#63-リクエストパラメータ定義)）。全 `in_service` メンバーの `baseline_kw` を指定 |
| `uncovered_kw` | – | – | – | VPP `/control/active_power` レスポンス、能力超過等で配分できなかった残量（[§6.11](#611-uncovered_kw)）|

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
- **VPP API のパスプレフィックスは `/v1/vpp/`**（物理 EMS API は `/v2/ems/`）。両 API は独立したバージョン体系を持つが、運用時は **VPP v1.6 ↔ 物理 EMS v2.4** の組み合わせで使用する前提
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
| `Idempotency-Key` | 任意 | `/control/active_power` での冪等性担保（最大 128 文字、空白だけの値は不可、24 時間保持、VPP ID 単位）|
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
| リセット周期 | 1時間（スライディングウィンドウ。物理 EMS API [§5.2](ems-openapi-v2.md#52-レートリミット) と同じ）。正時にまとめてリセットするのではなく、直近 1 時間のリクエスト数で判定する |

> `X-RateLimit-*` レスポンスヘッダーは、呼び出したエンドポイントが属するバケットの値を返す。

> `/auth/refresh` は VPP ID に紐付く Refresh Token 単位で、物理 EMS API と共通のレートリミット（1000 回/時）が適用される。詳細は [ems-openapi-v2.md §5.2](ems-openapi-v2.md#52-レートリミット) 参照。

**レスポンスヘッダー**:

| ヘッダー | 説明 |
|---------|------|
| `X-RateLimit-Limit` | 上限リクエスト数（呼び出したエンドポイントのバケット上限: 参照系 1000 / 制御系 200） |
| `X-RateLimit-Remaining` | 残りリクエスト数 |
| `X-RateLimit-Reset` | カウントリセット時刻（Unix時刻、秒） |
| `X-RateLimit-Reset-After` | リセットまでの残り秒数 |
| `Retry-After` | 429 のレスポンスで返す。再試行までの秒数（整数）|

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

> `reset_time`（`X-RateLimit-Reset`）は、直近 1 時間のリクエストのうち最も古いものがウィンドウから外れ、次のリクエストを受け付けられるようになる時刻。上の例は、最も古いリクエストが 10:00:00 のため 11:00:00 となる場合で、正時にリセットされるという意味ではない。

> VPP から配下メンバーの物理 EMS への配信（指令・取り消し）は、物理 EMS API のクライアント向けレートリミット（EMS ID 単位）に数えない（[§6.6](#66-物理-ems-への配信)）。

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
| 8.2 | **履歴** | `/measurements/energy` | POST | VPP電力量（kWh）累積データ取得（メンバー別 + VPP集計）。**保管 12 か月（365 日）/ 最小取得期間 60 秒 / 取得期間 最大 31 日 / レスポンスは常に `data[]` 形式（省略時は期間全体 1 レコード）**。`interval_seconds`（`1800` / `3600` / `86400`、任意）指定でコマ別・日次の時系列返却（複合上限 レコード数 × 取得対象メンバー数 ≤ 44,640）、`ems_ids` 絞り込み、`include_components: true` で component 内訳（経路追跡フィールド）返却可 |

---

## 4. メンバー管理 API

VPP 配下の物理 EMS（メンバー）の登録・更新・削除・参照を行う API 群。各 API のエラー表にないシステム異常の 503（一時的に処理できない場合）は、[§9 エラーコード体系](#9-エラーコード体系) の表の「全般」の行を参照。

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
- 取り消しに失敗した場合（通信断・タイムアウト・5xx、または物理 EMS の 400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）。最大 3 回再試行後。[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い) と同じ範囲）は、登録せず 503 `member_cancel_failed` を返す（時間をおいて再送する）。物理 EMS への取り消しは時間帯指定の DELETE 1 回のため、物理 EMS 上では「すべて取り消された」か「何も取り消されていない」かのどちらかになる。503 は取り消しが届いたか不明の場合で、取り消し済みの分は元に戻さない。再送すると、すでに取り消し済みであれば何も取り消さずに登録を完了する
- 登録後は、当該物理 EMS への直接の `/control/active_power` の POST と `/control/active_power/schedules` の DELETE を、物理 EMS が 409 `managed_by_vpp` で拒否する

### レスポンス例

→ **[サンプル集 B.1.2](vpp-api-v1-samples.md#b12-post-members登録)**

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | `ems_id`の形式不正（`invalid_parameter`）|
| **400** | `allocation_weight` が範囲外（0〜999999.9 以外）、または `label` が 64 文字を超える（`invalid_parameter`）|
| **400** | `resource_type`の値不正（`invalid_resource_type`）|
| **400** | `resource_type`が物理 EMSの`components`構成と不一致（`resource_type_mismatch`）|
| **400** | 登録上限（100台）を超過（`member_limit_exceeded`）|
| **400** | 指定した`ems_id`の物理 EMSが存在しない（`ems_not_found`）|
| **404** | 指定した`vpp_id`が存在しない（`vpp_not_found`）|
| **409** | 指定した`ems_id`は既に登録済み（`ems_already_registered`）|
| **409** | 指定した`ems_id`は他のVPPに登録済み（`ems_registered_to_other_vpp`）|
| **503** | 当該物理 EMS 上に残っているスケジュールの取り消しに失敗（通信断・タイムアウト・5xx、または物理 EMS の 400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）。最大 3 回再試行後。[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い) と同じ範囲）。メンバーは登録されない（`member_cancel_failed`。時間をおいて再送する）|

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
| **400** | 変更不可フィールド（`ems_id`・`resource_type`）または **廃止フィールド**（`default_baseline_kw` 等、[§12 変更履歴](#12-変更履歴)参照）を指定（`invalid_parameter`）|
| **400** | `allocation_weight` が範囲外（0〜999999.9 以外）、または `label` が 64 文字を超える（`invalid_parameter`）|
| **404** | 指定した`vpp_id`が存在しない（`vpp_not_found`）|
| **404** | 指定した`ems_id`はこのVPPに登録されていない（`member_not_found`）|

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
| **404** | 指定した`vpp_id`が存在しない（`vpp_not_found`）|
| **404** | 指定した`ems_id`はこのVPPに登録されていない（`member_not_found`）|
| **503** | 当該メンバーの物理 EMS 上のスケジュールの取り消しに失敗（通信断・タイムアウト・5xx、または物理 EMS の 400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）。最大 3 回再試行後。[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い) と同じ範囲。EMS ID 不存在の 404 を除く）。メンバーは削除されない（`member_cancel_failed`。時間をおいて再送する）|

> **配信済みのスケジュールの扱い**: メンバーの削除時に、当該メンバーの物理 EMS に配信済みの VPP スケジュールを、物理 EMS API の DELETE（時間帯指定）で取り消す（物理 EMS API [§9.5](ems-openapi-v2.md#95-有効電力スケジュール管理-controlactive_powerschedules)）。
>
> - **物理 EMS 上のスケジュール**: 未実行のものは削除し、実行中のものは取り消しの時刻（削除の受付時刻+1分を分単位に切り上げた時刻。[§7.2](#72-delete-controlactive_powerschedules削除)）で打ち切る。取り消しの時刻以降、当該メンバーは指令のない状態（自律運転）に移行する。メンバーの物理 EMS 上のスケジュールは VPP が配信したものだけのため（[§1](#1-概要)）、取り消しの時刻以降のスケジュールはすべて取り消される。取り消しに失敗した場合は、メンバーを削除せず 503 `member_cancel_failed` を返す（物理 EMS への取り消しは時間帯指定の DELETE 1 回のため、物理 EMS 上では「すべて取り消された」か「何も取り消されていない」かのどちらかになる。503 は取り消しが届いたか不明の場合で、取り消し済みの分は元に戻さない。再送すると、すでに取り消し済みであれば何も取り消さずに削除を完了する）。取り消しの配信で、物理 EMS が EMS ID 不存在の 404 を返した場合は、取り消す対象がないものとして削除を完了する（`member_cancel_failed` にしない）。削除の時点から取り消しの時刻までの実行分は、VPP の `/status`・`/measurements` には含まれない（この 2 分未満のあいだ、当該メンバーは応動を続けるが、VPP の集計値は指令値より小さく見える）。
> - **再按分**: 当該メンバーへの配分（実行中のスケジュールの残りの時間帯、未実行のスケジュール、POST 時点でスキップして物理 EMS に登録していないスケジュールを含む）は、実行時の再評価（[§6.12](#612-実行時の再評価)）で外し、停止中のメンバーと同じく残りのメンバーへ再按分する（配分を固定していたメンバーは、固定を解く。[§6.12.4](#6124-拒否失敗したメンバー)）。実行中のスケジュールの再按分は、取り消しの時刻（当該メンバーの打ち切りの時刻）から行う。POST 時の配信の拒否・`failed` で配分を固定していたメンバー（[§6.12.4](#6124-拒否失敗したメンバー) の (a)）を削除した場合、`uncovered_kw` は按分し直しで減るが、[§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `members[]` には、`failed`（または `skipped_incompatible`）と配分値が残る。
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
| 構造 | **フラット**（top-level に直接フィールド）| **意味グループ別の階層**（VPP 集計値・各メンバーとも、top-level の項目と 5 つのブロック）|
| 集計値返却項目 | 概要レベル（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `import_*_available` / `export_*_available` / `fcr_active` / `dr_active` / `has_warning` 等）| 全フィールド（`fcr_response_kw` / `active_sku` 等を追加）|
| メンバー返却項目 | 概要レベル（`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `output_control_limit` / `has_warning` 等）| 全フィールド（`label` / `allocation_weight` / `active_sku` / `last_dispatch_status` / `fcr_response_kw` / `soc` / `dr_target/actual_reduction_kw` / `output_control_reason` / `irradiance_w_m2` 等を追加）|
| 用途 | ダッシュボード・一覧監視 | VPP 全体および個別メンバーの精密分析 |

#### レスポンス全体構造

VPP 集計値（top-level）も配下メンバー（`members[]` 各要素）も、**同じ構造**（top-level の項目 ① と、5 つのブロック ②〜⑥。③・④ は将来枠）で返却:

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

> **VPP 集計値とメンバーの対称構造**: 集計値（top-level）もメンバー（`members[]` 各要素）も**完全に同じフィールド名・同じ構造（top-level の項目と 5 つのブロック）**で返却する。集計値の意味は「配下 `in_service` メンバーの稼働中合算」、メンバーの意味は「当該物理 EMS の値」と文脈で区別する。同名・同構造によりクライアントは集計値・メンバーを共通パーサーで処理可能。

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
| `has_warning` | integer | - | 概要 | top | 配下に1台でも警告メンバー（`has_warning=1`）が存在すると 1（OR 集約。停止中のメンバーも含めて集約する）|
| `active_sku` | string\|null | - | 詳細 | top | VPP レベルで現在応動中の SKU。`in_service` メンバーのうち `active_sku` が `null` のメンバーを除いて判定する。非 `null` のメンバーの値がすべて同じならその値、異なれば `"mixed"`、全メンバー `null` なら `null`（**複合応動中は `"compound"`**、[ems-openapi-v2.md §7.2](ems-openapi-v2.md#72-sku-フィールドの命名規則) 参照）|
| `members` | array | - | 概要 | top | 物理 EMS個別状態一覧（下記 members 配列要素表参照）|
| `timestamp` | string | - | 概要 | top | API応答時刻（ISO 8601形式） |
| `active_power.current_kw` | number\|null | kW | 概要 | active_power | 全体現在電力（全 `in_service` メンバーが計測欠損の場合は `null`。全resource_type・稼働中のみ合算、受電+/送電-）|
| `active_power.fcr_active` | integer | - | 概要 | active_power | 配下に `fcr_capable: true` かつ有効化中の EMS が 1 台以上存在（OR 集約。`in_service` のメンバーで集約する）|
| `active_power.baseline_kw` | number | kW | 概要 | active_power | 全体ベースライン電力（稼働中メンバーの物理 EMS `/status` から引き当てた `baseline_kw` を合算した派生値、VPP 内には保管しない）。**用途**: 市場応札基準値合計の確認、FCR 応動レンジ `[baseline_kw ± fcr_response_kw]` の算出。**DR 履行精算には使用しない**（精算は物理 EMS 側で、各メンバーの `/baseline` の 30 分粒度値と連系点の受電量を用いて行われる）|
| `active_power.delta_kw` | number\|null | kW | 概要 | active_power | 全体実測差分 = `current_kw - baseline_kw`（稼働中合算。`current_kw` が `null` の場合は `null`）|
| `active_power.dispatched_delta_kw` | number\|null | kW | 概要 | active_power | VPP全体の実行中指令Δ電力合計（稼働中メンバーの `active_power.dispatched_delta_kw` 合算）。**集計ルール**: `null` メンバーは合算から除外、ただし**全稼働中メンバーが `null` の場合は本フィールドも `null`**。FCR のみ実行中・実行中のスケジュールがない時（指令の終了後）は `null`。待機指令と、応動量 0 の指令（`delta_kw: 0.0`）の実行中は `0`（達成度は算出しない）。指令達成度 = `delta_kw / dispatched_delta_kw` |
| `active_power.fcr_response_kw` | number\|null | kW | 詳細 | active_power | VPP 全体の、実行中の指令で各メンバーへ配分している FCR 応動可能量の合計（双方向幅、絶対値）。稼働中メンバーの `fcr_response_kw`（メンバーへの配分値）の合算で、リクエストの `fcr_response_kw`（指令値）とは、クリップ・丸め・スキップの分だけ異なることがある（`null` は除外。全稼働中メンバーが `null` なら `null`。いずれかの稼働中メンバーで FCR を含む指令の実行中は `active_sku` によらず非null）|
| `capacity.import_energy_available` | number\|null | kWh | 概要 | capacity | 全体受電可能エネルギー（稼働中の battery メンバーと、battery component を含む `multi_component` メンバー（値が `null` でないメンバー）を合算。`in_service` のメンバーに該当がない場合は `null`）|
| `capacity.export_energy_available` | number\|null | kWh | 概要 | capacity | 全体送電可能エネルギー（稼働中の battery メンバーと、battery component を含む `multi_component` メンバー（値が `null` でないメンバー）を合算。`in_service` のメンバーに該当がない場合は `null`）|
| `capacity.import_power_available` | number | kW | 概要 | capacity | 全体受電可能電力（稼働中のみ合算。generator 単機は 0（物理 EMS API は返却しないため VPP が 0 とする）、consumer は契約電力ベース（物理 EMS API と同じ））|
| `capacity.export_power_available` | number | kW | 概要 | capacity | 全体送電可能電力（稼働中のみ合算。全 resource_type 含む。consumer 単機は 0（物理 EMS API は返却しないため VPP が 0 とする））|
| `resource_state.dr_active` | integer\|null | - | 概要 | resource_state | 配下の `in_service` のメンバーに DR 削減モード実行中の consumer / `multi_component` メンバーが 1 台以上存在（OR 集約）。`in_service` のメンバーに、consumer または consumer component を含む `multi_component`（`dr_active` が非 `null` のメンバー）がない場合は `null`（停止中のメンバーは数えない。`current_kw` などの合算値と同じく、稼働中のメンバーで集約する）|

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

- `/control/active_power` の POST 時に `dispatchable = 0`（全員 `out_of_service` または `allocation_weight=0`）の場合（FCR・FCR を含む `compound` では、`fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが 0 の場合）は 503 エラー（待機指令を除く。[§6.11.3](#6113-分配可能メンバーがない場合)）。判定は POST 時点のメンバーの状態で行う。`status = 0` でも全員 weight=0 なら 503 になる点に注意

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
| `measure_timestamp` | string\|null | - | 全 | 概要 | top | 計測時刻（ISO 8601 形式。計測欠損時は `null`）|
| `active_power.current_kw` | number\|null | kW | 全 | 概要 | active_power | 現在有効電力（正: 受電, 負: 送電。計測欠損時は `null`）|
| `active_power.fcr_active` | integer | - | 全 | 概要 | active_power | FCR 自立運転モード有効化フラグ（0/1）|
| `active_power.output_control_limit` | integer\|null | % | battery / generator / `multi_component` | 概要 | active_power | 出力制御上限（0〜100）。consumer は `null` |
| `active_power.baseline_kw` | number | kW | 全 | 概要 | active_power | ベースライン電力（物理 EMS の `/status` から引き当てた値: `consumer` 単機メンバーと、`negawatt-spot` の指令の実行中の `multi_component` メンバーは `/baseline` 登録値（未登録のスロットは 0）、その他は実行中の schedule の `baseline_kw`（未指定、または実行中の schedule がなければ 0））|
| `active_power.delta_kw` | number\|null | kW | 全 | 概要 | active_power | 実測差分 = `current_kw - baseline_kw`、`current_kw: null` 時は `null` |
| `active_power.dispatched_delta_kw` | number\|null | kW | 全 | 概要 | active_power | 現在実行中のスケジュールから配信された指令Δ電力。実行中のスケジュールがない時（指令未配信時、指令の終了後）・FCR のみ実行中は `null`。待機指令と、応動量 0 の指令（`delta_kw: 0.0`）の実行中は `0`（達成度は算出しない）、`status: 9`（out of service）の間は、待機指令の実行中でも `null`（物理 EMS API [§4.2](ems-openapi-v2.md#42-電力フィールドの関係式) と同じ）。達成度 = `delta_kw / dispatched_delta_kw` |
| `active_power.fcr_response_kw` | number\|null | kW | 全 | 詳細 | active_power | 当該メンバーへ配分された FCR 応動可能量。FCR を含む指令の実行中に非null（`status: 9` の間は `null`。物理 EMS API [§9.2.2](ems-openapi-v2.md#922-statusdetails-詳細)） |
| `active_power.output_control_reason` | string\|null | - | generator / `multi_component`（generator component を含む）| 詳細 | active_power | 出力制御の理由（`fit_curtailment` / `non_firm_congestion` / `manual` / `other` / `null`）|
| `capacity.import_energy_available` | number\|null | kWh | battery / `multi_component` | 概要 | capacity | 受電可能エネルギー（battery のみ非 null、`multi_component` は battery component を含む場合）|
| `capacity.export_energy_available` | number\|null | kWh | battery / `multi_component` | 概要 | capacity | 送電可能エネルギー（同上）|
| `capacity.import_power_available` | number | kW | 全 | 概要 | capacity | 受電可能電力（generator 単機は常に 0（物理 EMS API は返却しないため VPP が 0 とする）、consumer は契約電力ベース（物理 EMS API と同じ））。`multi_component` メンバーは、物理 EMS のサイト全体の値（component の可用電力の合計を、連系点の上限 `site_import_max_kw` で頭打ちにした値。物理 EMS API [§9.2](ems-openapi-v2.md#92-リアルタイム状態取得-status-statusdetails)）を使う |
| `capacity.export_power_available` | number | kW | 全 | 概要 | capacity | 送電可能電力（consumer 単機は常に 0（物理 EMS API は返却しないため VPP が 0 とする））。`multi_component` メンバーは、物理 EMS のサイト全体の値（component の可用電力の合計を、連系点の上限 `site_export_max_kw` で頭打ちにした値）を使う |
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

**概要**: VPP全体への**有効電力指令**（kW 系）。`in_service` かつ `allocation_weight>0` のメンバーへ`allocation_weight`に従って自動按分する（待機指令は全登録メンバーへ配信、[§6.5 待機指令の配信](#65-待機指令の配信)）。無効電力指令は将来 `/control/reactive_power` で別エンドポイント提供予定。  
物理 EMS API v2 の `/control/active_power`（[§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)）と同じ指令項目（`delta_kw` / `fcr_response_kw` / `sku` 等）に `member_baselines` を追加した形式（`site_kw` は受け付けない。[§6.3](#63-リクエストパラメータ定義)）。

VPP は、POST の時点で指令を各メンバーへ按分し、各物理 EMS へスケジュールとして登録する（[§6.6](#66-物理-ems-への配信)・[§6.7](#67-按分)）。`start_time` の時点で配分を必ず計算し直し、実行中は、メンバーの `status` の変化またはメンバーの削除があったときだけ計算し直す（60 秒周期で確認。[§6.12](#612-実行時の再評価)）。

| 節 | 内容 |
|---|---|
| [6.1](#61-baseline_kw-について) | `baseline_kw` の考え方と `member_baselines[]` |
| [6.2](#62-リクエスト例)・[6.3](#63-リクエストパラメータ定義)・[6.4](#64-バリデーション) | リクエストの例・パラメータ・検証と、メンバー単位のスキップ |
| [6.5](#65-待機指令の配信) | 待機指令（`sku: null`、`delta_kw: 0.0`）|
| [6.6](#66-物理-ems-への配信) | 物理 EMS の応答の扱いと配信時刻 |
| [6.7](#67-按分)・[6.8](#68-応動量-0-の指令)・[6.9](#69-配分が-0-のメンバー)・[6.10](#610-約定量の按分) | `delta_kw` / `fcr_response_kw` の按分・クリップ、応動量 0 の指令、配分が 0 のメンバー、`contracted_kw` / `compound_breakdown` の按分 |
| [6.11](#611-uncovered_kw) | `uncovered_kw` と、分配可能メンバーがない場合の 503 |
| [6.12](#612-実行時の再評価)・[6.13](#613-スケジュール実行終了後) | 実行時の再評価、実行終了後の動作 |
| [6.14](#614-上書き後勝ちルール) | 同じ時間帯への再登録（後勝ちルール）|
| [6.15](#615-冪等性idempotency-key)〜[6.18](#618-エラーレスポンス) | 冪等性、レスポンス、エラー |

### 6.1 baseline_kw について

#### 設計方針: VPP に baseline を保管しない

VPP API は配下メンバーの **ベースライン値を一切保管しない**。指令時にアグリゲーターが `member_baselines[]` で全 `in_service` メンバー分を必須指定し（待機指令を除く。[§6.3](#63-リクエストパラメータ定義)）、VPP は受け取った値をそのまま各物理 EMS API の `/control/active_power` リクエストの `baseline_kw` として渡す。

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
連系点目標電力 = baseline_kw + ΔkW
ΔkW = 連系点目標電力 - baseline_kw  （ベースラインからの変化量）
```

> **注**: 上式の `ΔkW` は数学記号表記。連系点目標電力は説明用の名前で、API のフィールドではない（`baseline_kw + delta_kw` で求める）。JSONレスポンスのフィールド名は `delta_kw`（同義、メンバー個別Δ）。VPP合計のΔ電力指令は `delta_kw`（リクエストパラメータ）で指定する。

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
  → 蓄電所A 連系点目標電力 = -24.5、baseline_kw = 0.0、delta_kw = -24.5（24.5kW 送電）
  → 需要家B 連系点目標電力 = +5.5、baseline_kw = +30.0、delta_kw = -24.5（消費を 30→5.5 kW へ削減）
```

#### 例: ベースライン活用（generator）

```
指令時の member_baselines[]:
  発電所X: アグリ計画発電量 1500 kW → baseline_kw = -1500.0

指令値: delta_kw = +700 kW（700kW 抑制方向）
member_baselines = [{ ems_id: "X", baseline_kw: -1500.0 }]
  → 発電所X 連系点目標電力 = -800、baseline_kw = -1500、delta_kw = +700（発電を 1500→800 kW へ抑制）
```

### 6.2 リクエスト例

本節の例は、[§6.1](#61-baseline_kw-について) の例（需要家B の `baseline_kw` は 30.0）とは別の例で、需要家B の `baseline_kw` は 25.0 としている（サンプル集と同じ値）。

#### 6.2.1 FCR スケジュール設定パラメータ（`fcr_response_kw` 使用）

一次調整力の商品ブロック（3 時間）に合わせた例。

```json
{
  "type": "schedule",
  "fcr_response_kw": 60.0,
  "start_time": "2026-04-04T18:00:00Z",
  "end_time": "2026-04-04T21:00:00Z",
  "sku": "fcr",
  "member_baselines": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "baseline_kw": 0.0 },
    { "ems_id": "b2c3d4e5f6789012345678901234abcd", "baseline_kw": 25.0 },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "baseline_kw": 0.0 }
  ]
}
```

> FCR の場合、`fcr_response_kw` は **VPP全体の応動可能量（双方向幅、絶対値。0 より大きい値）**。応動レンジ = `[baseline_kw - 60, baseline_kw + 60]` の範囲で配下メンバーが自動応動。`delta_kw` は指定不可（400 エラー）。VPP 配下の `fcr_capable: true` メンバーへ `allocation_weight` に従って按分される（[§6.7.5](#675-fcr-応動量の按分と能力上限)）。

#### 6.2.2 スケジュール設定パラメータ

```json
{
  "type": "schedule",
  "delta_kw": -49.0,
  "start_time": "2026-04-04T14:00:00Z",
  "end_time": "2026-04-04T16:00:00Z",
  "sku": null,
  "member_baselines": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "baseline_kw": 0.0 },
    { "ems_id": "b2c3d4e5f6789012345678901234abcd", "baseline_kw": 25.0 },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "baseline_kw": 0.0 }
  ]
}
```

> **`consumer` メンバーを含む場合**: 指令前に物理 EMS API `GET /baseline` で該当時間帯の 30 分粒度 CBL を取得し、`member_baselines[]` に反映する。consumer 単機メンバーの `member_baselines[].baseline_kw` は物理 EMS では使われず、物理 EMS は各 30 分スロットの `/baseline` 登録値を使う（物理 EMS API [§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)）。`multi_component` メンバーへの `negawatt-spot` の指令も同様で、物理 EMS は `/baseline` の登録値（連系点の受電の基準値）を基準に consumer component と battery（放電による負荷補填）に配分する。必須チェック・記録と、上げ指令の応動可能量（consumer 単機メンバーの削減の上限）の算出のために、開始時刻を含むスロットの登録値を指定する。
>
> **`member_baselines[].baseline_kw` の用途と精算の関係**: 本フィールドは**各メンバーの物理 EMS への指令の基準値（連系点目標電力 = `baseline_kw + delta_kw`）と schedule 記録用**であり（consumer 単機メンバーと、`multi_component` メンバーへの `negawatt-spot` の指令では、物理 EMS で `/baseline` の登録値に置き換わる）、**DR 履行精算には使用されない**。`consumer` メンバーと consumer component を含む `multi_component` メンバーの DR 履行は、物理 EMS 側で連系点の値から、30 分コマごとに `max(0, baseline_kwh - import_kwh)` を計算した合計（`dr_delivered_kwh`）として算出され、ここでの `baseline_kwh` は、そのコマで DR 指示を実行した時間についての、物理 EMS `/baseline` の 30 分粒度登録値の積分（[EMS §9.6.5](ems-openapi-v2.md#965-dr-履行評価への接続) 参照）。つまり、`member_baselines[].baseline_kw` が CBL と若干乖離していても精算結果は影響を受けない。`allocation_weight` による按分の比率の計算には使わない（下げ指令で generator・`multi_component` に分配するかどうか、発電抑制のクリップ、応動可能量の算出には使う。[§6.7.2](#672-指令の向き別の扱い)〜[§6.7.4](#674-応動可能量によるクリップと再按分)）。

### 6.3 リクエストパラメータ定義

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `type` | string | 必須 | `schedule`（固定）。`immediate`（即座指示）と `duration_minutes` は v1.5 で廃止（指定時 400 `invalid_parameter`、物理 EMS API [§9.4](ems-openapi-v2.md#即座指示immediateの廃止) と同じ）|
| `delta_kw` | number | `sku: "fcr"` 以外で必須（compound 含む）、`sku: "fcr"` では指定不可 | VPP 全体への電力変化量（kW）（-999999.9〜999999.9）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。単方向 Δ 電力。需給調整市場の SKU（`s-frr` / `frr` / `rr` / `rr-fit` / `compound`）では、約定量ではなく指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値）で、原則として ΔkW 約定量が上限（物理 EMS API [§10.5](ems-openapi-v2.md#105-二次三次調整力s-frr--frr--rr--rr-fit)）。`sku: "compound"` 時は FCR 以外の商品（`s-frr` / `frr` / `rr`）に対する指令値。二次調整力①（`s-frr`）の扱いは下の注記を参照。0 も指定できる（エラーにしない）。市場応札 SKU（`sku` が `null` 以外）の 0 は応動量 0 の指令（[§6.8](#68-応動量-0-の指令)）、`sku: null` の 0 は待機指令（[§6.5 待機指令の配信](#65-待機指令の配信)）|
| `fcr_response_kw` | number | `sku: "fcr"` で必須 / `sku: "compound"` かつ FCR を含む場合に指定 / それ以外は指定不可 | VPP 全体の FCR 応動可能量（kW）（0 より大きく 999999.9 以下、双方向幅、絶対値。0 以下は 400 `fcr_response_kw_must_be_positive`）。応動レンジ = `[baseline_kw - fcr_response_kw, baseline_kw + fcr_response_kw]`（`compound` で `delta_kw` が 0 以外の間は、指令値の水準を中心に重なる。物理 EMS API §7.4）。compound に含まれる場合も同フィールドで FCR 部分を表現 |
| `compound_breakdown` | object | **任意**（`sku: "compound"` 時のみ、`sku != "compound"` では指定不可。`null` は未指定と同じ扱い）| VPP 全体の複合商品の ΔkW 約定量の内訳。キーは `fcr_response_kw` / `s-frr` / `frr` / `rr` の 2 つ以上の組み合わせ（一次と FCR 以外の 1 商品だけの複合で内訳を渡す場合は、`fcr_response_kw` キーも含める。含めないとキー数が 1 になり、400 `compound_breakdown_invalid_key`）。例: `{ "fcr_response_kw": 5000.0, "s-frr": -8000.0, "frr": -10000.0, "rr": -15000.0 }`。`fcr_response_kw` を含む場合はトップレベル `fcr_response_kw` と一致、`s-frr` / `frr` / `rr` は 0 以外で互いに同符号（`delta_kw` の符号とは独立）。`\|delta_kw\|` との大小は検証しない。出力の目標はトップレベル `delta_kw` / `fcr_response_kw` で決まり、本フィールドは各メンバーへ按分して物理 EMS に渡す（[§6.10.2](#6102-compound_breakdown-の按分)。物理 EMS が維持する容量とクリップの上限の算出に使う。[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `contracted_kw` | number | **任意**（`sku` が `s-frr` / `frr` / `rr` / `rr-fit` の場合のみ。それ以外では指定不可。`null` は未指定と同じ扱い）| VPP 全体の ΔkW 約定量（kW）。0 以外で、符号で約定の方向を示す（`delta_kw` の符号とは独立で、約定の向きと逆向きの指令にも指定できる）。`\|delta_kw\|` との大小は検証しない。各メンバーへ按分して物理 EMS に渡し、物理 EMS はその容量を供出可能状態で維持する（[§6.10.1 `contracted_kw` の按分](#6101-contracted_kw-の按分)。物理 EMS API [§9.4](ems-openapi-v2.md#バリデーション)）。省略した場合、物理 EMS は `\|delta_kw\|` の配分を約定量とみなす（v1.5 までと同じ動作）|
| `start_time` | string | 必須 | 開始時刻（ISO 8601形式）。現在時刻+1分〜+90日、1 分単位（物理 EMS API [§8.2](ems-openapi-v2.md#82-スケジュール登録パラメータ未来時刻) と同じ）|
| `end_time` | string | 必須 | 終了時刻（ISO 8601形式）。`start_time`+1分〜+24時間、1 分単位 |
| `sku` | string\|null | 条件付き必須 | 応札商品SKU。[§6.3.1 の SKU 一覧](#631-市場応札-sku-一覧)参照。`fcr`の場合は必須、それ以外は任意。省略時は `null`（市場応札を伴わない運用指令。`null` は未指定と同じ扱い）|
| `member_baselines` | array | **必須**（待機指令を除く）| **全 `in_service` メンバー分**（`allocation_weight: 0` のメンバーを含む）の baseline_kw を指定（VPP は baseline を保管しない）。`out_of_service` メンバーは省略可だが、実行時刻までに `in_service` へ復帰しうるメンバーを含め**全登録メンバー分の指定を推奨**（実行時に baseline 未指定のまま `in_service` となったメンバーは `skipped_baseline_missing`）。不足時 400 `member_baselines_incomplete`、未登録 ems_id 混入時 400 `member_baselines_unknown_ems`。待機指令では省略・空配列・一部のメンバーのみの指定も可（[§6.5 待機指令の配信](#65-待機指令の配信)）。配列要素は [§6.3.2](#632-member_baselines-配列要素) |

> **`site_kw` は指定できない**: 物理 EMS API の `site_kw`（連系点の絶対値による指令）は、VPP API では受け付けない（指定時は 400 `invalid_parameter`）。VPP 全体の指令は `delta_kw`（ベースラインからの変化量）で指定する。

> **二次調整力①（`s-frr`）の指令値**（`sku: "s-frr"` と、`s-frr` を含む `compound`）:
>
> - **`delta_kw`**: アグリゲーターが本 API で渡す、FCR 以外の商品に対する指令値である
> - **LFC 信号を設備が直接受ける構成**: 二次調整力①の LFC 信号を、設備が専用線で TSO から直接受ける構成では、その分はアグリゲーターの指令値に含まれない（本 API の範囲外）。この場合、`sku: "s-frr"` の指令と、FCR 以外の商品が `s-frr` だけの `compound` の指令では、`delta_kw` は通常 0.0 のままになる（`frr` / `rr` を含む `compound` では、`frr` / `rr` に対する指令値を指定する）
> - **アグリゲーターが二次調整力①の分を含む指令値を渡す場合**: `delta_kw` に含める
> - **どちらになるか**: 属地エリアの一般送配電事業者との協議で決まる指令方法による（取引規程別冊（複合約定）別表３）
> - **約定量**: 約定量（`contracted_kw`、`compound_breakdown` の `s-frr`）には、どの場合も二次調整力①を含める

> **`multi_component` メンバーの扱い**: VPP `/control/active_power` は **メンバー（物理 EMS）単位** で按分・配信する。`resource_type: "multi_component"` のメンバーには、物理 EMS API の**サイトレベル制御**（サイト全体の `delta_kw` / `fcr_response_kw`）として配信し、各 component への配分は物理 EMS が行う（[ems-openapi-v2.md §9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power) 参照）。物理 EMS API の `component_id` 指定の指令は v2.3 で廃止された（物理 EMS API [§9.4](ems-openapi-v2.md#コンポーネント指定の指令component_idの廃止)）ため、component 個別の指令はできない。物理 EMS が 200 で受理した場合、物理 EMS 内の component への配分の結果（`dispatched_components` で全 component が `skipped_incompatible` となる場合や、実行時のクリップを含む）は VPP の `dispatch_status`・`uncovered_kw` に反映しない。実際の応動は `/status/details` の `members[].active_power.dispatched_delta_kw` と `delta_kw` の差で確認する。`allocation_weight` による按分はメンバー（サイト全体）単位で行い、component 単位では行わない。

#### 6.3.1 市場応札 SKU 一覧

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
>
> - **`sku: "fcr"`**: `fcr_response_kw` が必須、`delta_kw` は指定不可
> - **`sku: "compound"` で FCR を含む**: `delta_kw`（FCR 以外の商品に対する指令値）と `fcr_response_kw`（FCR 部分双方向応動幅）の**両方を指定**。複合 ΔkW 約定量は一次を含む全商品の最大値（`compound_breakdown` を省略した場合は `|delta_kw|` と `fcr_response_kw` の大きいほう）で、一次が最大の約定では `fcr_response_kw` が `|delta_kw|` を超える（物理 EMS API [§7.4](ems-openapi-v2.md#74-複合商品-compound)）
> - **`sku: "compound"` で FCR を含まない、または単独 SKU（FCR 以外）**: `delta_kw` が必須、`fcr_response_kw` は指定不可
>
> FCR は VPP 配下の `fcr_capable: true` メンバーへ `fcr_response_kw` を `allocation_weight` に従って按分し、各メンバーに `fcr_response_kw` として配信する。FCR を含む compound では、`delta_kw` も `fcr_capable: true` のメンバーだけに同じ比率で按分する（能力超過のクリップは `delta_kw` と `fcr_response_kw` で別々に行う。`fcr_response_kw` の配分が `|delta_kw|` の配分を超えてもよい）。`fcr_capable: false` のメンバーは `skipped_incompatible`（`delta_kw` / `fcr_response_kw` とも `null`）で、503 も FCR と同じ条件で判定する。FCR を含む `compound` で、上げ指令・下げ指令の向きによるスキップ（[§6.7.2](#672-指令の向き別の扱い)）に当たるメンバーは、`fcr_response_kw` の按分からも外す（`skipped_incompatible`。`delta_kw` / `fcr_response_kw` とも `null`）。

#### 6.3.2 `member_baselines` 配列要素

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `ems_id` | string | 必須 | 対象の物理 EMS ID（VPP 登録済みメンバー。`out_of_service` のメンバーも指定可）|
| `baseline_kw` | number | 必須 | ベースライン電力値（kW）（-999999.9〜999999.9）。`consumer` 単機メンバーは物理 EMS `/baseline` の開始時刻を含む 30 分スロット値（物理 EMS では使われず、各スロットの `/baseline` 登録値が使われる。`multi_component` メンバーへの `negawatt-spot` の指令も同様）、`generator` / `battery` はアグリの運転計画値 |

### 6.4 バリデーション

リクエスト全体の検証（400 / 503。[§6.4.1](#641-バリデーション一覧)）と、メンバー単位の整合性チェック（エラーにせず `skipped_*` で扱う。[§6.4.2](#642-メンバー単位の整合性チェック)）に分かれる。

#### 6.4.1 バリデーション一覧

物理 EMS API [§9.4 バリデーション](ems-openapi-v2.md#バリデーション) と整合する形で、VPP レベルの整合性チェックは以下の通り実施。

**判定の順序**: リクエストの検証（400）を先に行い、その後に `no_dispatchable_members`（503）を判定する。400 に当たるリクエストは、分配可能メンバーが 0 でも 400 を返す。

| 条件 | エラーコード | error_type | 対処 |
|------|:----:|------------|------|
| `sku: "fcr"` で `fcr_response_kw` 未指定 | 400 | `fcr_response_kw_required` | FCR 時は必須 |
| `sku: "fcr"` で `delta_kw` 指定 | 400 | `delta_kw_not_allowed_for_fcr` | FCR では `delta_kw` 指定不可 |
| `sku: "compound"` で `delta_kw` 未指定 | 400 | `delta_kw_required` | 複合商品では `delta_kw`（FCR 以外の商品に対する指令値）が必須 |
| `sku != "fcr"` かつ `sku != "compound"` で `delta_kw` 未指定 | 400 | `delta_kw_required` | 単独 SKU（FCR 以外）では必須 |
| `sku != "fcr"` かつ `sku != "compound"` で `fcr_response_kw` 指定 | 400 | `fcr_response_kw_not_allowed` | スタンドアロン SKU（FCR / compound 以外）では指定不可 |
| `fcr_response_kw ≤ 0` | 400 | `fcr_response_kw_must_be_positive` | 双方向幅は 0 より大きい値（`compound` で指定する場合も同じ）|
| `type` が `schedule` 以外、または `duration_minutes` を指定 | 400 | `invalid_parameter` | v1.5 で廃止。`type: "schedule"` と `start_time` / `end_time` で登録 |
| `site_kw` を指定 | 400 | `invalid_parameter` | VPP API は `site_kw` を受け付けない。`delta_kw` で指定（[§6.3](#63-リクエストパラメータ定義)）|
| `start_time` / `end_time` が範囲外、または秒以下が 0 でない | 400 | `invalid_parameter` | [§10](#10-パラメータ範囲仕様) の範囲内で 1 分単位で指定 |
| `member_baselines` 未指定または空配列（待機指令を除く）| 400 | `member_baselines_required` | 全 `in_service` メンバー分の baseline_kw を必須指定 |
| `member_baselines[]` に `in_service` メンバーの一部が欠落（待機指令を除く）| 400 | `member_baselines_incomplete` | 全 `in_service` メンバー分（`allocation_weight: 0` のメンバーを含む）を漏れなく指定 |
| `member_baselines[].ems_id` がVPPに未登録| 400 | `member_baselines_unknown_ems` | メンバー登録を先に実施 |
| `member_baselines[]` に同一 `ems_id` が重複 | 400 | `member_baselines_duplicate` | 各メンバーは 1 件のみ指定可 |
| 配下 `dispatchable` メンバー = 0（全員 out_of_service / weight=0。待機指令を除く。POST 時点で判定）| 503 | `no_dispatchable_members` | `/status` で稼働状況を確認し、復帰後に再送 |
| FCR・FCR を含む `compound` で、`fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバー = 0 | 503 | `no_dispatchable_members` | FCR応動可能なメンバー登録 |

> `compound_breakdown` のチェック（`compound_breakdown_*`）、`contracted_kw` のチェック（`contracted_kw_*`）と `schedule_split_too_narrow` は、[§9 エラーコード体系](#9-エラーコード体系) を参照。

#### 6.4.2 メンバー単位の整合性チェック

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
| `consumer` 単機メンバーへの `sku` が `jepx-da` / `jepx-ttv` の指令 | `skipped_incompatible` | 逆潮流不可（物理 EMS [§9.4 逆潮流規制](ems-openapi-v2.md#逆潮流規制送電上限) と整合）。consumer 単機メンバーについて、VPP が SKU によって事前にスキップするのはこの 2 つの SKU だけ（`fcr_capable: false` のメンバーの FCR のスキップは別の行）|
| 実行時の再評価で `in_service` となったメンバーに、`member_baselines[]` の該当エントリがない（待機指令を除く）| `skipped_baseline_missing` | 残メンバーで自動再按分（VPP は baseline を保管・補完しない。[§6.12.3](#6123-使う値)）|

> **VPP が事前にスキップしない SKU**: この表にない、SKU とメンバーの組み合わせの適否は、VPP では判定せず、物理 EMS の判定（`site_capability.marketable`）による。POST 時の配信で物理 EMS が拒否したメンバーは `skipped_incompatible` + `skip_reason`（物理 EMS の `error_type`。`sku_not_marketable` など）とし、その配分は再按分せず `uncovered_kw` に積算する（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）。

> **skip 理由の優先順位**: 1 つのメンバーが複数のスキップ理由に該当する場合は、`skipped_out_of_service` > `skipped_weight_zero` > `skipped_incompatible` > `skipped_baseline_missing` の順で 1 つを返す。

> **配下メンバー単位の物理 EMS API バリデーション結果**: 各メンバーへの配信時、物理 EMS API の `/control/active_power` 側のバリデーション（`sku_not_marketable`、`reverse_power_flow_forbidden` 等）に該当した場合、VPP は当該メンバーを `skipped_incompatible` として扱い、`skip_reason` に物理 EMS側の `error_type` を格納した上で `uncovered_kw` に積算する（待機指令を除く。[§6.5 待機指令の配信](#65-待機指令の配信)）。VPP リクエスト全体は 200 OK で受理される（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）。

### 6.5 待機指令の配信

待機指令（`sku` が `null` または省略、かつ `delta_kw` が 0）は、ベースラインを保持して待機させる指令である。

**配信先**:

- `in_service` 状態・`allocation_weight`・メンバー種別にかかわらず**全登録メンバーへ配信**する（`skipped_out_of_service` / `skipped_weight_zero` / `skipped_incompatible` / `skipped_baseline_missing` にしない）
- 停止中のメンバーにも配信することで、復帰後に古い指令が実行されることを防ぐ（物理 EMS は `status: 9` でもスケジュール登録を受理する）
- 停止中のメンバーへの待機指令の `dispatch_status` は、実行時刻に停止中のままでも `dispatched` とする（`skipped_out_of_service` にしない）
- 全メンバーが配信対象外の状態でも 503 にしない

**`member_baselines[]`**:

- 待機指令では `member_baselines[]` を省略・空配列・一部のメンバーのみの指定にでき、含まれないメンバーへは `baseline_kw` なしで配信する（物理 EMS 上では `baseline_kw` 0 として扱われる。consumer 単機メンバーは `/baseline` の登録値。物理 EMS API [§9.5.2](ems-openapi-v2.md#952-スケジュール取得-get-controlactive_powerschedules)）
- 待機中もベースラインを維持するメンバー（generator を含むメンバー、consumer を含む `multi_component` メンバー等）は、`member_baselines[]` に元の指令と同じ値を必ず含める（省略すると 0 kW を基準に運転し、generator では発電停止に相当する）

**物理 EMS 側の扱い**:

- 待機指令は物理 EMS 側でも DR 指示のバリデーションの対象外（物理 EMS API [§9.4](ems-openapi-v2.md#dr-指示の追加バリデーション)）
- 物理 EMS が待機指令を拒否した場合は、当該メンバーを `failed` とし、`skip_reason` に物理 EMS の `error_type` を格納する

**取り消しとの違い**:

- 待機指令は、ベースラインを保持して待機させる指令で、指令をなくして自律運転に戻す場合は DELETE で取り消す（[§7.2](#72-delete-controlactive_powerschedules削除)）
- 実行中の指令を待機に切り替える例は [サンプル集 B.3.1](vpp-api-v1-samples.md#b31-待機指令実行中の指令を待機に切り替える)、上書き後の一覧は [B.4.3](vpp-api-v1-samples.md#b43-待機指令による上書き後の一覧)

### 6.6 物理 EMS への配信

VPP は、POST の時点で、按分した指令を各メンバーの物理 EMS API `/control/active_power` へスケジュールとして登録する。VPP から物理 EMS への配信（指令・取り消し）は、物理 EMS API のクライアント向けレートリミット（[§5.2](ems-openapi-v2.md#52-レートリミット)）に数えない。

#### 6.6.1 物理 EMS の応答と VPP の扱い

| 物理 EMS応答 | VPP側の扱い |
|---|---|
| 400 / 422 系バリデーション（待機指令を除く。`sku_not_marketable` / `dr_cooldown_active` / `baseline_not_configured` / `reverse_power_flow_forbidden` 等）| `dispatch_status: skipped_incompatible` + `skip_reason` に当該 `error_type` を格納、`uncovered_kw` に積算 |
| 通信断・タイムアウト・5xx | 派生 `Idempotency-Key` で最大 3 回再試行 → 失敗確定で `dispatch_status: failed` + `skip_reason` に `delivery_failed` を格納、`uncovered_kw` に積算 |
| 400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）| 通信断と同じ扱い（最大 3 回再試行 → 失敗確定で `dispatch_status: failed` + `skip_reason` に `delivery_failed` を格納、`uncovered_kw` に積算）。例外: メンバーの削除に伴う取り消しの配信で、EMS ID 不存在の 404 が返った場合は、取り消す対象がないものとして削除を完了する（[§4.4](#44-delete-membersems_id削除)）|
| POST 時の配信で、（配信の遅れで）配信時点で `end_time` までの残りが 1 分未満 | 登録せず `dispatch_status: failed` + `skip_reason` に `delivery_failed` を格納、`uncovered_kw` に積算（待機指令以外）。実行時の再評価に伴う配信で残りが 1 分未満の場合は、配信せず、`failed` にもしない（[§6.12.5](#6125-再配信の方法)）|
| 按分・能力によるクリップ・実行時の再評価の結果、`fcr_response_kw` の配分が 0（`sku: "fcr"`。小数第 1 位への丸めで 0 になった場合を含む）| 配信せず `dispatch_status: skipped_incompatible`（`skip_reason` は `null`。[§6.9](#69-配分が-0-のメンバー)）|

- 上の表の 1〜4 行目（物理 EMS の応答と、残り 1 分未満）は、POST 時の配信の扱いである。POST 時の配信を物理 EMS が拒否したメンバーと、POST 時の配信が `failed` のメンバーの配分は、配信後に判明するため再按分しない（[§6.11.4](#6114-uncovered_kw--00-時の処理方針)）。実行時の再評価でも配分先に戻さず、その配分値を固定する（そのメンバーが停止中になった場合を除く。[§6.12.4](#6124-拒否失敗したメンバー) の (a) と「固定したメンバーが停止中になった場合」）
- **POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバーの取り消し**: POST 時の配信が、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）で `failed` になったメンバーは、物理 EMS に登録が残っている可能性があるので、[§6.12.4](#6124-拒否失敗したメンバー) の (c) と同じく、当該スケジュールの時間帯の DELETE（時間帯指定）を配信し、届かなければ 60 秒周期で再試行する（終了条件と確認方法は [§6.14.2](#6142-配信されないメンバーの既存スケジュール) と同じ）。既存スケジュールと重ならない新規 POST の場合も配信する
    - **残り 1 分未満で登録しなかった `failed`**: POST 時の配信で、再試行の遅れにより残りが 1 分未満となって登録しなかった `failed` のメンバー（上の表の 4 行目）には、この DELETE を配信しない（取り消す時間帯が残らないため）。前の試行が物理 EMS に登録されている可能性はあるので、クライアントの DELETE（[§7.2](#72-delete-controlactive_powerschedules削除)）の「配下メンバーへの連動」の対象には入れる（取り消しの時刻が `end_time` より前であれば、時間帯指定の DELETE が届く。対象がなくても 200）
    - **物理 EMS が拒否した場合**: 物理 EMS が拒否した場合（400 / 422。登録されていない。待機指令を物理 EMS が拒否した `failed` を含む）は、今回の指令のための DELETE を配信しない。既存スケジュールと重なる上書きでは、[§6.14.2](#6142-配信されないメンバーの既存スケジュール) のとおり、`skipped_*` / `failed` のメンバーにも、上書きされた時間帯の DELETE を配信する
    - **クライアントの DELETE の連動**: このメンバーは、DELETE を再試行中かどうかにかかわらず、クライアントの DELETE（[§7.2](#72-delete-controlactive_powerschedules削除)）の「配下メンバーへの連動」の対象にも入れる（再評価での最初の配信が、再試行しても配信できない失敗で `failed` になったメンバーも同じ。[§6.12.4](#6124-拒否失敗したメンバー) の (c)）
- 実行時の再評価での最初の配信（物理 EMS にこの VPP スケジュールの指令がないメンバーへの配信）が通らなかった場合、`dispatch_status` / `skip_reason` は上の表と同じとするが、そのメンバーを分配対象から外して按分し直す（配分値をそのまま `uncovered_kw` に積算しない。以後の再評価でも、そのメンバーが停止中になり復帰した場合を除いて、分配対象に戻さない。[§6.12.4](#6124-拒否失敗したメンバー) の (c)）
- 実行時の再評価で、物理 EMS に登録済みの指令を置き換える再配信が通らなかった場合は、`dispatch_status` を変えず、`uncovered_kw` にも積まない（直前の配分のまま実行中として扱い、その配分値を固定する。固定は、そのメンバーが停止中になった場合を除いて変えない。[§6.12.4](#6124-拒否失敗したメンバー) の (b) と「固定したメンバーが停止中になった場合」）。固定していたメンバーが停止して `skipped_out_of_service` になり、復帰後の再配信が通らず再び (b) として固定した場合は、`dispatch_status` を `dispatched` に戻す
- 待機指令を物理 EMS が拒否した場合は `failed`（`skip_reason` は物理 EMS の `error_type`。[§6.5](#65-待機指令の配信)）
- 取り消し（DELETE）の配信で 401 / 403 / 404 / 409 / 429 / 498 が返った場合も、通信断と同じ扱いとする（[§7.2](#72-delete-controlactive_powerschedules削除) の「配下メンバーへの連動」、[§4.2](#42-post-members登録)・[§4.4](#44-delete-membersems_id削除) の取り消し。メンバーの削除に伴う取り消しでの EMS ID 不存在の 404 を除く。[§4.4](#44-delete-membersems_id削除)）
- **派生 `Idempotency-Key`**: VPP が物理 EMS への配信に付ける `Idempotency-Key` は、VPP スケジュール × メンバー × 配信の回（POST 時、各再評価、各取り消し）ごとに一意とし、同じ配信の再試行にだけ同じキーを使う。同じ再評価の中で、[§6.12.4](#6124-拒否失敗したメンバー) の (b)・(c) の確定後に按分し直して、同じメンバーへ内容の違う指令を配信する場合は、別の配信として別のキーを使う。クライアントが `Idempotency-Key` を付けなかった指令でも、VPP が生成する（[§6.15](#615-冪等性idempotency-key)）
- **再試行の間隔**: 上の表の再試行（最大 3 回）の間隔は、仕様では定めない（回数の上限だけを定め、間隔は実装による）

#### 6.6.2 配信時刻

VPP から物理 EMS への配信には、物理 EMS 側の `start_time` の下限（現在時刻+1分）を適用しない。再試行などで配信時点が `start_time` を過ぎた場合は、配信時点を分単位に切り上げた時刻（配信時点が分の境界ちょうどの場合は、その翌分）から `end_time` までを登録する（残りが 1 分未満の場合は登録しない。物理 EMS API [§8.2](ems-openapi-v2.md#82-スケジュール登録パラメータ未来時刻)）。POST 時の配信で登録しなかったメンバーは `failed`（`skip_reason: delivery_failed`）とし、待機指令以外では配分量を再按分せず `uncovered_kw` に積算する。実行時の再評価に伴う配信（再配信と、再評価での最初の配信）は、配信する時点（再評価の計算を終えて配信する時点。再試行で遅れた場合は、その配信の時点）を分単位に切り上げた時刻（配信する時点が分の境界ちょうどの場合は、その翌分）からの登録になる。`start_time` の再評価では、配信は `start_time` を過ぎてからになるので、`start_time` の翌分からの登録になる（[§6.12.2](#6122-開始時刻の評価)・[§6.12.5](#6125-再配信の方法)）。再評価に伴う配信（再評価に伴う DELETE を含む）で残りが 1 分未満になる場合は、そのメンバーへの配信だけを行わず、`failed` にもしない（そのメンバーの分は、[§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `dispatch_status` も更新しない。[§6.12.5](#6125-再配信の方法)）。再評価に伴う配信が通らなかった場合の扱いは [§6.12.4](#6124-拒否失敗したメンバー) による。

### 6.7 按分

#### 6.7.1 按分計算式と丸め

```
// delta_kw: リクエストパラメータ（VPP全体）、delta_kw(i): 各メンバーへの分配値
delta_kw(i)          = delta_kw × (weight_i / Σweight_in_service_weight_gt0)
連系点目標電力(i)    = baseline_kw(i) + delta_kw(i)
```

> **丸め**: 配分値（`delta_kw` / `fcr_response_kw` / `contracted_kw` / `compound_breakdown` の各値）は小数第 1 位に丸める（小数第 2 位を四捨五入する。負値は絶対値を四捨五入して符号を付ける）。丸めの残差（配分値の合計とリクエストの値の差）は、`uncovered_kw` に含めない。`uncovered_kw` は、クリップ・再按分後の最終残余と、物理 EMS が拒否したメンバー・`failed` のメンバーの配分値の合計で、小数第 1 位に丸める。配分値の合計は、丸めのためリクエストの値を上回ることがある。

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

#### 6.7.2 指令の向き別の扱い

指令の向き別の generator・consumer・`multi_component` の扱いは次のとおり（スキップの条件の一覧は [§6.4.2](#642-メンバー単位の整合性チェック)）。

| `delta_kw` の符号 | `generator` / `consumer` への扱い | `multi_component` への扱い | `dispatch_status` |
|------------------|----------------------------------|-------------------|-------------------|
| 負（上げ：放電・発電・削減） | 通常通り分配（変動電源（`pv` / `wind`）・FIT 区分の generator と `dr_capable: false` の consumer はスキップ） | 通常通り分配（サイト合計として処理） | `pending` または `skipped_*` |
| 正（下げ） | generator: 発電抑制として分配（抑制できるのは計画発電量まで。連系点目標 `baseline_kw + delta_kw` が 0 を超える分はクリップし、ほかのメンバーへ再按分（最終残余は `uncovered_kw` に積算）。`baseline_kw` が 0 以上のメンバーと FIT 区分のメンバーは分配スキップ）。consumer: 分配スキップ。スキップ分は残メンバーで再按分 | `site_import_max_kw>0` の場合は受電可として扱う。`site_import_max_kw=0` のサイトは、`baseline_kw` が 0 以上なら分配スキップ。負なら連系点目標 `baseline_kw + delta_kw` が 0 を超える分をクリップし、ほかのメンバーへ再按分。consumer component のみのサイトは分配スキップ | スキップ時は `skipped_incompatible` |

> **`multi_component` の下げ指令対応**: 下げ指令（`delta_kw > 0` = 受電方向へのΔ。generator では発電抑制）の可否は **`site_import_max_kw`** で判定する（`site_export_max_kw` は送電＝逆潮流側の制約であり、下げ指令の可否判定には用いない。物理 EMS API [§3.4](ems-openapi-v2.md#34-逆潮流可否の判定) 参照）。`site_import_max_kw > 0` のサイトには分配する。`site_import_max_kw = 0` のサイトは、`baseline_kw` が負（送電中）なら連系点目標（`baseline_kw + delta_kw`）が 0 になるまで分配し（generator component の発電抑制など。0 を超える分はクリップしてほかのメンバーへ再按分）、`baseline_kw` が 0 以上なら分配をスキップする（`skipped_incompatible`）。consumer component のみで構成されたサイトは下げ指令の分配対象外（`skipped_incompatible`）。詳細は物理 EMS API（[ems-openapi-v2.md §3.1](ems-openapi-v2.md#31-統一リソースモデルcomponents-ベース)）参照。

#### 6.7.3 下げ指令時の再按分

[§6.7.2](#672-指令の向き別の扱い) の表で分配をスキップするメンバー（consumer 単機メンバー、`baseline_kw` が 0 以上の generator メンバー、FIT 区分の generator メンバー、`baseline_kw` が 0 以上の `site_import_max_kw=0` の `multi_component` メンバー、consumer component のみの `multi_component` メンバー）を除いた、`in_service` かつ `weight>0` のメンバーで再按分する。generator メンバーへの配分のうち、計画発電量（`-baseline_kw`）を超える分はクリップし、ほかの能力超過と同じく余裕のあるメンバーへ再按分する（最終残余は `uncovered_kw` に積算。[§6.7.4](#674-応動可能量によるクリップと再按分)）。`site_import_max_kw=0` の `multi_component` メンバーへの配分のうち、連系点目標が 0 を超える分も同様にクリップする。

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

#### 6.7.4 応動可能量によるクリップと再按分

配分値が各メンバーの応動可能量（`baseline_kw` を基準とした Δ の上限）を超える場合は、超過分をクリップし、余裕のあるほかの分配対象メンバーへ `allocation_weight` で再按分する（上限到達まで反復。FCR と同じ）。最終残余は `uncovered_kw` に積算。

- 応動可能量は、下げ指令（正）では `import_power_available − baseline_kw`、上げ指令（負）では `export_power_available + baseline_kw` の大きさとする（[§5](#5-リアルタイム状態取得-status-statusdetails) の値。generator 単機では下げ指令の上限が計画発電量 `−baseline_kw`、consumer 単機では上げ指令の上限が `baseline_kw` になる）。`multi_component` メンバーの `import_power_available` / `export_power_available` は、物理 EMS のサイト全体の値（component の可用電力の合計を、連系点の上限で頭打ちにした値）を使う
- consumer 単機メンバーの削減は `max_dr_reduction_kw` も上限とする
- `multi_component` メンバーへの `negawatt-spot` の指令では、実際の削減の上限は物理 EMS の中で決まり（consumer component の `max_dr_reduction_kw` と battery の負荷補填の範囲）、超える分は VPP の `uncovered_kw` に反映しない（物理 EMS API [§9.4](ems-openapi-v2.md#dr-指示の追加バリデーション)）

#### 6.7.5 FCR 応動量の按分と能力上限

`fcr_response_kw` を `fcr_capable: true` メンバーへ `allocation_weight` で按分する際、各メンバーの能力上限（双方向応動可能幅）を超える場合のクリップ・補完ロジックは以下の通り。

```
按分初期値:
fcr_response_kw(i) = fcr_response_kw × (weight_i / Σweight_fcr_capable_in_service)

メンバーiの能力上限:
fcr_capacity_max(i) = min(
  baseline_kw(i) - max_export_floor(i),    // 送電方向（上げ側）の応動可能幅（送電側上限まで）
  max_import_ceiling(i) - baseline_kw(i)   // 受電方向（下げ側）の応動可能幅（受電側上限まで）
)
  （負になる場合は 0 とする）

max_import_ceiling(i) / max_export_floor(i)（連系点基準。受電 = 正、送電 = 負）:
  ※ battery / multi_component:
      max_import_ceiling = import_power_available（連系点の受電可能電力）
      max_export_floor   = -export_power_available（連系点の送電可能電力）
      （下げ・上げの応動可能量 import_power_available − baseline_kw / export_power_available + baseline_kw と同じ読み方）
  ※ generator 単機（thermal / pumped_storage 等のディスパッチ可能電源）:
      max_import_ceiling = -min_output_kw（最低出力まで。発電抑制の下限）
      max_export_floor   = -export_power_available（送電可能電力。上限は rated_output_kw）
  ※ consumer 単機（高速応答 DR）:
      max_import_ceiling = import_power_available（受電可能電力。上限は contract_kw）
      max_export_floor   = max(0, baseline_kw − max_dr_reduction_kw)（削減は max_dr_reduction_kw まで。受電は 0 を下回らない）

クリップ判定:
if fcr_response_kw(i) > fcr_capacity_max(i):
    overflow(i)        = fcr_response_kw(i) - fcr_capacity_max(i)
    fcr_response_kw(i) = fcr_capacity_max(i)
    残余を他の余裕メンバーで再按分（上限到達まで反復）
    最終残余は uncovered_kw に積算（sku: "fcr" の場合。FCR を含む compound は §6.11.2）
```

> **能力上限の値**: `import_power_available` / `export_power_available` は [§5](#5-リアルタイム状態取得-status-statusdetails) の値、`min_output_kw` / `rated_output_kw` / `contract_kw` / `max_dr_reduction_kw` は物理 EMS API [`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications) の値。[§6.7.4](#674-応動可能量によるクリップと再按分) の応動可能量と同じ読み方で、generator 単機の下げ側だけは、FCR では最低出力（`min_output_kw`）までとする。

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

> **FCR の能力上限と片側だけの応動**: `fcr_capacity_max` は上げ側・下げ側の応動可能幅の小さいほうなので、基準を定格の端に置いて片側だけに応動させる入札（物理 EMS API §10.4 の「定格を超える側の応動レンジ」の例）は、VPP 経由では配分されない（能力上限が 0 になる）。

### 6.8 応動量 0 の指令

市場応札 SKU（`sku` が `null` 以外）の `delta_kw: 0.0` は、その SKU のまま応動量 0 で保持する指令として受け付ける（約定中で指令量が 0 の時間帯の登録などに使う。取り消しではない。取り消しは DELETE、[§7.2](#72-delete-controlactive_powerschedules削除)）。

- **配信先**: 通常の指令と同じ扱いとし（`member_baselines[]` は必須、分配可能メンバーが 0 なら 503）、上げ指令・下げ指令の向きによるスキップ（[§6.7.2](#672-指令の向き別の扱い) の表）は適用せず、分配対象の全メンバーへ `delta_kw: 0.0` を配信する（`uncovered_kw` は 0）
- **各メンバーの運転**: 各メンバーは期間中 `baseline_kw` を目標に運転し（consumer 単機メンバーと、`multi_component` メンバーへの `negawatt-spot` では、物理 EMS は各 component に指令を与えず、`dr_active` は 0。物理 EMS API [§9.4](ems-openapi-v2.md#バリデーション)）、`active_sku` は指令の `sku`、`dispatched_delta_kw` は 0 となる（物理 EMS API [§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)。consumer 単機メンバーと、`multi_component` メンバーへの `negawatt-spot` では DR とみなされない）
- **待機指令との違い**: 待機指令（`sku: null`。[§6.5](#65-待機指令の配信)）とは、停止中・`allocation_weight: 0` のメンバーへ配信しない点と、`member_baselines[]` を省略できない点が異なる
- **向きに関係しないスキップ**: 向きに関係しないスキップ（FIT 区分の generator、`sku` が `jepx-da` / `jepx-ttv` の指令での consumer 単機メンバー、FCR を含む `compound` での `fcr_capable: false` のメンバー。[§6.4.2](#642-メンバー単位の整合性チェック)）は、応動量 0 の指令にも適用する
- **`dr_capable: false` の consumer 単機メンバー**: 物理 EMS が 400 `not_supported` で拒否するため `skipped_incompatible` となる
- **FCR を含む `compound`**: FCR を含む `compound` でも `delta_kw: 0.0` を指定できる（`fcr_response_kw` は通常どおり `fcr_capable: true` のメンバーへ按分する。`compound_breakdown` も指定できる。この場合、`fcr_capable: true` の consumer 単機メンバーでは、物理 EMS は単独の FCR 指令と同じく DR 指示として扱う（`baseline_not_configured`・クールダウン・最小継続時間のチェックを受け、拒否されたメンバーは `skipped_incompatible`。削減量のチェックは適用しない）。物理 EMS API [§9.4](ems-openapi-v2.md#バリデーション)）

### 6.9 配分が 0 のメンバー

按分・能力によるクリップ・実行時の再評価の結果、配分が 0 となったメンバーの扱いは次のとおり。

- **`delta_kw` の配分が 0**: `delta_kw` の配分が 0 となったメンバーには、`delta_kw: 0.0` のまま配信する（スキップしない。小数第 1 位への丸めで 0 になった場合を含む）
- **`sku: "fcr"` で `fcr_response_kw` の配分が 0**: `fcr_response_kw` の配分が 0 となったメンバーには配信しない（物理 EMS API が 0 以下の `fcr_response_kw` を 400 とするため）。当該メンバーは `skipped_incompatible`（`skip_reason` は `null`）とする
    - **POST 時にスキップした場合**: `members[].fcr_response_kw` は `null`
    - **実行時の再評価で 0 になった場合**: [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `members[].fcr_response_kw` は POST 時点の値のまま（`null` にしない）。物理 EMS 上に配信済みの当該スケジュールの残りの時間帯を、配信する時点を分単位に切り上げた時刻（分の境界ちょうどの場合は、その翌分。再配信と同じ基準。[§6.12.5](#6125-再配信の方法)）から物理 EMS API の DELETE（時間帯指定）で取り消す（再評価に伴う処理で、物理 EMS は VPP が指定した時刻から取り消す。この「取り消す時刻」の扱いは [§6.14.2](#6142-配信されないメンバーの既存スケジュール) の「取り消す時刻」を参照）
    - **DELETE が届かない場合**: [§6.12.5](#6125-再配信の方法) のとおり、最大 3 回まで再試行し、それでも届かなければ、再配信が通らなかったメンバー（[§6.12.4](#6124-拒否失敗したメンバー) の (b)）と同じ扱いとする
- **FCR を含む `compound` で `fcr_response_kw` の配分だけが 0**: `fcr_response_kw` の配分だけが 0 となったメンバーには、`fcr_response_kw` を省いて `delta_kw` だけを配信する（当該メンバーの `members[].fcr_response_kw` は `null`。`compound_breakdown` は `fcr_response_kw` キーを除いて配信する。[§6.10.2](#6102-compound_breakdown-の按分)）

### 6.10 約定量の按分

`contracted_kw`（単独の SKU）と `compound_breakdown`（複合商品）は、VPP 全体の ΔkW 約定量を各メンバーへ按分して物理 EMS に渡す。上書きのときの扱い（[§6.10.3](#6103-上書きと約定量)）と、渡らない約定量（[§6.10.4](#6104-能力の不足と渡らない約定量)）は両方に共通する。

#### 6.10.1 `contracted_kw` の按分

`contracted_kw` を指定した場合、各メンバーへ按分し、`contracted_kw` として配信する。

- **基本**: `delta_kw` の分配対象のメンバーへ `allocation_weight` に従って按分し、小数第 1 位に丸める（[§6.7.1](#671-按分計算式と丸め) の「丸め」。丸めのため、`members[].contracted_kw` の合計はリクエストの `contracted_kw` と一致しないことがある。メンバーの `delta_kw` の配分との大小は調整しない）。結果が 0 のメンバーには `contracted_kw` を付けずに配信する
- **`delta_kw: 0.0` の指令と逆符号の指令**: `delta_kw: 0.0` の指令と、`delta_kw` が `contracted_kw` と逆符号の指令（約定の向きと逆向きの指令）では、`contracted_kw` の符号を約定の向きとみなす。`delta_kw` の分配対象のメンバーのうち、約定の向きでも上げ指令・下げ指令の向きによるスキップ（[§6.7.2](#672-指令の向き別の扱い) の表）に当たらないメンバーだけに、その `allocation_weight` の合計を分母として按分する。約定の向きに応動できないメンバーへは、`contracted_kw` を付けずに指令を配信する
- **`members[].contracted_kw`**: VPP が POST 時点の判定でスキップしたメンバーと、`contracted_kw` を付けずに配信したメンバーは `null`。物理 EMS が拒否したメンバーと `failed` のメンバーは按分値
- **実行時の再按分**: 実行時の再評価（[§6.12](#612-実行時の再評価)）で `delta_kw` を再按分する場合は、`contracted_kw` も、リクエストの値から固定したメンバーの按分値（[§6.12.4](#6124-拒否失敗したメンバー) の (a) では POST 時点の按分値、(b) では物理 EMS に残っている直近の配信値）を引いた残りを、その時点の分配対象のメンバーで同じルールで求め直し、再配信する指令に付ける（残りがリクエストの値と逆符号になる場合は、`delta_kw` と同じく 0 とし、0 のメンバーには `contracted_kw` を付けずに配信する。`delta_kw: 0.0` の指令でも、分配対象のメンバーが変わった場合は求め直す。[§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `members[].contracted_kw` は、`members[].delta_kw` と同じく POST 時点の値のまま）
- **上書き・渡らない約定量**: [§6.10.3](#6103-上書きと約定量)・[§6.10.4](#6104-能力の不足と渡らない約定量)
- **例**（メンバー A・B・C、`allocation_weight` は 50 / 49 / 1、能力によるクリップなし。`sku: "rr"`、`delta_kw: -60.0`、`contracted_kw: -100.0`）: `delta_kw` の配分は −30.0 / −29.4 / −0.6、`contracted_kw` の配分は −50.0 / −49.0 / −1.0

#### 6.10.2 `compound_breakdown` の按分

`compound_breakdown` を指定した場合、メンバーへ渡す内訳を次の (1)〜(4) の順で求める。

- **(1) 按分と丸め**: `s-frr` / `frr` / `rr` の各値を、`contracted_kw` と同じ対象のメンバーへ `allocation_weight` に従って按分し、小数第 1 位に丸める（`delta_kw: 0.0` の指令と、`delta_kw` が内訳と逆符号の指令では、内訳の符号を約定の向きとみなす。約定の向きに応動できないメンバーには `compound_breakdown` を付けない）
- **(2) 0 のキー**: どのメンバーでも、値が 0 の `s-frr` / `frr` / `rr` のキーは除く
- **(3) `fcr_response_kw` キー**: リクエストの `compound_breakdown` に `fcr_response_kw` キーがある場合、このキーは按分せず、そのメンバーの `fcr_response_kw` の配分値（クリップ・再按分後）と同じ値とする（物理 EMS の「トップレベルと一致」の検証に合わせる）。`fcr_response_kw` の配分が 0 のメンバーでは、このキーを除く。リクエストにこのキーがない場合は、メンバーへ渡す内訳にも付けない
- **(4) キーが 2 つ未満**: 残ったキーが 2 つ未満のメンバーには `compound_breakdown` を付けずに配信し、`members[].compound_breakdown` は `null` とする（このメンバーには約定量が渡らず、物理 EMS は `|delta_kw|` と `fcr_response_kw` の大きいほうを複合 ΔkW 約定量とみなす）
- 丸めのため、`members[].compound_breakdown` の値の合計はリクエストの値と一致しないことがある。約定量に対する能力の不足は判定しない（[§6.10.4](#6104-能力の不足と渡らない約定量)）。実行時の再評価（[§6.12](#612-実行時の再評価)）で再按分する場合も、`s-frr` / `frr` / `rr` の各値から固定したメンバーの按分値（[§6.12.4](#6124-拒否失敗したメンバー) の (a) では POST 時点の按分値、(b) では物理 EMS に残っている直近の配信値）を引いた残りを、同じ順で求め直す（残りがリクエストの値と逆符号になる場合は、`delta_kw` と同じく 0 とする。0 になった値の扱いは、上の (2)・(4) による）
- **例**（メンバー A・B・C、`allocation_weight` は 50 / 49 / 1、全員 `fcr_capable: true`、能力によるクリップなし。`sku: "compound"`、`delta_kw: -60.0`、`fcr_response_kw: 20.0`、`compound_breakdown: { "fcr_response_kw": 20.0, "s-frr": -4.0, "rr": -100.0 }`）
    - A: `delta_kw: -30.0`、`fcr_response_kw: 10.0`、内訳は `{ "fcr_response_kw": 10.0, "s-frr": -2.0, "rr": -50.0 }`
    - B: `delta_kw: -29.4`、`fcr_response_kw: 9.8`、内訳は `{ "fcr_response_kw": 9.8, "s-frr": -2.0, "rr": -49.0 }`（`s-frr` は −1.96 を丸めて −2.0）
    - C: `delta_kw: -0.6`、`fcr_response_kw: 0.2`、内訳は `{ "fcr_response_kw": 0.2, "rr": -1.0 }`（`s-frr` は −0.04 を丸めて 0 になるので除く。残りが 2 キーなので内訳を付ける）
    - リクエストの内訳に `fcr_response_kw` キーがない場合、C に残るのは `rr` の 1 キーだけなので、C には内訳を付けない

#### 6.10.3 上書きと約定量

上書きの POST（[§6.14](#614-上書き後勝ちルール)）は、上書きされるスケジュールの `contracted_kw` / `compound_breakdown` を引き継がない。約定量を維持する場合は、上書きのたびに指定する（分割で残った部分は元の値のまま）。

#### 6.10.4 能力の不足と、渡らない約定量

約定量に対する能力の不足は判定しない（`uncovered_kw` は `delta_kw` の不足量）。次の分は、どの物理 EMS にも約定量として渡らないが、`uncovered_kw` には反映しない。

- 物理 EMS が拒否したメンバーと `failed` のメンバーの按分値
- 丸めで 0 になった分
- `contracted_kw` / `compound_breakdown` を付けずに配信したメンバーの分

渡った約定量は、`dispatch_status` が `skipped_*` / `failed` 以外のメンバーの `members[].contracted_kw` / `members[].compound_breakdown` の合計で確認する。

### 6.11 `uncovered_kw`

#### 6.11.1 値と符号

未補完の電力はレスポンスの`uncovered_kw`に返す（0.0の場合は完全補完。単位は kW）。`uncovered_kw`は`delta_kw`と同じ符号（上げ指令なら負値）で返す。

- `uncovered_kw` は、クリップ・再按分後の最終残余と、物理 EMS が拒否したメンバー・`failed` のメンバーの配分値の合計で、小数第 1 位に丸める（丸めの残差は含めない。[§6.7.1](#671-按分計算式と丸め)）
- POST のレスポンスの値は POST 時点の試算で、実行時の値は [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧で確認する（[§6.12](#612-実行時の再評価)）
- 実行時の値は、`start_time` の時点と、実行中にメンバーの `status` の変化または削除があって計算し直した時点で更新する。応動可能量（SOC など）の変化だけでは更新しない（物理 EMS が実行時にクリップした分は反映しない）。実行時の再評価で再配信が通らなかったメンバーの配分は、直前の配分のまま実行中として扱い、`uncovered_kw` に積まない（[§6.12.4](#6124-拒否失敗したメンバー)）
- 実行時の値は、リクエストの値から、実行中として扱う配分の合計（再配信が通らなかったメンバーの固定した配分と、分配対象のメンバーへの配分の合計）を引いた値で、リクエストの値と逆符号になる場合は 0 とする（[§6.12.3](#6123-使う値) の手順 3）。固定した配分がない場合と、残りが逆符号にならない場合は、上の「最終残余と、物理 EMS が拒否したメンバー・`failed` のメンバーの配分値の合計」と同じ値になる（実行時の再評価での最初の配信が通らなかったメンバーは、分配対象から外して按分し直すので、その配分値は合計に含めない。[§6.12.4](#6124-拒否失敗したメンバー) の (c)）
- 約定量（`contracted_kw` / `compound_breakdown`）の不足は反映しない（[§6.10.4](#6104-能力の不足と渡らない約定量)）

#### 6.11.2 FCR の場合

- **`sku: "fcr"`**: FCR は双方向幅（絶対値）のため、`uncovered_kw` も 0 以上で返す（不足量の絶対値）
- **FCR を含む `compound`**: `uncovered_kw` は ΔkW 部分（`delta_kw` = FCR 以外の商品に対する指令値）の不足量（`delta_kw` と同じ符号。複合 ΔkW 約定量の不足量ではない）とし、FCR 部分の不足は、`dispatch_status` が `skipped_*` / `failed` 以外のメンバーの `members[].fcr_response_kw` の合計とリクエストの `fcr_response_kw` の差で確認する（差には丸めの残差を含む。物理 EMS が拒否したメンバーと `failed` のメンバーも配分値を返すため、合計から除く）
- **FCR 部分の確認の範囲**: この確認は POST 時点の配分に対するもので、[§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `fcr_response_kw` は実行時の再按分を反映しない。実行中の配分は `/status/details` の `members[].fcr_response_kw` で確認する
- **定格を超える側の応動レンジ**: `delta_kw` と `fcr_response_kw` は別々にクリップするので、両方を合わせた応動レンジがメンバーの定格を超える側は物理 EMS がクリップし（物理 EMS API §7.4・§10.4）、その分は VPP の `uncovered_kw` に反映しない

#### 6.11.3 分配可能メンバーがない場合

- **503 となる場合**: **分配可能メンバーが存在しない場合（全員`out_of_service`または`allocation_weight=0`、FCR・FCR を含む compound の時は `fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが0台）は503エラー**（待機指令を除く）。リクエストの検証（400）の後に判定する（[§6.4.1](#641-バリデーション一覧)）。判定は POST 時点のメンバーの状態で行う（全員が一時的に停止中の場合は、復帰後に再送する）
- **実行時に全メンバーがスキップとなった場合**: POST 後、実行時の再評価（[§6.12](#612-実行時の再評価)）で全メンバーがスキップとなった場合は、エラーにせず、指令値の全量を `uncovered_kw`（[§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧）に積算する
- **POST 時点で全員が `skipped_incompatible` となる場合**: POST 時点で、分配対象（`in_service` かつ `allocation_weight>0`）のメンバーが VPP の判定により全員 `skipped_incompatible` となる場合（下げ指令で分配できるメンバーがない等。`fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが 0 で 503 となる FCR・FCR を含む `compound` を除く）も、503 にせず全量を `uncovered_kw` に積算する

#### 6.11.4 `uncovered_kw != 0.0` 時の処理方針

`uncovered_kw != 0.0` の場合、VPP APIは部分補完を受理した上で200 OKを返す。残余分の処理はアグリゲーター側の責務とする。

| 発生原因 | 説明 |
|---------|------|
| 残メンバーの能力上限到達 | 再按分後の指令値が各メンバーの応動可能量（[§6.7.4](#674-応動可能量によるクリップと再按分)・[§6.7.5](#675-fcr-応動量の按分と能力上限)）を超え、クリップされた |
| 再按分先の不足 | VPP が事前に判定してスキップしたメンバー（`skipped_out_of_service` / `skipped_weight_zero` / VPP の種別判定による `skipped_incompatible` / `skipped_baseline_missing`）を除いて再按分した結果、残メンバー全員が能力上限に到達した |
| 物理 EMS の拒否・配信失敗 | POST 時の配信で、物理 EMS のバリデーションで拒否されたメンバー（`skipped_incompatible`、`skip_reason` に物理 EMS の `error_type`）と `failed` のメンバーへの配分量。配信後に判明するため再按分しない（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）|

> VPP が事前に判定してスキップしたメンバーは自動再按分するため、スキップ**そのもの**では未補完は発生しない（残メンバーに十分な能力がある限り `uncovered_kw = 0.0`）。POST 時の配信での物理 EMS の拒否・配信失敗の分は再按分せず、そのまま `uncovered_kw` に積算する。実行時の再評価での最初の配信が通らなかったメンバーは、分配対象から外して按分し直す（[§6.12.4](#6124-拒否失敗したメンバー) の (c)）。

アグリゲーター側の対応例（VPP APIは関与しない）:

- `uncovered_kw` を計量・精算システムへ記録
- 別途VPP外リソース（他アグリゲーター等）で補完
- 上位システムへ補完不足をアラート通知

### 6.12 実行時の再評価

POST のレスポンスの配分（`members[]` の `delta_kw` / `fcr_response_kw` と `uncovered_kw`）は、POST 時点のメンバーの状態で試算した予定値である。VPP は、次のとおり配分を計算し直す（再評価）。

- **計算し直す時点**: `start_time` の時点（必ず）と、実行中にきっかけ（メンバーの `status` の変化、メンバーの削除）があった時点（[§6.12.1](#6121-周期ときっかけ)・[§6.12.2](#6122-開始時刻の評価)）
- **計算の手順**: 固定する配分（[§6.12.4](#6124-拒否失敗したメンバー)）を除いた残りを、その時点の分配対象のメンバーへ、POST 時と同じ手順で配分する（残りがリクエストの値と逆符号になる場合は 0 とする。[§6.12.3](#6123-使う値)）
- **再配信**: 配分が変わるメンバーへ、物理 EMS API の上書き POST で配信する（[§6.12.5](#6125-再配信の方法)）
- **結果の確認**: [§6.12.6](#6126-結果の確認)

#### 6.12.1 周期ときっかけ

- **`start_time` の時点**: きっかけの有無にかかわらず、その時点のメンバーの状態と応動可能量で、按分・クリップを必ず計算し直す（[§6.12.2](#6122-開始時刻の評価)）
- **実行中（`start_time` の後、`end_time` まで）**: 60 秒周期でメンバーの `status`（物理 EMS API の `/status` の値）を確認し、次のきっかけがあったときだけ計算し直す（きっかけがなければ、計算も再配信もしない）
    - メンバーの `status` の変化（`in_service` ⇄ `out_of_service`）。変化は、そのメンバーについて直前の再評価で使った状態と比べて判定する
    - メンバーの削除（[§4.4](#44-delete-membersems_id削除)）
- **`/status` を取得できないメンバー**: 60 秒周期の確認で物理 EMS の `/status` を取得できなかったメンバーは、直前の確認の状態のまま扱う（取得できなかったことは、きっかけにしない）。`start_time` の再評価で取得できなかった場合は [§6.12.2](#6122-開始時刻の評価)
- **計算し直さないもの**:
    - 応動可能量（SOC など）の変化だけの場合。計算し直さず、再配信もしない。配分が応動可能量を超えた分は物理 EMS が実行時にクリップし、`uncovered_kw` には反映しない（実績は `/status/details`・`/measurements` で確認する）。きっかけがあって計算し直すときは、その時点の応動可能量を使う（[§6.12.3](#6123-使う値)）
    - `allocation_weight`・`label` の変更。スケジュール実行中に`/members/{ems_id}`でパラメータ変更を行っても、**実行中スケジュールへの影響はない**（次回指令から反映）。再評価の按分には、POST 時点の `allocation_weight`（`members[].allocation_weight`）を使う
    - POST の後に登録したメンバー。登録済みのスケジュールの配分と `members[]` に含めない（次の指令から分配対象）
- **メンバーの削除**: メンバーを削除した場合は、当該メンバーに配信済みのスケジュールを物理 EMS 上から取り消し（未実行は削除、実行中は打ち切り）、当該メンバーへの配分は実行時に残りのメンバーへ再按分する（[§4.4](#44-delete-membersems_id削除)）
- **待機指令**: 按分しないので、再評価による再配信はない（全登録メンバーへ配信済み。[§6.5](#65-待機指令の配信)）

#### 6.12.2 開始時刻の評価

`start_time` の時点では、きっかけの有無にかかわらず、[§6.12.3](#6123-使う値) の手順で必ず計算し直す。POST から `start_time` までの変化（`status` の変化、メンバーの削除、応動可能量の変化）は、この最初の再評価で反映する。

- POST 時に `skipped_out_of_service` だったメンバーが `start_time` の時点で `in_service` に復帰していれば、その時点から配分する（当該メンバーの `member_baselines[]` がない場合は `skipped_baseline_missing`。[§6.12.3](#6123-使う値)）
- POST 時に配分したメンバーが `start_time` の時点で `out_of_service` であれば、当該メンバーへの配分を残りのメンバーへ再按分する
- **応動可能量の変化**: POST の後に応動可能量が変わっていれば、`start_time` の時点の値でクリップし直す（`status` の変化がなくても、配分と `uncovered_kw` が POST 時点の試算から変わることがある）
- **`/status` を取得できないメンバー**: `start_time` の再評価で物理 EMS の `/status` を取得できなかったメンバーは、POST 時点の状態（POST 時に判定した `in_service` / `out_of_service`）と POST 時点の応動可能量のまま扱う
- **再配信が届く時刻**: 再評価に伴う配信の開始時刻は、配信する時点（再評価の計算を終えて配信する時点。再試行で遅れた場合は、その配信の時点）を分単位に切り上げた時刻（配信する時点が分の境界ちょうどの場合は、その翌分）とする（[§6.12.5](#6125-再配信の方法)・[§6.6.2](#662-配信時刻)）。`start_time` の再評価では、配信は `start_time` を過ぎてからになるので、`start_time` の翌分から `end_time` までの指令として配信することになる（再試行で遅れた場合は、その配信の時点を分単位に切り上げた時刻から）。それまで（通常は最初の 1 分）は、POST 時点の配分のまま実行される（POST 時にスキップしたメンバーは、再配信が届くまで指令のない状態）。これは許容する
- **1 分間のスケジュール**: 1 分間のスケジュール（`end_time` = `start_time` + 1 分）では、`start_time` の再評価による配信は常に残り 1 分未満になり、行われない（POST 時点の配分のまま。[§6.12.5](#6125-再配信の方法) の「残りが 1 分未満の場合」）
- **実行中の変化**: 実行中の `status` の変化とメンバーの削除は、変化の後の最初の確認（60 秒周期）で、同じ手順で計算し直して反映する（[§6.12.1](#6121-周期ときっかけ)）

#### 6.12.3 使う値

| 項目 | 再評価で使う値 |
|---|---|
| 按分する量 | リクエストの `delta_kw`（FCR は `fcr_response_kw`）から、固定した配分（[§6.12.4](#6124-拒否失敗したメンバー) の (a)・(b)）の合計を引いた残り。残りがリクエストの値と逆符号になる場合（FCR は 0 未満になる場合）は 0 とする |
| 按分の比率 | POST 時点の `allocation_weight`。分母は、再評価の時点の分配対象のメンバー（`in_service` かつ `allocation_weight>0` で、VPP の事前判定のスキップに当たらず、固定の対象（[§6.12.4](#6124-拒否失敗したメンバー) の (a)・(b)）でも、分配対象から外したメンバー（同 (c)）でもないメンバー）の合計 |
| スキップの判定 | POST 時と同じルール（[§6.4.2](#642-メンバー単位の整合性チェック)）を、再評価の時点の状態に適用する |
| `baseline_kw` | リクエストの `member_baselines[]` の値（VPP は baseline を保管・補完しない）|
| クリップに使う応動可能量 | 再評価の時点の値（[§5](#5-リアルタイム状態取得-status-statusdetails) の `import_power_available` / `export_power_available`。[§6.7.4](#674-応動可能量によるクリップと再按分)・[§6.7.5](#675-fcr-応動量の按分と能力上限)）。`start_time` の再評価で `/status` を取得できなかったメンバーは、POST 時点の値（[§6.12.2](#6122-開始時刻の評価)）|

**計算の手順**（`start_time` の時点と、実行中にきっかけがあったとき）:

1. **固定する配分を決める**: [§6.12.4](#6124-拒否失敗したメンバー) の (a)（POST 時の配信を物理 EMS が拒否したメンバーと、POST 時の配信が `failed` のメンバー）と (b)（再配信が通らなかったメンバー）の配分は、確定した時点の値で固定する。同 (c)（再評価での最初の配信が通らなかったメンバー）は、分配対象から外し、配分値を 0 として扱う。固定したメンバーが停止中（`out_of_service`）の間は、固定を外して通常の停止メンバーと同じ扱いにする。(c) のメンバーも、停止中になり復帰した場合は、通常の復帰メンバーとして分配対象に戻す（[§6.12.4](#6124-拒否失敗したメンバー) の「固定したメンバーが停止中になった場合」）
2. **残りを配分する**: リクエストの `delta_kw`（FCR は `fcr_response_kw`。FCR を含む `compound` は両方を別々に）から、固定した配分の合計を引いた残りを、その時点の分配対象のメンバー（`in_service` かつ `allocation_weight>0` で、VPP の事前判定のスキップに当たらず、固定の対象でも、分配対象から外したメンバーでもないメンバー）へ、POST 時と同じ手順で配分する（`allocation_weight` で按分 → その時点の応動可能量でクリップ → 余裕のあるメンバーへ再按分 → 丸め。[§6.7](#67-按分)）。按分には POST 時点の `allocation_weight` を使う
    - **残りが逆符号になる場合**: 残りがリクエストの値と逆符号になる場合（`fcr_response_kw` は 0 未満になる場合）は、残りを 0 とする。分配対象のメンバーには `delta_kw: 0.0` を配信する（`fcr_response_kw` の配分が 0 のメンバーには FCR を配信しない。[§6.9](#69-配分が-0-のメンバー)）
3. **復帰・停止を反映する**: 復帰したメンバーへ配分する分、ほかのメンバーの配分は減る。停止したメンバー・削除したメンバーの分は、ほかのメンバーへ再按分する。配分しきれない分（クリップ・再按分後の最終残余）は `uncovered_kw` に積む
    - **実行時の `uncovered_kw`**: リクエストの値（`delta_kw`。`sku: "fcr"` では `fcr_response_kw`）から、実行中として扱う配分の合計（(b) で固定した配分と、分配対象のメンバーへの配分の合計）を引いた値とする。この値がリクエストの値と逆符号になる場合（`sku: "fcr"` では 0 未満になる場合）は 0 とする
    - **丸め**: 分配対象のメンバーへの配分は、丸める前の値で計算する（丸めの残差は含めない。[§6.7.1](#671-按分計算式と丸め)）。結果は小数第 1 位に丸める
    - **POST 時の値との関係**: (a) で固定した配分と、(c) のメンバーの分は、実行中として扱う配分に含めない。残りが逆符号にならない場合、この値は「クリップ・再按分後の最終残余 + (a) で固定した配分値の合計」になり、POST 時の `uncovered_kw`（[§6.11.1](#6111-値と符号)）と同じ定義になる。残りが逆符号になる場合は、(a) の配分値をそのまま足した値にはならない
4. **約定量を求め直す**: `contracted_kw` / `compound_breakdown` も、リクエストの値から固定したメンバーの按分値を引いた残りを、同じ分配対象のメンバーへ [§6.10](#610-約定量の按分) のルールで求め直す。残りがリクエストの値と逆符号になる場合は、`delta_kw` と同じく 0 とする（0 のメンバーには付けずに配信する。[§6.10.1](#6101-contracted_kw-の按分)・[§6.10.2](#6102-compound_breakdown-の按分)）。固定したメンバーの按分値は、(a) では POST 時点の按分値、(b) では物理 EMS に残っている直近の配信値（そのメンバーへ最後に配信して成功した指令の `contracted_kw` / `compound_breakdown`）とする

- POST のレスポンスの値は、POST 時点の試算のまま変わらない（POST 時点の応動可能量で試算した値）
- **実行時の baseline 欠落**: 実行時再評価で `in_service` となったメンバーに `member_baselines[]` の該当エントリが無い場合、当該メンバーは **`skipped_baseline_missing`** としてスキップし、残メンバーで自動再按分する（VPP は baseline を保管・補完しない）。待機指令は対象外で、`member_baselines[]` に含まれないメンバーへも `baseline_kw` なしで配信する（[§6.5 待機指令の配信](#65-待機指令の配信)）

**計算の例**（蓄電所 A・B・C、`allocation_weight` は 100 / 100 / 100、いずれも応動可能量に余裕がある。`sku: null`、`delta_kw: -49.0`。POST 時は B が停止中）:

| 時点 | A の配分 | B の配分 | C の配分 | `uncovered_kw` | 再配信 |
|---|---|---|---|---|---|
| POST 時（B は停止中）| −24.5 | 指令なし（`skipped_out_of_service`）| −24.5 | 0.0 | -（A・C へ POST 時に配信）|
| `start_time`（B は停止中のまま）| −24.5 | 指令なし | −24.5 | 0.0 | なし（計算し直すが、配分は変わらない）|
| 実行中に B が復帰 | −16.3 | −16.3 | −16.3 | 0.0 | A・B・C へ配信 |

- POST 時と `start_time`: −49.0 × 100/200 = −24.5
- B の復帰後: −49.0 × 100/300 = −16.33… を丸めて −16.3。配分の合計は −48.9 で、丸めの残差 −0.1 は `uncovered_kw` に含めない（[§6.7.1](#671-按分計算式と丸め)）
- **C への再配信が通らなかった場合**: C の物理 EMS には −24.5 の指令が残るので、C の配分を −24.5 で固定する（[§6.12.4](#6124-拒否失敗したメンバー) の (b)。`uncovered_kw` には積まない）。残りの −49.0 − (−24.5) = −24.5 を A・B へ按分し直し、−24.5 × 100/200 = −12.25 を丸めて各 −12.3 を A・B へ再配信する（配分の合計は −49.1 で、丸めのため指令値を 0.1 上回る）。`uncovered_kw` は 0.0 のまま
- **変形 1: 固定したメンバーが停止中になった場合**（上の「C への再配信が通らなかった場合」の続き。C は −24.5 で固定、A・B は各 −12.3）
    - C が停止中になると、C の固定を外し、通常の停止メンバーと同じ扱いにする（`skipped_out_of_service`）。−49.0 を A・B へ按分し直し、−49.0 × 100/200 = −24.5 を A・B へ再配信する。C には再配信しない（C の物理 EMS には −24.5 の指令が残るが、停止中は実行されない）。`uncovered_kw` は −49.0 − (−24.5 − 24.5) = 0.0
    - C が復帰すると、C を分配対象に戻して計算し直す。−49.0 × 100/300 = −16.33… を丸めて、各 −16.3 を A・B・C へ再配信する（C は −24.5 から −16.3 へ。`uncovered_kw` は 0.0）
    - C への再配信がまた通らなかった場合は、C をあらためて −24.5（C の物理 EMS に残っている配分）で固定し、残りの −24.5 を A・B へ按分し直して、各 −12.3 を再配信する
- **変形 2: 残りが逆符号になる場合**（POST 時に A・B が停止中で、C が全量の −49.0 を持つ。実行中に A・B が復帰）
    - 計算し直した配分は各 −16.3。新しく配信する A・B への配信（各 −16.3）の結果を確認してから、C の減額（−49.0 から −16.3 へ）を再配信する
    - C への再配信が通らなかった場合は、C を −49.0 で固定する。残りは −49.0 − (−49.0) = 0.0 なので、A・B へ `delta_kw: 0.0` を再配信する
    - さらに A への再配信（−16.3 から 0.0 へ）も通らなかった場合は、A を −16.3 で固定する。残りは −49.0 − (−49.0 − 16.3) = +16.3 で、リクエストの値と逆符号なので 0 とする。B の配分は 0.0（配信済みの値と同じなので、再配信はない）
    - `uncovered_kw` は −49.0 − (−49.0 − 16.3 + 0.0) = +16.3 で、リクエストの値と逆符号なので 0.0 とする。実行中の配分の合計は −65.3 で、指令値を 16.3 上回る（実際の配分は `/status/details` で確認する。[§6.12.6](#6126-結果の確認)）

#### 6.12.4 拒否・失敗したメンバー

次のメンバーは、再評価で次のとおり扱う。(a)・(b) のメンバーは、配分を確定した時点の値で固定する（分配対象に戻さない）。(c) のメンバーは、分配対象から外す。(a)・(b) はそのメンバーが停止中になった場合を、(c) はそのメンバーが停止中になり復帰した場合を除く（下の「固定したメンバーが停止中になった場合」）。

| メンバー | 再評価での扱い | `uncovered_kw` | `dispatch_status` |
|---|---|---|---|
| (a) POST 時の配信を物理 EMS が拒否したメンバーと、POST 時の配信が `failed` のメンバー | POST 時の配分値で固定する | その配分値の分が残る（[§6.12.3](#6123-使う値) の手順 3 の式による）| `skipped_incompatible` + `skip_reason`、または `failed`（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）|
| (b) 再配信が通らなかったメンバー（物理 EMS に登録済みの指令を置き換える再配信を、物理 EMS が拒否した、または再試行のうえ配信に失敗した）| 直前の配分（物理 EMS に残っている指令の値）で固定する | 積まない（実行中として扱う）| 変えない（停止を挟んで再び固定した場合は、実行中の値に戻す。下の「固定したメンバーが停止中になった場合」）|
| (c) 再評価での最初の配信が通らなかったメンバー（物理 EMS にこの VPP スケジュールの指令がないメンバーへの配信。POST 時に `skipped_out_of_service` で、復帰したメンバーへの配信など）| 分配対象から外し、配分値を 0 として扱う | そのメンバーの分は積まない（外して按分し直した結果による）| 物理 EMS が拒否した場合は `skipped_incompatible` + `skip_reason`、配信に失敗した場合は `failed`（`skip_reason: delivery_failed`）|

- **(a) POST 時の配信の拒否・`failed`**: 再評価でも配分先に戻さない（停止・復帰がない限り再配信しない。下の「固定したメンバーが停止中になった場合」）。POST 時は、拒否・失敗が配信後に判明するため、その配分をほかのメンバーへ再按分しない（[§6.11.4](#6114-uncovered_kw--00-時の処理方針)）。`start_time` 以後の再評価では、その配分値を固定し、残りを分配対象のメンバーへ配分する（[§6.12.3](#6123-使う値)）
    - **POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバー**: POST 時の配信が、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）で `failed` になったメンバーは、物理 EMS に登録が残っている可能性があるので、(c) と同じく、当該スケジュールの時間帯の DELETE（時間帯指定）を配信し、届かなければ 60 秒周期で再試行する（終了条件と確認方法は [§6.14.2](#6142-配信されないメンバーの既存スケジュール) と同じ。当該メンバーへ、この VPP スケジュールの配信（再評価による再配信）が成功した時点でも再試行を終える）。既存スケジュールと重ならない新規 POST の場合も配信する。POST 時の配信で、再試行の遅れにより残りが 1 分未満となって登録しなかった `failed` のメンバーには、この DELETE を配信しない（取り消す時間帯が残らないため）。前の試行が物理 EMS に登録されている可能性はあるので、クライアントの DELETE（[§7.2](#72-delete-controlactive_powerschedules削除)）の「配下メンバーへの連動」の対象には入れる（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）。物理 EMS が拒否した場合（400 / 422。登録されていない。待機指令を物理 EMS が拒否した `failed` を含む）は、今回の指令のための DELETE を配信しない（既存スケジュールと重なる上書きでは、[§6.14.2](#6142-配信されないメンバーの既存スケジュール) のとおり、`skipped_*` / `failed` のメンバーにも、上書きされた時間帯の DELETE を配信する）。このメンバーは、DELETE を再試行中かどうかにかかわらず、クライアントの DELETE（[§7.2](#72-delete-controlactive_powerschedules削除)）の「配下メンバーへの連動」の対象にも入れる（(c) の、再試行しても配信できない失敗で `failed` になったメンバーと同じ例外）
    - **登録が残っていた場合**: POST 時の配信が `failed` のメンバーに登録が残っていた場合、当該メンバーは、DELETE が届くまで POST 時の配分で応動する（`uncovered_kw` には積まれたまま）。実際の状態は、当該メンバーの `/status/details` の `dispatched_delta_kw` で確認できる
- **(b) 再配信が通らなかったメンバー**: そのメンバーの物理 EMS には直前の配分のスケジュールが残り、実行され続ける。VPP は、そのメンバーを「直前の配分のまま実行中」として扱う（`dispatch_status` は変えず、`uncovered_kw` に積まない）。その配分値を固定し、通らなかったことが確定した時点で、残りをほかのメンバーへ按分し直して再配信する（[§6.12.3](#6123-使う値) の手順。再配信の開始時刻は、配信する時点を分単位に切り上げた時刻。[§6.12.5](#6125-再配信の方法)）。以後の再評価でも、そのメンバーの配分は固定のまま変えない（そのメンバーが停止中になった場合を除く。下の「固定したメンバーが停止中になった場合」）。`dispatch_status` を変えないのは、停止を挟まない通常の場合で、停止を挟んで再び固定した場合は実行中の値に戻す（同）
- **(b) で固定する値（直前の配分）**: 次のとおり決める
    - **物理 EMS が拒否した場合（400 / 422）**: 物理 EMS 上のスケジュールは変わっていないので、VPP がそのメンバーへ直前に配信して成功した配分で固定する
    - **再試行しても配信できない失敗の場合**（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）: 物理 EMS API の `GET /control/active_power/schedules` で当該時間帯のスケジュールを確認し、確認できた値で固定する。確認できた値が再配信の値だった場合は、再配信が通ったものとして扱う（固定しない）。確認もできない場合は、直前に配信して成功した配分とみなす
- **(c) 再評価での最初の配信が通らなかったメンバー**: そのメンバーを、その再評価の中で分配対象から外して按分し直す（そのメンバーへ配分する前提で、ほかのメンバーの配分を減らしたままにしない）。そのメンバーは、以後の再評価でも分配対象に戻さない（そのメンバーが停止中になり復帰した場合を除く。下の「固定したメンバーが停止中になった場合」。配分値は 0 として扱う。`uncovered_kw` は [§6.12.3](#6123-使う値) の手順 3 の式で決まる）
    - **再試行しても配信できない失敗の場合**（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）: 物理 EMS に登録されている場合に備えて、[§6.14.2](#6142-配信されないメンバーの既存スケジュール) と同じく、当該時間帯の DELETE（時間帯指定）を配信する。届かない場合は 60 秒周期で再試行する（終了条件は [§6.14.2](#6142-配信されないメンバーの既存スケジュール) と同じ。当該メンバーへ、この VPP スケジュールの配信（再評価による再配信）が成功した時点でも再試行を終える）。このメンバーは、DELETE を再試行中かどうかにかかわらず、クライアントの DELETE（[§7.2](#72-delete-controlactive_powerschedules削除)）の「配下メンバーへの連動」の対象に入れる
- **配信の順序**: 新しく配信するメンバー（最初の配信）への配信の結果を確認してから、ほかのメンバーの減額を再配信する
- **「通らなかった」の範囲**: 物理 EMS が 400 / 422 で拒否した場合と、通信断・タイムアウト・5xx・400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）で、最大 3 回の再試行のうえ配信に失敗した場合（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い) と同じ範囲）。`sku: "fcr"` で `fcr_response_kw` の配分が 0 になったメンバーへの DELETE（[§6.12.5](#6125-再配信の方法)）が、[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い) の最大 3 回の再試行のうえ届かなかった場合も、(b) と同じ扱いとする
- **consumer 単機メンバー**: consumer 単機メンバーへの再配信は、物理 EMS の DR 指示のチェック（最小継続時間、最小削減量、`/baseline` 未登録など。物理 EMS API [§9.4](ems-openapi-v2.md#dr-指示の追加バリデーション)）で拒否されることがある（残りの時間が最小継続時間を下回る場合など）。この場合も (b) の扱いとする（再評価での最初の配信が拒否された場合は (c)、POST 時の配信が拒否された場合は (a)）
- **固定が続く期間**: (a)・(b) の固定は、スケジュールの終了、当該メンバーの VPP からの削除、またはそのメンバーが停止中（`out_of_service`）になるまで続く。メンバーを削除した場合は固定を解き、その配分は残りのメンバーへ按分し直す（[§4.4](#44-delete-membersems_id削除)）
- **固定したメンバーが停止中になった場合**: 停止中の間は固定を一時的に外し、通常の停止メンバーと同じ扱いにする（`dispatch_status` は `skipped_out_of_service`。その配分をほかの分配対象のメンバーへ再按分し、配分しきれない分は `uncovered_kw` に積む。停止中のメンバーには再配信しない）。復帰を検知した再評価で、通常の復帰メンバーと同じく分配対象に戻して計算し直し、再配信する
    - **(b) で固定していたメンバー**: 復帰後の再配信が通らなければ、あらためて (b) として固定する（固定する値は、物理 EMS に残っている直前の配分）。このとき、停止中に `skipped_out_of_service` とした `dispatch_status` は、`dispatched` に戻す
    - **(a) で固定していたメンバー**: 通常の復帰メンバーと同じく配信を試みる（再評価での最初の配信に当たり、通らなかった場合は (c)）。復帰後の配信が、再試行しても配信できない失敗になった場合は、(c) の「再試行しても配信できない失敗の場合」の当該時間帯の DELETE の配信が、この場合にも当てはまる（POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバーには、POST 時にも当該スケジュールの時間帯の DELETE を配信している。上の (a)）
    - **(c) で分配対象から外していたメンバー**: (a)・(b) と同じく、停止中になり復帰した場合は、通常の復帰メンバーとして分配対象に戻し、配信を試みる（通らなければ、あらためて (c)）
- **実際の配分の確認**: 再配信が通らなかったメンバーの実際の配分は、`/status/details` の `members[].active_power.dispatched_delta_kw`（FCR は `members[].active_power.fcr_response_kw`）で確認する（[§6.12.6](#6126-結果の確認)）

#### 6.12.5 再配信の方法

- 配分（`delta_kw` / `fcr_response_kw` / `contracted_kw` / `compound_breakdown` のいずれか）が、当該メンバーの物理 EMS に登録済みの値から変わるメンバーへ、配信する時点（再評価の計算を終えて配信する時点。再試行で遅れた場合は、その配信の時点）を分単位に切り上げた時刻（配信する時点が分の境界ちょうどの場合は、その翌分）から `end_time` までの指令を、物理 EMS API の上書き POST（後勝ちルール）で配信する。VPP スケジュール自体（`schedule_id`・`start_time`・`end_time`）は変わらない。メンバーの削除による再按分だけは、当該メンバーの取り消しの時刻（受付時刻+1分を分単位に切り上げた時刻）から行う（[§4.4](#44-delete-membersems_id削除)）
- `contracted_kw` / `compound_breakdown` も同じルールで求め直して、再配信する指令に付ける（[§6.10.1](#6101-contracted_kw-の按分)・[§6.10.2](#6102-compound_breakdown-の按分)）
- `sku: "fcr"` で `fcr_response_kw` の配分が 0 になったメンバーには、上書き POST ではなく、残りの時間帯の DELETE（時間帯指定）を配信する（[§6.9](#69-配分が-0-のメンバー)。取り消す時間帯の開始時刻は、再配信と同じく、配信する時点を分単位に切り上げた時刻（分の境界ちょうどの場合は、その翌分））。届かない場合は [§6.6.1](#661-物理-ems-の応答と-vpp-の扱い) の最大 3 回まで再試行し、それでも届かなければ、再配信が通らなかったメンバー（[§6.12.4](#6124-拒否失敗したメンバー) の (b)）と同じ扱いとする
- 削除したメンバーの物理 EMS 上のスケジュールは、削除時に取り消す（[§4.4](#44-delete-membersems_id削除)）
- **再配信が通らなかったメンバー**: そのメンバーの配分を直前の値で固定し、残りをほかのメンバーへ按分し直して再配信する（[§6.12.4](#6124-拒否失敗したメンバー) の (b)）
- **最初の配信が通らなかったメンバー**: 再評価での最初の配信（物理 EMS にこの VPP スケジュールの指令がないメンバーへの配信）が通らなかったメンバーは、その再評価の中で分配対象から外して按分し直す（[§6.12.4](#6124-拒否失敗したメンバー) の (c)）
- **配信の順序**: 新しく配信するメンバーへの配信の結果を確認してから、ほかのメンバーの減額を再配信する（[§6.12.4](#6124-拒否失敗したメンバー)）
- **停止中になったメンバー**: 停止中（`out_of_service`）になったメンバーには再配信しない（配信済みのスケジュールは物理 EMS 上に残す）。配分を固定していたメンバーも同じで、停止中の間は固定を外す（[§6.12.4](#6124-拒否失敗したメンバー)）。物理 EMS は `status: 9` の間は指令を実行せず、復帰した時点から残りの期間を実行する（物理 EMS API [§9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)）。VPP は、復帰を検知した最初の再評価で、そのメンバーを分配対象に戻して計算し直し、配分が変わるメンバーへ再配信する
- **一時的な超過**: 次の間は、VPP 全体の応動量が指令値を一時的に上回ることがある。これは許容する
    - **復帰の直後**: 復帰から再配信が届くまでの間（60 秒周期の確認と分単位の切り上げに加えて、再試行にかかる時間を含む。再試行は [§6.6.1](#661-物理-ems-の応答と-vpp-の扱い) の最大 3 回）。復帰したメンバーが実行する旧い配分と、停止中にほかのメンバーへ再按分した増分が重なる
    - **再配信が通らなかった場合**: 再配信が通らなかったことが確定し、按分し直した再配信が届くまでの間。通らなかったメンバーが実行し続ける直前の配分と、ほかのメンバーの配分が重なる
    - **登録が残っていた場合**: 再評価での最初の配信が、再試行しても配信できない失敗で `failed` になったメンバー（[§6.12.4](#6124-拒否失敗したメンバー) の (c)）に登録が残っていた場合の、DELETE が届くまでの間。配分を 0 として全量をほかのメンバーへ按分しているので、当該メンバーの応動が重なる。実際の状態は、当該メンバーの `/status/details` の `dispatched_delta_kw` で確認できる。POST 時の配信が `failed` のメンバー（同 (a)）は、POST 時の配分値を固定して残りだけをほかのメンバーへ配るので、登録が残っていても合計は指令値を超えない
- **`pending` から `dispatched` への遷移**: `dispatch_status` の `pending` から `dispatched` への遷移は、再配信の有無・成否にかかわらず、`start_time` の到達で行う。`dispatch_status` を「変えない」「更新しない」としている箇所（[§6.12.4](#6124-拒否失敗したメンバー) の (b)、下の「残りが 1 分未満の場合」の「どのメンバーへも配信しなかった場合」など）は、再評価の結果による `skipped_*` / `failed` への変更をしない、という意味である
- **`start_time` の再評価の再配信**: `start_time` の再評価では、配信は `start_time` を過ぎてからになるので、上の基準（配信する時点を分単位に切り上げた時刻）により `start_time` の翌分からの登録になり、最初の 1 分は POST 時点の配分のまま実行される。これは許容する（[§6.12.2](#6122-開始時刻の評価)）
- **残りが 1 分未満の場合**: 再評価に伴う配信（再配信と、再評価での最初の配信。再評価に伴う DELETE（`sku: "fcr"` で `fcr_response_kw` の配分が 0 になったメンバーへの DELETE と、再評価での最初の配信の失敗に伴う DELETE）を含む）は、配信する時点（再評価の計算を終えて配信する時点。再試行で遅れた場合は、その配信の時点）を分単位に切り上げた時刻（配信する時点が分の境界ちょうどの場合は、その翌分）が `end_time` 以降になる場合（残りが 1 分未満）は、行わない。行わなかった配信は、通らなかった配信として扱わない（配分を固定せず、`failed` にもしない）
    - **再試行の遅れで、一部のメンバーだけ残りが 1 分未満になった場合**: そのメンバーへの配信だけを行わず、そのメンバーの分は [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `dispatch_status` を更新しない（直前の値のまま）。同じ再評価でほかのメンバーへの配信が済んでいる分は、通常どおり一覧の `uncovered_kw` / `dispatch_status` を更新する
    - **配信しなかったメンバーの扱い**: 直前の配分のまま実行中として扱う（[§6.12.4](#6124-拒否失敗したメンバー) の (b) と同じ計算上の扱い。固定ではなく、次のきっかけで計算し直す）
    - **どのメンバーへも配信しなかった場合**: 一覧の `uncovered_kw` / `dispatch_status` も更新しない（直前の値のまま）

#### 6.12.6 結果の確認

| 確認する値 | 確認先 |
|---|---|
| POST 時点の配分（予定値）| POST のレスポンスと [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `members[].delta_kw` / `fcr_response_kw` / `contracted_kw` / `compound_breakdown`（一覧でも POST 時点の値のまま）|
| 実行時の `uncovered_kw` と `members[].dispatch_status` | [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧（実行時刻以降は実行時の再評価の結果。`start_time` の時点と、実行中に計算し直した時点で更新し、終了後は終了時点の値）。指令レスポンスの `uncovered_kw` は POST 時点の試算値であり更新されない |
| 実行中の各メンバーへの配分（再配信が通らなかったメンバーの実際の配分を含む）| `/status/details` の `members[].active_power.dispatched_delta_kw` / `members[].active_power.fcr_response_kw`（[§5](#5-リアルタイム状態取得-status-statusdetails)）|
| 応動可能量を超えて物理 EMS がクリップした分（計算し直さない間の変化）| `/status/details`・`/measurements/active_power` の実績（`delta_kw` と `dispatched_delta_kw` の差）。`uncovered_kw` には反映しない |

実行時の再評価で全メンバーがスキップとなった場合は、エラーにせず、指令値の全量を `uncovered_kw` に積算する（[§6.11.3](#6113-分配可能メンバーがない場合)）。

### 6.13 スケジュール実行終了後

スケジュールの実行が終わると（`end_time` 到達）、当該物理 EMS 上でその時刻から実行されるスケジュール（SKU を問わない）がなければ、各物理 EMS は指令のない状態（battery: 自律運転、generator: 発電抑制の指令を解除、consumer: DR 解除）に移行する。VPP API からの明示的な待機指令は不要（物理 EMS API [§9.4 指令終了後の挙動](ems-openapi-v2.md#指令終了後の挙動) と同方針）。DELETE（[§7.2](#72-delete-controlactive_powerschedules削除)）で取り消した後も同じ。

### 6.14 上書き（後勝ちルール）

同じ時間帯に再登録すると、既存のスケジュールは後勝ちルールで上書きされる（DELETE は不要）。指令の差し替え・TSO の指令の当日変更はこの上書きで行い、指令をなくす場合は DELETE で取り消す（[§7.2](#72-delete-controlactive_powerschedules削除)）。

#### 6.14.1 同一時間帯のスケジュール重複

同一時間帯に再登録した場合、既存スケジュールは SKU を問わず後勝ちルールで上書き（[§6.14.4](#6144-後勝ちルールの適用範囲)）。

- 同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合は `schedule_id` を引き継ぐ（新ID発番なし）
- それ以外は今回登録された区間に新規 `schedule_id` を発番し、中間部分重複では分割で生じた後ろの部分にも新規 `schedule_id` を発番する
- レスポンスの `affected_schedules` 配列で全 ID と動作（`created` / `inherited` / `split` / `deleted`）を返却する
- 上書きされるスケジュールの `contracted_kw` / `compound_breakdown` は引き継がない（[§6.10.3](#6103-上書きと約定量)）

#### 6.14.2 配信されないメンバーの既存スケジュール

上書きは VPP スケジュールの全メンバーに及ぶ。新しい指令が配信されないメンバーの旧スケジュールも、上書きされた時間帯には残さない。

- **`skipped_*` のメンバー**: 新しい指令で `skipped_*` となったメンバーについても、上書きされた VPP スケジュールの当該メンバーの部分は、後勝ちルールで削除・分割する（上書きは VPP スケジュールの全メンバーに及ぶ）。当該メンバーの物理 EMS 上の対応するスケジュールも、実行中のものを含めて、上書きされた時間帯を物理 EMS API の DELETE（時間帯指定）で削除・打ち切り・分割する（当該メンバーは、その時間帯は指令のない状態になる）。この DELETE が届かない場合は、`failed` のメンバーと同じく 60 秒周期で再試行する
- **`failed` のメンバー**: 新しい指令の配信が `failed` になったメンバーにも、上書きされた時間帯の DELETE（時間帯指定）を配信する。届かない場合は、[§7.2](#72-delete-controlactive_powerschedules削除) の取り消しと同じく 60 秒周期で再試行する。待機指令が `failed` の場合も同じ
- **POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバー**: POST 時の配信が、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）で `failed` になったメンバーは、物理 EMS に登録が残っている可能性があるので、当該スケジュールの時間帯の DELETE（時間帯指定）を配信し、届かない場合は 60 秒周期で再試行する（[§6.12.4](#6124-拒否失敗したメンバー) の (a)。同 (c) と同じ扱い）。既存スケジュールと重ならない新規 POST の場合も配信する。POST 時の配信で、再試行の遅れにより残りが 1 分未満となって登録しなかった `failed` のメンバーには、この DELETE を配信しない（取り消す時間帯が残らないため）。前の試行が物理 EMS に登録されている可能性はあるので、クライアントの DELETE（[§7.2](#72-delete-controlactive_powerschedules削除)）の「配下メンバーへの連動」の対象には入れる（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）。物理 EMS が拒否した場合（400 / 422。登録されていない。待機指令を物理 EMS が拒否した `failed` を含む）は、今回の指令のための DELETE を配信しない（既存スケジュールと重なる上書きでは、上の「`skipped_*` のメンバー」「`failed` のメンバー」のとおり、上書きされた時間帯の DELETE を配信する）
- **実行時の再評価での最初の配信**: 実行時の再評価での最初の配信（物理 EMS にこの VPP スケジュールの指令がないメンバーへの配信）が、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）になったメンバーにも、同じく当該時間帯の DELETE（時間帯指定）を配信し、届かない場合は 60 秒周期で再試行する（[§6.12.4](#6124-拒否失敗したメンバー) の (c)。POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバーが停止・復帰し、復帰後の配信が、再試行しても配信できない失敗になった場合を含む）
- **再試行と結果の確認**: 再試行は、[§7.2](#72-delete-controlactive_powerschedules削除) の取り消しと同じ条件で終える（DELETE が届いた時点、取り消す時間帯の全体が当該メンバーへ配信された新しい指令で覆われた時点、取り消す時間帯の終了時刻を過ぎた時点、当該メンバーを VPP から削除した時点）。取り消す時間帯は、上書きでは上書きされた時間帯、POST 時の配信失敗と再評価での最初の配信の失敗（[§6.12.4](#6124-拒否失敗したメンバー) の (a)・(c)）では当該スケジュールの時間帯である。(a)・(c) の DELETE の再試行は、当該メンバーへ、この VPP スケジュールの配信（再評価による再配信）が成功した時点でも終える（成功した配信より後に、その DELETE を配信しない）。これは上書き・POST 時の配信失敗・実行時の再評価に伴う処理のため、`members[].cancel_status` は付かない（`null`。クライアントの DELETE（§7.2）でスケジュールを取り消した場合の、(a)・(c) の、再試行しても配信できない失敗で `failed` になったメンバーと、(a) の、残り 1 分未満で登録しなかった `failed` のメンバーを除く）。届いたかどうかは、VPP `/status/details` の当該メンバーの `active_sku` / `active_power.dispatched_delta_kw`、または物理 EMS API の `GET /control/active_power/schedules`（スケジュールの参照）で確認する
- **取り消す時刻**: これは取り消し（[§7.2](#72-delete-controlactive_powerschedules削除)）ではなく上書き・POST 時の配信失敗・実行時の再評価に伴う処理で、取り消す時間帯の開始時刻は新しい指令の `start_time` とする（再評価に伴う DELETE（再評価での最初の配信の失敗に伴う DELETE と、`sku: "fcr"` で `fcr_response_kw` の配分が 0 になったメンバーへの DELETE。[§6.9](#69-配分が-0-のメンバー)）は、再配信と同じく、配信する時点を分単位に切り上げた時刻（分の境界ちょうどの場合は、その翌分）から。[§6.12.5](#6125-再配信の方法)）。物理 EMS は VPP が指定した時刻から取り消す（VPP API から配信される取り消しには、物理 EMS 側の取り消しの時刻の下限を適用しない。配信時点で過ぎている場合は、配信時点を分単位に切り上げた時刻から。物理 EMS API [§9.5.3](ems-openapi-v2.md#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）ため、旧指令は新しい指令の開始時刻以降に残らない

#### 6.14.3 実行中スケジュールへの上書き POST

後勝ち上書きは実行中のスケジュールにも適用可能。新規 `start_time` は現在時刻+1分以降（物理 EMS API [§8.2](ems-openapi-v2.md#82-スケジュール登録パラメータ未来時刻)）のため、実行中スケジュールは interval splitting により**新規 `start_time` までの部分（既存 ID 継承、実行済みの実績を含む）と置換部分**に分割される。TSO の指令の当日変更はこの上書きで行う。実行中の指令の取り消し（指令をなくす）は DELETE で行う（[§7.2](#72-delete-controlactive_powerschedules削除)）。

#### 6.14.4 後勝ちルールの適用範囲

SKU を問わず適用する（`sku: null` を含む）。期間が重なるスケジュールは後に登録したものが上書きし、同じ時刻に実行されるスケジュールは常に 1 つだけとなる。

- 期間が重なる + **同一 SKU**（`jepx-da` ⇄ `jepx-ttv` を含む。同一の kWh ディスパッチカテゴリとして扱う、物理 EMS API [§10.3](ems-openapi-v2.md#103-jepx-時間前市場jepx-ttv) と整合）→ **上書き**（5 ケース処理。時間帯が完全一致する場合は `schedule_id` を継承）
- 期間が重なる + **異なる SKU**（`null` ⇄ 市場応札 SKU を含む。例: `frr` ⇄ `rr`、`compound` ⇄ `frr`、`fcr` ⇄ `jepx-da`）→ **上書き**（5 ケース処理。時間帯が完全一致する場合も `deleted` + `created`）
- 1 つの VPP で同じ時間帯に、複数の約定の指令を別々のスケジュールとして並行実行することはできない（例: `fcr` と `jepx-da`、TSO の指令が別々に行われる組み合わせ）。同じ SKU の複数約定は、1 つの指令として登録する（約定量の渡し方は物理 EMS API §10.5。`compound` の複数約定では規定しない）。FCR は `member_baselines[]` にほかの運転計画を含めて指定できる（応動レンジ `baseline_kw ± fcr_response_kw`）。複数の約定に同時に応動させる場合は、約定ごとに別の VPP（別のメンバー）で登録する
- 詳細は物理 EMS API [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール) 参照

### 6.15 冪等性（Idempotency-Key）

物理 EMS API [§9.4 冪等性](ems-openapi-v2.md#冪等性) と同形式で `Idempotency-Key` ヘッダーをサポート。クライアント側のリトライ処理によって同一指令が重複配信されることを防ぐ。

#### スコープ
- **VPP ID 単位** で管理（同一キーでも別 VPP なら独立）
- **24 時間** で自動失効（同一キーが期限後再利用可能）
- 最大 **128 文字**（ASCII 印刷可能文字、`-` `_` `.` を含む）。空白だけの値は不可（先頭と末尾は空白以外の文字。途中の空白は可。形式に合わない値は 400 `invalid_parameter`。形式の検証は、保存済みレスポンスの照合・処理中の判定より先に行う）

#### 動作

| 条件 | 動作 |
|------|------|
| 初回リクエスト | 通常処理し、配下メンバーへ配信、成功（200）のレスポンスをキャッシュ |
| 同一キー＋同一リクエスト本文の再送（保存済みの成功（200）のレスポンスがある）| キャッシュ済レスポンスを返却（**配下メンバーへの再配信は行われない**）|
| 同一キー＋**異なる**リクエスト本文（保存済みの成功（200）のレスポンスがある）| **409 Conflict**（`error_type: idempotency_conflict`。リクエスト本文は処理されない）|
| 初回がエラー（4xx / 5xx）だったキーの再送 | あらためて判定・処理する（新規リクエストと同じ扱い。本文が初回と異なっていてもよい）|
| 同じキーのリクエストを処理している間に届いた、同じキーのリクエスト | **409 Conflict**（`error_type: idempotency_conflict`）|
| 24 時間経過後の再送 | 新規リクエストとして処理（再配信される）|

- 保存するのは成功した 200 のレスポンスだけで、エラー（4xx / 5xx）のレスポンスは保存しない（物理 EMS API [§9.4 冪等性](ems-openapi-v2.md#冪等性) と同じ）
- 「同一リクエスト本文」かどうかは、リクエスト本文を JSON として解釈した値で比較する（文字列としての比較ではない。数値は値として比較し、`1500` と `1500.0` は同じ）。[§6.3](#63-リクエストパラメータ定義) の表で「`null` は未指定と同じ扱い」としている項目（`sku` / `compound_breakdown` / `contracted_kw`）は、`null` と省略を同じ内容とみなす（物理 EMS API [§9.4 冪等性](ems-openapi-v2.md#冪等性) と同じ）

> **VPP配下メンバーへの伝播**: VPP `/control/active_power` の冪等性キーは VPP API レイヤーで管理される。物理 EMS API への配信時、VPP は各メンバーにも独立した `Idempotency-Key`（派生キー）を付与し、メンバー側の重複配信も防ぐ。派生キーは、VPP スケジュール × メンバー × 配信の回（POST 時、各再評価、各取り消し）ごとに一意とし、同じ配信の再試行にだけ同じキーを使う（同じ再評価の中で、[§6.12.4](#6124-拒否失敗したメンバー) の (b)・(c) の確定後に按分し直して、同じメンバーへ内容の違う指令を配信する場合は、別の配信として別のキーを使う）。クライアントが `Idempotency-Key` を付けなかった指令でも、VPP が派生キーを生成する。アグリゲーターがこのキー設計を意識する必要はない。

### 6.16 レスポンス例

→ **[サンプル集 B.3](vpp-api-v1-samples.md#b3-controlactive_power)**

### 6.17 レスポンス項目定義

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `vpp_id` | string | - | VPP識別子 |
| `message` | string | - | 処理結果メッセージ |
| `control_type` | string | - | `schedule`（固定）|
| `delta_kw` | number\|null | kW | 指示したVPP全体の電力変化量（FCR以外）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。FCR 時は `null` |
| `fcr_response_kw` | number\|null | kW | VPP全体の FCR 応動可能量（双方向幅、絶対値）。`sku: "fcr"` または `sku: "compound"` で FCR を含む場合に非null |
| `compound_breakdown` | object\|null | kW | VPP 全体の複合商品の約定量の内訳。`sku: "compound"` でクライアントが指定した場合のみ非 null。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`（[§6.3 リクエストパラメータ定義](#63-リクエストパラメータ定義) と同形式）|
| `contracted_kw` | number\|null | kW | VPP 全体の ΔkW 約定量。クライアントが指定した場合のみ非 null |
| `uncovered_kw` | number | kW | 能力超過等で配分できなかった電力。`delta_kw`と同じ符号（`sku: "fcr"` では 0 以上、FCR を含む `compound` では ΔkW 部分の不足量。[§6.11](#611-uncovered_kw)）。0.0 = 完全補完。**POST 時点の各メンバーの状態・応動可能量（[§6.7.4](#674-応動可能量によるクリップと再按分)）で試算した予定値**（実行時の値は [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧で確認。[§6.12](#612-実行時の再評価)）|
| `sku` | string\|null | - | 応札商品SKU（市場応札を伴わない運用指令は `null`）|
| `schedule_id` | string | - | VPPスケジュール識別子。[§7.2](#72-delete-controlactive_powerschedules削除) の削除・[§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧で使用する。既存スケジュールと重複する場合は、今回登録された区間の ID（同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合は継承した既存 ID、それ以外は新規 ID。物理 EMS API [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール) と同じ）。分割・削除された既存スケジュールは `affected_schedules` を参照 |
| `start_time` | string | - | 開始時刻 |
| `end_time` | string | - | 終了時刻 |
| `affected_schedules` | array | - | スケジュール重複解決の影響を受けた全スケジュール一覧。`schedule_id` / `action`（`created`/`inherited`/`split`/`deleted`）/ `start_time` / `end_time` を返却（後勝ちルール適用時。[§6.14](#614-上書き後勝ちルール)）。既存スケジュールと重ならない場合は省略する（物理 EMS API [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール) と同じ）|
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
| `delta_kw` | number\|null | kW | ベースラインからの変化量（ΔkW、連系点目標電力 = `baseline_kw + delta_kw` で派生）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。**FCR 以外で値あり**。**VPP の判定でスキップしたメンバーは `null`**（指令なし。物理 EMS が拒否したメンバーと `failed` のメンバーは配分値を返し、その値を `uncovered_kw` に積算）。**`pending` の場合は登録時計算値（予定値）**。`sku: "compound"` 時は FCR 以外の商品（`s-frr` / `frr` / `rr`）に対する指令値の配分 |
| `compound_breakdown` | object\|null | kW | 当該メンバーへの複合商品の約定量の内訳（**リクエストの top-level `compound_breakdown` を按分した結果**。`fcr_response_kw` キーは当該メンバーの `fcr_response_kw` の配分値。[§6.10.2 `compound_breakdown` の按分](#6102-compound_breakdown-の按分)）。**`sku: "compound"` でクライアント指定時のみ非 null、それ以外は `null`**。VPP が POST 時点の判定でスキップしたメンバーと、`compound_breakdown` を付けずに配信したメンバー（[§6.10.2](#6102-compound_breakdown-の按分) の (1)(4)）は `null`（物理 EMS が拒否したメンバーと `failed` のメンバーは按分値）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`（[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `contracted_kw` | number\|null | kW | 当該メンバーへ配信した ΔkW 約定量（リクエストの `contracted_kw` の按分結果。[§6.10.1 `contracted_kw` の按分](#6101-contracted_kw-の按分)）。クライアント指定時のみ非 null。VPP が POST 時点の判定でスキップしたメンバーと、`contracted_kw` を付けずに配信したメンバーは `null`（物理 EMS が拒否したメンバーと `failed` のメンバーは按分値）|
| `dispatch_status` | string | - | `dispatched`（実行時刻を迎え、物理 EMS で実行対象となった。停止中のメンバーへの待機指令も含む、[§6.5 待機指令の配信](#65-待機指令の配信)）/ `skipped_out_of_service`（停止中のためスキップ）/ `skipped_incompatible`（指令種別非対応でスキップ。FCR で `fcr_capable: false` のメンバー、`sku: "fcr"` で FCR の配分が 0 のメンバーを含む）/ `skipped_weight_zero`（`allocation_weight=0`のためスキップ）/ `skipped_baseline_missing`（実行時再評価で baseline 未指定）/ `failed`（物理 EMSへの配信失敗: 通信断・タイムアウト・5xx、または物理 EMS の 400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）で、最大 3 回の再試行のうえ失敗（[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）、POST 時の配信で配信時点の残りが 1 分未満のため登録しなかった場合、または物理 EMS が待機指令を拒否。POST 時の配信の失敗分は `uncovered_kw` に積算）/ `pending`（物理 EMS に登録済み・実行時刻前）。POST のレスポンスでは `pending` / `skipped_*` / `failed` のいずれか。`pending` から `dispatched` への遷移は、再配信の有無・成否にかかわらず、`start_time` の到達で行う（実行時の再評価の説明で `dispatch_status` を「変えない」「更新しない」としている箇所は、再評価の結果による `skipped_*` / `failed` への変更をしない、という意味。[§6.12.5](#6125-再配信の方法)）|
| `skip_reason` | string\|null | - | `skipped_incompatible` / `failed` 時の詳細。物理 EMS API の `error_type`（`sku_not_marketable` / `dr_cooldown_active` / `baseline_not_configured` / `reverse_power_flow_forbidden` 等）または `delivery_failed` を格納。VPP の判定による `skipped_incompatible`（FCR で `fcr_capable: false`、下げ指令で分配できない等）とそれ以外は `null` |

### 6.18 エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | パラメータ不正（範囲外、必須項目欠落、`site_kw` の指定など。[§6.4.1](#641-バリデーション一覧)）。503 より先に判定する |
| **404** | 指定した`vpp_id`が存在しない |
| **409** | `Idempotency-Key` の内容不一致、または同じキーのリクエストの処理中（`idempotency_conflict`。[§6.15](#615-冪等性idempotency-key)）|
| **503** | 分配可能メンバーなし（POST 時点で、全員`out_of_service`または`allocation_weight=0`。FCR・FCR を含む `compound` の時は `fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが0台。待機指令を除く） |

システム異常の 503（一時的に処理できない場合）は、[§9 エラーコード体系](#9-エラーコード体系) の表の「全般」の行を参照。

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

> 取得範囲外を指定した場合は 400 エラー（`schedule_query_out_of_range`）。`start_time_from` が `start_time_to` より後の場合は 400 `invalid_parameter`（物理 EMS API [§9.5.2](ems-openapi-v2.md#952-スケジュール取得-get-controlactive_powerschedules) と同じ）。`start_time_from` を省略した場合は現在時刻 - 30 日 から、`start_time_to` を省略した場合は現在時刻 + 90 日 までを対象とする（両方を省略すると取得範囲の全体を返す。物理 EMS API [§9.5.2](ems-openapi-v2.md#952-スケジュール取得-get-controlactive_powerschedules) と同じ）。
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
| `compound_breakdown` | object\|null | kW | VPP 全体の複合商品の約定量の内訳（クライアント指定時のみ非 null）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr` |
| `contracted_kw` | number\|null | kW | VPP 全体の ΔkW 約定量（クライアント指定時のみ非 null）|
| `sku` | string\|null | - | 応札商品SKU（市場応札を伴わない運用指令は `null`）|
| `start_time` | string | - | 開始時刻（ISO 8601形式） |
| `end_time` | string | - | 終了時刻（ISO 8601形式） |
| `created_at` | string | - | 登録時刻（ISO 8601形式）。後勝ちルールで `schedule_id` を継承した場合は上書きの POST の時刻、分割で残った部分は元の値（物理 EMS API [§9.5.2](ems-openapi-v2.md#952-スケジュール取得-get-controlactive_powerschedules) と同じ）|
| `cancelled_at` | string\|null | - | 取り消しの受付時刻（ISO 8601形式）。DELETE（§7.2）で `end_time` が短縮されたスケジュールに設定する（再度打ち切った場合は、最後の取り消しの受付時刻）。それ以外は `null` |
| `uncovered_kw` | number | kW | 能力超過等で配分できなかった電力。`delta_kw`と同じ符号（`sku: "fcr"` では 0 以上、FCR を含む `compound` では ΔkW 部分の不足量。[§6.11](#611-uncovered_kw)）。0.0 = 完全補完。実行時刻前は POST 時点の試算値（予定値）、実行時刻以降は実行時の再評価（[§6.12](#612-実行時の再評価)）の結果（`start_time` の時点と、実行中にメンバーの `status` の変化または削除があって計算し直した時点で更新し、終了後は終了時点の値。応動可能量の変化だけでは更新しない。再配信が通らなかったメンバーの配分は積算しない）。実行時の値は、リクエストの値から、実行中として扱う配分の合計（再配信が通らなかったメンバーの固定した配分と、分配対象のメンバーへの配分の合計）を引いた値で、リクエストの値と逆符号になる場合は 0 とする（[§6.12.3](#6123-使う値)）。再評価に伴う配信を、残りが 1 分未満のためどのメンバーへも行わなかった場合は更新しない（再試行の遅れで一部のメンバーへの配信だけを行わなかった場合は、ほかのメンバーへの配信が済んでいる分を通常どおり更新し、配信しなかったメンバーは直前の配分のまま実行中として扱う。[§6.12.5](#6125-再配信の方法)）。`members[].delta_kw` は POST 時点の按分値のままで、実行中の配分（再配信が通らなかったメンバーの実際の配分を含む）は `/status/details` の `members[].active_power.dispatched_delta_kw` で確認する |
| `members` | array | - | 各物理 EMSへの分配情報。削除したメンバーは、削除の時点で、未実行のスケジュールから除く（実行中・完了済みには残る。[§4.4](#44-delete-membersems_id削除)）|

**members配列要素**:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `ems_id` | string | - | 物理 EMS識別子 |
| `label` | string | - | 識別用ラベル |
| `allocation_weight` | number | - | 指令時点の分配重み（監査証跡用） |
| `fcr_response_kw` | number\|null | kW | その物理 EMS への FCR 応動可能量配分（双方向幅、絶対値）。**`sku: "fcr"` または `sku: "compound"` で FCR を含む場合に非 null、それ以外は `null`**。VPP が POST 時点の判定でスキップしたメンバー（`fcr_capable: false`、停止中、FCR の配分が 0 など）と、FCR を含む `compound` で FCR の配分だけが 0 のため `fcr_response_kw` を省いて配信したメンバーは `null`。物理 EMS が拒否したメンバーと `failed` のメンバーは配分値 |
| `baseline_kw` | number\|null | kW | リクエストの `member_baselines[]` で指定された値（consumer 単機メンバーと `multi_component` メンバーへの `negawatt-spot` の指令の物理 EMS 上の値は `/baseline` の登録値）。**スキップ時も返す**（決済・計量用途のため）。`member_baselines[]` に含まれないメンバー（省略した `out_of_service` メンバー、待機指令で含まれないメンバー）は `null` |
| `delta_kw` | number\|null | kW | ベースラインからの変化量（ΔkW、連系点目標電力 = `baseline_kw + delta_kw` で派生）。正: 下げ（受電増・発電減）, 負: 上げ（発電増・需要減）。**FCR 以外で値あり、FCR 時は `null`**。**VPP が POST 時点の判定でスキップしたメンバーは `null`**（指令なし。物理 EMS が拒否したメンバーと `failed` のメンバーは配分値）。**`pending` の場合は登録時計算値（予定値）**。`sku: "compound"` 時は FCR 以外の商品（`s-frr` / `frr` / `rr`）に対する指令値の配分 |
| `compound_breakdown` | object\|null | kW | 当該メンバーへの複合商品の約定量の内訳。**`sku: "compound"` でクライアント指定時のみ非 null**、それ以外は `null`。VPP が POST 時点の判定でスキップしたメンバーと、`compound_breakdown` を付けずに配信したメンバー（[§6.10.2](#6102-compound_breakdown-の按分) の (1)(4)）は `null`（物理 EMS が拒否したメンバーと `failed` のメンバーは按分値。POST 時点の値のまま）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`（[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `contracted_kw` | number\|null | kW | 当該メンバーへ配信した ΔkW 約定量（按分結果、POST 時点の値）。クライアント指定時のみ非 null。VPP が POST 時点の判定でスキップしたメンバーと、`contracted_kw` を付けずに配信したメンバーは `null`（物理 EMS が拒否したメンバーと `failed` のメンバーは按分値）|
| `dispatch_status` | string | - | `dispatched`（実行時刻を迎え、物理 EMS で実行対象となった。停止中のメンバーへの待機指令も含む、[§6.5 待機指令の配信](#65-待機指令の配信)）/ `skipped_out_of_service`（停止中のためスキップ）/ `skipped_incompatible`（指令種別非対応でスキップ。FCR で `fcr_capable: false` のメンバー、`sku: "fcr"` で FCR の配分が 0 のメンバーを含む）/ `skipped_weight_zero`（`allocation_weight=0`のためスキップ）/ `skipped_baseline_missing`（実行時再評価で baseline 未指定）/ `failed`（物理 EMSへの配信失敗（通信断・タイムアウト・5xx、または物理 EMS の 400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）で、最大 3 回の再試行のうえ失敗。POST 時の配信で、残り 1 分未満のため登録しなかった場合を含む。[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）、または物理 EMS が待機指令を拒否）/ `pending`（物理 EMS に登録済み・実行時刻前）。POST のレスポンスでは `pending` / `skipped_*` / `failed` のいずれか。`pending` から `dispatched` への遷移は、再配信の有無・成否にかかわらず、`start_time` の到達で行う（以下の「変えない」「更新しない」は、再評価の結果による `skipped_*` / `failed` への変更をしない、という意味。[§6.12.5](#6125-再配信の方法)）。一覧では、実行時刻以降は実行時の再評価の結果（停止中によるスキップなど）に更新する（`start_time` の時点と、実行中に計算し直した時点で更新し、終了後は終了時点の値。`uncovered_kw` と同じ）。再配信が通らなかったメンバーの `dispatch_status` は変えない（停止を挟まない通常の場合。配分を固定していたメンバーが停止して `skipped_out_of_service` になり、復帰後の再配信が通らず再び固定した場合は、`dispatched` に戻す）。再評価に伴う配信を、残りが 1 分未満のため行わなかったメンバーの `dispatch_status` は更新しない（[§6.12.5](#6125-再配信の方法)）。再評価での最初の配信が通らなかったメンバーは `failed`（物理 EMS が拒否した場合は `skipped_incompatible`）、配分を固定していたメンバーが停止中の間は `skipped_out_of_service` とする（[§6.12.4](#6124-拒否失敗したメンバー)）。このとき `delta_kw` / `fcr_response_kw` は POST 時点の値のまま（`null` は、VPP が POST 時点でスキップと判定したメンバーに限る）。削除したメンバーの扱いは [§4.4](#44-delete-membersems_id削除)|
| `skip_reason` | string\|null | - | `skipped_incompatible` / `failed` 時の詳細（物理 EMS API の `error_type` または `delivery_failed`）。VPP の判定による `skipped_incompatible` とそれ以外は `null` |
| `cancel_status` | string\|null | - | DELETE（§7.2）で打ち切られたスケジュール（`cancelled_at` が非 null）での、当該メンバーの物理 EMS 上の個別スケジュールの取り消し結果。`cancelled`（取り消し済み。その時間帯に新しい指令が配信されて上書きされた場合と、メンバーの削除で再試行を終えた場合を含む）/ `pending`（物理 EMS へ未達で、VPP が再試行中）/ `failed`（取り消しが届かないまま、取り消す時間帯の終了時刻を過ぎた。当該メンバーは元の指令を最後まで実行した。[§6.12.4](#6124-拒否失敗したメンバー) の (a)・(c) のメンバーでは、登録が残っていた場合に限る）。取り消されていないスケジュールと、物理 EMS に登録していないメンバーは `null`（[§7.2](#72-delete-controlactive_powerschedules削除) の「配下メンバーへの連動」の対象に入れる、[§6.12.4](#6124-拒否失敗したメンバー) の (a)・(c) の、再試行しても配信できない失敗で `failed` になったメンバーと、(a) の、残り 1 分未満で登録しなかった `failed` のメンバーを除く。DELETE を再試行中かどうかにかかわらない）|

---

### 7.2 DELETE `/control/active_power/schedules`（削除）

```
DELETE /v1/vpp/{vpp_id}/control/active_power/schedules?schedule_id={schedule_id}
DELETE /v1/vpp/{vpp_id}/control/active_power/schedules?start_time={start_time}&end_time={end_time}
```

**概要**: VPPスケジュールを取り消す（配下メンバーの物理 EMS に配信した個別スケジュールも連動して取り消す）。開始前のスケジュールは削除し、実行中のスケジュールは打ち切る。取り消した後、各物理 EMS は指令のない状態（自律運転）に移行する（[§6.13 スケジュール実行終了後](#613-スケジュール実行終了後) と同じ）。物理 EMS API [§9.5.3](ems-openapi-v2.md#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id) と同じ仕様（取り消しの時刻は、どちらも受付時刻+1分を分単位に切り上げた時刻（受付から 1 分以上 2 分未満）。配下メンバーへの連動と `members[]` は VPP API 固有。「取り消しの動作」の「配下メンバーへの連動」参照）

> **取り消し・待機・変更の使い分け**: 指令をなくして自律運転に戻す場合は本 API（DELETE）で取り消す。ベースラインを保持して待機させる場合は待機指令（`sku: null`、`delta_kw: 0.0`）を POST する（[§6.5 待機指令の配信](#65-待機指令の配信)）。別の指令に差し替える場合は、同じ時間帯に POST して後勝ちルールで上書きする（[§6.14](#614-上書き後勝ちルール)）。

### クエリパラメータ

| パラメータ | 型 | 必須 | 説明 |
|-----------|------|------|------|
| `schedule_id` | string | △ | VPPスケジュール識別子（スケジュール指定）。`start_time` / `end_time` と同時に指定できない |
| `start_time` | string | - | 取り消す時間帯の開始時刻（時間帯指定。ISO 8601形式、1 分単位）。省略時、または取り消しの時刻より前の場合は、取り消しの時刻から |
| `end_time` | string | △ | 取り消す時間帯の終了時刻（時間帯指定。ISO 8601形式、1 分単位。取り消しの時刻より後、現在時刻 + 90 日 + 24 時間 以前。登録できるスケジュールの `end_time` の上限（`start_time` の上限 + 24 時間）と同じで、+90 日をまたぐスケジュールの後ろの部分が残らないようにする）|

`schedule_id` と `end_time` のどちらか一方が必須（両方を指定した場合、どちらも指定しない場合は 400 `invalid_parameter`）。

### 取り消しの動作

**取り消しの時刻**は、受付時刻+1分を分単位に切り上げた時刻とする（受付から 1 分以上 2 分未満。[§6.3](#63-リクエストパラメータ定義) の POST の `start_time` の下限と同じ決め方で、物理 EMS API も同じ。例: 14:40:30 に受け付けた場合は 14:42）。取り消しの時刻までの部分は、元の指令のまま実行される。VPP は、この時刻を開始時刻とする時間帯指定の DELETE を各メンバーの物理 EMS へ配信し、物理 EMS は VPP が指定した時刻で打ち切る（VPP API から配信される取り消しには、物理 EMS 側の取り消しの時刻の下限を適用しない。物理 EMS API [§9.5.3](ems-openapi-v2.md#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）。そのため、全メンバーが同じ時刻に打ち切られる。再試行などで配信が遅れ、届いた時点でこの時刻を過ぎている場合、当該メンバーは届いた時点を分単位に切り上げた時刻から打ち切られる（VPP スケジュールの `end_time` より遅れる）。メンバーの登録・削除に伴う取り消し（[§4.2](#42-post-members登録) / [§4.4](#44-delete-membersems_id削除)）も同じ時刻の決め方とし、VPP が配信する時間帯指定の DELETE の `end_time` にも同じ上限（現在時刻 + 90 日 + 24 時間）を使う（+90 日をまたぐスケジュールの後ろの部分を残さない）。上書き POST や実行時の再評価に伴う打ち切り（[§6.14.2](#6142-配信されないメンバーの既存スケジュール)・[§6.9](#69-配分が-0-のメンバー)）は取り消しではなく、開始時刻は VPP が指定する（新しい指令の `start_time`。再評価に伴う DELETE では、再配信と同じく、配信する時点を分単位に切り上げた時刻（分の境界ちょうどの場合は、その翌分））。

**スケジュール指定**（`schedule_id`）:

| 対象のスケジュール | 動作 | `affected_schedules[].action` |
|------|------|------|
| `start_time` が取り消しの時刻以降（開始前）| スケジュールごと削除 | `deleted` |
| 取り消しの時刻が `start_time` より後で `end_time` より前（実行中・開始直前）| 打ち切り。`end_time` を取り消しの時刻に短縮し、`schedule_id` は継承する（実行済みの部分は残る）。`cancelled_at` に取り消しの受付時刻を設定する（打ち切り済みのスケジュールを再度打ち切った場合は、最後の取り消しの受付時刻） | `split` |
| `end_time` が取り消しの時刻以前（取り消しの時刻までに終了する。完了済みを含む）で、取り消しをしていない | 409 `schedule_not_deletable` | - |
| 取り消してから 24 時間以内の再送（DELETE で打ち切られ（`cancelled_at` が非 null）、`end_time` が取り消しの時刻以前のスケジュール。または DELETE で削除した `schedule_id`）| **再送**として 200 を返す（何も変更しない）。`affected_schedules` と `members` は空配列。24 時間（`Idempotency-Key` の保持期間と同じ）を過ぎた後は、打ち切り済みのスケジュールは 409、削除した `schedule_id` は 404 | -（空配列）|

**時間帯指定**（`start_time` / `end_time`）: 指定した時間帯にかかる VPP スケジュールを、後勝ちルールの分割（[§6.14](#614-上書き後勝ちルール)、物理 EMS API [§9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール)）と同じ切り出しで削除・短縮・分割する。後勝ちルールで分割され複数の `schedule_id` にまたがった指令をまとめて取り消す場合に使う。

| 対象のスケジュール | 動作 | `affected_schedules[].action` |
|------|------|------|
| 時間帯に完全に含まれる | 削除 | `deleted` |
| 前の部分だけが残る | `end_time` を短縮（`schedule_id` を継承、`cancelled_at` を設定）| `split` |
| 後ろの部分だけが残る | `start_time` を後ろへ移動（`schedule_id` を継承）| `split` |
| 時間帯が中間をくり抜く | 前の部分は `schedule_id` を継承（`cancelled_at` を設定）、後ろの部分は新規 `schedule_id` を発番 | `split` + `created` |

時間帯にかかる VPP スケジュールがない場合は、200 で `affected_schedules` は空配列とする（404 にしない）。

**配下メンバーへの連動**:

- VPP は、取り消した VPP スケジュール（の取り消した部分）から配信した配下メンバーの物理 EMS 上の個別スケジュールを、物理 EMS API の DELETE（取り消した時間帯を指定した時間帯指定）で取り消す（開始前は削除、実行中は打ち切り）。メンバーの物理 EMS 上のスケジュールは VPP が配信したものだけのため（[§1](#1-概要)）、ほかのスケジュールを巻き込むことはない
- 対象は、当該 VPP スケジュールから配信したスケジュールが物理 EMS 上にある全メンバー。`in_service` 状態・`allocation_weight`・メンバー種別を問わない。物理 EMS に登録していないメンバー（スキップされ、実行時の再評価でも配信されていないメンバー）は対象外（レスポンスの `members[]` にも含めない）。例外として、POST 時の配信が、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）で `failed` になったメンバー（[§6.12.4](#6124-拒否失敗したメンバー) の (a)、[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）と、実行時の再評価での最初の配信が、再試行しても配信できない失敗で `failed` になったメンバー（同 (c)）は、物理 EMS に登録が残っている可能性があるため、当該時間帯の DELETE を再試行中かどうかにかかわらず、全員を対象に入れる（時間帯指定の DELETE は対象がなくても 200 なので害がなく、遅れて届いた POST の登録も取り消せる）。POST 時の配信で、再試行の遅れにより残りが 1 分未満となって登録しなかった `failed` のメンバー（POST 時の DELETE は、取り消す時間帯が残らないため配信していない。[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）も、前の試行が物理 EMS に登録されている可能性があるので、対象に入れる（取り消しの時刻が `end_time` より前であれば、時間帯指定の DELETE が届く）
- **実行済みの部分は削除できない。** 完了済みのスケジュールと、打ち切りまでの部分のうち、実行済みの部分は、DELETE でも上書き POST でも削除・変更されず、履歴として §7.1 の一覧で取得できる（過去 30 日）。削除されるのは、未実行のスケジュール（実行中のスケジュールは未実行の部分）だけである
- 取り消した後、各物理 EMS は、その時刻から実行されるスケジュールがなければ指令のない状態に移行する。consumer 単機メンバーの DR 指示、`multi_component` メンバーへの `negawatt-spot` の指令も同じ方法で取り消す（`member_baselines[]` の指定は不要）
- メンバーの物理 EMS へ取り消しが届かなくても（通信断・タイムアウト・5xx。401 / 403 / 404 / 409 / 429 / 498 の応答も同じ扱い。[§6.6.1](#661-物理-ems-の応答と-vpp-の扱い)）、VPP の DELETE は 200 とし、VPP スケジュールは取り消し済みとする。当該メンバーはレスポンスで `members[].cancel_status: pending` とし、**VPP が、最初に決めた時間帯（取り消しの時刻から）のまま、取り消しが届くまで 60 秒周期で再試行する**（クライアントは DELETE を再送しない）。再試行で届いた時点で取り消しの時刻を過ぎている場合、当該メンバーは届いた時点を分単位に切り上げた時刻から打ち切られる（上記「取り消しの時刻」）。再試行は、取り消しが届いた時点、取り消す時間帯の全体が、当該メンバーへ配信された新しい指令で覆われた時点（新しい指令が後勝ちルールで上書き済みのため。一部だけ覆われた場合は、覆われていない部分の再試行を続ける）、取り消す時間帯の終了時刻を過ぎた時点（取り消す対象が残っていないため。届いた時点で残りが 1 分未満の場合も同じ）、当該メンバーが VPP から削除された時点（削除時の取り消しが同じ範囲を取り消すため。[§4.4](#44-delete-membersems_id削除)）で終える
- 再試行の結果の確認方法は、取り消し後の VPP スケジュールの状態による
    - **打ち切られたスケジュール**（`end_time` を短縮。`cancelled_at` が非 `null`）: [§7.1](#71-get-controlactive_powerschedules一覧取得) の一覧の `members[].cancel_status` で確認する
    - **スケジュールごと削除された場合**（一覧に残らない）: VPP `/status/details` の当該メンバーの `active_sku` / `active_power.dispatched_delta_kw`、または物理 EMS API の `GET /control/active_power/schedules`（スケジュールの参照）で確認する
    - **時間帯指定で後ろの部分だけが残ったスケジュール**（`start_time` を後ろへ移動。中間をくり抜いた場合の、新規 `schedule_id` の後ろの部分も同じ）: 一覧に残るが、`cancelled_at` は `null` で、`members[].cancel_status` も `null` となる（`cancel_status` は打ち切られたスケジュールだけに返す）。未達のメンバーがあることは DELETE のレスポンスの `members[].cancel_status: pending` で分かり、その後の結果は、スケジュールごと削除された場合と同じ方法で確認する

### レスポンスボディ

| 項目名 | 型 | 説明 |
|--------|------|------|
| `vpp_id` | string | VPP識別子 |
| `message` | string | 結果メッセージ |
| `schedule_id` | string | 取り消した VPP スケジュール識別子（スケジュール指定の場合のみ）|
| `affected_schedules` | array | 取り消しの影響を受けた VPP スケジュールの一覧。`schedule_id` / `action`（`deleted` / `split` / `created`）/ `start_time` / `end_time`（取り消し後の値。`deleted` は削除前の値）。[§6.17](#617-レスポンス項目定義) のレスポンスと同じ形式。DELETE のレスポンスでは省略せず、影響を受けたスケジュールがない場合は空配列を返す |
| `members` | array | 取り消しの対象となったメンバーの一覧（対象のメンバーがなければ空配列）|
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
| **404** | 指定した`vpp_id`が存在しない（`vpp_not_found`）|
| **404** | 指定したスケジュールIDが存在しない（`schedule_not_found`。DELETE で削除してから 24 時間以内の `schedule_id` の再送は 200）|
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
  "end_time": "2026-04-04T03:00:00Z",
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
| `request_id` | string\|null | - | リクエスト識別子（リクエストで省略時は `null`）|
| `start_time` | string | - | 取得開始時刻（ISO 8601形式） |
| `end_time` | string | - | 取得終了時刻（ISO 8601形式） |
| `interval_seconds` | integer | 秒 | データ間隔 |
| `data` | array | - | 履歴データ配列 |
| `timestamp` | string | - | API応答時刻（ISO 8601形式） |

**data配列要素**（top-level 集計値 + `members[]` 構造、物理 EMS API [§9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) と同一フィールド名）:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `timestamp` | string | - | レコード時刻（ISO 8601形式） |
| `current_kw` | number | kW | 配下 `in_service` メンバーの `current_kw` 稼働中合算（`in_service` で `current_kw` が `null` でないメンバーだけを合算する。一部のメンバーだけ計測欠損のレコードでは、そのメンバーを `current_kw` / `baseline_kw` / `delta_kw` の 3 つすべての合算から除く）|
| `baseline_kw` | number | kW | 配下 `in_service` メンバーの `baseline_kw` 稼働中合算（`current_kw` と同じく、`in_service` で `current_kw` が `null` でないメンバーだけを合算する）|
| `delta_kw` | number | kW | 配下 `in_service` メンバーの `delta_kw` 稼働中合算（`current_kw` と同じく、`in_service` で `current_kw` が `null` でないメンバーだけを合算する。そのため、`delta_kw = current_kw − baseline_kw` が成り立ち、`null` にならない）|
| `dispatched_delta_kw` | number\|null | kW | 配下 `in_service` メンバーの `dispatched_delta_kw` 合算（`null` は除外、全 `null` なら本フィールドも `null`、FCR のみ実行中 / 実行中のスケジュールがない時は `null`）。各メンバーの値は、待機指令と、応動量 0 の指令（`delta_kw: 0.0`）の実行中は `0` |
| `fcr_response_kw` | number\|null | kW | 配下 `in_service` メンバーの `fcr_response_kw` 合算（`null` は除外。全稼働中メンバーが `null` なら `null`。いずれかの稼働中メンバーで FCR を含む指令の実行中は `active_sku` によらず非null）|
| `compound_breakdown` | object\|null | kW | VPP レベルの複合商品の約定量の内訳（メンバーの `compound_breakdown` 合算。按分時の丸めと、内訳を付けなかったメンバーの分だけ、リクエストの値と一致しないことがある。いずれかのメンバーで `compound` の指令の実行中で、内訳を渡したメンバーがある場合のみ非 null（`active_sku` によらない。内訳を渡したメンバーが 1 つもない場合は `null`））|
| `active_sku` | string\|null | - | VPP レベル応動 SKU（`in_service` メンバーのうち `active_sku` が `null` のメンバーを除いて判定する。非 `null` のメンバーの値がすべて同じならその値、異なれば `"mixed"`、全メンバー `null`（非応動時）なら `null`。**複合応動中は `"compound"`**。[§5](#5-リアルタイム状態取得-status-statusdetails) と同じ）|
| `members` | array | - | メンバー別データ（`actual_frequency` 等の系統状態フィールドはメンバー側のみ）|

**data[].members配列要素**:

凡例: **✓** = 必ず返却 / **–** = 返却しない（または常に `null`）/ **△** = 条件付き返却（説明欄参照）。`multi_component` 列はサイトレベル値（component 個別値はデフォルトでは返却せず、リクエストで `include_components: true` を指定した場合のみ `members[].components[]` に格納して返却）

| 項目名 | 型 | 単位 | battery | generator | consumer | multi_component | 説明 |
|--------|------|------|:-:|:-:|:-:|:-:|------|
| `ems_id` | string | - | ✓ | ✓ | ✓ | ✓ | 物理 EMS識別子 |
| `current_kw` | number\|null | kW | ✓ | ✓ | ✓ | ✓ | **連系点絶対電力**（実測、受電+/送電-。そのメンバーだけが計測欠損のタイムスタンプでは `null`）。物理 EMS API の `current_kw` と同義 |
| `baseline_kw` | number | kW | ✓ | ✓ | ✓ | ✓ | ベースライン電力値（存在しない場合は0.0として扱う）|
| `delta_kw` | number\|null | kW | ✓ | ✓ | ✓ | ✓ | **実測差分** = `current_kw - baseline_kw`（FCR 応動中も値を返す。計測欠損時は `null`）。物理 EMS API [§4.2](ems-openapi-v2.md#42-電力フィールドの関係式) の `delta_kw` と同義 |
| `dispatched_delta_kw` | number\|null | kW | ✓ | ✓ | ✓ | ✓ | **その時点で実行中のスケジュールから配信されていた指令Δ電力**（時系列達成度分析用）。実行中のスケジュールがない時刻・FCR のみ実行中は `null`、待機指令と、応動量 0 の指令（`delta_kw: 0.0`）の実行中は `0`、`status: 9`（out of service）の間は、待機指令の実行中でも `null`。`delta_kw / dispatched_delta_kw` で時系列達成度を算出可能。物理 EMS API [§9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) と同値 |
| `fcr_response_kw` | number\|null | kW | △ | △ | △ | △ | FCR 応動可能量（双方向幅、絶対値）。FCR を含む指令の実行中に非null（`status: 9` の間は `null`。物理 EMS API [§9.2.2](ems-openapi-v2.md#922-statusdetails-詳細)）、`/specifications.fcr_capable: true` のみ意味を持つ |
| `compound_breakdown` | object\|null | kW | △ | △ | △ | △ | その時点で当該メンバーに配信されていた複合商品の約定量の内訳（登録時にクライアント指定があった場合のみ）。キー: `fcr_response_kw` / `s-frr` / `frr` / `rr`。`compound` の指令の実行中のみ非 null（[ems-openapi-v2.md §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|
| `output_control_limit` | integer\|null | % | ✓ | ✓ | – | ✓ | 出力制御上限。consumer は `null` |
| `soc` | number\|null | % | ✓ | – | – | – | 現在 SOC（`multi_component` サイトレベルでは集約値を返さず、必要なら `include_components: true` で battery component の `soc` を取得）|
| `active_sku` | string\|null | - | ✓ | ✓ | ✓ | ✓ | 応動中SKU。非応動時・`status: 9` の間は `null`、**複合応動中は `"compound"`**|
| `dr_active` | integer\|null | - | – | – | ✓ | △ | DR削減モード実行状態（0/1）。`multi_component`: consumer component を含む場合のみ意味を持つ |
| `dr_target_reduction_kw` | number\|null | kW | – | – | △ | △ | DR指令削減量。非応動時 `null`、`multi_component`: 同上 |
| `dr_actual_reduction_kw` | number\|null | kW | – | – | △ | △ | DR実履行量 = `baseline_kw - current_kw`。非応動時 `null`、`multi_component`: 同上 |
| `irradiance_w_m2` | number\|null | W/m² | – | △ | – | △ | 日射強度（PV のみ、任意。`multi_component` では generator component が PV の場合に集約値）|
| `actual_frequency` | number\|null | Hz | ✓ | ✓ | ✓ | ✓ | 系統周波数（周波数を計測していないメンバー・取得できなかった時刻では `null`。物理 EMS API §9.7 と同じ）|
| `components` | array | - | – | – | – | △ | **`include_components: true` 指定時のみ**返却。各要素は物理 EMS API [§9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) の `components[]` と同一定義（`component_id` / `component_type` / `current_kw` / `delta_kw` / `baseline_kw` / `soc` / `irradiance_w_m2` / `output_control_limit` 等のサブセット。VPP では、そのメンバーだけ計測欠損のタイムスタンプで `current_kw` が `null` になり得る。メンバーの値はあるが、一部の component だけ計測欠損の場合は、その component の `current_kw` / `delta_kw` が `null`（物理 EMS API §9.7 と同じ））。蓄電池の充放電電力・PV の発電電力の監視は本フィールドの `current_kw`（受電+/送電-）で取得できる |

> **静的属性は本 API で返却しない**: `resource_type` / `label` 等のメンバー登録情報や `/specifications` 由来の静的属性（`fcr_capable` / `dr_capable` / `voltage_class` / `measurement_point` 等）はメンバーごとの**履歴サンプル**には含めない（時系列の各サンプルで同じ値を繰り返さないため）。クライアントは VPP `/members` または物理 EMS API [`/specifications`](ems-openapi-v2.md#93-仕様情報-specifications) で取得・キャッシュし、`ems_id` で突合する運用前提。

**データ取得ルール**:

- データが存在しないタイムスタンプは `data[]` に含まれない（null 埋め・0 埋めなし）
- 当該時間帯にVPPに未登録だったEMSは `members` に含まれない
- `in_service` の全メンバーが計測欠損（通信断等）のタイムスタンプと、`in_service` のメンバーがないタイムスタンプも `data[]` に含まれない（VPP 集計の `current_kw` / `baseline_kw` / `delta_kw` は `null` にならない。一部のメンバーだけが欠損の場合は、そのメンバーの `current_kw` / `delta_kw` が `null` で、VPP 集計の `current_kw` / `baseline_kw` / `delta_kw` の合算からそのメンバーを除く）
- この条件に当たらないタイムスタンプでは、`out_of_service` だったメンバーも、計測値が存在する場合は `members` に含まれる

> **アグリゲーター側の実装注意**: `data[]` のタイムスタンプは連続することが保証されない。返却されたタイムスタンプが `interval_seconds` 間隔で飛んでいる場合は、その区間のデータが欠損していると判断すること。欠損補完（前値保持・線形補間など）が必要な場合はアグリゲーター側で実施する。

**時系列ポイント数上限**: 44,640（時系列ポイント数 = `ceil((end_time - start_time) / interval_seconds)`。`data[]` の長さの上限。計測欠損のタイムスタンプは含めないため）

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
| **400** | パラメータ不正（`start_time` > `end_time`、`interval_seconds` が `1` / `60` / `1800` / `3600` / `86400` 以外 等。`invalid_parameter`）|
| **410** | 取得期間が31日を超過（`period_too_long`）|
| **410** | 時系列ポイント数が44,640を超過、または複合上限（ポイント数 × 取得対象メンバー数 > 446,400）を超過（`data_points_exceeded`）|
| **404** | 指定した`vpp_id`が存在しない（`vpp_not_found`）|
| **404** | 指定した`start_time`以前のデータが保管期間（60日）外で存在しない（`data_not_available`）|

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
  "end_time": "2026-05-01T00:00:00Z"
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

**集計整合性**: 省略時（期間全体 1 レコード）の各 kWh フィールド値 = `interval_seconds` 指定時の `Σ data[]`（イベント系を除く）。ただし、kWh の値はレコードごとに小数第 1 位に丸めるため、省略時の値と `Σ data[]` は丸めの分だけずれることがある（全 kWh フィールド共通。物理 EMS API [§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) と同じ）。計測欠損・`out_of_service` 時間帯は 0 として集計されるため、`data[]` は欠損レコードのスキップなく全区間分を返却する（§8.1 の欠損スキップ方式とは異なる）。なお、DR 履行量（`dr_delivered_kwh`）だけは例外で、計測欠損の時間帯と `status: 9` の時間帯を集計から除く（受電量を 0 とみなして履行量を算定しない。下の「データ取得ルール」）。実行時点で `/baseline` が未登録のスロットも DR 履行量の集計から除く。`start_time` が 30 分境界でない取得では、`dr_delivered_kwh` の `Σ data[]` が省略時の値と一致しないことがある（物理 EMS API [§9.6.5](ems-openapi-v2.md#965-dr-履行評価への接続)）。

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
| `request_id` | string\|null | - | リクエスト識別子（リクエストで省略時は `null`）|
| `start_time` | string | - | 取得開始時刻（ISO 8601形式） |
| `end_time` | string | - | 取得終了時刻（ISO 8601形式） |
| `interval_seconds` | integer | 秒 | リクエストで指定した場合のみ返却（指定値のエコーバック。省略時は非返却）|
| イベント系サマリ | - | - | `dr_dispatched_count` / `dr_total_dispatched_minutes` を top-level に直接配置（期間サマリ、下表参照）|
| `data` | array | - | **常に返却**。省略時は期間全体 1 レコード、`interval_seconds` 指定時は集計粒度別の複数レコード（各要素 = 集計区間 + kWh 系集計値 + `members[]`、[前述](#レスポンス構造data-統一) 参照）|
| `members` | array | - | `data[]` 各レコード内に配置（メンバー別の当該区間集計値）|
| `timestamp` | string | - | API応答時刻（ISO 8601形式） |

**集計値フィールド**（全メンバーの合計。`status: 9` の時間帯の電力量は 0 として集計するので、配下メンバーの稼働中合算と同じ値。下の「データ取得ルール」。物理 EMS API [§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) と同一フィールド名。kWh 系は `data[]` 各レコード内、イベント系 2 フィールド（`dr_dispatched_count` / `dr_total_dispatched_minutes`）のみ top-level に配置）:

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `import_kwh` | number | kWh | 全メンバーの受電量合計 |
| `export_kwh` | number | kWh | 全メンバーの送電量合計 |
| `self_consumed_kwh` | number | kWh | 全メンバーの自家消費量合計（`multi_component` メンバーの値を加算）|
| `dr_delivered_kwh` | number | kWh | 全メンバーの DR 履行量合計（consumer / consumer component を含む `multi_component` のみ加算。メンバーの値の合算で、メンバーの値は 30 分コマごとに計算した合計。計測欠損と `status: 9` の時間帯、`/baseline` が未登録のスロットは集計から除く。下の「データ取得ルール」）|
| `dr_dispatched_count` | integer | - | VPP全体の DR 発動回数（メンバー別の和ではなく、**VPP 全体で DR を実行していた、ひと続きの時間の数**）。物理 EMS API と同じく、切れ目なく続く DR の指令は 1 回と数える。VPP では、DR の対象メンバーが 1 台以上、DR を実行している時間が続いている間を 1 回と数える。VPP の指令を後勝ちの上書き POST で切れ目なく差し替えた場合と、分割で `schedule_id` が分かれた場合も 1 回（前の指令の `end_time` と次の指令の `start_time` が同じ時刻なら連続）。実行時の再評価の再配信で物理 EMS 上のスケジュールが分かれても 1 回と数える（[§6.12](#612-実行時の再評価)）。切れ目（どの対象メンバーも DR を実行していない時間）があれば別の回と数える。メンバーごとの DR を実行している時間は、物理 EMS API §9.6.5 の DR 発動時間帯で判定する（サイトの `status: 9` の時間、consumer 単機サイトの FCR だけの指令の時間、`multi_component` メンバーの `negawatt-spot` 以外の SKU の指令で consumer component の `dr_active` が 0 の時間、`multi_component` メンバーの `negawatt-spot` の指令で、全 component が `skipped_incompatible` の時間は、DR を実行していない時間）。1 台が停止しても、ほかの対象メンバーが DR を実行していれば切れ目にならない。打ち切った指令も 1 回と数え、開始前に取り消した指令と応動量 0 の指令（`delta_kw: 0.0`）は数えない。`ems_ids` で絞り込んだ場合は、絞り込んだメンバーの 1 台以上が DR を実行している時間が続いている間を 1 回と数える。`status: 9` で実行されなかった指令と、FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は数えない。該当するメンバーがない場合も省略せず 0 を返す |
| `dr_total_dispatched_minutes` | integer | 分 | 全メンバーの DR 発動合計時間の合計（メンバーの値の和。打ち切った指令は実行した時間。consumer / consumer component を含む `multi_component` のみ加算。複数メンバー同時応動時はそれぞれ加算）。該当するメンバーがない場合も省略せず 0 を返す。メンバーの値は、DR 指示を実行した時間を秒で合計し、60 で割って切り捨てた値で、サイトの `status: 9` の時間を除く（物理 EMS API §9.8）|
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
- **DR 履行量（`dr_delivered_kwh`）の例外**: 計測欠損の時間帯と `status: 9` の時間帯は、DR 履行量の集計から除く（0 として集計しない）。メンバーの DR 履行量は、30 分コマごとに、そのコマで DR 指示を実行した時間（複数のスケジュールに分かれていても合計する）について `max(0, baseline_kw × 時間 − その時間の受電量)` を計算した合計である（期間全体で 1 回の `max(0, ·)` ではない。実行時点で `/baseline` が未登録のスロットは除く。物理 EMS API [§9.6.5](ems-openapi-v2.md#965-dr-履行評価への接続)・[§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy) と同じ）。VPP の `dr_delivered_kwh`（`data[]` 各レコードの集計値）は、メンバーの値の合算である
- `data[]` レコード内集計値・top-level イベント系サマリの各フィールドは当該フィールドが存在するメンバーのみを合算（例：`dr_delivered_kwh` は consumer / consumer component を含む `multi_component` のみ）
- **該当するメンバーがないフィールドは返さない**（kWh 系の集計値。例: 取得対象に `multi_component` メンバーがなければ `self_consumed_kwh` を、consumer / consumer component を含む `multi_component` メンバーがなければ `dr_delivered_kwh` を省略する。0 では返さない）。`import_kwh` / `export_kwh` は全種別が対象のため常に返す。**回数・時間のカウンタ（`dr_dispatched_count` / `dr_total_dispatched_minutes`）は、該当するメンバーがなくても 0 を返す**（上の `interval_seconds` 指定時のレスポンス例を参照）

### エラーレスポンス

| コード | 説明 |
|--------|------|
| **400** | パラメータ不正（`start_time` > `end_time`、`interval_seconds` が `1800` / `3600` / `86400` 以外 等。`invalid_parameter`）|
| **410** | 取得期間が31日を超過（`period_too_long`）|
| **410** | 複合上限超過（時系列レコード数 × 取得対象メンバー数 > 44,640。省略時はレコード数 1 のため実質 `interval_seconds` 指定時のみ発生。`data_points_exceeded`）|
| **404** | 指定した`vpp_id`が存在しない（`vpp_not_found`）|
| **404** | 指定した`start_time`以前のデータが保管期間（12か月）外で存在しない（`data_not_available`）|

---

## 9. エラーコード体系

> 同一時間帯のスケジュールが既に存在する場合は**上書き**（200 OK。エラーにならない）。`schedule_id` は同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯が完全一致する場合のみ既存のものを引き継ぐ（それ以外は `affected_schedules` 参照、[§6.14](#614-上書き後勝ちルール)）

> **VPP / 物理 EMS の error_type 統一**: VPP API の error_type は物理 EMS API ([EMS §11](ems-openapi-v2.md#11-エラーコード体系)) と完全に同じ名前を使用する（例: `delta_kw_required` / `fcr_response_kw_required` / `compound_breakdown_max_mismatch` 等）。**呼び出した URL の `/v1/vpp/...` か `/v2/ems/...` でコンテキストを判別**すること（VPP 由来エラーは VPP リクエストパラメータに対する違反、EMS 由来エラーは個別 EMS への配信時違反）。クライアントは両 API のエラーハンドラを共通化できる。

### HTTPコード一覧

| コード | 説明 | 対象API | error_type |
|--------|------|---------|-----------|
| **400** | パラメータ不正（形式・範囲・バリデーション。例: `type: "immediate"`・`duration_minutes` の指定、`site_kw` の指定、`compound_breakdown` がオブジェクトでない、`compound_breakdown` の値の型（数値以外）・範囲（±999999.9 を超える）・小数の桁の不正、`allocation_weight`・`label` の範囲外、`start_time` / `end_time` の範囲外・秒以下が 0 でない時刻、スケジュール一覧の `start_time_from` が `start_time_to` より後、DELETE で `schedule_id` と時間帯を両方指定または両方省略、`Idempotency-Key` の形式不正） | 4.2, 4.3, 6, 7.1, 7.2, 8.1, 8.2 | `invalid_parameter` |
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
| **400** | `compound_breakdown` のキーが `fcr_response_kw` / `s-frr` / `frr` / `rr` 以外、またはキー数 < 2（一次と FCR 以外の 1 商品だけの複合で、内訳に `fcr_response_kw` キーを含めない場合を含む）| 6 | `compound_breakdown_invalid_key` |
| **400** | `compound_breakdown.fcr_response_kw` が 0 以下、または `compound_breakdown.{s-frr, frr, rr}` の符号が互いに不一致、または値が 0 | 6 | `compound_breakdown_sign_mismatch` |
| **400** | `compound_breakdown.fcr_response_kw` がトップレベル `fcr_response_kw` と不一致（トップレベルが未指定の場合を含む。内訳の値が 0 以下の場合は、`compound_breakdown_sign_mismatch` を先に返す）| 6 | `compound_breakdown_max_mismatch` |
| **400** | `sku` が `s-frr` / `frr` / `rr` / `rr-fit` 以外で `contracted_kw` 指定 | 6 | `contracted_kw_not_allowed` |
| **400** | `contracted_kw` が 0 | 6 | `contracted_kw_must_be_nonzero` |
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
| **409** | `Idempotency-Key` 内容不一致（同一キー＋異なるリクエスト本文）、または同じキーのリクエストの処理中に届いた同じキーのリクエスト（[§6.15](#615-冪等性idempotency-key)）| 6 | `idempotency_conflict` |
| **429** | レートリミット超過（参照系 1000回 / 制御系 200回 / 時間） | 全般 | `rate_limit_exceeded` |
| **498** | Access Token 期限切れ（`/auth/refresh` では Refresh Token の期限切れ・無効化）| 全般 | `token_expired` |
| **503** | 分配可能メンバーなし（POST 時点で、全員`out_of_service`または`allocation_weight=0`。FCR・FCR を含む `compound` の時は `fcr_capable: true` かつ `in_service` かつ `allocation_weight>0` のメンバーが0台。待機指令を除く。リクエストの検証（400）の後に判定する） | 6 | `no_dispatchable_members` |
| **503** | メンバーの登録・削除時、物理 EMS 上のスケジュールの取り消しに失敗（通信断・タイムアウト・5xx、または物理 EMS の 400 / 422 以外の 4xx（401 / 403 / 404 / 409 / 429 / 498）。最大 3 回再試行後。メンバーは登録・削除されない。削除時の EMS ID 不存在の 404 は、取り消す対象がないものとして削除を完了する。[§4.4](#44-delete-membersems_id削除)）| 4.2, 4.4 | `member_cancel_failed` |
| **503** | システム異常（一時的に処理できない。時間をおいて再送する）| 全般（`/auth/refresh` を含む）| - |

### エラーオブジェクト共通項目

物理 EMS API [§11 エラーオブジェクト共通項目](ems-openapi-v2.md#11-エラーコード体系) と同形式。トップレベルの `ems_id` の代わりに `vpp_id` を使用。下表は `error` オブジェクトの中の項目。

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

いずれも `error` オブジェクトの中の項目（[§4.2](#42-post-members登録) の 409 の例の `error.ems_id` を参照。OpenAPI YAML も同じ）。

| 項目名 | 型 | 適用コード | 説明 |
|--------|------|:---------:|------|
| `ems_id` | string | 400, 404, 409, 503（メンバー系）| 対象物理 EMS識別子（`error.ems_id`）|
| `schedule_id` | string | 404, 409（スケジュール系）| 対象スケジュール識別子 |
| `start_time` / `end_time` / `current_time` | string | 409（`schedule_not_deletable`）| 対象スケジュールの開始・終了時刻と、判定に用いたサーバー時刻 |
| `idempotency_key` | string | 409（冪等性競合）| 競合した冪等性キー |
| `expires_at` | string | 401, 498 | トークン有効期限 |
| `limit` | integer | 429 | レートリミット上限値（参照系 1000 / 制御系 200）|
| `remaining` | integer | 429 | 残りリクエスト数 |
| `reset_time` | string | 429 | レートリミットリセット時刻（ISO 8601）|
| `retry_after` | integer | 429, 503 | 再試行までの推奨待機秒数 |

### VPP共通エラーレスポンス形式

物理 EMS APIと同形式。トップレベルの `ems_id` の代わりに `vpp_id` を使用:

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
| `delta_kw` | -999999.9 | 999999.9 | kW | 配下 EMS 合計の利用可能電力は登録時にチェックしない（応動可能量を超える分は余裕のあるメンバーへ再按分し、最終残余を `uncovered_kw` に積算。[§6.7.4](#674-応動可能量によるクリップと再按分)）。0 も指定できる（市場応札 SKU では応動量 0 の指令、`sku: null` では待機指令。[§6.8](#68-応動量-0-の指令)・[§6.5](#65-待機指令の配信)）。**小数第 1 位まで指定可** |
| `fcr_response_kw` | 0 より大きい | 999999.9 | kW | 双方向幅、絶対値（0 以下は 400 `fcr_response_kw_must_be_positive`）。配下 `fcr_capable: true` メンバー合計の応動可能量を超過した分はクリップされ、`sku: "fcr"` では `uncovered_kw`（正値）に積算（FCR を含む `compound` の `uncovered_kw` は ΔkW 部分の不足量、[§6.11.2](#6112-fcr-の場合)。分配できる `fcr_capable: true` メンバーが 0 台の場合は 503、[§6.11.3](#6113-分配可能メンバーがない場合)）。**小数第 1 位まで指定可** |
| `compound_breakdown` | - | - | - | 任意（`sku: "compound"` 時のみ）。ΔkW 約定量の内訳のオブジェクト、キーは `fcr_response_kw` / `s-frr` / `frr` / `rr` の 2 つ以上の組み合わせ。`fcr_response_kw` は 0 より大きい値、その他は 0 以外で互いに同符号（`delta_kw` の符号とは独立）。`\|delta_kw\|` との大小は検証しない（`fcr_response_kw` も `\|delta_kw\|` を超えてよい）|
| `contracted_kw` | -999999.9 | 999999.9（0 を除く）| kW | 任意（`sku` が `s-frr` / `frr` / `rr` / `rr-fit` の場合のみ）。VPP 全体の ΔkW 約定量。符号で約定の方向を示す（`delta_kw` の符号とは独立）。`\|delta_kw\|` との大小は検証しない。小数第 1 位まで |
| `start_time` / `end_time` | - | - | - | `start_time` は現在時刻+1分〜+90日、`end_time` は `start_time`+1分〜+24時間。1 分単位 |
| 時間帯指定 DELETE の `start_time` / `end_time`（[§7.2](#72-delete-controlactive_powerschedules削除)）| - | - | - | `start_time` は任意（省略時、または取り消しの時刻より前の場合は、取り消しの時刻から）。`end_time` は取り消しの時刻（受付時刻+1分を分単位に切り上げた時刻）より後、現在時刻 + 90 日 + 24 時間 以前。1 分単位。範囲外は 400 `invalid_parameter` |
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
| メンバー数（VPP全体） | 0 | 100 | 台 | 上限は 100 台。メンバーが 0 台の VPP も有効（`status` は 9、[§5](#5-リアルタイム状態取得-status-statusdetails)）|

---

## 11. 市場別利用フロー（参考）

### 早見表（約定時と当日にアグリゲーターが送る指令）

どの市場でも、アグリゲーターは `POST /control/active_power`（`type: "schedule"`）で指令を登録し、VPP が各物理 EMS へ按分して配信する（各メンバーの `baseline_kw` は `member_baselines` で渡す。[§6.3](#63-リクエストパラメータ定義)）。市場によって違うのは、約定時に登録する内容と、当日に上書きするかどうかである。

| 市場 | `sku` | 約定時に登録する内容 | 当日（TSO の指令を受けたときなど）| 詳細 |
|------|-------|---------------------|----------------------------------|------|
| JEPX スポット市場 | `jepx-da` | 約定結果を、コマごとの計画として登録する（`delta_kw` = 約定量）| TSO の指令はない。変更しない | [A](#a-jepx利用フロースポット市場時間前市場) |
| JEPX 時間前市場 | `jepx-ttv` | 同上（既存の計画を上書き、または新規に登録）| TSO の指令はない。時間前市場の約定のたびに上書きする | [A](#a-jepx利用フロースポット市場時間前市場) |
| 一次調整力 | `fcr` | 約定量を `fcr_response_kw` で登録する | 指令はない。各物理 EMS が周波数偏差を検知して自動で応動する | [B-1](#b-1-一次調整力fcr) |
| 二次調整力②・三次調整力①・三次調整力② | `frr` / `rr` / `rr-fit` | 提供期間を、暫定スケジュール（`delta_kw: 0.0`）として登録する。約定量は `contracted_kw` で渡せる（任意）| TSO の指令を受けるたびに、指令値を `delta_kw` に指定して上書きする（`start_time` = 指令の到達時刻、`end_time` = 提供期間の終了時刻）| [B-2](#b-2-二次三次調整力s-frr--frr--rr--rr-fit) |
| 二次調整力① | `s-frr` | 約定の時間帯を登録する（`delta_kw: 0.0`。約定量は `contracted_kw` で渡せる）| LFC 信号を設備が専用線で直接受ける構成では、本 API での指令はない。アグリゲーターが二次調整力①の分を含む指令値を渡す構成では、指令値で上書きする | [B-2](#b-2-二次三次調整力s-frr--frr--rr--rr-fit) |
| 複合商品 | `compound` | 暫定スケジュール（`delta_kw: 0.0`）に、一次の約定量（`fcr_response_kw`。FCR を含む場合）と約定量の内訳（`compound_breakdown`。任意）を付けて登録する | FCR の分は自動で応動する。FCR 以外の商品の分は、TSO の指令を受けるたびに `delta_kw` を上書きする（`s-frr` の分は上の行と同じ）| [B-2](#b-2-二次三次調整力s-frr--frr--rr--rr-fit) |
| ネガワット・スポット市場（DR）| `negawatt-spot` | 削減量を `delta_kw`（負値）で登録する。基準値は、事前に各物理 EMS の `/baseline` へ登録しておく（[§1.2](#12-アグリゲーター向け推奨パターン)）| TSO の指令はない。変更があれば上書きする | [C](#c-ネガワットスポット市場利用フローdr) |

取り消しは、どの市場でも `DELETE /control/active_power/schedules` で行う（[§7.2](#72-delete-controlactive_powerschedules削除)）。実績は `POST /measurements/active_power`（瞬時電力）と `POST /measurements/energy`（電力量、DR 履行量）で取得する（[§8](#8-履歴-api)）。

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
    V->>E: 各物理 EMS へ按分して登録
    V-->>A: 200 OK（members）

    Note over J,A: 当日（時間前市場・1時間前まで）
    A->>J: 追加入札・修正
    J-->>A: 約定更新

    A->>V: POST /control/active_power（上書き）<br/>type=schedule, sku=jepx-ttv<br/>delta_kw=修正後の量
    V->>E: 各物理 EMS へ按分して登録（上書き）
    V-->>A: 200 OK

    Note over V,E: 実行時刻
    E->>E: 各物理 EMS が実行
    V->>E: 開始時刻と、メンバーの status の変化・削除があったときに再評価（配分が変わるメンバーへ再配信）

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
    V->>E: 各物理 EMS へ按分して登録
    V-->>A: 200 OK

    Note over E,G: 当日（自動応動）
    G-->>E: 系統周波数（物理信号）
    E->>E: 周波数偏差を検知し自動応動（リアルタイム指令不要）
    V->>E: 開始時刻と、メンバーの status の変化・削除があったときに再評価（配分が変わるメンバーへ再配信）

    Note over A,V: 事後報告（精算用）
    A->>V: POST /measurements/active_power
    V-->>A: 応動実績データ
```

#### B-2. 二次〜三次調整力（s-frr / frr / rr / rr-fit）

TSO の指令に基づく**指令型**（`s-frr` は LFC 型）。落札後に暫定スケジュールを登録し、TSO の指令を受けるたびに schedule を上書きする（二次調整力①（`s-frr`）の扱いは下の「二次調整力①の指令値」）。

- **指令値と約定量**: `delta_kw` は約定量ではなく指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値）で、落札量（ΔkW 約定量）は原則としてその上限（物理 EMS API [§10.5](ems-openapi-v2.md#105-二次三次調整力s-frr--frr--rr--rr-fit)）
- **二次調整力①の指令値**: `delta_kw` は、アグリゲーターが本 API で渡す、FCR 以外の商品に対する指令値である。二次調整力①の LFC 信号を、設備が専用線で TSO から直接受ける構成では、その分はアグリゲーターの指令値に含まれない（本 API の範囲外）。この場合、`sku: "s-frr"` の指令と、FCR 以外の商品が `s-frr` だけの `compound` の指令では、`delta_kw` は通常 0.0 のままになる（`frr` / `rr` を含む `compound` では、`frr` / `rr` に対する指令値を指定する）。アグリゲーターが二次調整力①の分を含む指令値を渡す場合は、`delta_kw` に含める。どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法による（取引規程別冊（複合約定）別表３）。約定量（`contracted_kw`、`compound_breakdown` の `s-frr`）には、どの場合も二次調整力①を含める（[§6.3](#63-リクエストパラメータ定義) の注記）
- **暫定スケジュール**: 指令を受けるまでの暫定スケジュールは `delta_kw: 0.0` で登録する
- **上書きの `start_time`**: 上書きの `start_time` は指令の到達時刻とする（物理 EMS は `start_time` から出力を変え始める。出力の変化に時間がかかるリソースと、三次調整力②の扱いは物理 EMS API §10.5）
- **逆向きの指令・約定量を上回る指令**: 約定の向きと逆向きの指令と、約定量の範囲を上回る指令（余力活用に関する契約）にも、`contracted_kw` / `compound_breakdown` を付けたまま登録できる
- **同じ SKU の複数約定**: 同じ SKU の複数約定は、約定量を合計して 1 つの指令として登録する（`fcr` は `fcr_response_kw` に合計を指定する。`compound` の複数約定の約定量の渡し方は規定しない）
- **二次調整力②と三次調整力①の同時約定**: 同じ提供期間の二次調整力②と三次調整力①の同時約定は複合商品なので、`compound` で登録する（約定量は合計ではなく最大値）
- **三次調整力②との同時約定**: 三次調整力②を二次調整力②・三次調整力①と同じ提供期間に約定して 1 本の指令にまとめる扱いは単独発電機だけで、リスト・パターンにはない（物理 EMS API §10.5）
- **配信と実行**: VPP は POST の時点で各物理 EMS へ按分して登録し（[§6.6](#66-物理-ems-への配信)）、`start_time` の時点と、実行中にメンバーの `status` の変化または削除があったときに、配分を計算し直す（[§6.12](#612-実行時の再評価)）

```mermaid
sequenceDiagram
    participant O as 需給調整市場
    participant T as TSO
    participant A as アグリゲーター
    participant V as VPP API
    participant E as 各物理 EMS

    Note over O,A: 前日（応札・落札）
    A->>O: 応札（商品・kW・時間帯）
    O-->>A: 落札通知

    Note over A,V: 落札後（暫定登録）
    A->>V: POST /control/active_power<br/>type=schedule, sku=s-frr|frr|rr|rr-fit<br/>delta_kw=0.0（暫定。指令を受けるまでは指令量 0）<br/>contracted_kw=落札量（任意）
    V->>E: 各物理 EMS へ按分して登録
    V-->>A: 200 OK

    Note over T,A: 当日（TSO の指令。提供期間中に複数回あり得る）
    T->>A: 指令（指令値・時間帯）
    A->>V: POST /control/active_power（上書き。s-frr は、アグリゲーターが二次調整力①の分を含む指令値を渡す場合のみ）<br/>type=schedule, sku=s-frr|frr|rr|rr-fit<br/>delta_kw=指令値<br/>contracted_kw=落札量（任意。暫定と同じ値を再指定）<br/>start_time=指令の到達時刻（出力の変化に時間がかかるリソースは、その分だけ前）<br/>end_time=提供期間の終了時刻
    V->>E: 各物理 EMS へ按分して登録（上書き）
    V-->>A: 200 OK

    Note over V,E: 実行時刻
    E->>E: 各物理 EMS が実行
    V->>E: 開始時刻と、メンバーの status の変化・削除があったときに再評価（配分が変わるメンバーへ再配信）

    Note over A,V: 事後報告（精算用）
    A->>V: POST /measurements/active_power
    V-->>A: 応動実績データ
```

**商品別API対応まとめ**:

| 商品 | `sku` | `type` | 当日更新 |
|------|-------|--------|---------|
| 一次調整力 | `fcr` | `schedule` | 落札後に約定量を schedule 登録。当日応動は自動（リアルタイム指令不要）|
| 二次調整力① | `s-frr` | `schedule` | 約定の時間帯を schedule で登録（約定量は `contracted_kw` で渡せる。任意。約定量には、どの場合も二次調整力①を含める）。LFC 信号を設備が専用線で TSO から直接受ける構成では、その分はアグリゲーターの指令値に含まれず（本 API の範囲外）、`delta_kw` は通常 0.0 のまま。アグリゲーターが二次調整力①の分を含む指令値を渡す場合は、`delta_kw` に含めて上書き。どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法による（取引規程別冊（複合約定）別表３。[§6.3](#63-リクエストパラメータ定義) の注記）|
| 二次調整力② | `frr` | `schedule` | TSO の指令を受けるたびに schedule 上書き |
| 三次調整力① | `rr` | `schedule` | TSO の指令を受けるたびに schedule 上書き |
| 三次調整力② | `rr-fit` | `schedule` | TSO の指令を受けるたびに schedule 上書き |
| **複合商品**（一次〜三次① の 2 商品以上を 1 約定で兼ねる前日商品）| `compound` | `schedule` | 落札後に FCR 以外の商品に対する指令値（`delta_kw`。指令を受けるまでは 0.0）+ FCR 双方向幅（`fcr_response_kw`。FCR を含む場合）+ 約定量の内訳（`compound_breakdown`。任意）を schedule 登録し、TSO の指令を受けるたびに上書き（`frr` / `rr` を含む場合と、アグリゲーターが `s-frr` の分を含む指令値を渡す場合）。`s-frr` を含む場合、LFC 信号を設備が専用線で TSO から直接受ける構成では、その分は `delta_kw` に含まれない（アグリゲーターが二次調整力①の分を含む指令値を渡す場合は `delta_kw` に含める。`compound_breakdown` の `s-frr` には、どの場合も二次調整力①を含める。[§6.3](#63-リクエストパラメータ定義) の注記）。**`rr-fit` は対象外**。各商品の応動タイミングは内数ロジックで自律処理（[EMS §7.4](ems-openapi-v2.md#74-複合商品-compound) 参照）|

### C. ネガワット・スポット市場利用フロー（DR）

TSO の指令はなく、アグリゲーターの DR 指示がそのまま実行内容になる。基準値（ベースライン）の登録だけは VPP API を通さず、メンバーごとに物理 EMS API の `/baseline` を直接呼ぶ（[§1.2](#12-アグリゲーター向け推奨パターン)）。物理 EMS 側の動作は、物理 EMS API [§10.6](ems-openapi-v2.md#106-ネガワットスポット市場negawatt-spotdr) を参照。

```mermaid
sequenceDiagram
    participant M as ネガワット市場
    participant A as アグリゲーター
    participant V as VPP API
    participant E as 各物理 EMS

    Note over M,A: 応札・約定
    A->>M: 応札（削減量・時間帯）
    M-->>A: 落札通知

    Note over A,E: 基準値の登録（物理 EMS API を直接呼ぶ。メンバーごと）
    A->>E: POST /baseline<br/>30分粒度の baseline_kw（DR の時間帯をカバー）
    E-->>A: 200 OK

    Note over A,V: 約定登録
    A->>V: POST /control/active_power<br/>type=schedule, sku=negawatt-spot<br/>delta_kw=-削減量の合計（負値）<br/>member_baselines=各メンバーの基準値（開始時刻を含むスロットの /baseline 登録値）
    V->>V: allocation_weight で按分<br/>（削減の上限を超える分はクリップして再按分）
    V->>E: 各物理 EMS へ配信
    E-->>V: 200 OK、または拒否（400 / 422）
    V-->>A: 200 OK（members[] の dispatch_status / skip_reason、uncovered_kw）

    Note over A,E: 当日調整（必要な場合。DR の開始まで）
    A->>E: POST /baseline（DR の時間帯のスロットを後勝ちで再登録）

    Note over V,E: 実行時刻
    E->>E: 各物理 EMS が削減を実行（負荷の停止・縮退、battery の放電による負荷補填）
    V->>E: 開始時刻と、メンバーの status の変化・削除があったときに再評価（配分が変わるメンバーへ再配信）

    Note over A,V: 履行実績の取得
    A->>V: POST /measurements/energy
    V-->>A: dr_delivered_kwh（VPP 集計とメンバー別）
```

- **配分先**: 上げ指令（`delta_kw` が負）として、`in_service` かつ `allocation_weight` が 0 より大きいメンバーへ按分する（[§6.7](#67-按分)）。`dr_capable: false` の consumer 単機メンバーは、VPP が事前にスキップして残りのメンバーで再按分する（[§6.4.2](#642-メンバー単位の整合性チェック)）
- **consumer を含まないメンバー**: battery 単機・generator 単機など、consumer component を含まないメンバーは `negawatt-spot` に応札できない（物理 EMS API §10.6）。VPP は事前にスキップせず、物理 EMS が拒否した時点で `skipped_incompatible` + `skip_reason` とし、その配分は再按分せず `uncovered_kw` に積算する（[§6.4.2](#642-メンバー単位の整合性チェック) の注記）
- **削減の上限**: consumer 単機メンバーの配分は、`baseline_kw` と `max_dr_reduction_kw` を上限にクリップし、超える分をほかのメンバーへ再按分する。`multi_component` メンバーの実際の削減の上限は物理 EMS の中で決まり（consumer component の `max_dr_reduction_kw` と battery の負荷補填の範囲）、超える分は `uncovered_kw` に反映しない（[§6.7.4](#674-応動可能量によるクリップと再按分)）
- **`member_baselines`**: consumer 単機メンバーと `multi_component` メンバーには、開始時刻を含むスロットの `/baseline` 登録値を指定する。物理 EMS はこの値ではなく、各 30 分スロットの `/baseline` 登録値を使う（[§6.3](#63-リクエストパラメータ定義) の注記）
- **物理 EMS のチェック**: 物理 EMS は DR 指示の追加バリデーション（`/baseline` の登録、最小削減量、最小継続時間、クールダウン）を行う。拒否されたメンバーは `skipped_incompatible` + `skip_reason`（物理 EMS の `error_type`）になる（物理 EMS API [§9.4](ems-openapi-v2.md#dr-指示の追加バリデーション)）
- **変更と取り消し**: 削減量や時間帯の変更は、同じ時間帯への POST（後勝ちの上書き）で行う。取り消しは `DELETE /control/active_power/schedules` で行う（[§7.2](#72-delete-controlactive_powerschedules削除)）
- **履行実績**: `dr_delivered_kwh` は、メンバーごとに連系点で評価した値（物理 EMS API §10.6）で、VPP 集計はメンバーの合計である。回数（`dr_dispatched_count`）と時間（`dr_total_dispatched_minutes`）も同じ API で取得できる（[§8.2](#82-post-measurementsenergy電力量履歴)）

---

## 12. 変更履歴

> **互換性方針**: クライアント実装は常に最新版（現行 **v1.6**）ベースで開発すること。物理 EMS API **v2.4** と一体で運用する前提。

> **物理 EMS API との改版タイミング**: 両 API にまたがる変更は同時改版し（v1.2・v1.3・v1.5・v1.6）、**VPP API 側のみで完結する変更は VPP API 単独で改版**します（v1.4 がこれに該当）。v1.5 は物理 EMS API v2.3 と、v1.6 は物理 EMS API v2.4 と同時改版です。

### v1.6 (2026-12-04) — 正式版

複合商品（`compound`）で `fcr_response_kw` が `|delta_kw|` を超える指定（一次が最大の複合約定）を受け付けます（物理 EMS API v2.4 と同時改版、**VPP v1.6 ↔ 物理 EMS v2.4**）。複合 ΔkW 約定量を需給調整市場の定義（一次を含む全商品の ΔkW 約定量の最大値）に合わせるものです。あわせて、需給調整市場の SKU（`s-frr` / `frr` / `rr` / `rr-fit` / `compound`）では、`delta_kw` は約定量ではなく指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値。原則として約定量が上限）であることを明記し、`compound_breakdown` を ΔkW 約定量の内訳として扱い、単独の SKU の約定量を渡す `contracted_kw`（任意）を追加します。**リクエスト・レスポンスの形式に非互換変更はありません**（既存の項目は変わりません。VPP 集計の `dr_active` と、`/measurements/active_power` の `members[].actual_frequency` が `null` になる場合があることを除く。下記）。

ただし、v1.5 で受け付けていたリクエストでも、`compound` では次の 3 点で配分結果が変わります（(a) は FCR を含む場合）。

- (a) v1.5 で `fcr_response_kw` の配分を `|delta_kw|` の配分以下に抑えていたメンバー（`delta_kw` だけが能力超過でクリップされるメンバーなど）の `fcr_response_kw` の配分（#2）
- (b) メンバーへ渡す `compound_breakdown` の値（#4）
- (c) `compound_breakdown` を指定した指令で、`delta_kw` または `fcr_response_kw` の配分がクリップ・再按分で変わったメンバーの扱い。v1.5 と物理 EMS API v2.3 の規定では、`allocation_weight` で按分した内訳がそのメンバーの配分と整合せず、物理 EMS が 400（`compound_breakdown_max_mismatch` または `compound_breakdown_value_exceeds_total`）で拒否することになっていた（`skipped_incompatible` とし、`uncovered_kw` に積算）。v1.6 では物理 EMS API v2.4 が受理するので、`dispatch_status` と `uncovered_kw` が変わる（#4）

全体の見直し（#4 / #9 / #10 / #11）で、v1.5 までは規定していなかった点を定めました。このうち次の点は、v1.5 で受け付けていたリクエストの結果や、レスポンスの値が変わる場合があります。

- VPP 集計の `active_sku`: `null` のメンバーを除いて判定する（v1.5 の記載では、応動中のメンバーと非応動のメンバーが混在すると `"mixed"`。§5 / §8.1）
- VPP 集計の `dr_active`: `in_service` のメンバーに、consumer または consumer component を含む `multi_component` がない場合は `null`（停止中のメンバーは数えない。v1.5 の型は integer。§5）
- `/measurements/active_power` の `members[].actual_frequency`: `number|null` とする（周波数を計測していないメンバー・取得できなかった時刻では `null`。物理 EMS API v2.4 に追随。§8.1 / §1.4 / OpenAPI YAML）
- FCR を含む `compound` で、向きによるスキップに当たるメンバーは、`fcr_response_kw` の按分からも外す（§6.3.1）
- 内訳の `s-frr` / `frr` / `rr` の値 0 と、内訳に `fcr_response_kw` キーがありトップレベルが未指定の指定は、400 とする（#4 / #9。v1.5 では規定していなかった）
- 丸めの残差は `uncovered_kw` に含めない（#9）
- consumer 単機メンバーについて VPP が SKU で事前にスキップするのは `jepx-da` / `jepx-ttv` だけとする（`fcr_capable: false` のメンバーの FCR のスキップは従来どおり）。それ以外の SKU は物理 EMS が判定し、POST 時の配信で拒否されたメンバーの配分は再按分せず `uncovered_kw` に積算する（§6.4.2）
- 上書きの POST で新しい指令の配信が `failed` になったメンバーにも、上書きされた時間帯の旧スケジュールの取り消しを配信する（§6.14.2）
- 物理 EMS の 401 / 403 / 404 / 409 / 429 / 498 の応答は、通信断と同じく再試行のうえ `failed` とする（§6.6.1。メンバーの登録・削除時の取り消しでは 503 `member_cancel_failed`。§4.2 / §4.4）
- `site_kw` を指定したリクエストは 400 `invalid_parameter` とする（§6.3 / §6.4.1）
- リクエストの検証（400）を `no_dispatchable_members`（503）より先に判定する（§6.4.1）
- 時間帯指定の DELETE の `end_time` の上限を、現在時刻 + 90 日 から 現在時刻 + 90 日 + 24 時間 に広げる（v1.5 で 400 となっていた指定を受け付ける。§7.2）
- 実行時の再評価（§6.12）。次の点で、配分・`uncovered_kw`・`dispatch_status` が変わる場合がある
    - **計算し直す条件**: `start_time` の時点では、きっかけの有無にかかわらず、その時点のメンバーの状態と応動可能量で必ず計算し直す。実行中は 60 秒周期でメンバーの `status` を確認し、`status` の変化またはメンバーの削除があったときだけ計算し直す（応動可能量の変化だけでは計算し直さず、再配信もしない。超えた分は物理 EMS が実行時にクリップする）
    - **固定する配分**: POST 時の配信を物理 EMS が拒否したメンバー・POST 時の配信が `failed` のメンバーと、再配信が通らなかったメンバーの配分は固定し、リクエストの値から固定した配分の合計を引いた残りを、その時点の分配対象のメンバーへ配分する
    - **固定の期間**: 固定は、スケジュールの終了、メンバーの削除、またはそのメンバーが停止中になるまで続く
    - **固定したメンバーが停止した場合**: 停止中の間は固定を外し、通常の停止メンバーと同じ扱いにする（`skipped_out_of_service`。その配分はほかのメンバーへ再按分する）。復帰後は、通常の復帰メンバーと同じく分配対象に戻して配信を試みる。復帰後の配信が通らなかった場合、再配信が通らず固定していたメンバーは、あらためて直前の配分で固定し、`dispatch_status` を `dispatched` に戻す。POST 時の配信の拒否・`failed` で固定していたメンバーは、再評価での最初の配信が通らなかったメンバーとして、分配対象から外す
    - **残りが逆符号の場合**: 固定した配分の合計を引いた残りがリクエストの値と逆符号になる場合は、残りを 0 とする（分配対象のメンバーには `delta_kw: 0.0` を配信する）。実行時の `uncovered_kw` は、リクエストの値から、実行中として扱う配分の合計（再配信が通らなかったメンバーの固定した配分と、分配対象のメンバーへの配分）を引いた値とし、逆符号になる場合は 0 とする
    - **再配信が通らなかったメンバー**: 物理 EMS に残っている直前の配分のまま実行中として扱う（`dispatch_status` は変えず、`uncovered_kw` に積まない）。残りをほかのメンバーへ按分し直して再配信する
    - **最初の配信が通らなかったメンバー**: 再評価での最初の配信（POST 時にスキップして物理 EMS に登録していないメンバーへの配信）が通らなかったメンバーは、その再評価の中で分配対象から外して按分し直す（`failed`、または `skipped_incompatible`。以後の再評価でも分配対象に戻さない。そのメンバーが停止中になり復帰した場合を除く。復帰した場合は、通常の復帰メンバーとして分配対象に戻して配信を試み、通らなければあらためて分配対象から外す）
    - **残りが 1 分未満の場合**: 再評価に伴う配信（再評価に伴う DELETE を含む）は、残りが 1 分未満のメンバーへは行わず、そのメンバーの分は §7.1 の一覧の `dispatch_status` を更新しない（直前の配分のまま実行中として扱い、次のきっかけで計算し直す）。再試行の遅れで一部のメンバーだけが残り 1 分未満になった場合、同じ再評価でほかのメンバーへの配信が済んでいる分は、一覧（`uncovered_kw` / `dispatch_status`）を通常どおり更新する
    - **`/status` を取得できないメンバー**: `start_time` の再評価で `/status` を取得できなかったメンバーは、POST 時点の状態と POST 時点の応動可能量のまま扱う
    - **約定量の残りが逆符号の場合**: `contracted_kw` / `compound_breakdown` の残り（リクエストの値 − 固定したメンバーの按分値）がリクエストの値と逆符号になる場合は、`delta_kw` と同じく 0 とする（0 のメンバーには付けずに配信する）
    - **最初の配信が、再試行しても配信できない失敗になったメンバーの取り消し**: このメンバーは、物理 EMS に登録が残っている可能性があるため、当該時間帯の DELETE を再試行中かどうかにかかわらず、クライアントの DELETE（§7.2）の「配下メンバーへの連動」の対象に入れる
    - **POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバーの取り消し**: POST 時の配信が、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）で `failed` になったメンバーにも、当該スケジュールの時間帯の DELETE（時間帯指定）を配信し、届かなければ 60 秒周期で再試行する（既存スケジュールと重ならない新規 POST の場合も配信する。POST 時の配信で、再試行の遅れにより残り 1 分未満となって登録しなかった `failed` のメンバーには、取り消す時間帯が残らないため配信しないが、クライアントの DELETE（§7.2）の「配下メンバーへの連動」の対象には入れる。物理 EMS が拒否した場合（400 / 422。待機指令を物理 EMS が拒否した `failed` を含む）は、今回の指令のための DELETE を配信しない。上書きでは、§6.14.2 のとおり、上書きされた時間帯の DELETE を配信する）。この DELETE の再試行は、当該メンバーへ、この VPP スケジュールの配信（再評価による再配信）が成功した時点でも終える。このメンバーも、DELETE を再試行中かどうかにかかわらず、クライアントの DELETE（§7.2）の「配下メンバーへの連動」の対象に入れる（§6.6.1 / §6.12.4 / §6.14.2）
    - **再試行**: 物理 EMS への配信の再試行は回数の上限（最大 3 回）だけを定め、間隔は定めない（実装による。§6.6.1）。派生 `Idempotency-Key` は同じ配信の再試行にだけ同じキーを使い、同じ再評価の中で按分し直して同じメンバーへ内容の違う指令を配信する場合は別のキーを使う
    - **一時的な超過の許容**: 停止中のメンバーの復帰から再配信が届くまでの間（再試行にかかる時間を含む）、再配信が通らなかったことが確定し、按分し直した再配信が届くまでの間と、再評価での最初の配信が、再試行しても配信できない失敗で `failed` になったメンバーに登録が残っていた場合の、DELETE が届くまでの間は、VPP 全体の応動量が指令値を上回ることがある（POST 時の配信が `failed` のメンバーは、POST 時の配分値を固定して残りだけをほかのメンバーへ配るので、登録が残っていても合計は指令値を超えない。DELETE が届くまで POST 時の配分で応動する）。`start_time` の再評価による再配信は `start_time` の翌分からの登録になり、最初の 1 分は POST 時点の配分のまま実行される
- VPP 集計の DR 履行量（`dr_delivered_kwh`）は、計測欠損と `status: 9` の時間帯を集計から除く（物理 EMS API v2.4 に追随。§8.2）。メンバーの値は 30 分コマごとに `max(0, ·)` を計算した合計で（期間全体で 1 回の `max(0, ·)` ではない）、実行時点で `/baseline` が未登録のスロットも集計から除く
- DR の回数・時間（`dr_dispatched_count` / `dr_total_dispatched_minutes`）の数え方: 回数は、物理 EMS API と同じく、切れ目なく続く DR の指令を 1 回と数える（DR の対象メンバーが 1 台以上、DR を実行している時間が続いている間を 1 回とする。VPP の指令を後勝ちの上書き POST で切れ目なく差し替えた場合、分割で `schedule_id` が分かれた場合、再評価の再配信で物理 EMS 上のスケジュールが分かれた場合も 1 回。切れ目があれば別の回）。時間はメンバーの値の和で、メンバーの値は、実行した時間を秒で合計し 60 で割って切り捨てた値（`status: 9` の時間を除く。§8.2）
- 冪等性（`Idempotency-Key`）: 保存するのは成功（200）のレスポンスだけで、エラーだったキーの再送はあらためて判定する。同じキーのリクエストを処理している間に届いた同じキーのリクエストは 409 `idempotency_conflict` とする（§6.15）
- `Idempotency-Key` は、空白だけの値を受け付けない（§6.15）
- メンバーの削除に伴う取り消しの配信で、物理 EMS が EMS ID 不存在の 404 を返した場合は、取り消す対象がないものとして削除を完了する（§4.4）
- 瞬時電力履歴で、`in_service` の全メンバーが計測欠損のタイムスタンプと、`in_service` のメンバーがないタイムスタンプは `data[]` に含めない（v1.5 の OpenAPI YAML は、VPP 集計の `current_kw` を「全メンバーが計測欠損の場合は null」と定義していた）。VPP 集計の `current_kw` / `baseline_kw` / `delta_kw` は、`in_service` で `current_kw` が `null` でないメンバーだけを合算し、`delta_kw` も `null` にならない（§8.1）
- スケジュール一覧の `dispatch_status` の `pending` から `dispatched` への遷移は、再配信の有無・成否にかかわらず、`start_time` の到達で行う（§6.12.5 / §6.17）
- VPP 集計の可用エネルギー（`capacity.import_energy_available` / `export_energy_available`）: 合算の対象は、battery メンバーと、battery component を含む `multi_component` メンバー（値が `null` でないメンバー）とする。`in_service` のメンバーに該当がない場合は `null`（§5 / §1.4）
- スケジュール一覧で、`start_time_from` が `start_time_to` より後の場合は 400 `invalid_parameter` とする（§7.1）

経緯は物理 EMS API [§12 v2.4](ems-openapi-v2.md#v24-2026-12-04) を参照。

#### 変更（v1.5 → v1.6）

| # | 変更 | 影響 |
|---|------|------|
| 1 | §6 / §9 / §10 / OpenAPI YAML: `sku: "compound"` で `fcr_response_kw` が `\|delta_kw\|` を超える指定を受け付ける（v1.5 までは 400 `compound_breakdown_value_exceeds_total`。物理 EMS API v2.4 に追随）。複合 ΔkW 約定量は一次を含む全商品の最大値とする（`compound_breakdown` を省略した場合は `\|delta_kw\|` と `fcr_response_kw` の大きいほう）| 追加（一次が最大の複合約定を登録できる）|
| 2 | §6: FCR を含む `compound` の按分で、各メンバーの `fcr_response_kw` を `\|delta_kw\|` 以下に抑える処理をやめ、`delta_kw` と `fcr_response_kw` をそれぞれの能力上限で別々にクリップする（`fcr_response_kw` の配分が `\|delta_kw\|` の配分を超えてもよい）| v1.5 で受け付けていたリクエストでも、v1.5 では `fcr_response_kw` の配分を `\|delta_kw\|` の配分以下に抑えていたメンバー（`delta_kw` だけが能力超過でクリップされるメンバーなど）では、`fcr_response_kw` の配分が減らなくなる |
| 3 | §6: FCR を含む `compound` でも `delta_kw: 0.0`（応動量 0 の指令）を指定できる（v1.5 までは #1 の制限により 400）。`fcr_response_kw` は通常どおり `fcr_capable: true` のメンバーへ按分する。`delta_kw: 0.0` の `compound` でも `compound_breakdown` を指定できる。`fcr_capable: true` の consumer 単機メンバーでは、物理 EMS は単独の FCR 指令と同じく DR 指示として扱う | 追加 |
| 4 | §6 / §7.1 / §8.1 / §9 / §10 / OpenAPI YAML: `compound_breakdown` の定義と検証の見直し<br>・`compound_breakdown` を ΔkW 約定量の内訳と定義し、`s-frr` / `frr` / `rr` の最大値（絶対値）を `\|delta_kw\|` と一致させる検証を廃止した（指令値が約定量より小さい指令も、約定量の範囲を上回る指令も、約定量の内訳つきで登録できる。`compound_breakdown_max_mismatch` は、内訳の `fcr_response_kw` がトップレベルと不一致の場合だけ返す。物理 EMS API v2.4 に追随）<br>・各値を `\|delta_kw\|` 以下とする検証は廃止し、`compound_breakdown_value_exceeds_total` は返さない（error_type から削除）<br>・メンバーへ渡す内訳の求め方を §6 に定めた（`s-frr` / `frr` / `rr` は `allocation_weight` で按分する。`fcr_response_kw` キーは、リクエストの内訳にある場合に、メンバーの `fcr_response_kw` の配分値とする。0 になったキーは除き、残りが 2 つ未満なら付けない）<br>・`s-frr` / `frr` / `rr` の値は 0 以外であることを明記（0 は 400 `compound_breakdown_sign_mismatch`。v1.5 では 0 の扱いを規定していなかった）<br>・`s-frr` / `frr` / `rr` を `delta_kw` と同符号とする検証は廃止し、互いに同符号であればよい（約定の向きと逆向きの指令にも内訳を付けられる。物理 EMS API v2.4 #3）| 追加<br>・v1.5 で受け付けていた指定でも、FCR の配分がクリップ・再按分で変わったメンバーと、FCR の配分が 0 のメンバーでは、メンバーへ渡す内訳の `fcr_response_kw` キーが変わる<br>・丸めで 0 になった `s-frr` / `frr` / `rr` のキーは除かれ、残りが 2 つ未満のメンバーには内訳が付かなくなる<br>・`delta_kw` / `fcr_response_kw` の配分がクリップ・再按分で変わったメンバーは、v1.5 では物理 EMS に拒否されることになっていたが、受理される（`dispatch_status`・`uncovered_kw` が変わる）|
| 5 | §1.4 / §6 / §7.1 / §9 / §10 / §11 / OpenAPI YAML: `/control/active_power` のリクエストに `contracted_kw`（VPP 全体の ΔkW 約定量、任意）を追加（物理 EMS API v2.4 #4 に追随）。`sku` が `s-frr` / `frr` / `rr` / `rr-fit` の指令で指定でき、`delta_kw` の分配対象のメンバーへ `allocation_weight` で按分して配信する（`contracted_kw` と `delta_kw` の符号・大小の関係は検証しない。`delta_kw: 0.0` の指令と、`delta_kw` が `contracted_kw` と逆符号の指令では、`contracted_kw` の符号の向きに応動できるメンバーだけに按分する。実行時の再按分では求め直す）。上書きの POST は既存スケジュールの `contracted_kw` / `compound_breakdown` を引き継がないので、上書きのたびに指定する。POST のレスポンスとスケジュール一覧に `contracted_kw` / `members[].contracted_kw` を追加（未指定は `null`）。エラーコード `contracted_kw_not_allowed` / `contracted_kw_must_be_nonzero` を追加 | 追加（省略した場合は v1.5 と同じ動作）|

#### 明確化

| # | 変更 |
|---|------|
| 6 | §6 / §7.1 / §11: 需給調整市場の SKU（`s-frr` / `frr` / `rr` / `rr-fit` / `compound`）では、`delta_kw` は約定量ではなく指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値。原則として ΔkW 約定量が上限）であることを明記し、`compound` の `delta_kw` の説明を「複合 ΔkW 約定量」から「FCR 以外の商品に対する指令値」に改めた。§11 の暫定スケジュールは `delta_kw: 0.0` で登録するよう改めた（落札量で登録すると、指令を受ける前から落札量を出力するため）。§11 に、約定量の範囲を超える指令・逆向きの指令（余力活用に関する契約）の登録方法と、同じ SKU の複数約定を、約定量を合計して 1 つの指令として登録することを追記（物理 EMS API v2.4 #5）。§6 の FCR を含む `compound` の `uncovered_kw` は `delta_kw` の不足量であり、複合 ΔkW 約定量の不足量ではないことを明記。§6 に、FCR の能力上限の式では、片側だけに応動させる入札（物理 EMS API v2.4 #8）が配分されないことを明記 |
| 7 | §6.3 / §11: 二次調整力①（`s-frr`）の指令値の扱いを明記（物理 EMS API v2.4 #6）。`delta_kw` は、アグリゲーターが本 API で渡す、FCR 以外の商品に対する指令値である。二次調整力①の LFC 信号を、設備が専用線で TSO から直接受ける構成では、その分はアグリゲーターの指令値に含まれず（本 API の範囲外）、`sku: "s-frr"` の指令と、FCR 以外の商品が `s-frr` だけの `compound` の指令では、`delta_kw` は通常 0.0 のままになる。アグリゲーターが二次調整力①の分を含む指令値を渡す場合は、`delta_kw` に含める。どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法による（取引規程別冊（複合約定）別表３）。約定量（`contracted_kw`、`compound_breakdown` の `s-frr`）には、どの場合も二次調整力①を含める。§1.1 に、本 API の位置づけ（アグリゲーター向けの API で、TSO からアグリゲーターや設備への指令の伝達方法は範囲外）を追記 |
| 8 | 冒頭 / §2.1 / §12: 組み合わせる物理 EMS API の版を v2.4 に更新 |
| 9 | §1.4 / §6 / §7.1 / §9 / §11 / 付録 B / OpenAPI YAML: 按分の丸めと約定量の按分の明確化<br>・按分の丸めは小数第 2 位の四捨五入であること（`delta_kw` / `fcr_response_kw` の配分も同じ）と、丸めの残差は `uncovered_kw` に含めないことを明記<br>・§6 に `contracted_kw` と `compound_breakdown` の按分の数値例を追加<br>・約定量のうち物理 EMS に渡らない分と、`delta_kw` と `fcr_response_kw` を合わせた応動レンジが定格を超える分は、`uncovered_kw` に反映しないことを明記<br>・§1.4 の `compound_breakdown` / `contracted_kw` のレスポンスの説明を訂正（`/control/*` は指定値、`/measurements/active_power` はメンバーの合算）<br>・`members[].contracted_kw` は、物理 EMS が拒否したメンバーと `failed` のメンバーでは按分値であることを §6 / §7.1 の表にも記載<br>・§9: 内訳の `fcr_response_kw` キーは、トップレベルが未指定の場合も不一致とする（物理 EMS API v2.4 #9）<br>・§11: 上書きの `start_time` と到達時刻の関係、`fcr` の複数約定の扱いを追記<br>・付録 B（サンプル集）に `contracted_kw` と `compound_breakdown` の按分の例を追加し、既存の例の SKU を見直した（§6 の「スケジュール設定パラメータ」の例も `sku: null` にそろえた）<br>・§5 / §6 / §7.2 / §8: `delta_kw: 0` の表記を `delta_kw: 0.0` に統一 |
| 10 | 全体の見直しによる訂正・明確化<br>・§1.4: `delta_kw` / `fcr_response_kw` のレスポンスの説明を訂正（`/control/*` は指令値と按分結果、`/status`・`/measurements/active_power` は集計）<br>・§5 / §8: 表の型に `null` を返す場合を明記（OpenAPI YAML と一致させた）<br>・§8.1: `in_service` の全メンバーが計測欠損のタイムスタンプと、`in_service` のメンバーがないタイムスタンプは `data[]` に含めず、VPP 集計の `current_kw` / `baseline_kw` / `delta_kw` は `null` にならない（一部のメンバーだけが欠損の場合は、そのメンバーの値が `null` で、VPP 集計の 3 つの合算からそのメンバーを除く）<br>・§9: エラー表から、#1 / #4 で廃止した検証の行（`compound_breakdown_max_mismatch` の `\|delta_kw\|` との不一致の行と、`compound_breakdown_value_exceeds_total` の 2 行）を削除し、`contracted_kw_not_allowed` / `contracted_kw_must_be_nonzero` の行（#5）と、503「システム異常（全般）」の行を追加した（残りの行の並びは変えていない）。498 の行は、対象 API を「全般（/auth/refresh 除く）」から「全般」に改め、`/auth/refresh` では Refresh Token の期限切れ・無効化で返すことを記載した<br>・§11: B-2 の図で、TSO の指令を TSO から出る矢印に訂正<br>・§6: 入れ子の箇条書きのインデントを 4 スペースにそろえた<br>・OpenAPI YAML: エラーの `ems_id` を `error` の中に移し（本文の例と一致）、`/auth/refresh` に 429 を追加、全オペレーション（`/auth/refresh` を含む）に 503（システム異常）を補完、内訳の `s-frr` / `frr` / `rr` に 0 以外の制約を追加、`Idempotency-Key` の pattern を空白だけの値を許さない形に変更、`/measurements/energy` のカウンタ（`dr_dispatched_count` / `dr_total_dispatched_minutes`）を required に追加（本文 §8.2 のとおり常に返す）|
| 11 | 全体の見直しによる追記・整理（仕様を新しく定めた点は **太字**）<br>・§6: 節に番号を振った（6.2〜6.18）。「注意事項」の箇条書きを、性質ごとの節に分けた（6.8 応動量 0 の指令、6.9 配分が 0 のメンバー、6.10 約定量の按分、6.11 `uncovered_kw`、6.13 スケジュール実行終了後、6.14 上書き）。「上書きと約定量」「能力の不足と、渡らない約定量」は `contracted_kw` と `compound_breakdown` に共通の節（6.10.3 / 6.10.4）とした。本文中の「上表」「§6 の注意事項」などの参照を、節番号つきのリンクに改めた<br>・**§6.12（新設）/ §1.3 / §4.4 / §6.6 / §6.9 / §6.10 / §6.11 / §6.14 / §6.15 / §7.1 / §7.2 / §11: 実行時の再評価**。散らばっていた記述をまとめ、次の点を定めた<br>　- 計算し直す条件: `start_time` の時点では、きっかけの有無にかかわらず、その時点のメンバーの状態と応動可能量で必ず計算し直す。実行中は 60 秒周期でメンバーの `status` を確認し、`status` の変化またはメンバーの削除があったときだけ計算し直す（応動可能量の変化だけでは計算し直さず、超えた分は物理 EMS が実行時にクリップする）<br>　- 固定する配分: POST 時の配信を物理 EMS が拒否したメンバー・POST 時の配信が `failed` のメンバーと、再配信が通らなかったメンバーの配分は固定し、リクエストの値から固定した配分の合計を引いた残りを、その時点の分配対象のメンバーへ POST 時と同じ手順で配分する（`contracted_kw` / `compound_breakdown` も同じ。約定量の残りがリクエストの値と逆符号になる場合は、`delta_kw` と同じく 0 とし、0 のメンバーには付けずに配信する）。3 台の数値例を追加<br>　- 固定の期間: スケジュールの終了、メンバーの削除、またはそのメンバーが停止中になるまで。固定したメンバーが停止中の間は固定を外して通常の停止メンバーと同じ扱いにし（`skipped_out_of_service`、ほかのメンバーへ再按分）、復帰後は、通常の復帰メンバーと同じく分配対象に戻して配信を試みる。復帰後の配信が通らなかった場合、再配信が通らず固定していたメンバーは、あらためて直前の配分で固定し、`dispatch_status` を `dispatched` に戻す。POST 時の配信の拒否・`failed` で固定していたメンバーは、再評価での最初の配信が通らなかったメンバーとして、分配対象から外す（復帰後の配信が、再試行しても配信できない失敗になった場合は、当該時間帯の DELETE を配信する）。「固定は戻さない・変えない」という記述には、そのメンバーが停止中になった場合を除くことを添えた<br>　- 残りが逆符号の場合: 固定した配分の合計を引いた残りがリクエストの値と逆符号になる場合は、残りを 0 とする。実行時の `uncovered_kw` は、リクエストの値から、実行中として扱う配分の合計（再配信が通らなかったメンバーの固定した配分と、分配対象のメンバーへの配分）を引いた値とし、逆符号になる場合は 0 とする<br>　- 再配信: 配信する時点（再評価の計算を終えて配信する時点。再試行で遅れた場合は、その配信の時点）を分単位に切り上げた時刻（配信する時点が分の境界ちょうどの場合は、その翌分）から `end_time` までの上書き POST で行う（`start_time` の再評価では、配信は `start_time` を過ぎてからになるので、`start_time` の翌分から。1 分間のスケジュールでは、`start_time` の再評価による配信は常に残り 1 分未満になり、行われない）。再配信が通らなかったメンバーは、物理 EMS に残っている直前の配分のまま実行中として扱い（`dispatch_status` は変えず、`uncovered_kw` に積まない）、残りをほかのメンバーへ按分し直して再配信する。固定する値は、物理 EMS が拒否した場合は直前に配信して成功した配分、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）の場合は物理 EMS のスケジュールを確認した値とする。再評価に伴う配信（再評価に伴う DELETE を含む）は、残りが 1 分未満のメンバーへは行わず、そのメンバーの分は §7.1 の一覧の `dispatch_status` を更新しない（直前の配分のまま実行中として扱い、固定はせず、次のきっかけで計算し直す）。再試行の遅れで一部のメンバーだけが残り 1 分未満になった場合、同じ再評価でほかのメンバーへの配信が済んでいる分は、一覧（`uncovered_kw` / `dispatch_status`）を通常どおり更新する<br>　- 最初の配信が通らなかったメンバー: 再評価での最初の配信（POST 時にスキップして物理 EMS に登録していないメンバーへの配信）が通らなかったメンバーは、その再評価の中で分配対象から外して按分し直し、以後の再評価でも分配対象に戻さない（`failed`、または `skipped_incompatible`。再試行しても配信できない失敗の場合は、当該時間帯の DELETE を配信する）。ただし、そのメンバーが停止中になり復帰した場合は、通常の復帰メンバーとして分配対象に戻して配信を試みる（通らなければ、あらためて分配対象から外す）。再試行しても配信できない失敗で `failed` になったメンバーは、物理 EMS に登録が残っている可能性があるため、当該時間帯の DELETE を再試行中かどうかにかかわらず、クライアントの DELETE（§7.2）の「配下メンバーへの連動」の対象に入れる。新しく配信するメンバーへの配信の結果を確認してから、ほかのメンバーの減額を再配信する<br>　- POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバー: POST 時の配信が、再試行しても配信できない失敗（通信断・タイムアウト・5xx・400 / 422 以外の 4xx）で `failed` になったメンバーは、物理 EMS に登録が残っている可能性があるので、最初の配信が通らなかったメンバーと同じく、当該スケジュールの時間帯の DELETE（時間帯指定）を配信し、届かなければ 60 秒周期で再試行する（既存スケジュールと重ならない新規 POST の場合も配信する。POST 時の配信で、再試行の遅れにより残り 1 分未満となって登録しなかった `failed` のメンバーには、取り消す時間帯が残らないため配信しないが、クライアントの DELETE（§7.2）の「配下メンバーへの連動」の対象には入れる。物理 EMS が拒否した場合（400 / 422。待機指令を物理 EMS が拒否した `failed` を含む）は、今回の指令のための DELETE を配信しない。上書きでは、§6.14.2 のとおり、上書きされた時間帯の DELETE を配信する）。この DELETE の再試行は、当該メンバーへ、この VPP スケジュールの配信（再評価による再配信）が成功した時点でも終える。このメンバーも、DELETE を再試行中かどうかにかかわらず、クライアントの DELETE（§7.2）の「配下メンバーへの連動」の対象に入れる（§6.6.1 / §6.12.4 / §6.14.2 / §7.2）<br>　- きっかけの判定: `status` の変化は、直前の再評価で使った状態と比べて判定する。60 秒周期の確認で `/status` を取得できなかったメンバーは、直前の確認の状態のまま扱う。`start_time` の再評価で `/status` を取得できなかったメンバーは、POST 時点の状態と POST 時点の応動可能量のまま扱う<br>　- 一時的な超過の許容: 停止中のメンバーの復帰から再配信が届くまでの間（再試行にかかる時間を含む）、再配信が通らなかったことが確定し、按分し直した再配信が届くまでの間と、再評価での最初の配信が、再試行しても配信できない失敗で `failed` になったメンバーに登録が残っていた場合の、DELETE が届くまでの間は、VPP 全体の応動量が指令値を上回ることがある（POST 時の配信が `failed` のメンバーは、POST 時の配分値を固定して残りだけをほかのメンバーへ配るので、登録が残っていても合計は指令値を超えない。DELETE が届くまで POST 時の配分で応動する）。`start_time` の再評価による再配信は `start_time` の翌分からの登録になり、最初の 1 分は POST 時点の配分のまま実行される<br>　- 派生 `Idempotency-Key`: VPP が物理 EMS への配信に付けるキーは、VPP スケジュール × メンバー × 配信の回ごとに一意とし、同じ配信の再試行にだけ同じキーを使う（同じ再評価の中で、按分し直して同じメンバーへ内容の違う指令を配信する場合は、別の配信として別のキーを使う）。クライアントがキーを付けなかった指令でも VPP が生成する（§6.6.1 / §6.15）<br>　- 再試行の間隔: 物理 EMS への配信の再試行（最大 3 回）は、回数の上限だけを定め、間隔は仕様では定めない（実装による。§6.6.1）<br>・**§6.14.2: 上書きの POST で新しい指令の配信が `failed` になったメンバーにも、上書きされた時間帯の DELETE を配信する**（届かない場合は 60 秒周期で再試行。待機指令が `failed` の場合も同じ）。`skipped_*` のメンバーへの DELETE が届かない場合も同じく再試行することと、結果の確認方法（`cancel_status` は付かない）を明記<br>・**§6.4.2 / §6.8: consumer 単機メンバーについて VPP が SKU で事前にスキップするのは `jepx-da` / `jepx-ttv` だけ**とした（「等」を削除）。それ以外の SKU の適否は物理 EMS の判定（`marketable`）による<br>・**§6.3.1: FCR を含む `compound` で、向きによるスキップに当たるメンバーは `fcr_response_kw` の按分からも外す**<br>・**§6.6.1 / §7.2 / §2.4 / §4.2 / §4.4 / §6.17 / §7.1 / §9: 物理 EMS の 400 / 422 以外の応答（401 / 403 / 404 / 409 / 429 / 498）は通信断と同じ扱い**（再試行のうえ `failed`、`skip_reason: delivery_failed`。メンバーの登録・削除時の取り消しでは 503 `member_cancel_failed`）。VPP から物理 EMS への配信は、物理 EMS API のクライアント向けレートリミットに数えない<br>・**§1 / §1.4 / §6.3 / §6.4.1: `site_kw` は受け付けない**（指定時は 400 `invalid_parameter`）。「差分は members 関連フィールドの有無のみ」の記載を改めた<br>・**§5 / §8.1 / §1.4: VPP 集計の `active_sku` は `null` のメンバーを除いて判定する**。**§5 / §1.4: VPP 集計の `dr_active` は、`in_service` のメンバーに、consumer または consumer component を含む `multi_component` がない場合は `null`**（停止中のメンバーは数えない。型は `integer\|null`）<br>・**§8.1 / §1.4 / OpenAPI YAML: `members[].actual_frequency` は `number\|null`**（周波数を計測していないメンバー・取得できなかった時刻では `null`。物理 EMS API v2.4 に追随）。§1.4 と付録 B（サンプル集）の「任意メンバーの値を参照」は、「`null` でない任意のメンバーの値を参照」に改めた。§8.1 の表の型の `\|` のエスケープ漏れを訂正<br>・**§8.2: 該当するメンバーがない kWh 系の集計値は返さず、回数・時間のカウンタは 0 を返す**ことを明記（既存の例のとおり）。**DR 履行量（`dr_delivered_kwh`）は、計測欠損と `status: 9` の時間帯を集計から除く**（物理 EMS API v2.4 に追随。VPP の値はメンバーの値の合算）。**DR 履行量の評価の単位は 30 分コマごと**（メンバーの値は、30 分コマごとに `max(0, ·)` を計算した合計。実行時点で `/baseline` が未登録のスロットは集計から除く）。**`dr_dispatched_count` は、物理 EMS API と同じく、切れ目なく続く DR の指令を 1 回と数える**（DR の対象メンバーが 1 台以上、DR を実行している時間が続いている間を 1 回とする。VPP の指令を後勝ちの上書き POST で切れ目なく差し替えた場合、分割で `schedule_id` が分かれた場合、再評価の再配信で物理 EMS 上のスケジュールが分かれた場合も 1 回。切れ目があれば別の回）、**`dr_total_dispatched_minutes` はメンバーの値の和**（メンバーの値は、実行した時間を秒で合計し 60 で割って切り捨てた値。`status: 9` の時間を除く）とした。`ems_ids` で絞り込んだときの `dr_dispatched_count` の数え方を明記。リクエスト例の `end_time` を `2026-05-01T00:00:00Z`（翌月 1 日 00:00:00）に訂正<br>・**§6.4.1 / §6.11.3 / §6.18: リクエストの検証（400）を `no_dispatchable_members`（503）より先に判定する**<br>・**§7.2: 時間帯指定の DELETE の `end_time` の上限を「現在時刻 + 90 日 + 24 時間 以前」とした**（+90 日をまたぐスケジュールの後ろの部分を残さない。メンバーの登録・削除時に VPP が配信する取り消しも同じ）。取り消しの時刻の表現を「受付から 1 分以上 2 分未満」に統一し、後ろの部分だけが残るスケジュールでの未達の確認方法を追記<br>・§6.7.5: FCR の能力上限の `max_import_ceiling` / `max_export_floor` を種別ごとの式で記載。§6.1 / §6.7.1: `dispatched_kw` を「連系点目標電力」に統一。§6.2.1: FCR のリクエスト例を 3 時間の商品ブロック（18:00〜21:00）に変更。§6.11 / §6.17 / §7.1: `uncovered_kw` の説明の「電力量」を「電力」に訂正。§6.17: `affected_schedules` は既存スケジュールと重ならない場合に省略することを明記<br>・§1.2 / §1.3: 登録例を `POST /members` の形式に訂正し、分配対象の説明を訂正。§2.4: レートリミットの `reset_time` の説明を追記（スライディングウィンドウ）。§3: 「最小集計単位」を「最小取得期間」に訂正。§4.2〜§4.4: エラー表に `error_type` と、`allocation_weight`・`label` の範囲外の行を追加。§5: 「5 ブロック」の説明と、集計の `fcr_response_kw` の説明を訂正。§7.1: `start_time_from` / `start_time_to` の省略時の扱いを明記。**§7.1 / §9: `start_time_from` が `start_time_to` より後の場合は 400 `invalid_parameter`**（物理 EMS API §9.5.2 と同じ）。§9: 追加フィールドが `error` オブジェクトの中の項目であることを明記。§10: メンバー数の最小値を 0 に訂正し、時間帯指定 DELETE の `start_time` / `end_time` の範囲の行を追加。§11: 図の「実行時刻に按分指示」を、POST 時の登録と実行時の再評価に訂正し（B-1 の図にも POST 時の登録の矢印を追加）、「GC（給電指令）」を「TSO の指令」に統一。**§6.15: `Idempotency-Key` は空白だけの値を不可とした**。**§6.15 / §6.18 / §9: 冪等性の動作を物理 EMS API §9.4 にそろえた**（保存するのは成功（200）のレスポンスだけで、エラーだったキーの再送はあらためて判定する。同一リクエスト本文かどうかは JSON として解釈した値で比較する。同じキーのリクエストを処理している間に届いた同じキーのリクエストは 409 `idempotency_conflict`）。§9 の `invalid_parameter` の例に `Idempotency-Key` の形式不正を追加。**§4.4 / §6.6.1 / §9: メンバーの削除に伴う取り消しの配信で、物理 EMS が EMS ID 不存在の 404 を返した場合は、取り消す対象がないものとして削除を完了する**。§5 / §1.4: 集計値の母集団を明記（`fcr_active` は `in_service` のメンバーで集約、`has_warning` は停止中のメンバーも含めて集約、`import_energy_available` / `export_energy_available` の合算の対象は、battery メンバーと、battery component を含む `multi_component` メンバー（値が `null` でないメンバー）で、`in_service` のメンバーに該当がない場合は `null`）。§5 / §6.7.4: `multi_component` メンバーの `import_power_available` / `export_power_available` は、物理 EMS のサイト全体の値（component の合計を連系点の上限で頭打ちにした値）を使うことを明記。§4 / §6.18: システム異常の 503 は §9 の「全般」の行を参照する旨を追記。§7.1 / §7.2: 「POST 時点でスキップされ、物理 EMS に登録していないメンバー」を「物理 EMS に登録していないメンバー」に改めた（実行時の再評価で後から配信されるメンバーがあるため）。全体: 段落の直後に続く箇条書きの前に空行を入れた（表示の崩れの訂正）。付録 B（サンプル集）: B.2 の VPP 集計の `dr_active` を `null` に訂正し（consumer のメンバーが停止中の例のため）、B.6 に抑制量の内訳（`other` の抑制量）の注記を追加。B.2 の蓄電所A・蓄電所C の実測値（`current_kw` / `delta_kw`）と VPP 集計値を、実行中の指令に応動している値に改めた。B.5 の取得期間を 00:00〜03:00（3 時間の商品ブロック）に、レコード時刻を 01:00 に改めた（§8.1 のリクエスト例の `end_time` も同じ値にそろえた）。B.6 の `end_time` を翌月 1 日 00:00:00 に訂正。冒頭に、時刻が UTC であることと `ems_id` が例示用であることの断り書きを、B.3・B.5 に、その例に関係しない `null` のフィールドを省略している旨の断り書きを追加。FCR の例の時間帯を 3 時間の商品ブロック（18:00〜21:00）に変更。本文へのリンクのラベルを節番号つきに改め、B.5 の注記（VPP の top-level と物理 EMS API の `data[]` 要素の差分）を訂正。§6.5 / §6.8 / §11 / §12: 長い段落を箇条書きに分けた。**§6.15: 冪等性の比較で、§6.3 の表で「`null` は未指定と同じ扱い」としている項目は、`null` と省略を同じ内容とみなす**（物理 EMS API §9.4 と同じ）。§8.2: kWh の値はレコードごとに小数第 1 位に丸めるため、省略時の値と `Σ data[]` は丸めの分だけずれることがあることを明記（物理 EMS API §9.8 と同じ）。§6.9: `sku: "fcr"` で FCR の配分が 0 のメンバーの `fcr_response_kw` が `null` になるのは POST 時にスキップした場合に限ることを明記（実行時の再評価で 0 になった場合、一覧の値は POST 時点の値のまま）。§6.4.2: 表に `skipped_baseline_missing` の行を追加。§6.8: 向きに関係しないスキップの列挙に、FCR を含む `compound` での `fcr_capable: false` のメンバーを追加。§11: B-1 の図に実行時の再評価を追加し、「計画調整型」を「指令型」に改めた。OpenAPI YAML: メンバー単位の値に物理 EMS API と同じ値の範囲を付け（VPP 集計の値には `current_kw` の範囲と可用量の上限を付けない）、VPP 集計の `compound_breakdown` を値の範囲のない別のスキーマとし、`/measurements/energy` の `data[]` の `import_kwh` / `export_kwh` を required に追加、レスポンスの `interval_seconds` に enum を追加<br>・**§6.6.1 / §6.12.4 / §6.12.5 / §6.14.2 / §7.1 / §7.2: 再試行しても配信できない失敗で `failed` になったメンバーの扱いの補足**（上の「POST 時の配信が、再試行しても配信できない失敗で `failed` になったメンバー」「最初の配信が通らなかったメンバー」の項目）。POST 時の配信で、再試行の遅れにより残り 1 分未満となって登録しなかった `failed` のメンバーには、DELETE を配信しない（取り消す時間帯が残らないため。前の試行が登録されている可能性はあるので、クライアントの DELETE の連動の対象には入れる）。物理 EMS が拒否した場合に配信しないのは、今回の指令のための DELETE である。DELETE の再試行は、当該メンバーへ、この VPP スケジュールの配信が成功した時点でも終える。クライアントの DELETE の連動の対象は、DELETE を再試行中かどうかにかかわらず、このメンバーの全員とする（`cancel_status: failed` の「元の指令を最後まで実行した」は、このメンバーでは、登録が残っていた場合に限る）<br>・**§6.12.5 / §6.17 / §7.1: `dispatch_status` の `pending` から `dispatched` への遷移は、再配信の有無・成否にかかわらず、`start_time` の到達で行う**（「変えない」「更新しない」は、再評価の結果による `skipped_*` / `failed` への変更をしない、という意味）<br>・**§6.6.2 / §6.9 / §6.12.5 / §6.14.2 / §7.2: 再評価に伴う DELETE（`sku: "fcr"` で配分が 0 になったメンバーへの DELETE と、最初の配信の失敗に伴う DELETE）の開始時刻は、再配信と同じく、配信する時点を分単位に切り上げた時刻（分の境界ちょうどの場合は、その翌分）**とし、残りが 1 分未満の場合は配信しない<br>・**§6.12.4: 再配信が、再試行しても配信できない失敗になり、物理 EMS のスケジュールを確認した値が再配信の値だった場合は、再配信が通ったものとして扱う**（固定しない）<br>・**§8.1 / OpenAPI YAML: 瞬時電力履歴の VPP 集計の `current_kw` / `baseline_kw` / `delta_kw` は、`in_service` で `current_kw` が `null` でないメンバーだけを合算する**（`delta_kw = current_kw − baseline_kw` が成り立つ。`delta_kw` の型を `number` とし、3 項目を required に追加）。`components[]` で一部の component だけ計測欠損の場合は、その component の `current_kw` / `delta_kw` が `null`。「`data[]` の長さ」を「時系列ポイント数（`data[]` の長さの上限）」に訂正<br>・§8.2: `dr_dispatched_count` の、DR を実行していない時間の列挙に、`multi_component` メンバーの `negawatt-spot` の指令で全 component が `skipped_incompatible` の時間を追加し、数えない指令の表記を「FCR だけの指令」にそろえた（物理 EMS API v2.4 に追随）。集計値の「稼働中合算」と「全メンバーの合計」の関係を明記<br>・§6.3 / §9: 一次と FCR 以外の 1 商品だけの複合で内訳を渡す場合は `fcr_response_kw` キーも含めること（含めないと 400 `compound_breakdown_invalid_key`）と、`compound_breakdown` がオブジェクトでない場合・値の型・範囲・小数の桁の不正は 400 `invalid_parameter` であることを明記（物理 EMS API v2.4 と同じ）<br>・**§6.15: `Idempotency-Key` の形式の検証は、保存済みレスポンスの照合・処理中の判定より先に行う**。冪等性の比較で、`sku` も `null` と省略を同じ内容とみなす（§6.3 の `sku` の行に「`null` は未指定と同じ扱い」を記載）<br>・冒頭 / §1.1 / §1.4 / §6.3 / §6.4.1 / §7.2 / §8.1 / §8.2 / §9 / §11: 冒頭の「VPP API のみで完結」を実績の取得に限定し、§1.1 の用途 (1) を「充放電・発電の計画」に改めた。§1.4 の `members[].last_dispatch_status` の EMS 列を記載。`member_baselines` の必須範囲に `allocation_weight: 0` のメンバーを含むことを明記。§7.2・§8.1・§8.2 のエラー表に `error_type` を併記し、§4.2〜§4.4・§7.2 のエラー表に 404 `vpp_not_found` の行を追加（§9 の表のとおり）。§7.2 の「実行済みの部分は削除できない」の対象を、物理 EMS API §9.5.3 と同じ表現に改めた。§11 に、`s-frr` が LFC 型であること、`compound` の指令値を上書きする場合、DR のフローの参照先を追記<br>・OpenAPI YAML: 本文で必ず返すとしている項目を required に追加（`/status` の `import_power_available` / `export_power_available`、component の `status`、スケジュール一覧の `cancelled_at`、`/measurements/active_power` の `members[].baseline_kw`、`/measurements/energy` の `members[]` の `import_kwh` / `export_kwh`）。VPP 集計の可用量に下限 0 を付けた。リクエストの制約を追加（内訳の `s-frr` / `frr` / `rr` が互いに同符号であること、`site_kw` と廃止済みの `duration_minutes` の拒否、`MemberUpdateRequest` の `additionalProperties: false`。いずれも本文で 400 としている指定で、API の動作は変わらない）。リクエストの時刻（`/control/active_power` の `start_time` / `end_time` と、スケジュール一覧・DELETE のクエリパラメータ）に末尾 `Z` の pattern を付け（§2.3 の日時形式のとおり）、レスポンスの `contracted_kw` に 0 以外の制約を付けた（按分の結果が 0 のメンバーは `null`。§6.10.1）。§11: 冒頭に、市場別の早見表（約定時に登録する内容と、当日に TSO の指令を受けたときなどの操作。JEPX・需給調整市場・DR）を追加。「C. ネガワット・スポット市場利用フロー（DR）」を新設し、VPP 経由の DR の手順（`/baseline` の登録は物理 EMS API を直接呼ぶ、`member_baselines` の指定、配分先と削減の上限、consumer を含まないメンバーの扱い、履行実績の取得）を図と箇条書きで示した（いずれも §6・§8 と物理 EMS API §10.6 の規定をまとめたもので、動作は変えていない）|

---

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
