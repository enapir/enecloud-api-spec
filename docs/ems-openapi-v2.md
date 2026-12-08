# ENECloud EMS OpenAPI 説明書 v2

**バージョン**: 2.4
**ステータス**: **正式版（Released）**
**最終更新日**: 2026年12月4日
**作成者**: 株式会社ナピル ソリューション事業部 EMS開発担当
**ライセンス**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — 出典表示のもと、引用・再配布・本仕様に準拠した実装が可能です。
**OpenAPI 定義**: <a href="../openapi/ems-openapi-v2.yaml" download="ems-openapi-v2.yaml"><code>ems-openapi-v2.yaml</code></a>（ダウンロード）

> ### 本書の位置づけ
>
> 本書は **EMS OpenAPI v2**（パスプレフィックス `/v2/ems/{id}/`）の仕様であり、**新規開発の推奨版**です。
>
> 1 サイト = 1 連系点単位の制御・計測 API です。複数 EMS を束ねる場合は [VPP API v1](vpp-api-v1.md) を併用してください（**v2.4 ↔ VPP v1.6** の組み合わせで運用）。
>
> 旧版の [EMS OpenAPI v1](ems-openapi-v1.md) は既存互換のために維持されています。

---

## 目次

1. [概要](#1-概要)
2. [基本情報](#2-基本情報)
3. [リソース構成とサイト分類](#3-リソース構成とサイト分類)
4. [符号規則・関係式](#4-符号規則関係式)
5. [データ形式・レートリミット](#5-データ形式レートリミット)
6. [API 一覧](#6-api-一覧)
7. [市場応札 SKU 一覧](#7-市場応札-sku-一覧)
8. [パラメータ範囲仕様](#8-パラメータ範囲仕様)
9. [API 仕様](#9-api-仕様)
   - 9.1 [認証](#91-認証-authrefresh)
   - 9.2 [リアルタイム状態取得 `/status` `/status/details`](#92-リアルタイム状態取得-status-statusdetails)
   - 9.3 [仕様情報 `/specifications`](#93-仕様情報-specifications)
   - 9.4 [有効電力制御 `/control/active_power`](#94-有効電力制御-controlactive_power)
   - 9.5 [有効電力スケジュール管理 `/control/active_power/schedules`](#95-有効電力スケジュール管理-controlactive_powerschedules)
   - 9.6 [ベースライン管理 `/baseline`](#96-ベースライン管理-baseline)
   - 9.7 [瞬時電力履歴 `/measurements/active_power`](#97-瞬時電力履歴-measurementsactive_power)
   - 9.8 [電力量履歴 `/measurements/energy`](#98-電力量履歴-measurementsenergy)
   - 9.9 [運転計画 `/serviceplan`](#99-運転計画-serviceplan)
10. [市場別利用フロー](#10-市場別利用フロー)
    - 10.0 [アクター（主体）定義](#100-アクター主体定義)
    - 10.1 [市場別フロー早見表](#101-市場別フロー早見表)
    - 10.2 [JEPX スポット市場（jepx-da）](#102-jepx-スポット市場jepx-da前日約定)
    - 10.3 [JEPX 時間前市場（jepx-ttv）](#103-jepx-時間前市場jepx-ttv)
    - 10.4 [一次調整力（fcr）](#104-一次調整力fcr)
    - 10.5 [二次〜三次調整力（s-frr / frr / rr / rr-fit）](#105-二次三次調整力s-frr--frr--rr--rr-fit)
    - 10.6 [ネガワット・スポット（DR）](#106-ネガワットスポット市場negawatt-spotdr)
    - 10.7 [非市場応札の運用指令（sku: null）](#107-非市場応札の運用指令sku-null)
    - 10.8 [SKU 切替を伴う複合運用](#108-sku-切替を伴う複合運用)
11. [エラーコード体系](#11-エラーコード体系)
12. [変更履歴](#12-変更履歴)
13. [付録 A: 移行ガイド](#付録-a-移行ガイド)
14. [サンプル集（別ファイル）](ems-openapi-v2-samples.md)

---

## 1. 概要

ENECloud EMS OpenAPI v2 は、複数種別のエネルギーリソース（蓄電池・発電所・需要家、およびそれらを組み合わせたサイト）を統一インターフェースで操作するための REST API 仕様です。

本 API はアグリゲーター向けの API で、主な用途は次の 3 つです。

1. アグリゲーターからの指令の受け渡し（需給調整市場の指令値、JEPX の約定に基づく充放電・発電の計画、[DR 指示](#dr-指示の追加バリデーション)）
2. 需給調整市場の約定量の受け渡し
3. アセスメント・精算に必要な実績の提供（瞬時電力、電力量、DR 履行量）

TSO からアグリゲーターや設備への指令の伝達方法は、本 API の範囲外とします。

> **v1.x からの主要変更点**: 後段 [§12 変更履歴](#12-変更履歴) を参照。

### スコープ

```mermaid
graph LR
    AGG[アグリゲーター<br/>クライアント]
    API[ENECloud<br/>EMS API v2]

    subgraph SITE[1 サイト = 1 連系点]
        BAT[battery component]
        GEN[generator component]
        CON[consumer component]
    end

    AGG -->|REST/JSON| API
    API --> SITE
```

> 各サイトは `components[]` 配列で 1 つ以上の component を保持する（[§3.1](#31-統一リソースモデルcomponents-ベース) 参照）。

> 本仕様は **系統連系点 (PCC) を計測基準** とする設計です。系統連系がない完全オフグリッドサイト（マイクログリッド独立運用、移動式蓄電池の屋外単独運用等）は対象外ですが、系統連系契約済みかつ一時的に解列している状態の「孤立島運転型サイト」（[§3.3](#33-サイトの典型構成) 参照）は登録可能です。

### アグリゲーター向け推奨パターン

> **VPP API を唯一のインターフェースとして使用することを推奨**。EMS が 1 台のみの場合も VPP に 1 メンバーとして登録することで、将来の複数 EMS 化（蓄電所追加・需要家追加等）に対応可能。VPP API を利用する場合、本 EMS API の直接呼び出しは、**`/baseline` の登録・取得、`/specifications` の参照、スケジュールの参照（VPP 配信済みスケジュールの確認）、EMS運用担当による保守・診断** に限定する。VPP に登録中の EMS への直接の `POST /control/active_power` と `DELETE /control/active_power/schedules` は 409 `managed_by_vpp` で拒否し、VPP API から配信される指令・取り消しだけを受け付ける（VPP で登録するスケジュールと直接登録するスケジュールは併存できない。[§9.4](#vpp-に登録中の-ems-への直接の指令)）。詳細は [`vpp-api-v1.md`](vpp-api-v1.md) を参照。

```mermaid
graph LR
    AGG[アグリゲーター<br/>クライアント]
    VPP[VPP API<br/>v1.6]
    EMS[EMS API v2<br/>本仕様]
    DEV[EMS制御装置<br/>リソース]

    AGG -->|推奨: VPP API| VPP
    AGG -.->|/baseline 登録・取得・/specifications 参照<br/>スケジュール参照・保守・診断| EMS
    VPP -->|按分・配信| EMS
    EMS --> DEV
```

> リソース（EMS制御装置）側は **EMS API の形式しか意識しない**（VPP の存在は透過的）。VPP API は本 EMS API と**同じ JSON 構造・同じフィールド名**を採用する。主な差分は、members 関連フィールド（`vpp_id` / `members[]` / `member_baselines[]` / `uncovered_kw` など）があることと、`site_kw` が VPP API にはないこと（[vpp-api-v1.md §1.4](vpp-api-v1.md#14-用語フィールド対応表vpp-api--物理-ems-api)）。VPP top-level の電力値（`current_kw` / `baseline_kw` 等）は配下メンバーの稼働中合算、メンバー要素は EMS top-level と同形式。

---

## 2. 基本情報

### Base URL

> **Base URL について**: 本番／テスト環境のホスト名は公開仕様には含めません。ご契約時に個別提供します。
>
> 以下ではパスプレフィックス以降を記述します。

| 区分 | ホスト | パス |
|------|--------|------|
| 通常API | `{APIホスト}` | `/v2/ems/{id}/` |
| 認証API | **`{認証ホスト}`（別ホスト）** | `/auth/refresh` |

`{id}` には EMS ID（16バイトUUID = 32文字hex）を指定します。

**例**: `/status` を呼び出す場合 → `{APIホスト}/v2/ems/{id}/status`

> ⚠️ **`/auth/refresh` のみ URL 体系が異なります**: `/v2/ems/{id}/` プレフィックスを**使用せず**、かつ **`{APIホスト}` とは別の `{認証ホスト}`** で提供されます（`{認証ホスト}/auth/refresh`）。`{APIホスト}/v2/ems/{id}/auth/refresh` ではありません。
>
> 本書ではこの 2 つのホストを `{APIホスト}` / `{認証ホスト}` と表記します（[§9.1 認証](#91-認証-authrefresh) でも同じ表記を使用）。いずれもご契約時に個別提供します。
>
> OpenAPI 定義では、`{APIホスト}` をトップレベルの `servers`（`baseUrl`）、`{認証ホスト}` を `/auth/refresh` オペレーション側の `servers`（`authBaseUrl`）として表現しています。

### 認証方式

2 種類のトークンで認証します。

| トークン | 用途 | 使用 API | 有効期限 |
|---------|------|---------|---------|
| **Refresh Token** | Access Token 取得用 | `/auth/refresh` のみ | 原則無期限。ただし以下のいずれかで無効化される: ①EMS運用担当による明示的な無効化、②**最終使用時刻から 90 日間 `/auth/refresh` が呼ばれなかった場合の自動無効化** |
| **Access Token** | API 呼び出し用 | `/auth/refresh` 以外の全 API | 30 日 |

認証ヘッダー形式: `Authorization: Bearer {token}`

1 つのトークンセットは 1 つの EMS ID に紐付きます。複数 EMS を操作する場合は EMS ID ごとに取得・管理してください。

#### Refresh Token のライフサイクル管理

| 項目 | 仕様 |
|------|------|
| **最終使用時刻** | サーバー側で各 Refresh Token の `last_used_at`（最後に `/auth/refresh` が成功した時刻）を記録 |
| **自動無効化条件** | `now - last_used_at >= 90 日` で自動無効化（次回使用時 `498` を返却）|
| **EMS運用担当による明示的無効化** | 紛失・流出疑いの申告等で EMS運用担当が即時無効化可能 |
| **無効化時の通知** | EMS運用担当の登録メールアドレス宛に通知（Webhook 通知は将来対応予定）|
| **再発行** | 無効化後の再発行は EMS運用担当への申請（オンボーディング時と同じフロー）|

> **クライアント実装ガイド**: 30 日有効の Access Token を更新する都度 `/auth/refresh` が呼ばれるため、通常運用では Refresh Token は 30 日以内に必ず使用される。90 日間の未使用は「クライアントシステムが長期停止していた状態」を示唆するため、**復帰時には EMS運用担当への確認・必要に応じて再発行依頼**を推奨。

### 認証フロー

```mermaid
sequenceDiagram
    autonumber
    participant AGG as アグリゲーター<br/>クライアント
    participant AUTH as /auth/refresh
    participant API as EMS API<br/>その他の全API

    Note over AGG: 事前準備: EMS運用担当から<br/>Refresh Token を取得
    AGG->>AUTH: POST /auth/refresh<br/>Authorization: Bearer {refresh_token}
    AUTH-->>AGG: 200 OK<br/>access_token (JWT, 30日有効)

    loop 30日間
        AGG->>API: API 呼び出し<br/>Authorization: Bearer {access_token}
        API-->>AGG: レスポンス
    end

    Note over AGG: 期限前に再取得
    AGG->>AUTH: POST /auth/refresh<br/>Authorization: Bearer {refresh_token}
    AUTH-->>AGG: 新しい access_token
```

### HTTP ヘッダー規約

#### リクエストヘッダー

| ヘッダー | 必須 | 説明 |
|---------|:----:|------|
| `Authorization` | ○ | `Bearer {token}` 形式 |
| `Content-Type` | POST/PUT/PATCH 時 | `application/json; charset=utf-8` |
| `Accept` | 任意 | `application/json`（デフォルト） |
| `Idempotency-Key` | 任意 | `/control/active_power` と `POST /baseline` で冪等性担保（最大 128 文字。形式と動作は [§9.4 の冪等性](#冪等性)） |
| `X-Request-Id` | 任意 | クライアント側追跡用 ID（レスポンスにも返却） |

#### レスポンスヘッダー（共通）

| ヘッダー | 説明 |
|---------|------|
| `Content-Type` | `application/json; charset=utf-8` |
| `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `X-RateLimit-Reset` / `X-RateLimit-Reset-After` | レートリミット情報 |
| `Retry-After` | 429 のレスポンスで返す。再試行までの秒数（整数。[§5.2](#52-レートリミット)）|
| `X-Request-Id` | リクエスト時指定があれば返却 |

---

## 3. リソース構成とサイト分類

### 3.1 統一リソースモデル（components[] ベース）

本仕様では、すべてのリソースを **「1 連系点 + 1 つ以上の component」** という統一モデルで表現します。リソースは以下の **2 階層** で分類されます。

#### 第 1 階層: 調整可否（`adjustable`）

EMS API からの能動指令（`/control/active_power`、FCR / DR / 需給調整市場応動）の対象になるか否か:

| `adjustable` | 意味 | 主な制御インターフェース |
|---|---|---|
| `true` | EMS制御装置を介して連系点 Δ 電力を能動的に制御できる | `/control/active_power`（`delta_kw` / `fcr_response_kw` / DR 等）、市場 SKU 応札 |
| `false` | 連系点の電力を計測する。増出力・充放電・DR などの能動的な調整はできない（指令の扱いは下記の注記）| `/measurements/active_power` / `/measurements/energy`（計測）。出力制御は TSO 由来の `output_control_limit` を反映。FIP / non_subsidized の変動電源は `/control/active_power` の正の `delta_kw` による出力抑制のみ可（FIT は待機指令以外の指令の対象外）|

#### 第 2 階層: 潮流の方向（`component_type`）

物理的なエネルギー潮流の向きで分類:

| `component_type` | 潮流の方向 | 代表例 |
|---|---|---|
| `battery` | 双方向（受電 = 充電 / 送電 = 放電）| 蓄電池 |
| `generator` | 送電のみ（連系点 → 系統。揚水のポンプ運転時を除く）| PV、風力、火力、揚水、バイオマス、水力 |
| `consumer` | 受電のみ（系統 → 連系点）| 工場、商業施設、データセンター 等の負荷 |

```mermaid
graph TB
    SITE[1 連系点 = 1 EMS ID<br/>site_capability + site_constraints]
    SITE --> ADJ{第 1 階層<br/>adjustable?}

    ADJ -->|true 調整可能| ADJT[能動指令対象<br/>/control/active_power<br/>FCR / DR / 調整力市場応動]
    ADJ -->|false 調整不可| ADJF[計測中心<br/>/measurements/*<br/>出力抑制のみ可（FIT は対象外）]

    ADJT --> CB1[component_type: battery<br/>双方向潮流<br/>充放電指令]
    ADJT --> CG1[component_type: generator<br/>送電潮流<br/>出力指令]
    ADJT --> CC1[component_type: consumer<br/>受電潮流<br/>DR 削減指令]

    ADJF --> CB2[component_type: battery<br/>双方向潮流<br/>※ 稀]
    ADJF --> CG2[component_type: generator<br/>送電潮流<br/>PV / 風力 等の変動電源]
    ADJF --> CC2[component_type: consumer<br/>受電潮流<br/>DR 不可の通常負荷]
```

#### 2 階層の組み合わせと典型例

| `component_type` | `adjustable: true`（調整可能）| `adjustable: false`（調整不可）|
|---|---|---|
| `battery` | 通常の蓄電所（典型）| ほぼ存在しない（バッテリーは原理的に調整可能）|
| `generator` | 火力、揚水、調整可能型バイオマス / 水力 | PV、風力、流れ込み式水力（変動電源、出力制御のみ）|
| `consumer` | DR 対応需要家（`dr_capable: true`）| DR 不可需要家（消費計測のみ、純粋な負荷）|

> **PV の出力抑制**: FIP / non_subsidized の PV などの変動電源は増出力はできないが、`/control/active_power` の `delta_kw`（正値。`baseline_kw` に計画発電量を負値で指定）で出力を抑制できる。FIT-PV は待機指令以外の指令の対象外（[§3.3](#33-サイトの典型構成)）。

> **`adjustable` の位置づけ**: `adjustable` は本節の分類上の概念で、API のフィールドではない（`/specifications` には返さない。応札可否は `site_capability.marketable` で表現する）。次の単機サイトへの指令は 400 `not_supported` とする: consumer 単機サイトへの需要増の指令、`dr_capable: false` の consumer 単機サイトへの指令、`pv` / `wind` の generator 単機サイトへの増出力の指令、FIT 区分の generator 単機サイトへの `sku: null` の運用指令（いずれも待機指令を除く。[§9.4](#94-有効電力制御-controlactive_power)）。それ以外の能力の不足は登録時に拒否せず、実行時にクリップする。

#### サイト構成の例

| 概念 | 説明 |
|------|------|
| **1 EMS ID = 1 連系点** | 1 物理 EMS が 1 つの系統連系点（PCC）を持ち、その下に 1 つ以上の component を含む |
| **components.length == 1** | 「単機サイト」相当（例: 単独 battery、単独 PV、単独 consumer）|
| **components.length >= 2** | 複数 component を組み合わせたサイト（例: PV+battery、battery+consumer、PV+battery+consumer）|

> **本モデルへの移行**: v1.x（battery 固定スキーマ、resource_type なし）は **`components: [{ component_type: "battery" }]`** の単 component サイトに対応する（v1.x の battery は概念上「調整可能」）。**ラベルとして「battery サイト」「発電所」等の表記は引き続き運用上使われるが、API スキーマでは `components[]` のみで判別する**。

> **調整可否とサイト応札可否の関係**: サイト内に調整可能な component が 1 つも存在しない場合、能動応動系 SKU（`fcr` / `s-frr` / `frr` / `rr` / `rr-fit` / `compound` / `negawatt-spot`）への応札は不可。ただし予測投函型 SKU（`jepx-da` / `jepx-ttv`）は調整不可な PV / 風力等のサイトでも応札可能（PV・風力の単機サイトでは、約定量（計画発電量）を `baseline_kw` に負値で指定し、`delta_kw: 0.0` で登録する。約定量より発電を抑える場合は、正の `delta_kw` を指定する。[§10.2](#102-jepx-スポット市場jepx-da前日約定)）。API 上は `site_capability.marketable` 配列でこの判定結果を表現する（[§3.5](#35-サイト分類フラグsite_capability--site_constraints) 参照）。

### 3.2 サイト構造（1 連系点モデル）

```mermaid
graph TB
    subgraph SITE[1 連系点サイト]
        direction TB
        CP[連系点 / 系統 PCC]
        CP <-->|AC| BAT[battery component<br/>bat-1]
        CP <-->|AC| GEN[generator component<br/>pv-1]
        CP <-->|AC| LOAD[consumer component<br/>load-1]
        BAT <-->|内部潮流| LOAD
        GEN -->|内部潮流| LOAD
        GEN -->|内部潮流| BAT
    end
    GRID[電力系統]
    CP <==> GRID
```

| 概念 | 説明 |
|------|------|
| `component_id` | サイト内で一意のコンポーネント識別子（例: `"bat-1"`, `"pv-1"`, `"load-1"`）|
| `component_type` | コンポーネント種別（`battery` / `generator` / `consumer`）|
| サイトレベル | 連系点視点の集約値（`active_power.current_kw` 等）+ サイト分類フラグ（`site_capability` / `site_constraints`）|
| コンポーネントレベル | 個別機器の動的状態（`active_power.current_kw` 等）+ 機器仕様（`/specifications` の component 個別フィールド）|

**物理法則の整合**:

```
site.active_power.current_kw = Σ component[i].active_power.current_kw  （連系点キルヒホッフ則）
site.import_kwh / export_kwh は連系点での実測（自家消費分は含まない）
```

### 3.3 サイトの典型構成

「代表的な制度区分」列は登録時の EMS運用台帳で確定する想定。本 API では `site_capability.marketable` で応札可否のみを返却し、制度区分の生値は返却しない（[§9.3](#93-仕様情報-specifications) 参照）。

| サイト種類 | components 構成 | 代表的な制度区分 | 逆潮流 | 需給調整<br>(fcr/s-frr/frr/rr) | rr-fit | compound | JEPX<br>(jepx-da/ttv) | negawatt-spot |
|-----------|----------|:----:|:-----:|:--:|:--:|:--:|:--:|:--:|
| **単独蓄電所**（系統側蓄電池）| battery × 1 | non_subsidized | 可 | ✓ | ✓ | ✓ | ✓ | – |
| **FIP-PV+蓄電（発電事業者）**| battery + generator(PV) | **FIP** | 可 | ✓ | ✓ | ✓ | ✓ | – |
| **non_sub-PV+蓄電（卒FIT 等）**| battery + generator(PV) | non_subsidized | 可 | ✓ | ✓ | ✓ | ✓ | – |
| **FIP 余剰売電型 自家消費** | battery + generator(PV) + consumer + 余剰送電契約 | **FIP**（余剰分）| 可（余剰のみ）| ✓ | ✓ | ✓ | ✓ (余剰量制約) | ✓ |
| **完全自家消費型** | battery + generator + consumer | n/a（系統送電なし）| **不可** | ✓ (battery の放電と需要減による受電減で供出。逆潮流はできないので、受電量の範囲内) | ✓ | ✓ | **✗** | ✓ |
| **工場+蓄電** | battery + consumer | n/a | **不可** | ✓ (battery の放電と需要減による受電減で供出。逆潮流はできないので、受電量の範囲内) | ✓ | ✓ | **✗** | ✓ |
| **工場+自家発電** | generator + consumer | non_subsidized（余剰なし）| 通常不可 | △ (限定的、generator 出力制御 + DR) | △ | △ | **✗** | ✓ |
| **FIP 単独 PV** | generator(PV) × 1 | **FIP** | 可 | **✗** | **✗** | **✗** | ✓ | – |
| **単独 FIT-PV** | generator(PV) × 1 | FIT | 可 | **✗** | **✗** | **✗** | **✗** | – |
| **単独需要家（DR）**| consumer × 1 | n/a | **不可** | △ (消費削減で供出。供出できる量・時間が DR 仕様で限られる。fcr は高速応答 DR で双方向に応動、[§10.4](#104-一次調整力fcr)) | △ | △ | **✗** | ✓ |
| **火力発電所** | generator(thermal) × 1 | non_subsidized | 可 | ✓ | ✓ | ✓ | ✓ | – |
| **揚水発電所** | generator(pumped_storage) × 1 | non_subsidized | 可 | ✓ | ✓ | ✓ | ✓ | – |
| **孤立島運転型** | battery + generator（consumer なし、`site_*_max_kw=0`）| n/a | **送受電なし** | – | – | – | – | – |

凡例: **✓** = 応札可能 / **△** = 制約あり（詳細は注記参照）/ **✗** = 応札不可（明示的に制限される）/ **–** = 該当しない（component 構成上適用外、または当該構成では通常想定しない）

> **JEPX 売電が「✗」となる条件**: `site_capability.reverse_flow_allowed: false` のサイトは **`jepx-da` / `jepx-ttv` への応札は不可**。これは JEPX が「卸電力市場で送電する」性質であるため。買い約定に基づく充電・受電の計画は、`sku: null`（運用指令）で登録する。これらのサイトでも需給調整市場・ネガワット市場には参加可能性がある（受電方向の調整、消費削減等）。

> **需給調整市場 (fcr/s-frr/frr/rr/rr-fit) の上げ・下げ方向**:
>
> - **上げ調整** = 発電増・需要減（連系点では送電増 or 受電減。`delta_kw` は負）→ 逆潮流可能サイトは送電増（battery 放電・発電増）、不可サイトは受電減（消費削減（DR）・battery 放電による自家消費）で対応
> - **下げ調整** = 発電減・需要増（連系点では送電減 or 受電増。`delta_kw` は正）→ battery 充電・発電抑制・需要増で対応
> - 現行の需給調整市場の商品の ΔkW は上げ方向だけで、下げ方向は、FCR の応動と、JEPX の計画変更や余力活用に関する契約などの指令の場合である
> - 「△」は、供出できる量・時間が DR 仕様で限られるサイト（battery を持たない需要家など）

> **FIP 関連サイトの精算**: FIP 区分は API では明示的なフィールドとして返却しないが、`/measurements/energy` に **`fip_export_kwh`**（PV → 連系点直接送電）と **`battery.from_generator_kwh`**（PV → 蓄電池充電量）が個別に集計される。これによりプレミアム交付対象量はクライアント側で算出可能。`balancing_responsible: true` と `imbalance_kwh` でインバランス精算が完結。

> **FIT 電源の `marketable`**: 単独 FIT-PV サイトでは `site_capability.marketable` は **空配列 `[]`**（全市場 SKU で応札不可）。FIT サイトは買取電力会社に固定価格で売電するのみで、本 API 経由の市場応札・指令の対象にはならない（待機指令は受け付けるが、運転は指令のない状態と変わらない。[§9.4](#94-有効電力制御-controlactive_power)）。

### 3.4 逆潮流可否の判定

逆潮流可否は `/specifications.site_capability.reverse_flow_allowed`（boolean）で表現されます。物理制約値（最大送電電力 kW）は `site_constraints.site_export_max_kw` で別途返却されますが、**可否判定そのものは `reverse_flow_allowed` 1 つで完結**します。

#### サイト種類の分類（EMS運用担当が登録時に判定）

| サイト種類 | components 構成 | `site_export_max_kw` | `reverse_flow_allowed` | 備考 |
|---|---|:--:|:--:|---|
| **発電事業者連系** | generator / battery のみ（consumer なし）| > 0 | `true` | 逆潮流可。応札可能な SKU は `site_capability.marketable` に従う |
| **余剰売電型自家消費** | consumer 含む + 余剰送電契約 | > 0 | `true` | 余剰量まで送電可能、JEPX 売電は余剰量制約付き |
| **完全自家消費型** | consumer 含む + 余剰送電契約なし | 0 | `false` | 需要家連系、JEPX 売電不可、`battery.to_grid_kwh = 0` |
| **孤立島運転型** | consumer なし、`site_*_max_kw = 0` | 0 | `false` | 系統解列状態、応札 SKU は `marketable: []`、`sku: null` 運用のみ |

> **クライアントの利用**: 上記の分類結果は `reverse_flow_allowed` に反映される。**クライアントは `reverse_flow_allowed` の真偽だけで送電方向の指令可否を判定**できる（components 構成や `site_export_max_kw` を直接参照する必要はない）。

#### §3.3 典型構成との対応

[§3.3 サイトの典型構成](#33-サイトの典型構成) で挙げた 13 個の具体ケースと、上記 4 種類のサイト種類との対応を以下に示す:

| サイト種類 | `reverse_flow_allowed` | §3.3 の該当ケース |
|---|:--:|---|
| **発電事業者連系** | `true` | 単独蓄電所、FIP-PV+蓄電、non_sub-PV+蓄電、FIP 単独 PV、単独 FIT-PV、火力発電所、揚水発電所 |
| **余剰売電型自家消費** | `true` | FIP 余剰売電型 自家消費 |
| **完全自家消費型** | `false` | 完全自家消費型、工場+蓄電、工場+自家発電、単独需要家（DR）|
| **孤立島運転型** | `false` | 孤立島運転型 |

> **単独 FIT-PV の扱い**: 物理的には逆潮流が発生する（FIT 制度上、発電全量を系統送電）ため `reverse_flow_allowed: true` となるが、`site_capability.marketable` が空配列のため本 API を経由した市場応札・指令の対象にはならない（待機指令は受け付ける。[§3.3](#33-サイトの典型構成)「FIT 電源の marketable」注記を参照）。

### 3.5 サイト分類フラグ（`site_capability` / `site_constraints`）

`/specifications` のサイトレベルブロックで、市場応札可否・物理制約等のサイト分類情報を返却します。

#### `site_capability`（サイトレベル能力フラグ）

| フィールド | 型 | 説明 |
|---|---|---|
| `fcr_capable` | boolean | 一次調整力応動可能か（components 内に `fcr_capable: true` を 1 つ以上含む場合 `true`）|
| `dr_capable` | boolean | DR 応動可能か（consumer component を含み、その component の `dr_capable: true` の場合 `true`）|
| `reverse_flow_allowed` | boolean | 逆潮流可否（`site_export_max_kw > 0` で `true`）|
| `marketable` | `array<string>` | 市場応札適格 SKU の配列（応札可能な SKU のみを含む。下記参照）|
| `balancing_responsible` | boolean | 計画値同時同量責任の有無（FIP の電源と、計画値同時同量の責任を負う non_subsidized の電源で `true`。non_subsidized は契約による。登録時に EMS運用担当が判定）|
| `non_firm_connection` | boolean | ノンファーム連系（抑制補償なし）か |

> **将来追加予定の能力フラグ**: `reactive_power_capable`（無効電力応動可否）・`tso_dispatch_capable`（TSO 個別指令受信可否）。詳細は [§9.3](#93-仕様情報-specifications) と [§9.2.2](#922-statusdetails-詳細) を参照。

#### `site_capability.marketable`（市場応札適格 SKU の配列）

| 配列に含まれうる値 | 説明 |
|---|---|
| `"fcr"` | 一次調整力 |
| `"s-frr"` | 二次調整力① |
| `"frr"` | 二次調整力② |
| `"rr"` | 三次調整力① |
| `"rr-fit"` | 三次調整力② |
| `"compound"` | 複合商品 |
| `"jepx-da"` | JEPX スポット |
| `"jepx-ttv"` | JEPX 時間前 |
| `"negawatt-spot"` | ネガワット・スポット |

> **判定根拠**: `marketable` 配列の内容は、components 構成・契約上の制度区分（FIT/FIP/non_subsidized）・連系区分（firm/non_firm）・容量要件等を EMS運用担当が**サイト登録時に総合判定**して設定する。本 API では**応札可能な SKU のみを配列に含める**（応札不可な SKU は配列に出現しない）形で結果のみを公開する。

> **精算ラベルとの関係**: 制度別の精算出力（`fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh` 等の分割集計フィールド）は `/measurements/energy` で**維持される**。これらの分割集計フィールドの非ゼロ有無で、各サイトの制度区分は事後的に判別可能。

#### `site_constraints`（サイト物理制約）

| フィールド | 型 | 説明 |
|---|---|---|
| `voltage_class` | string | 連系点電圧階級（`low` / `high` / `extra_high`）|
| `measurement_point` | string | 計測点（`grid` / `device`、[§3.6](#36-計測点受電点--機器点) 参照）|
| `site_import_max_kw` | number | 連系点最大受電電力 |
| `site_export_max_kw` | number | 連系点最大送電電力（`0` で逆潮流不可）|

### 3.6 計測点（受電点 / 機器点）

電力値・電力量フィールドの計測位置を表す属性。`/specifications` の `site_constraints.measurement_point` で返す（設定は EMS運用担当が行う）。

```mermaid
graph LR
    DEV[主機<br/>battery PCS / 発電機端 / インバータ]
    AUX[補機電力<br/>冷却・空調・制御・照明]
    LOSS[主機損失<br/>変圧器・整流器・配線]
    PCC[連系点<br/>PCC = 受電点]
    GRID[電力系統]

    DEV -->|機器点計測| AUX
    AUX --> LOSS
    LOSS -->|受電点計測| PCC
    PCC <==> GRID

    style DEV fill:#dff
    style PCC fill:#fdd
```

| 計測点 | 値 | 計測位置 | 補機電力・主機損失の扱い |
|--------|----|---------|--------------|
| **受電点（PCC）** | `"grid"` | 連系点（系統との境界）| 含まない（補機電力・主機損失を差し引いた後の、系統への送電量・系統からの受電量の純額）|
| **機器点** | `"device"` | 主機の出力端（battery: PCS、generator: 発電機端／インバータ、consumer: 主装置端）| 含む（補機電力消費・主機損失（変圧器・配線等）を差し引く前の値）|

**関係式**:
```
受電点送電量 = 機器点発電量 − 主機損失 − 補機電力（発電方向）
受電点受電量 = 機器点充電量 + 主機損失 + 補機電力（充電方向）
```

#### 選択ルール

- **1 リソース 1 計測点**: 機器点と受電点を**同時に評価することはできない**。リソース登録時または応札開始前に確定する
- **デフォルト**: `"grid"`（受電点）。後方互換のため、`measurement_point` を未指定のリソースは `"grid"` として扱う
- **切替**: 運用中の途中切替は不可。新規応札サイクル開始前に EMS運用担当へ申請して `/specifications` を更新
- **影響範囲**: `current_kw` / `delta_kw` / `import_kwh` / `export_kwh` 等のすべての電力・エネルギーフィールドが指定された計測点の値で返却される

#### EMS運用担当による審査ポイント（参考、2026 年 4 月時点）

機器点計測（`measurement_point: "device"`）を EMS運用担当に申請した場合、EMS運用担当は制度・運用ルールに照らして以下を確認する:

- 制度上、機器点計測が認められる組み合わせか（voltage_class × 想定 SKU）
- 機器点計測機能を持つハードウェア（PCS / 計量器）が設置されているか
- `/specifications` で承認された計測点と整合する SKU での応札に限定されているか

> **VPP 配下メンバー**: VPP `/status` `/status/details` は静的属性を返却しないため、各メンバーの `measurement_point` は物理 EMS API `/specifications` で取得・キャッシュする。VPP配下に機器点計測のメンバーと受電点計測のメンバーが混在する場合、配下個別の計測点で応動評価され、VPP top-level 集約値は単純合算となる。

---

## 4. 符号規則・関係式

### 4.1 連系点基準の符号規則

```mermaid
graph LR
    GRID[電力系統]
    SITE["自設備<br/>1 サイト = 1 連系点<br/>components で構成"]
    
    GRID -->|受電 = 正 +| SITE
    SITE -->|送電 = 負 -| GRID
```

| 方向 | 符号 | 例 |
|------|:----:|-----|
| 連系点から**受電**（系統→自設備）| **正 (+)** | 蓄電所充電、需要家消費 |
| 連系点へ**送電**（自設備→系統）| **負 (-)** | 蓄電所放電、発電所発電 |

| リソース | 連系点電力（`current_kw`）の取りうる範囲 |
|---------|--------------------------|
| `battery` | 負〜正の両方向（充放電）|
| `generator` | **常に負（または0）**（揚水のポンプ運転時は正）|
| `consumer` | **常に正（または0）**|

### 4.2 電力フィールドの関係式

| フィールド | 文脈 | 意味 |
|----------|------|------|
| `current_kw` | `/status`, `/measurements/active_power`（全種別）| **連系点での絶対電力**（実測値、受電+/送電-）|
| `delta_kw` | `/control/active_power`（サイト全体への指令、リクエスト=指令値）、`/control/active_power/schedules`（予定指令値）、`/status`（**実測差分** = `current_kw - baseline_kw`）、`/measurements/active_power`（実測差分の履歴）| **連系点基準の単方向Δ電力**。文脈により 2 つの意味を持つ:<br>・**指令時** (`/control/active_power` リクエスト・`/control/active_power/schedules`): 指令された目標Δ電力（指令値）。需給調整市場の SKU では TSO の指令値で、ΔkW 約定量は原則としてその上限（[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）。二次調整力①（`s-frr`）の分を含めるかどうかは、指令方法による（[§7](#7-市場応札-sku-一覧) の注記）<br>・**実測時** (`/status`, `/measurements/active_power`): `current_kw - baseline_kw` の実測差分（実応動結果）<br>FCR を除く全 SKU で使用。連系点目標 = `baseline_kw + delta_kw` |
| `dispatched_delta_kw` | `/status`（全種別、現在配信中の指令値）、`/measurements/active_power`（履歴） | **現在実行中のスケジュールから配信された指令Δ電力**（指令時の `delta_kw` のスナップショット）。`/status` の `delta_kw`（実測）と並列で返し、達成度 = `delta_kw / dispatched_delta_kw` を即算出可能（`dispatched_delta_kw` が 0 の時間帯と、FCR を含む `compound` では算出しない）。実行中のスケジュールがない時（指令未配信時、指令の終了後）は `null`。FCR のみ実行中も `null`（FCR は `fcr_response_kw` で応動量を表現）。`site_kw` 指令では `site_kw − baseline_kw`。待機指令（`sku: null` かつ `delta_kw: 0.0`）と、`delta_kw: 0.0` の指令（応動量 0 の指令、[§9.4](#バリデーション)。`site_kw` が `baseline_kw` と等しい `site_kw` 指令も同じ）では `0.0`（達成度は算出しない）。`status: 9`（out of service）の間はスケジュールを実行しないため `null` |
| `contracted_kw` | `/control/active_power`（リクエスト・レスポンス、任意）、`/control/active_power/schedules` | **ΔkW 約定量**（連系点基準の単方向Δ電力。符号で約定の方向を示す。現行の需給調整市場の約定は上げ方向なので通常は負値だが、正値（下げ方向の約定量）も受け付ける。`delta_kw` の符号とは独立で、約定の向きと逆向きの指令にも指定できる）。`s-frr` / `frr` / `rr` / `rr-fit` の指令で、指令値（`delta_kw`）とは別に約定量を渡す。EMS はこの容量を供出可能状態で維持する（[§9.4](#バリデーション)）|
| `fcr_response_kw` | `/control/active_power`（FCR 応動時のみ、サイト全体への指令）、`/control/active_power/schedules`、`/status/details`、`/measurements/active_power` | **FCR 応動可能量（双方向幅、絶対値。指令では 0 より大きい値）**。±`fcr_response_kw` の範囲で周波数偏差に応じて自動応動（応動レンジ = `baseline_kw ± fcr_response_kw`。`compound` で `delta_kw` が 0.0 以外の間は、指令値の水準 `baseline_kw + delta_kw` を中心に重なり、同方向は上限でクリップされる。[§7.4](#74-複合商品-compound)）|
| `baseline_kw` | 全体 | **基準電力**（精算・履行評価用）|
| `output_control_limit` | `/status`, `/measurements/active_power`（battery / generator）| **EMS制御装置が TSO から取得した出力制御指令値**（%、`rated_output_kw` に対する比率）。アグリゲーターは EMS API 経由で参照のみ（指令値そのものは EMS API では設定不可、TSO → EMS制御装置 の経路で配信される）|

#### 関係式

```
FCR以外（単方向Δ指令）:
  連系点目標電力（概念値）    = baseline_kw + delta_kw    （指令時、/control/active_power リクエストの delta_kw を使用）
  delta_kw（実測）            = current_kw - baseline_kw  （/status, /measurements/active_power）
  dispatched_delta_kw         = 実行中スケジュールからの配信値（/status・/measurements/active_power、実行中のスケジュールがない時は null）
  達成度（参考）              = delta_kw / dispatched_delta_kw   （クライアント側で算出。dispatched_delta_kw が 0 の時間帯と、
                               FCR を含む compound では算出しない）

FCR（双方向応動幅）:
  応動レンジ                  = [baseline_kw - fcr_response_kw, baseline_kw + fcr_response_kw]
                               （単独の fcr と、delta_kw: 0.0 の compound の場合。compound で delta_kw が 0.0 以外の間は §7.4）
  fcr_response_kw は 0 より大きい絶対値。FCR のみ実行中は dispatched_delta_kw は null
```

> 「連系点目標電力」は概念値であり、API 上のフィールドとしては返却しない（クライアント側で `baseline_kw + delta_kw` から導出する）。

> 市場応札ワークフロー（応札 → 約定 → 指令 → 実行 → 精算）の詳細は [§10 市場別利用フロー](#10-市場別利用フロー) を参照。

#### 指令値（`delta_kw`）の符号と種別別の典型（FCR 以外）

| リソース | baseline_kw（典型）| 指令内容 | delta_kw 値 | 物理意味 |
|---------|:----------------:|---------|:------------:|----------|
| `battery` | 0 | 1200kW 放電（上げ指令）| **−1200** | 送電方向 |
| `battery` | 0 | 800kW 充電（下げ指令）| **+800** | 受電方向 |
| `consumer` | +1000（消費中）| 200kW DR削減（上げ指令）| **−200** | 受電減（消費削減）|
| consumer + battery のサイト | +1000（消費中）| 300kW 受電増（下げ指令、battery 充電）| **+300** | 受電増 |
| `generator` | −1500（発電中）| 出力制御 800kW へ（下げ指令）| **+700** | 送電減（発電抑制）|

> 上げ・下げは需給調整市場の定義（上げ = 発電増・需要減、下げ = 発電減・需要増）による。連系点基準の `delta_kw` では、上げが負、下げが正になる。現行の需給調整市場の商品の約定は上げ方向だけで、下げ方向は、FCR の応動と、JEPX の計画変更や余力活用に関する契約などの指令の場合である（本 API は、指令値・約定量とも、どちらの符号も受け付ける）。

#### FCR の応動可能量の典型

| リソース | baseline_kw（典型）| 約定内容 | fcr_response_kw 値 | 応動レンジ |
|---------|:----------------:|---------|:------------------:|-----------|
| `battery` | 0 | ±1999kW 双方向応動可 | **1999** | -1999 〜 +1999 |
| `generator` (thermal) | -1000（発電中）| ±500kW 双方向応動可 | **500** | -1500 〜 -500 |
| `consumer` (高速応答DR) | +1000（消費中）| ±300kW 双方向応動可 | **300** | +700 〜 +1300 |

**選択ルール（指令時）**:

| リソース | 使用可能フィールド |
|---------|------------------|
| battery 単機サイト | `delta_kw`（FCR以外）/ `fcr_response_kw`（FCR時）|
| consumer 単機サイト | `delta_kw`（負値で DR 削減指令、FCR以外）/ `fcr_response_kw`（FCR時）|
| generator 単機サイト | `delta_kw`（baseline_kw は負値で計画発電量を表現。正値の `delta_kw` で発電抑制、負値で発電増。PV・風力（`pv` / `wind`）の増出力は不可、[§9.4](#94-有効電力制御-controlactive_power)）/ `fcr_response_kw`（FCR時）|
| `components.length ≥ 2` のサイト | サイト全体の `delta_kw`（FCR以外）/ `site_kw`（連系点絶対値、`delta_kw` の代わり）/ `fcr_response_kw`（FCR時）。各 component への配分は EMS が行う（[§9.4](#94-有効電力制御-controlactive_power)）|

単機サイトでも `delta_kw` の代わりに `site_kw`（連系点の絶対値）を指定できる（単機サイトでは `delta_kw` の指令と同じ意味になる）。

> **`delta_kw` と `fcr_response_kw` の必須・禁止ルール**:
>
> - **FCR の場合（`sku: "fcr"`）**: `fcr_response_kw` が **必須**、`delta_kw` は **指定不可**
> - **複合商品の場合（`sku: "compound"`）**: `delta_kw` が **必須**、`fcr_response_kw` は **複合に FCR を含む場合のみ指定可**（[§7.4](#74-複合商品-compound) 参照）
> - **上記以外の SKU**: `delta_kw` が **必須**（`site_kw` を指定する場合を除く。`site_kw` と `delta_kw` は同時指定不可）、`fcr_response_kw` は **指定不可**
>
> 違反時は 400 エラー（[§9.4 バリデーション](#バリデーション) 参照）。

> **互換性に関する注意**: v1.x の `power_kw`（充電+/放電-）は v2 で **`delta_kw` にリネーム**された。値の符号方向は連系点基準（受電+/送電-）と**同一**。v2 では `delta_kw` を battery 限定から **全種別の指令フィールド**（連系点基準Δ電力）に拡張した。詳細は [§A.2 移行ガイド](#a2-既存蓄電所クライアントの差分破壊的変更含む) 参照。

---

## 5. データ形式・レートリミット

### 5.1 データ形式

| 項目 | 説明 |
|------|------|
| **電力種別** | **本仕様の電力・電力量フィールドはすべて有効電力 (Active Power, kW) ベース**。無効電力 (Reactive Power, kvar)・皮相電力 (Apparent Power, kVA)・力率 (Power Factor) は本 API のスコープ外（EMS制御装置（PCS）側で自律管理）。需給調整市場・JEPX・容量市場・ネガワット市場はすべて有効電力 kW で取引されるため、本仕様で十分カバーされる。電圧調整サービス等で無効電力対応が必要になった場合は将来バージョンで拡張検討 |
| **単位** | 電力値: kW（有効電力）、電力量値: kWh（有効電力量）、周波数: Hz |
| **数値精度** | **kW 値および kWh 値は小数点以下 1 桁まで**（例: `1500.0`、`-45.2`）。リクエスト・レスポンス・JSON 例は全て 1 桁の小数表記で統一。送信側が整数値（`1500`）を送っても受理（サーバー側で `1500.0` として正規化）。% 値・周波数値の精度は本仕様では規定しない |
| **日時形式** | ISO 8601 形式、**全て UTC**（末尾 `Z` 必須）。例: `2025-06-13T10:30:00Z`。本書のサンプルは主に **`2025-06-13` を基準日**として記述しています（`/baseline` とエラーの例は別の日時。VPP API 仕様書は `2026-04-04` を基準日とします）|
| **EMS ID** | 16 バイト（128bit）UUID を 32 文字 hex で表記（ハイフン無し）。文字種: 0-9, a-f（小文字）|
| **冪等性キー** | `/control/active_power` と `POST /baseline` のリクエストヘッダー `Idempotency-Key`（任意、最大 128 文字、24 時間保持。形式と動作は [§9.4 の冪等性](#冪等性)）|
| **`null` と省略** | レスポンスで値が `null` の項目は、必須項目（OpenAPI YAML の `required`）を除き、キーごと省略されることがある。クライアントはキーが存在しない場合を `null` と同等に扱う |

### 5.2 レートリミット

> VPP API から各物理 EMS への配信（指令・取り消し）は、クライアント向けのレートリミットに数えない（VPP API §6.6）。

| 制限回数 | 期間 | 適用範囲 |
|---------|------|----------|
| **1000 回** | **1 時間** | EMS ID 単位、スライディングウィンドウ |

> **単一バケットである点に注意**: 物理 EMS API は参照系・制御系を区別せず、`/auth/refresh` を除く全エンドポイントで **1 つのバケット**（1000 回/時）を共有します。参照ポーリングを高頻度で回すと市場応動時の `/control/active_power` が枯渇し得るため、クライアント側で参照系の呼び出し予算を確保してください。
>
> 複数サイトを束ねる運用では、参照系（1000 回/時）と制御系（200 回/時）を**独立したバケット**で管理する [VPP API](vpp-api-v1.md#24-レートリミット) の利用を推奨します。

> **`/auth/refresh` のレートリミット**: 認証エンドポイント（`{認証ホスト}`）は API 本体とは別ホストのため上記バケットには含まれず、**Refresh Token 単位の独立したバケット**が適用されます（物理 EMS API・VPP API 共通）。上限値は API 本体と同じ **1000 回 / 1 時間**（スライディングウィンドウ）で、カウント単位のみ EMS ID / VPP ID ではなく Refresh Token になります。Access Token の有効期限は 30 日のため、通常運用でこの上限に達することはありません。

レスポンスヘッダー:

| ヘッダー | 説明 |
|---------|------|
| `X-RateLimit-Limit` | 上限リクエスト数（1000）|
| `X-RateLimit-Remaining` | 残りリクエスト数 |
| `X-RateLimit-Reset` | カウントリセット時刻（Unix 時刻、秒）|
| `X-RateLimit-Reset-After` | リセットまでの残り秒数 |
| `Retry-After` | 429 のレスポンスで返す。再試行までの秒数（整数）|

超過時は `429 Too Many Requests`（[サンプル集 B.10](ems-openapi-v2-samples.md#b10-エラーレスポンス)）。

---

## 6. API 一覧

| No. | カテゴリ | エンドポイント | メソッド | 対象種別 | 概要 |
|-----|----------|---------------|----------|----------|------|
| 1 | **認証** | `/auth/refresh` | POST | 全 | Access Token 取得 |
| 2 | **リアルタイム状態（概要）** | `/status` | GET | 全 | **概要レベル**（一覧監視用、最小限のフィールド：状態、`current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw`、`fcr_active`、`dr_active`、能力可用量（`import/export_*_available`）、`output_control_limit`、`has_warning`、計測時刻）|
| 2-1 | **リアルタイム状態（詳細）** | `/status/details` | GET | 全 | **詳細レベル**（ドリルダウン分析用、概要 + `active_sku` / `last_dispatch_status` / `fcr_response_kw` / `soc` / `dr_target/actual_reduction_kw` / `output_control_reason` / `irradiance_w_m2` / `components[]` 等。将来の無効電力系フィールドもこちらに集約。静的属性（`fcr_capable` / `dr_capable` 等）は `/specifications` で取得）|
| 3 | **仕様情報** | `/specifications` | GET | 全 | 定格仕様 |
| 4 | **有効電力制御** | `/control/active_power` | POST | 全 | スケジュール指示（kW 系の指令。即座指示は v2.3 で廃止。無効電力は将来 `/control/reactive_power` で別途追加予定）|
| 5 | **有効電力スケジュール管理** | `/control/active_power/schedules` | GET/DELETE | 全 | 取得（**過去 30 日 〜 未来 90 日**）・取り消し（未実行は削除、実行中は打ち切り。時間帯指定も可）。kW 系スケジュールのみ管理（無効電力スケジュールは将来 `/control/reactive_power/schedules` で別途追加予定）|
| 6 | **ベースライン管理** | `/baseline` | GET/POST | `consumer` component を含むサイト | DR 履行評価用の **30 分粒度ベースライン値**（kW）の登録・取得。算定ロジックはアグリゲーター側、API は値ストア（[§9.6](#96-ベースライン管理-baseline) 参照）|
| 7 | **瞬時電力履歴** | `/measurements/active_power` | POST | 全 | 時系列電力値（kW）。**保管 60 日 / サンプリング間隔 `1` / `60` / `1800` / `3600` / `86400` 秒の 5 値（デフォルト 60）/ 取得期間 最大 31 日**。共通: `current_kw` / `delta_kw` / `dispatched_delta_kw` / `fcr_response_kw` / `baseline_kw` / `actual_frequency` / `active_sku` / `compound_breakdown`（`compound` の指令の実行中）。種別固有: `soc`（battery）/ `irradiance_w_m2`（generator PV）/ `output_control_limit`（battery / generator）/ `dr_active` / `dr_target_reduction_kw` / `dr_actual_reduction_kw`（consumer）/ `components`（`components.length ≥ 2` のサイト）。**最大時系列ポイント数 44,640 件**（31日 × 24時間 × 60ポイント/時 = 60秒間隔基準。期間と `interval_seconds` の組み合わせで決まる） |
| 8 | **電力量履歴** | `/measurements/energy` | POST | 全 | 期間内累積電力量（kWh）。**保管 12 か月（365 日）/ 最小取得期間 60 秒 / レスポンスは常に `data[]` 形式（省略時は期間全体 1 レコード、`interval_seconds`（`1800` / `3600` / `86400`）指定でコマ別・日次の時系列）**。共通: `import_kwh` / `export_kwh` / `baseline_kwh`。助成区分別: `fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh`。抑制量内訳: `curtailed_kwh` / `fit_curtailed_kwh` / `non_firm_curtailed_kwh` / `manual_curtailed_kwh`。インバランス: `imbalance_kwh`（FIP/non_sub）。DR 履行: `dr_delivered_kwh` / `dr_dispatched_count` / `dr_total_dispatched_minutes`。経路追跡（`components.length ≥ 2` のサイト）: `self_consumed_kwh` / `grid_to_load_kwh` / `from_generator_kwh` / `from_grid_kwh` / `to_grid_kwh` / `to_load_kwh` / `to_battery_kwh`。負荷消費: `consumption_kwh`。集計ルールは [§9.8 集計ルール](#集計ルール) 参照 |
| 9 | **運転計画** | `/serviceplan` | GET | 全 | 30 分刻み 48 件運転計画 |

> **FCR パラメータについて**: 一次調整力（FCR）応動の動作パラメータ（基準周波数、不感帯、調定率）は **EMS運用担当による事前設定のみ** で、API からの変更はサポートしません。FCR 応動状態の確認は `/status` の `fcr_active`、および `/status/details` の `fcr_response_kw`（0 より大きければ FCR を含む指令の実行中。[§9.2.2](#922-statusdetails-詳細)）と `active_sku` で参照してください（v1.x の `/fcr/config` は廃止）。

---

## 7. 市場応札 SKU 一覧

> **「入札」と「応札」の使い分け**: 業界慣行として JEPX（kWh 市場）では「**入札**」、需給調整市場・容量市場・ネガワット市場では「**応札**」を使用します。本仕様では市場主催側の動作（応札受付）と、自発的な提案行為（応札）の両方を**「応札」**で表記しますが、[§10.2](#102-jepx-スポット市場jepx-da前日約定)/[§10.3](#103-jepx-時間前市場jepx-ttv) の JEPX 関連シーケンス図のみ「入札」を用います。意味的には同義です。

| SKU | 正式名称 | 日本語名 | battery component | generator component※ | consumer component (DR) |
|-----|----------|----------|:-------:|:----------:|:-------------:|
| `fcr` | Frequency Containment Reserve | 一次調整力 | ○ | △ | ○ ※高速応答可能DR |
| `s-frr` | Slow Frequency Restoration Reserve | 二次調整力① | ○ | △ | ○ |
| `frr` | Frequency Restoration Reserve | 二次調整力② | ○ | △ | ○ |
| `rr` | Replacement Reserve | 三次調整力① | ○ | △ | ○ |
| `rr-fit` | Replacement Reserve FIT | 三次調整力② | ○ | △ | ○ |
| `compound` | Compound Balancing Product | **複合商品**（一次調整力 / 二次調整力① / 二次調整力② / 三次調整力①の最大 4 商品を 1 約定で兼ねる前日商品。**`rr-fit`（三次調整力②）は FIT 予測誤差吸収用の別建て市場のため複合対象外**）| ○ | △ | ○ |
| `jepx-da` | JEPX Day Ahead | JEPXスポット | ○ | ○ FIP/non-sub | - |
| `jepx-ttv` | JEPX TTV | JEPX時間前 | ○ | ○ FIP/non-sub | - |
| `negawatt-spot` | Negawatt Spot | ネガワット・スポット | △ ※battery | - | ○ |
| `null`（省略可）| なし | 市場応札なし | ○ | ○ | ○ |

> ※battery: battery の `negawatt-spot` は、consumer component を含むサイトでの放電による負荷補填に限る（逆潮流させない。battery 単機サイト・consumer を含まないサイトは不可。[§9.4](#dr-指示の追加バリデーション)）。

> 表の列は **component_type 単位** の応札可否を示す。`components.length ≥ 2` のサイトの応札可能 SKU は、各 component の能力の OR 集約に、サイトの制約（逆潮流の可否・制度区分。[§3.3](#33-サイトの典型構成)）を加えて判定する（結果は `site_capability.marketable`。[§3.1](#31-統一リソースモデルcomponents-ベース)、[§3.5](#35-サイト分類フラグsite_capability--site_constraints) 参照）。

> ※ **generator は `generator_kind` × `incentive_type` で参加可否が決定**。`△` は条件付き可（[§7.3 SKU × generator_kind 対応表](#73-sku--generator_kind-対応表) 参照）。**`incentive_type: "fit"` の電源は需給調整市場・JEPX 全 SKU で応札不可**（FIT制度で売電先固定のため）。

> **複合商品（`compound`）について**: 不等時性を考慮した需給調整市場の前日商品（[§7.4 複合商品](#74-複合商品-compound) 参照）。
>
> - **対象商品**: **一次調整力 (`fcr`) / 二次調整力① (`s-frr`) / 二次調整力② (`frr`) / 三次調整力① (`rr`)** の中から **2 商品以上の組み合わせ** を 1 つの約定で兼ねる。
> - **応動制御**: `delta_kw`（FCR 以外の商品に対する指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値）。原則として、FCR 以外の商品の ΔkW 約定量の最大値が上限）と `fcr_response_kw`（FCR 部分の双方向応動幅、FCR を含む場合）で行う。
> - **複合 ΔkW 約定量**: **複合 ΔkW 約定量を一次を含む全商品の最大値とする内数ロジック**で運用される。
> - **約定量の内訳**: `compound_breakdown`（任意）で渡す。
> - **対象外の商品**: **`rr-fit`（三次調整力②）は FIT 電源の予測誤差吸収のための別建て市場（応札主体は調整力供出者であり FIT 電源自体は応札しない）で、複合商品の対象外**。
>
> **二次調整力①（`s-frr`）の LFC 信号**: 二次調整力①は、一般送配電事業者が専用線オンラインで LFC 制御周期（0.5 秒〜数十秒）ごとに指令する商品で、簡易指令システムでは参入できない（取引規程別冊（二次調整力①）第 26 条・第 35 条）。本 API のスケジュールは受付の 1 分先からの登録のため、LFC 信号への追従は本 API の範囲外とする。
>
> - **受け付ける指令**: `sku: "s-frr"` の指令と、`s-frr` を含む `compound` の指令は受け付ける。
> - **`delta_kw`**: `delta_kw` は、アグリゲーターが本 API で渡す、FCR 以外の商品に対する指令値である。二次調整力①の分を含むかどうかは、次のとおり指令方法による。
> - **LFC 信号を設備が専用線で直接受ける構成**: 二次調整力①の LFC 信号を、設備が専用線で一般送配電事業者から直接受ける構成では、その分はアグリゲーターの指令値に含まれない（本 API の範囲外。専用線の接続と応動は本仕様では規定しない）。本 API には約定の時間帯を登録する。この場合、`sku: "s-frr"` の指令と、FCR 以外の商品が `s-frr` だけの `compound` の指令では、`delta_kw` は通常 0.0 のままになる（`frr` / `rr` を含む `compound` では、`frr` / `rr` に対する指令値を指定する）。
> - **アグリゲーターが二次調整力①の分を含む指令値を渡す場合**: `delta_kw` に含める（`sku: "s-frr"` の指令では、その指令値を `delta_kw` に指定する）。
> - **どちらになるか**: 属地エリアの一般送配電事業者との協議で決まる指令方法による。取引規程では、二次調整力①を二次調整力②・三次調整力①・三次調整力②と組み合わせて約定した場合、二次調整力②・三次調整力①・三次調整力②の指令方法も協議による、としている（取引規程別冊（複合約定）第 35 条・別表３の引用。三次調整力②（`rr-fit`）は本 API では `compound` の対象外。一次調整力と二次調整力①だけの組み合わせでは、二次調整力①は二次調整力①の方法）。
> - **約定量**: `contracted_kw`（`compound` は `compound_breakdown`）で渡せる（どちらも任意）。約定量の内訳（`compound_breakdown`）と複合 ΔkW 約定量には、どの場合も二次調整力①を含める。

> **`sku: null` の用途**: **市場応札を伴わない運用指令**全般で使用（充電・放電・待機・自家消費・テスト運転等）。`sku` フィールドの省略も `null` と同等に扱われます。`active_sku: null`（応動状態フィールド）の表現と整合。詳細は [§10.7](#107-非市場応札の運用指令sku-null) 参照。

### 7.1 voltage_class と SKU の関係

電圧階級と SKU の組み合わせは **直接の制約はありません**（FCR の低圧アグリゲート対応など、近年の制度改正で全 SKU が全 voltage_class で参加可能）。実用上の制約は **市場ごとの最低応札量（kW）** であり、低圧の単機リソースでは応札量が不足するため、**アグリゲート（VPP）経由の応札**が必要になります。

| voltage_class | 単独応札の現実的可否 | アグリゲート経由 |
|---------------|:-------------------:|:---------------:|
| `low`（低圧）| 通常は応札量不足（単機 50 kVA 未満）| **○ 全 SKU 可能**（VPP で複数サイトを束ねる）|
| `high`（高圧）| 中〜大規模なら可（応札量による）| ○ 全 SKU 可能 |
| `extra_high`（特別高圧）| ○ 全 SKU 単独可 | ○ |

### 7.2 SKU フィールドの命名規則

文脈ごとに SKU を表すフィールド名が異なります:

| フィールド名 | 文脈 | 意味 |
|-----------|------|------|
| `sku` | `/control/active_power` リクエスト、`/control/active_power/schedules` 各要素 | 指令時に指定する応札商品（**意図値**）|
| `active_sku` | `/status/details`（全種別）、`/measurements/active_power` | **現在応動中の SKU**（非応動時 `null`）。**複合商品応動中は `"compound"`** を返す。同じ時刻に実行されるスケジュールは 1 つだけ（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）で、その `sku` を返す。`status: 9` の間は `active_sku` は `null`（[§9.4](#94-有効電力制御-controlactive_power)）。FCR を含む指令（`fcr`、または FCR を含む `compound`）が実行中かどうかは、`active_sku` ではなく `fcr_response_kw` が 0 より大きいことで判定する。複合商品の内訳（`compound_breakdown`）は `/status`・`/status/details` には含まないため、必要に応じて `/control/active_power/schedules` GET、`/measurements/active_power`（`compound` の指令の実行中）、または直近の `/control/active_power` レスポンスで参照する |
| `scheduled_sku` | `/serviceplan` plans 各要素 | 当該 30 分スロットで**予定されている SKU**（未予定時 `null`）|

### 7.3 SKU × generator_kind 対応表

**generator component を含むサイト**の参加可否は `generator_kind` と契約上の制度区分（FIT/FIP/non_subsidized）の組み合わせで EMS運用担当が登録時に判定し、結果は `site_capability.marketable` 配列に反映される（[§7](#7-市場応札-sku-一覧) SKU 一覧の `△` の詳細）。

| generator_kind | fcr | s-frr | frr | rr | rr-fit | compound | jepx-da | jepx-ttv | 備考 |
|---------------|:---:|:-----:|:---:|:--:|:------:|:--------:|:-------:|:--------:|------|
| `thermal` | ○ | ○ | ○ | ○ | ○ | ○ | ○ FIP/non-sub | ○ FIP/non-sub | ディスパッチ可能・調整力主力 |
| `pumped_storage` | ○ | ○ | ○ | ○ | ○ | ○ | ○ FIP/non-sub | ○ FIP/non-sub | 双方向（発電/ポンプ運転）|
| `biomass` | △ | ○ | ○ | ○ | ○ | ○ | ○ FIP/non-sub | ○ FIP/non-sub | FCR は応答速度要件次第 |
| `hydro` | △ | △ | ○（調整可能型）| ○（調整可能型）| ○（調整可能型）| △ | ○ FIP/non-sub | ○ FIP/non-sub | 調整可能型のみ調整力可 |
| `pv` | - | - | - | - | - | - | ○ FIP/non-sub | ○ FIP/non-sub | 変動電源・出力制御のみ |
| `wind` | - | - | - | - | - | - | ○ FIP/non-sub | ○ FIP/non-sub | 変動電源・出力制御のみ |
| `other` | 個別判定 | 個別判定 | 個別判定 | 個別判定 | 個別判定 | 個別判定 | 個別判定 | 個別判定 | 設備特性により判定 |

> **`incentive_type: "fit"` 制約**: FIT 認定電源は売電先・売電価格が固定されているため、**全ての市場応札 SKU で参加不可**（[§9.4 バリデーション](#バリデーション) 参照）。`generator_kind` に関わらず適用される。

> **「個別判定」の運用**: `generator_kind: "other"` および `△` 判定は、設備の応答速度・最低出力・運用制約により、EMS運用担当・市場運営機関との事前協議で参加可否を決定する。協議の結果は `site_capability.marketable` に反映され、本 API は `marketable` だけで判定する（設備特性を個別には検証しない）。

### 7.4 複合商品 (`compound`)

需給調整市場における**不等時性を考慮した前日商品**。一次調整力 / 二次調整力① / 二次調整力② / 三次調整力① の **必要量がピークとなるタイミングが各商品で異なる**ことを利用し、1 つのリソースに複数商品を入札させて調達コストを低減する仕組み（取引規程別冊（複合約定）準拠、複合約定の導入により調達量を約 4 割低減できることが確認されている）。

#### 対象商品

| 商品 | SKU | 複合対象 |
|---|---|:---:|
| 一次調整力 | `fcr` | ✅ |
| 二次調整力① | `s-frr` | ✅ |
| 二次調整力② | `frr` | ✅ |
| 三次調整力① | `rr` | ✅ |
| 三次調整力② | `rr-fit` | ❌ FIT 予測誤差吸収用の別建て市場のため複合対象外 |

複合商品応札時は、上記 4 商品から **2 つ以上** を組み合わせる。約定量の内訳は `compound_breakdown` で渡す（任意）。

#### 内数ロジック（取引規程別冊「複合約定」準拠）

複合商品は **「最大量を入札した商品」+「他商品はその内数として包含」** という構造を取る。

```
リソース能力:    15 MW 以上を放電できる蓄電池
複合応札:        一次  5MW  + 二次①  8MW + 二次② 10MW + 三次① 15MW
                ↓ 各商品の必要応動タイミングが異なる
複合 ΔkW 約定量: max(5, 8, 10, 15) = 15 MW   ← 全商品の最大値（三次①）、これを供出可能状態に維持
内訳:            一次 5 MW・二次① 8 MW・二次② 10 MW は、三次① 15 MW の内数
```

**重要**:

- リソースが供出するのは **複合 ΔkW 約定量（最大値）のみ**（合計 38 MW ではない）
- 供出可能な状態に維持する量は複合 ΔkW 約定量である（アセスメントⅠ）。指令への追従は、約定している商品それぞれの許容範囲を組み合わせて評価される（アセスメントⅡ。取引規程別冊（複合約定）第 39 条）

**本 API での表現**: 複合 ΔkW 約定量は、需給調整市場の定義どおり、一次を含む全商品の ΔkW 約定量の最大値とする。本 API では、指令値と約定量を次の 3 つの項目に分けて渡す。

- **`delta_kw`**: アグリゲーターが本 API で渡す、単方向の商品（FCR 以外の商品。`s-frr` / `frr` / `rr`）に対する指令値（二次調整力①の LFC 信号を設備が専用線で TSO から直接受ける構成では、`s-frr` の分は含まれない。アグリゲーターが `s-frr` の分を含む指令値を渡す場合は、含める。どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法による。[§7](#7-市場応札-sku-一覧) の注記）。指令値で、原則として `s-frr` / `frr` / `rr` の約定量の最大値を上限に変わる（余力活用に関する契約がある場合は、この範囲を超えることがある。最初の指令を受けるまでは 0.0。[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）。
- **`fcr_response_kw`**: 一次の ΔkW 約定量（規程上は上げ方向の量。本 API は同じ幅を上下両方向の応動幅として扱う）。
- **`compound_breakdown`**（任意）: 約定量の内訳（`delta_kw` に `s-frr` の分を含めるかどうかにかかわらず、`s-frr` の約定量を含める）。

複合 ΔkW 約定量は、次のとおり求める。

- **`compound_breakdown` を指定した場合**: max(`s-frr` / `frr` / `rr` の絶対値の最大値, `fcr_response_kw`)
- **`compound_breakdown` を省略した場合**: max(`|delta_kw|`, `fcr_response_kw`)（`delta_kw` を約定量とみなす）

暫定スケジュール（`delta_kw: 0.0`）で約定量（`contracted_kw` / `compound_breakdown`）を省略すると、約定量は 0（FCR を含む `compound` は `fcr_response_kw`）とみなされ、EMS は指令型の商品の分の容量を維持しない。容量を維持させる場合は約定量を指定する。

一次が最大の約定（例: 一次 2,000 kW + 三次① 1,000 kW）では、`fcr_response_kw`（2000.0）が `|delta_kw|`（1000.0 以下）を超える（v2.3 までは `fcr_response_kw` を `|delta_kw|` 以下に制限していたため、この約定は登録できなかった）。

#### 複合商品のリクエストフィールド構成

複合商品では **応動制御に実際に使うフィールドはトップレベルに昇格** し、`compound_breakdown` は全 SKU の約定量の内訳として扱う:

| フィールド | 必須 / 任意 | 意味 |
|------|:--:|------|
| `delta_kw` | **必須** | アグリゲーターが本 API で渡す、FCR 以外の SKU（`s-frr` / `frr` / `rr`）に対する指令値（単方向 Δ。0.0 も可）。原則として FCR 以外の SKU の ΔkW 約定量の最大値が上限で、約定量と同じ量の指令ではこの最大値と一致する。`s-frr` の分は、LFC 信号を設備が専用線で TSO から直接受ける構成では含まれず、アグリゲーターが `s-frr` の分を含む指令値を渡す場合は含める（[§7](#7-市場応札-sku-一覧) の注記）|
| `fcr_response_kw` | FCR を含む場合のみ指定 | FCR 部分の双方向応動幅（0 より大きい絶対値。一次が最大の約定では `\|delta_kw\|` を超える。スタンドアロン FCR と同じ意味）|
| `compound_breakdown` | **任意** | 複合に含まれる**全 SKU の ΔkW 約定量の内訳**（FCR を含む場合は `fcr_response_kw` キーも含められる。FCR 以外の商品が 2 つ以上ある場合、このキーは任意。一次と FCR 以外の 1 商品だけの複合で内訳を渡す場合は、このキーも含める）。指定した場合、EMS は内訳から求めた複合 ΔkW 約定量（上記「本 API での表現」）分の容量を供出可能状態で維持する。省略した場合は、`\|delta_kw\|` と `fcr_response_kw` の大きいほうを複合 ΔkW 約定量とみなす |

```json
{
  "sku": "compound",
  "delta_kw": -15000.0,              // TSO の指令値（15 MW 放電方向。この例は約定量と同じ量の指令）
  "fcr_response_kw": 5000.0,         // FCR 双方向応動幅 ±5 MW（複合に FCR を含むとき）
  "compound_breakdown": {           // 約定量の内訳（任意）、全 SKU
    "fcr_response_kw": 5000.0,        // FCR ±5 MW（トップレベル `fcr_response_kw` と同値）
    "s-frr": -8000.0,                 // 二次① 8 MW 放電方向（内数）
    "frr":  -10000.0,                 // 二次② 10 MW 放電方向（内数）
    "rr":   -15000.0                  // 三次① 15 MW 放電方向（FCR 以外の最大値 = delta_kw の上限）
  },
  "baseline_kw": 0.0
}
```

`compound_breakdown` 内の各キーの意味:

| キー | 値の型・意味 | 符号 |
|------|------|------|
| `fcr_response_kw` | number、FCR 双方向応動幅 | **0 より大きい**（絶対値）、トップレベル `fcr_response_kw` と同値 |
| `s-frr` / `frr` / `rr` | number（-999999.9〜999999.9、0 を除く）、各商品の ΔkW 約定量 | 0 以外で、**互いに同符号**（符号で約定の方向を示す。`delta_kw` の符号とは独立）。約定のない商品のキーは含めない |

**位置づけ**: `compound_breakdown` は約定量の内訳であり、`sku: "compound"` 指令時の必須フィールドではない。出力の目標を決めるのは **トップレベルの `delta_kw` / `fcr_response_kw`** で、`compound_breakdown` は、維持する容量と、同方向に重畳した場合のクリップの上限（どちらも複合 ΔkW 約定量が基準。クリップの詳細は下記）の算出、および応札内訳の記録・監査に使う。

**バリデーションルール（指定された場合のみ）**:

- キー数 ≥ 2（単一商品なら `compound` を使わず単独 SKU で応札）。一次と FCR 以外の 1 商品だけの複合で内訳を渡す場合は、`fcr_response_kw` キーも含める（含めないとキー数が 1 になり、400 `compound_breakdown_invalid_key`）
- 許可されるキーは `fcr_response_kw` / `s-frr` / `frr` / `rr` のみ（`rr-fit` 等は不可）
- `compound_breakdown.fcr_response_kw` を含む場合、**トップレベル `fcr_response_kw` と一致**（トップレベルの `fcr_response_kw` を指定していない場合も不一致とし、400 `compound_breakdown_max_mismatch`。トップレベルだけを指定し、内訳にこのキーを含めないのは、FCR 以外の商品が 2 つ以上ある場合は可）
- **`fcr_response_kw` の値は 0 より大きい**（双方向応動幅のため絶対値。0 以下は、トップレベルとの一致より先に判定し、400 `compound_breakdown_sign_mismatch`）
- **`s-frr` / `frr` / `rr` の値は互いに同符号**（符号で約定の方向を示す。`delta_kw` の符号とは一致しなくてよく、約定の向きと逆向きの指令（余力活用に関する契約。[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）にも内訳を付けられる。v2.3 までは `delta_kw` と同符号に制限していた）。0 は指定できない（約定のない商品のキーは含めない）
- `s-frr` / `frr` / `rr` の値と `|delta_kw|` の大小は検証しない（指令値は原則として約定量の範囲内だが、余力活用に関する契約があるリソースには約定量の範囲を上回る指令がある。[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)。v2.3 までは「最大値 = `|delta_kw|`」で、各値も `|delta_kw|` 以下に制限していた）

#### 複合商品 + FCR の応動セマンティクス

リソースは複合 ΔkW 約定量（上記「本 API での表現」）分の容量（`baseline_kw` を起点に数え、指令値で出力している分を含む。FCR を含む場合は、約定と逆の向きにも `fcr_response_kw` 分の応動幅を保つ。[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）を「供出可能状態」で維持し、その内訳の各 SKU は以下の応動方式で並行動作する:

| compound_breakdown キー | 応動方式 | 指令経路 | 応動方向 | 応動レンジ |
|---|---|---|---|---|
| `fcr_response_kw` | **自律応動**（EMS制御装置が周波数偏差検知）| 周波数信号（系統から直接）| 双方向 | `baseline_kw ± fcr_response_kw`（トップレベル。`delta_kw` が 0.0 以外の間は、指令値の水準 `baseline_kw + delta_kw` を中心に重なる。下記「同時応動時の重畳とクリップ」）|
| `frr` / `rr` | **指令型**（TSO の指令に従って出力を変える商品）| TSO → アグリゲーター → API → EMS | 単方向（`delta_kw` の符号の向きに応動）| `baseline_kw + delta_kw`（指令値。`compound_breakdown.<sku>` は各商品の約定量）|
| `s-frr` | **LFC 型** | 指令方法による（[§7](#7-市場応札-sku-一覧) の注記）。LFC 信号を設備が専用線で直接受ける構成では、TSO → EMS（専用線。本 API の範囲外）で、本 API には約定の時間帯を登録する（約定量の指定は任意）。アグリゲーターが `s-frr` の分を含む指令値を渡す場合は、アグリゲーター → API → EMS | 単方向（約定の向き。LFC 信号、または指令値による）| LFC 信号への追従は本 API の範囲外で、LFC 信号による応動は本仕様では規定しない。LFC 信号を設備が専用線で直接受ける構成では、`s-frr` の分は `delta_kw` に含まれない（FCR 以外の商品が `s-frr` だけの場合、`delta_kw` は通常 0.0 のまま）。アグリゲーターが `s-frr` の分を含む指令値を渡す場合は、`delta_kw` に含める。`compound_breakdown.s-frr` は、どの場合も約定量 |

> **同時応動時の重畳とクリップ**: 各 SKU の活性化タイミングが異なるため瞬間最大は max(各値) で十分（内数ロジック）。万一 FCR とほかの SKU が同方向で重畳した場合は、リソース容量の超過を防ぐため、`baseline_kw` からの `delta_kw` の方向の変化量を、次の上限でクリップする。FCR の応動は、指令値の水準（`baseline_kw + delta_kw`）を中心に重なる。`delta_kw` と逆の方向には FCR だけが応動し、応動量は、指令値の水準から `fcr_response_kw` までとする。
>
> | 指令 | `delta_kw` の方向の変化量の上限 |
> |------|------|
> | `delta_kw` が内訳と同符号、または内訳を省略 | 複合 ΔkW 約定量（上記「本 API での表現」）と `\|delta_kw\|` の大きいほう |
> | `delta_kw` が内訳と逆符号（約定の向きと逆向きの指令）| `\|delta_kw\|` と `fcr_response_kw` の大きいほう（内訳は、約定の向きに維持する容量の算出だけに使う）|
> | `delta_kw: 0.0` | クリップは働かない（FCR だけが応動する）|
>
> **内訳を省略した場合のクリップ**: `compound_breakdown` を省略すると、複合 ΔkW 約定量は `|delta_kw|` と `fcr_response_kw` の大きいほうになる。このため、約定量より小さい指令値を登録すると、`delta_kw` の方向の FCR の応動量が `fcr_response_kw` より小さくなる場合がある（例: 三次調整力① 15,000 kW・一次調整力 5,000 kW の約定で、内訳を省略して `delta_kw: -3000.0`、`fcr_response_kw: 5000.0` を登録すると、上限は 5,000 kW で、同方向の FCR の応動は 2,000 kW まで）。`compound_breakdown` は必須ではないが、FCR を含む `compound` で約定量より小さい指令値を登録する場合は、指定すればこの低下を避けられる。

#### 商品区分跨ぎの指令タイミング（取引規程別冊 各商品 第 35 条・別冊（複合約定）別表３）

指令のタイミングは商品ごとに異なる（簡易指令システムの場合）。

- **指令の期限**: 二次調整力②は到達時刻の 5 分前まで、三次調整力①は 15 分前まで、三次調整力②は対象の 30 分コマの 60 分前までに指令される。
- **最初の商品ブロック**: 約定した最初の商品ブロックの指令は、二次調整力②は開始後 5 分、三次調整力①は開始後 15 分を到達時刻とする。
- **連続して約定した場合**: 同一リソースが連続して約定し、後続の商品ブロックが二次調整力②（三次調整力①）の場合、後続の最初の指令はブロック開始時刻を到達時刻とし、開始の 5 分前（15 分前）までに届く。
- **複数の商品区分で約定している場合**: 同一提供期間に複数の商品区分で約定している場合、どの別冊の第 35 条に従うかは別冊（複合約定）別表３による（二次調整力②と三次調整力①の組み合わせは二次調整力②の方法。二次調整力①を二次調整力②・三次調整力①・三次調整力②と組み合わせた場合は、属地エリアの一般送配電事業者と協議した方法。一次調整力と二次調整力①だけの組み合わせでは、二次調整力①は二次調整力①の方法。以上は別表３の引用で、三次調整力②（`rr-fit`）は本 API では `compound` の対象外）。
- **専用線オンライン**: 専用線オンラインの指令方法は、各別冊 第 35 条第 1 項(2) と別表２による。

例（複合商品と二次調整力②を連続して約定した場合。時刻は例示。数値は約定量で、`delta_kw` には TSO の指令値を指定する）:

```
          9:00   10:00  11:00  12:00  13:00  14:00  15:00  16:00  17:00  18:00
          |== compound 20MW ===|===== frr 10MW =====|== compound 20MW ===|
          （compound = 複合、frr = 二次②）

指令の受信:
  9:00 まで  → 最初の商品ブロックの指令（到達時刻は、二次②は 9:05、三次①は 9:15）
  11:55 まで → 二次②の指令（12:00 を到達時刻。後続の商品ブロックが二次②の場合）
  14:55 まで → 複合の指令（15:00 を到達時刻。後続が複合商品の場合の扱いは、別表３と属地エリアの一般送配電事業者に確認する）
```

1 サイトで同一時間帯に複合商品と単独商品の指令を並行して実行することはできない（[§9.5.1 スケジュール重複時の動作](#951-スケジュール重複時の動作後勝ちルール) の後勝ちルールは SKU を問わず適用され、後に登録した指令が上書きする）。上の例のように、約定ブロックごとに時間帯を分けて登録する。

> **参考**: 取引規程別冊（二次調整力②）・（三次調整力①）第 35 条第 1 項(1)、別冊（三次調整力②）第 35 条第 1 項、別冊（複合約定）第 35 条・別表３

---

## 8. パラメータ範囲仕様

> **注意**: 同名パラメータ `start_time` / `end_time` は文脈ごとに意味が異なります（スケジュール登録は未来時刻、履歴取得は過去時刻。取り消し（DELETE）の時間帯指定は [§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）。各 API セクションで個別に明示します。

### 8.1 有効電力制御パラメータ

| パラメータ | 最小値 | 最大値 | 単位 | 適用種別 | 備考 |
|-----------|-------|-------|------|----------|------|
| `delta_kw` | -999999.9 | 999999.9 | kW | 全 | **指令値** = 連系点基準の単方向Δ電力（baseline からの差分）。需給調整市場の SKU では TSO の指令値で、原則として ΔkW 約定量が上限（[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）。**FCR 以外の SKU で必須（`site_kw` 指定時を除く）、FCR では指定不可**。**小数第 1 位まで指定可**。0.0 も指定可（応動量 0 の指令、[§9.4](#バリデーション)）|
| `fcr_response_kw` | 0 より大きい | 999999.9 | kW | `site_capability.fcr_capable: true` のサイト | **FCR 応動可能量**（双方向幅、絶対値）。**`sku: "fcr"` で必須、`sku: "compound"` では複合に FCR を含む場合のみ指定可、それ以外の SKU では指定不可**。**小数第 1 位まで指定可** |
| `compound_breakdown` | - | - | - | `sku: "compound"` 時のみ（任意）| 複合商品の約定量の内訳（オブジェクト、`fcr_response_kw` / `s-frr` / `frr` / `rr` の 2 つ以上の組み合わせ）。出力の目標はトップレベル `delta_kw` / `fcr_response_kw` で決まり、本フィールドは**全 SKU の ΔkW 約定量の内訳**（指定された場合のみバリデーションを適用、詳細は [§7.4](#74-複合商品-compound) 参照）|
| `contracted_kw` | -999999.9 | 999999.9（0 を除く）| kW | `s-frr` / `frr` / `rr` / `rr-fit` の指令で `delta_kw` を指定する場合（任意。`site_kw` の指令では不可）| **ΔkW 約定量**（符号で約定の方向を示す。`delta_kw` との符号・大小の関係は検証しない）。**小数第 1 位まで指定可**。省略した場合は `\|delta_kw\|` を約定量とみなす（[§9.4](#バリデーション)）|
| `baseline_kw` | -999999.9 | 999999.9 | kW | 全 | ベースライン電力（連系点基準、generator では計画発電量を負値で指定）。**小数第 1 位まで指定可**。省略時は 0。consumer 単機サイトへの指令（SKU を問わない）と、`components.length ≥ 2` のサイトへの `negawatt-spot` の指令では、指定しても無視し、`/baseline` の登録値を使う |
| `site_kw` | -999999.9 | 999999.9 | kW | 全（主に `components.length ≥ 2`。単機サイトでは `delta_kw` の指令と同じ意味になる）| サイトレベル目標電力（連系点絶対値）。`delta_kw` の代わりに指定（同時指定不可、`sku: "fcr"` / `"compound"` では指定不可）。**小数第 1 位まで指定可** |

> **約定量を省略した暫定スケジュール**: 暫定スケジュール（`delta_kw: 0.0`）で約定量（`contracted_kw` / `compound_breakdown`）を省略すると、約定量は 0（FCR を含む `compound` は `fcr_response_kw`）とみなされ、EMS は指令型の商品の分の容量を維持しない。容量を維持させる場合は約定量を指定する（[§9.4](#バリデーション) / [§7.4](#74-複合商品-compound)）。

### 8.2 スケジュール登録パラメータ（未来時刻）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| `start_time` | 現在時刻+1分 | 現在時刻+90日 | - | 1 分単位で設定可能 |
| `end_time` | `start_time`+1分 | `start_time`+24時間 | - | 1 分単位で設定可能 |

範囲外の時刻、または秒以下が 0 でない時刻（例: `2025-06-13T15:22:30Z`）は 400 `invalid_parameter` となる。

VPP API から配信されるスケジュールには、`start_time` の下限（現在時刻+1分）を適用しない。配信時点で `start_time` を過ぎている場合は、配信時点を分単位に切り上げた時刻（配信時点が分の境界ちょうどの場合は、その翌分）から `end_time` までを登録する（残りが 1 分未満の場合は登録しない。[vpp-api-v1.md §6](vpp-api-v1.md#6-有効電力制御-controlactive_power)）。VPP API から配信される取り消し（DELETE）にも、取り消しの時刻の下限（受付時刻+1分）を適用しない（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）。

### 8.3 履歴取得パラメータ（過去時刻）

データの**保管期間**と**サンプルレート**は API ごとに異なります。

#### 8.3.1 `/measurements/active_power`（瞬時電力履歴）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| `start_time` | 現在時刻-60日 | 現在時刻 | - | **保管期間 60 日**。それ以前のデータは取得不可（404）|
| `end_time` | `start_time`+1秒 | 現在時刻 | - | start_time より未来かつ現在時刻以前 |
| 取得期間（`end_time - start_time`）| 1秒 | 31日 | - | 上限超過時は 410 `period_too_long` |
| 時系列ポイント数 | - | 44,640 | 件 | `ceil((end_time - start_time) / interval_seconds)`。超過時は 410 `data_points_exceeded`（[§9.7](#97-瞬時電力履歴-measurementsactive_power)）|
| `interval_seconds` | 1 | 86400 | 秒 | サンプリング間隔。**`1`（高頻度）/ `60` / `1800` / `3600` / `86400` の 5 値のみ**指定可（それ以外は 400 `invalid_parameter`）。省略時は 60 |

#### 8.3.2 `/measurements/energy`（電力量履歴）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| `start_time` | 現在時刻-365日 | 現在時刻 | - | **保管期間 12 か月**（365 日）。それ以前のデータは取得不可（404）|
| `end_time` | `start_time`+60秒 | 現在時刻 | - | start_time より未来かつ現在時刻以前 |
| 取得期間（`end_time - start_time`）| **60秒** | 31日 | - | **最小 60 秒**から取得可能。上限超過時は 410 `period_too_long` |
| `interval_seconds` | 1800 | 86400 | 秒 | 任意。**`1800`（30 分コマ）/ `3600`（1 時間）/ `86400`（日次）の 3 値のみ**指定可（それ以外は 400 `invalid_parameter`）。省略時は期間全体 1 レコード。レスポンスは常に `data[]` 形式（[§9.8 レスポンス構造](#レスポンス構造data-統一) 参照）|
| 時系列レコード数（指定時）| - | 1,488 | 件 | `ceil(期間 / interval_seconds)`。期間上限 31 日 × `interval_seconds: 1800` = 最大 1,488 件（期間制限内で自動的に収まるため独立上限なし）|

### 8.4 ベースラインパラメータ

| パラメータ | 最小値 | 最大値 | 単位 | 適用 | 備考 |
|-----------|-------|-------|------|------|------|
| `baseline_kw` | 0 | `site_import_max_kw` | kW | `consumer` component を含むサイト | 30 分スロットのベースライン電力（連系点の受電の基準値）。**小数第 1 位まで**指定可。詳細は [§9.6](#96-ベースライン管理-baseline) 参照 |
| `method_note` | - | 64 文字 | - | 任意 | 算定方式の自由記述メモ（例: `"High 4 of 5 (adj)"`）、監査用。精算には用いない |
| スロット粒度 | 30 分 | 30 分 | - | 全 | UTC で 00 分 / 30 分境界に必須アライン |
| バルク登録件数 | 1 | 336 | 件 | POST `/baseline` | 1 リクエスト最大 1 週間分 |
| 保管期間（スロットの `start_time`）| 現在時刻-365日 | 現在時刻+90日 | - | POST / GET `/baseline` | **過去 12 か月（365 日）・未来 90 日**。範囲外のスロットの登録は 400 `invalid_parameter`、GET で `start_time` が保管期間より前の場合は 404 `data_not_available`（[§9.6.3](#963-post-baseline--登録一括) / [§9.6.4](#964-get-baseline--取得)）|
| 取得期間（`end_time - start_time`）| 30 分 | 7 日 | - | GET `/baseline` | **最大 7 日**（336 件）。超過時は 410 `baseline_query_too_large` |

> **算定方式は API レベルでは管理しない**: `High 4 of 5（当日調整あり）` 等の CBL 算定アルゴリズムはアグリゲーター側で実装し、本 API には 30 分粒度の値のみを登録する（[§9.6.1 設計方針](#961-設計方針) 参照）。

### 8.5 `/specifications` 関連定数値

| パラメータ | 最小値 | 最大値 | 単位 | 適用種別 | 備考 |
|-----------|-------|-------|------|----------|------|
| `voltage_class` | enum | enum | - | 全 | `low` / `high` / `extra_high` |
| `measurement_point` | enum | enum | - | 全 | `grid`（デフォルト、受電点）/ `device`（機器点）。選択可能な組み合わせは EMS運用担当が制度・運用ルールに基づき審査（[§3.6](#36-計測点受電点--機器点) 参照）|
| `rated_cap` | 0 | 999999 | kWh | `battery` | 定格容量 |
| `import_pwr_max` / `export_pwr_max` | 0 | 999999.9 | kW | `battery` | 定格最大受電/送電電力。**小数第 1 位まで指定可** |
| `soc_op_max` / `soc_op_min` | 0.0 | 100.0 | % | `battery` | 運用可能 SOC 範囲 |
| `rated_output_kw` | 0 | 999999.9 | kW | `generator` | 定格出力（共通）。**小数第 1 位まで指定可** |
| `min_output_kw` | 0 | `rated_output_kw` | kW | `generator` | 最低出力（ディスパッチ可能電源のみ）|
| `ramp_rate_kw_per_min` | 0 | 999999.9 | kW/分 | `generator` | 出力変化速度上限。**小数第 1 位まで指定可** |
| `pv_capacity_kw` | 0 | 999999.9 | kW | `generator` (kind=pv) | パネル定格。**小数第 1 位まで指定可** |
| `fuel_type` | 文字列 | 文字列 | - | `generator` (kind=thermal / biomass) | 燃料種別（`lng` / `coal` / `oil` / `wood_chip` 等。数値の範囲はない）|
| `upper_reservoir_capacity_kwh` | 0 | 999999999 | kWh | `generator` (kind=pumped_storage) | 上池蓄積電力量 |
| `pump_input_max_kw` | 0 | 999999.9 | kW | `generator` (kind=pumped_storage) | ポンプ運転時最大受電電力。**小数第 1 位まで指定可** |
| `contract_kw` | 0 | 999999.9 | kW | `consumer` | 契約電力。**小数第 1 位まで指定可** |
| `max_demand_kw` | 0 | 999999.9 | kW | `consumer` | 過去 1 年の最大需要。**小数第 1 位まで指定可** |
| `min_dr_reduction_kw` | 0 | `max_dr_reduction_kw` | kW | `consumer` | DR最小削減量 |
| `max_dr_reduction_kw` | `min_dr_reduction_kw` | `contract_kw` | kW | `consumer` | DR最大削減量 |
| `min_dr_duration_minutes` | 1 | 1440 | 分 | `consumer` | DR最小継続時間 |
| `min_dr_cooldown_minutes` | 0 | 1440 | 分 | `consumer` | DR発動間最小休止時間 |
| `site_import_max_kw` | 0 | 999999.9 | kW | 全（`site_constraints`）| 連系点最大受電電力（契約電力）。**小数第 1 位まで指定可** |
| `site_export_max_kw` | 0 | 999999.9 | kW | 全（`site_constraints`）| 連系点最大送電電力（連系容量、0 で逆潮流不可）。**小数第 1 位まで指定可** |
| `components[]` 要素数 | 1 | 50 | - | 全 | サイト内 component 上限（1 = 単機サイト、2 以上 = `components.length ≥ 2` のサイト）|

> **フィールド名の単位サフィックスについて**: `rated_cap`（kWh）/ `import_pwr_max`（kW）/ `export_pwr_max`（kW）は **EMS OpenAPI v1 からの互換名**のため単位サフィックスを持ちません。v2 で新設したフィールドは `rated_output_kw` / `site_import_max_kw` のように単位サフィックスを付す規約です。

### 8.6 計測値の範囲（`/status` / `/status/details` / `/measurements/active_power`）

各項目を返すエンドポイントは、[§6](#6-api-一覧) の API 一覧と [§9](#9-api-仕様) の各 API の説明を参照。

| パラメータ | 最小値 | 最大値 | 単位 | 適用種別 | 備考 |
|-----------|-------|-------|------|----------|------|
| `current_kw` | -999999.9 | 999999.9 | kW | 全 | 連系点絶対電力。**小数第 1 位まで指定可** |
| `import_energy_available` | 0 | `rated_cap` | kWh | `battery` | 連系点で受電可能な電力量。サイト全体の値は、サイト内の battery component の合計（`status: 9` の component は合計に含めない。[§9.2](#921-status-概要)）|
| `export_energy_available` | 0 | `rated_cap` | kWh | `battery` | 連系点で送電可能な電力量。サイト全体の値は、サイト内の battery component の合計（`status: 9` の component は合計に含めない。[§9.2](#921-status-概要)）|
| `import_power_available` | 0 | `import_pwr_max` | kW | `battery` / `consumer` | 連系点で受電可能な瞬時電力（consumer の上限は `contract_kw`）。最大値は component の値の上限。サイト全体の値は、component の合計（`status: 9` の component は含めない）を連系点の上限（`site_import_max_kw`）で頭打ちにした値（[§9.2](#921-status-概要)）|
| `export_power_available` | 0 | `export_pwr_max`（battery）/ `rated_output_kw`（generator） | kW | `battery`, `generator` | 連系点で送電可能な瞬時電力。最大値は component の値の上限。サイト全体の値は、component の合計（`status: 9` の component は含めない）を連系点の上限（`site_export_max_kw`）で頭打ちにした値（[§9.2](#921-status-概要)）|
| `soc` | 0.0 | 100.0 | % | `battery` | 現在の SOC |
| `dr_target_reduction_kw` | 0 | `max_dr_reduction_kw` | kW | `consumer` | 応動中の指令削減量 |
| `dr_actual_reduction_kw` | - | - | kW | `consumer` | 実履行量（`baseline_kw - current_kw` の式どおりの値。消費が基準を上回ると負値になり、`max_dr_reduction_kw` を超えることもある）|
| `irradiance_w_m2` | 0 | 1500 | W/m² | `generator` | 日射強度（任意）|
| `actual_frequency` | 45.0 | 65.0 | Hz | 全 | 系統周波数。周波数を計測していないサイトと、取得できなかった時刻では `null` を返す（[§9.7](#97-瞬時電力履歴-measurementsactive_power)）|
| `output_control_limit` | 0 | 100 | % | `battery`, `generator` | EMS制御装置が TSO から取得した出力制御指令値（参照のみ）|

### 8.7 `/measurements/energy` 種別固有フィールド

#### 8.7.1 助成制度・連系区分関連（generator component に出現）

> 「出現条件」は EMS運用台帳側の判定で確定する区分。`components.length ≥ 2` のサイトでは、`imbalance_kwh` を除き、`components[]` 内 generator component に格納する（サイトレベルには返さない。`imbalance_kwh` はサイトレベルにも返す。[§9.8](#98-電力量履歴-measurementsenergy)）。

| パラメータ | 範囲 | 単位 | 出現条件 | 備考 |
|-----------|------|------|------|------|
| `fit_export_kwh` | 0以上 | kWh | FIT 区分の generator | FIT 対象として系統に直接送電（battery 併設不可、generator→連系点のみ）|
| `fip_export_kwh` | 0以上 | kWh | FIP 区分の generator | FIP 対象として generator から連系点に直接送電（battery 経由は別計上）|
| `non_subsidized_export_kwh` | 0以上 | kWh | non_subsidized 区分の generator | 助成なしで系統に直接送電 |
| `imbalance_kwh` | 任意 | kWh | `site_capability.balancing_responsible: true` のサイト | 計画値同時同量インバランス（FIP の電源と、計画値同時同量の責任を負う non_subsidized の電源。non_subsidized は契約による）|
| `curtailed_kwh` | 0以上 | kWh | generator component を含むサイト | 出力制御により抑制された発電電力量の合計 |
| `fit_curtailed_kwh` | 0以上 | kWh | FIT 区分の generator | FIT 制度に基づく抑制量 |
| `non_firm_curtailed_kwh` | 0以上 | kWh | `site_capability.non_firm_connection: true` のサイト | ノンファーム連系による系統混雑時の抑制量 |
| `manual_curtailed_kwh` | 0以上 | kWh | generator component を含むサイト | EMS運用担当による手動制御の抑制量 |

#### 8.7.2 経路追跡フィールド（サイト内潮流の内訳）

> **表記規約**: 「`<component>.<field>`」表記は当該 component の `components[]` 要素内に格納されるフィールドを示す。JSON 上のキー名は `<field>` 部分のみ（prefix は説明用の文脈表記）。命名規約の詳細は [§9.8 経路追跡フィールドの命名規約](#98-電力量履歴-measurementsenergy) 参照。

| パラメータ | 範囲 | 単位 | 適用 | 備考 |
|-----------|------|------|------|------|
| `battery.from_generator_kwh` | 0以上 | kWh | battery component | サイト内 generator 由来の充電量（PV / wind / biomass / hydro 等の generator component からの充電合計）|
| `battery.from_grid_kwh` | 0以上 | kWh | battery component | 系統由来充電量 |
| `battery.to_grid_kwh` | 0以上 | kWh | battery component | 系統への放電量 |
| `battery.to_load_kwh` | 0以上 | kWh | battery component | サイト内負荷への放電量 |
| `generator.to_battery_kwh` | 0以上 | kWh | generator component（FIP / non_subsidized）| サイト内 battery 充電供給量（`battery.from_generator_kwh` と対称、同値）|
| `generator.to_load_kwh` | 0以上 | kWh | generator component | サイト内 load 直接供給量 |
| `grid_to_load_kwh` | 0以上 | kWh | サイトレベル | 系統 → 負荷の直接供給量（`import_kwh - battery.from_grid_kwh` の関係）|
| `self_consumed_kwh` | 0以上 | kWh | サイトレベル | 自家消費量 = `generator.to_load_kwh` + `battery.to_load_kwh` |

#### 8.7.3 DR 履行関連（consumer component を含むサイトに出現）

| パラメータ | 範囲 | 単位 | 適用 | 備考 |
|-----------|------|------|------|------|
| `dr_delivered_kwh` | 0以上 | kWh | consumer component を含むサイト（サイトレベル）| DR 履行量。UTC の 30 分コマごとに max(0, `/baseline` の登録値 × そのコマの中で DR 指示を実行した時間 − その時間の連系点の受電量) を計算し、その合計を返す（DR 発動時間帯のみ集計。同じコマの中の DR 指示の時間は、`schedule_id` が分かれていても合計して 1 回計算する。打ち切った DR は短縮後の `end_time` まで。計測欠損とサイトの `status: 9` の時間帯、`/baseline` が未登録のスロットは集計から除く。consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は含めない。[§9.6.5](#965-dr-履行評価への接続)）|
| `dr_dispatched_count` | 0以上 | - | consumer component を含むサイト（レスポンスのトップレベルだけ。`data[]` に含めない）| 期間内 DR 発動回数（取得期間内に実行した時間がある DR の数。切れ目なく続く DR 指示は、`schedule_id` が分かれていても 1 回。間に DR 指示でない時間があれば別の回。サイトの `status: 9` の時間、consumer 単機サイトの FCR だけの指令の時間、`components.length ≥ 2` のサイトの `negawatt-spot` 以外の SKU の指令で consumer component の `dr_active` が 0 の時間、`components.length ≥ 2` のサイトの `negawatt-spot` で全 component が `skipped_incompatible` の時間も、切れ目になる。これらの切れ目は回数の数え方で、クールダウンの判定（[§9.4](#dr-指示の追加バリデーション)）には使わない。打ち切った DR も 1 回。開始前に取り消した DR、`delta_kw: 0.0` の指令、サイトの `status: 9` で実行されなかった DR、consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は数えない。[§9.6.5](#965-dr-履行評価への接続)）|
| `dr_total_dispatched_minutes` | 0以上 | 分 | consumer component を含むサイト（レスポンスのトップレベルだけ。`data[]` に含めない）| 期間内 DR 発動の合計時間（DR 指示を実行した時間を秒で合計し、60 で割って小数点以下を切り捨てる。打ち切った DR は実行した時間。サイトの `status: 9` で実行されなかった時間は含めず、計測欠損と `/baseline` が未登録の時間は含める。consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は含めない。[§9.6.5](#965-dr-履行評価への接続)）|

### 8.8 Enum 値定義

#### `consumer_kind`（需要家種別）

| 値 | 説明 |
|----|------|
| `factory` | 工場・製造業 |
| `commercial` | 商業施設（オフィスビル・店舗等）|
| `residential_aggregate` | 集合住宅・住宅アグリゲート |
| `data_center` | データセンター |
| `cold_storage` | 冷蔵倉庫 |
| `ev_charging` | EV充電施設 |
| `other` | その他 |

#### `generator_kind`（発電所種別）

| 値 | 説明 | 主な特性 |
|----|------|---------|
| `thermal` | 火力発電（LNG・石炭・石油等）| ディスパッチ可能、調整力主力 |
| `pumped_storage` | 揚水発電 | 発電/ポンプ運転両方向、調整力主力 |
| `biomass` | バイオマス発電 | ディスパッチ可能（燃料制約あり）|
| `hydro` | 水力発電 | 流れ込み式は変動電源、調整可能型もあり |
| `pv` | 太陽光発電 | 変動電源（出力制御のみ）|
| `wind` | 風力発電 | 変動電源（出力制御のみ）|
| `other` | その他 | - |

> **ディスパッチ可能 vs 変動電源**: 火力・揚水・バイオマス・調整可能型水力は能動的な出力調整が可能で、需給調整市場（`fcr` / `s-frr` / `frr` / `rr` / `rr-fit`）に参入できる。PV・風力等の変動電源は出力制御（curtailment）のみで、需給調整市場の調整力提供には原則不向き（[§7.3 SKU × generator_kind 対応表](#73-sku--generator_kind-対応表) 参照）。

#### `dispatch_status`（指令結果）

| 値 | 説明 |
|----|------|
| `dispatched` | 実行時刻を迎え、実行対象となった（実行中・実行済み）|
| `pending` | スケジュール登録済・実行時刻前（サイトレベル制御で配分量が 0 kW となった component を含む）|
| `skipped_out_of_service` | out_of_service のためスキップ |
| `skipped_incompatible` | 種別非対応指令、または component の仕様（DR 仕様等）を満たせないためスキップ |

> 指令はすべてスケジュールのため、`/control/active_power` のレスポンス（`dispatched_components[].dispatch_status`）は `pending` または `skipped_incompatible` となり（`status: 9` の間も `pending`）、`dispatched` にはならない。`dispatched` / `skipped_out_of_service` は、実行期間中に `/status/details` の `last_dispatch_status` で確認する（実行期間が終わると `null`）。

> VPP API では追加値（`skipped_weight_zero` / `skipped_baseline_missing` / `failed` 等）が定義される（[vpp-api-v1.md §6](vpp-api-v1.md#6-有効電力制御-controlactive_power) 参照）。

#### `incentive_type`（発電所助成区分、参考分類）

> EMS運用担当が管理する区分で、API のフィールドとしては返さない（応札可否は `site_capability.marketable` に反映される）。

| 値 | 説明 |
|----|------|
| `fit` | FIT（固定価格買取制度）。蓄電池併設不可、市場応札不可（`marketable: []`）|
| `fip` | FIP（市場連動プレミアム）。蓄電池併設可、計画値同時同量責任あり（`balancing_responsible: true`）|
| `non_subsidized` | 助成なし（自家消費型・卒FIT 等）。蓄電池併設可 |

#### `connection_type`（系統連系区分、参考分類）

> EMS運用担当が管理する区分で、API のフィールドとしては返さない。

| 値 | 説明 |
|----|------|
| `firm` | ファーム型連系（系統空き容量確保、通常は出力制御なし、`non_firm_connection: false`）|
| `non_firm` | ノンファーム型連系（系統混雑時に出力制御を補償なしで受け入れる前提、`non_firm_connection: true`）|

#### `voltage_class`（連系点電圧階級）

| 値 | 説明 | 範囲 | 想定リソース |
|----|------|------|-------------|
| `low` | 低圧 | AC 100V/200V、契約 50 kVA 未満 | 家庭用、小規模商業、低圧蓄電所、低圧PV |
| `high` | 高圧 | 6kV / 6.6kV、契約 50 kW – 2,000 kW | 中規模工場・商業施設・業務用ビル、高圧蓄電所、高圧PV |
| `extra_high` | 特別高圧 | 22kV / 66kV 以上、契約 2,000 kW 以上 | 大規模工場・データセンター、特別高圧蓄電所、メガソーラー |

#### `output_control_reason`（出力制御の理由）

| 値 | 説明 |
|----|------|
| `null` | 制御なし |
| `fit_curtailment` | FIT-PV 出力制御 |
| `non_firm_congestion` | ノンファーム混雑制御 |
| `manual` | EMS運用担当による手動制御 |
| `other` | その他 |

#### `measurement_point`（計測点）

| 値 | 説明 |
|----|------|
| `grid` | 連系点（PCC = 受電点）計測。デフォルト値。系統への送電/受電量の純額（補機電力・主機損失を含まない） |
| `device` | 機器点計測（battery: PCS出力端、generator: 発電機端／インバータ、consumer: 主装置端）。補機電力・主機損失を含む。選択可能な組み合わせは制度・運用ルールに従い EMS運用担当の審査による（[§3.6 計測点](#36-計測点受電点--機器点) 参照）|

### 8.9 運転計画の取得パラメータ（`/serviceplan`）

| パラメータ | 最小値 | 最大値 | 単位 | 備考 |
|-----------|-------|-------|------|------|
| `start_time` | 現在時刻-30日 | 現在時刻+90日 | - | 任意（省略時は現在時刻を含む 30 分コマ）。30 分境界でない値は、その時刻を含む 30 分コマの開始時刻に切り捨て、範囲の判定は切り捨ての後の値で行う（下限の近くの値は、切り捨てで範囲外になることがある）。範囲外は 400 `invalid_parameter`（[§9.9](#99-運転計画-serviceplan)）|

---

## 9. API 仕様

> 本セクションは API のスキーマ・項目定義・バリデーションを記述します。リクエスト/レスポンスの JSON サンプルは [付録 B: サンプル集](#付録-b-サンプル集) を参照してください。

### 9.1 認証 `/auth/refresh`

```
POST {認証ホスト}/auth/refresh
```

#### リクエストヘッダー

```
Authorization: Bearer {refresh_token}
```

#### レスポンス（200 OK）項目

| 項目 | 型 | 必須 | 説明 |
|------|------|:----:|------|
| `access_token` | string | ○ | 以降の API 呼び出しで使用する JWT |
| `token_type` | string | ○ | `Bearer`（固定）|
| `expires_in` | integer | ○ | 有効期間（秒）= 2,592,000 秒（30 日）|
| `expires_at` | string | 任意 | 有効期限（ISO 8601）。省略されることがある |

#### エラー

| コード | `error_type` | 説明 | 対処 |
|--------|------|------|------|
| **401** | `authentication_error` | 認証失敗（Refresh Token 不正）| Refresh Token 確認・再発行依頼 |
| **403** | `permission_denied` | アクセス権限不足。Refresh Token そのものは有効（期限内で、無効化もされていない）だが、契約・利用権限が停止中（トークンの再発行では解消しない）| EMS運用担当に確認 |
| **498** | `token_expired` | Refresh Token 期限切れ／無効化（トークンそのものが使えない。403 と違い、再発行で解消する）| EMS運用担当に再発行依頼 |
| **429** | `rate_limit_exceeded` | レートリミット超過（Refresh Token 単位で 1 時間 1000 回。[§5.2](#52-レートリミット)）| `Retry-After` の時間を待って再試行 |
| **503** | —（503 の `error_type` は定義していない）| サービス利用不可（システム異常。[§11](#11-エラーコード体系)）| 時間をおいて再試行 |

`/auth/refresh` のエラーレスポンスには `ems_id` が付きません（EMS ID をパスに持たない API のため）。

サンプル: [付録 B.1](ems-openapi-v2-samples.md#b1-認証)

---

### 9.2 リアルタイム状態取得 `/status` `/status/details`

リアルタイム状態取得は **2 階層構成**:

| エンドポイント | 用途 | レスポンスフィールド |
|---|---|---|
| **`GET /status`**（概要）| **一覧監視・ダッシュボード**用途、最小フィールドで高速取得 | 識別、状態、`fcr_active` / `dr_active`、現在電力 / baseline / delta / dispatched_delta、能力可用量、警告フラグ、出力制御上限 |
| **`GET /status/details`**（詳細）| **個別ドリルダウン分析**用途、運用状態の全フィールド | 概要 + active_sku / last_dispatch_status / fcr_response_kw / SOC / DR 履行量 / 出力制御理由 / 日射強度 / components |

> 既存クライアントは `/status/details` を呼ぶことで運用状態の全情報を取得可能。`/status` は v2.0 で**概要レベルに絞り込まれた**（破壊的変更）。詳細フィールドが必要な場合は `/status/details` を呼ぶこと。
>
> **静的仕様属性（`site_capability` / `site_constraints` / `components[]` の各仕様フィールド：`voltage_class` / `measurement_point` / `site_*_max_kw` / `fcr_capable` / `dr_capable` / `contract_kw` / `generator_kind` 等）は `/status` `/status/details` の双方で返却しない**（[§9.3 `/specifications`](#93-仕様情報-specifications) で取得）。クライアントは EMS 登録時に `/specifications` で静的属性を取得・キャッシュし、`/status` の解釈に利用する設計。

> **以下の項目表における「適用」列の解釈**: 当該フィールドが返却されるサイト構成を示す:
>
> - **全**: 全サイトが対象（components 構成によらない。値が `null` の項目は [§5.1](#51-データ形式) により省略されることがある）
> - **battery / generator / consumer component を含むサイト**: 当該 component_type を 1 つ以上含むサイト（単機・複合いずれも）
> - **`components.length ≥ 2`**: 複数 component を持つサイト固有のフィールド
> - `components.length ≥ 2` のサイトでは、各種別のサイトレベル集約値として返却され、component 個別値は `components[]` 配列内に格納（詳細レベルのみ）

#### 9.2.1 `/status` 概要

```
GET /status
```

リソースの現在状態の**概要**を取得。一覧監視・ダッシュボード表示で必要な最小フィールドのみ返却。サイトの component 構成によって返却される能力可用量フィールド（`import_*_available` / `export_*_available`）の有無が変動する（クライアントは事前取得した `/specifications.components[]` の構成を用いて解釈）。

##### レスポンス項目（概要）

| 項目名 | 型 | 単位 | 適用 | 説明 |
|--------|------|------|------|------|
| `ems_id` | string | - | 全 | EMS 識別子（32 文字 hex）|
| `status` | integer | - | 全 | システム状態（0: in service, 9: out of service）|
| `fcr_active` | integer | - | 全 | FCR 自立運転モード有効化フラグ（0/1、`/specifications` の `site_capability.fcr_capable: true` のサイトでのみ意味を持つ）|
| `dr_active` | integer\|null | - | consumer component を含むサイト | DR 削減モード実行中フラグ（0/1）。consumer component を含まないサイトは `null` |
| `current_kw` | number\|null | kW | 全 | 連系点電力（受電+/送電-）|
| `baseline_kw` | number | kW | 全 | ベースライン電力（実行中のスケジュールの `baseline_kw`。未指定、または実行中のスケジュールがなければ 0。`status: 9` の間は、指令を実行しないが実行期間中のスケジュールの値を返す（[§9.4](#94-有効電力制御-controlactive_power)）。consumer 単機サイトでは常に、`components.length ≥ 2` のサイトでは `negawatt-spot` の指令の実行中は、30 分スロットの `/baseline` 登録値で、未登録のスロットは 0。[§9.6 ベースライン管理](#96-ベースライン管理-baseline)参照）|
| `delta_kw` | number\|null | kW | 全 | **実測差分** = `current_kw - baseline_kw`（連系点単方向Δ）。`current_kw: null` 時は `null`。FCR応動中も値を返す（周波数偏差により上下スイング）|
| `dispatched_delta_kw` | number\|null | kW | 全 | **現在実行中のスケジュールから配信された指令Δ電力**。実行中のスケジュールがない時（指令未配信時、指令の終了後）/ FCR のみ実行中は `null`（FCRは `fcr_response_kw` で表現）。`status: 9` の間も、スケジュールを実行しないため `null`。値の詳細は [§4.2](#42-電力フィールドの関係式) |
| `output_control_limit` | integer\|null | % | battery または generator component を含むサイト | 出力制御上限（0〜100）。consumer 単機サイトは `null` |
| `import_energy_available` | number\|null | kWh | battery component を含むサイト | 受電可能電力量。`components.length ≥ 2` のサイトはサイト内 battery component の合計（`status: 9` の component は合計に含めない）|
| `export_energy_available` | number\|null | kWh | battery component を含むサイト | 送電可能電力量。同上 |
| `import_power_available` | number | kW | battery / consumer component を含むサイト | 連系点受電可能瞬時電力（generator 単機サイトでは返却しない。consumer は契約電力ベース）。サイト全体の値は、component の可用電力の合計（`status: 9` の component は合計に含めない）を、連系点の上限（`site_import_max_kw`）で頭打ちにした値（単機サイトでも連系点の上限で頭打ちにする）|
| `export_power_available` | number | kW | battery / generator component を含むサイト | 連系点送電可能瞬時電力（consumer 単機サイトでは返却しない。generator は天候・出力制御反映後）。サイト全体の値は、component の可用電力の合計（`status: 9` の component は合計に含めない）を、連系点の上限（`site_export_max_kw`）で頭打ちにした値（単機サイトでも連系点の上限で頭打ちにする）|
| `has_warning` | integer | - | 全 | **警告フラグ**（0/1）。EMS制御装置が検知した運用警告（SOC運用範囲外、計測欠損、PCS応答遅延、応動失敗、出力制御逸脱、補機電力過大等）が 1 つでも存在すると `1`。**警告詳細は本 API では返却せず**、別途 EMS運用担当の監視システムで参照する（DR 開始時刻を含むスロットのベースライン値の未登録は API レイヤーの 422 `baseline_not_configured` で表現するため、本フラグの対象外。DR 期間の 2 スロット目以降の未登録は `GET /baseline` で確認する）|
| `measure_timestamp` | string\|null | - | 全 | 計測時刻（ISO 8601 UTC）。鮮度はこの値と現在時刻の差分で判定（典型的に 30 秒以上の遅延で計測欠損）|
| `timestamp` | string | - | 全 | API 応答時刻（ISO 8601 UTC）|

> **概要レベルでは `components[]` 配列は返却されない**（`components.length ≥ 2` のサイトであっても）。component 個別の状態は `/status/details` で取得。

#### 9.2.2 `/status/details` 詳細

```
GET /status/details
```

##### 概要

精算・履行評価・ドリルダウン分析用途で、リソースの**運用状態の全フィールド**を意味別ブロックに整理して返却する。

**用途例**:

- 市場応動（DR 等。FCR を除く）の達成度分析（`active_power.delta_kw` ÷ `dispatched_delta_kw`。`dispatched_delta_kw` が 0 の時間帯と、FCR を含む `compound` では算出しない）
- battery の SOC 推移確認、generator の日射と発電量の相関確認
- TSO 指令（電圧維持・並列継続）受信状況の確認（将来）
- `components.length ≥ 2` のサイト内の component 個別状態の取得

##### 概要 (`/status`) との違い

| 観点 | `/status` 概要 | `/status/details` 詳細 |
|---|---|---|
| 構造 | **フラット**（top-level に直接フィールド）| **意味グループ別の階層**（トップレベルの項目と 5 ブロック。うち 2 ブロックは将来枠）|
| 返却フィールド数 | 最小限（一覧監視用）| 全フィールド（精算・履行評価用）|
| `components[]` 配列 | 返却しない | 返却する（component 個別状態、`components.length ≥ 2` のサイトで必須）|
| 用途 | ダッシュボード・一覧監視 | 個別リソースの精密分析 |

##### レスポンス全体構造

```json
{
  // ── ① top-level（識別・運用状態）──
  "ems_id": "...", "status": 0, "has_warning": 0,
  "active_sku": "...", "last_dispatch_status": "...",
  "measure_timestamp": "...", "timestamp": "...",

  // ── ② 有効電力（kW 系）── 現行版で返却
  "active_power":        { current_kw, baseline_kw, delta_kw, dispatched_delta_kw,
                           fcr_active, fcr_response_kw,
                           output_control_limit, output_control_reason },

  // ── ③ 無効電力（kvar 系）── 将来枠、現行版では未返却
  "reactive_power":      { current_kvar, voltage_at_pcc_kv, power_factor, ...,
                           baseline_kvar, delta_kvar, dispatched_delta_kvar,
                           voltage_control_active, voltage_response_kvar,
                           output_control_limit_kvar },

  // ── ④ TSO 指令詳細（出力制御以外）── 将来枠、現行版では未返却
  "tso_dispatch_detail": { voltage_dispatch: {...},
                           sync_dispatch: {...},
                           other_dispatch: [...] },

  // ── ⑤ 容量・可用量 ── 現行版で返却
  "capacity":            { import_energy_available, export_energy_available,
                           import_power_available,  export_power_available },

  // ── ⑥ リソース種別固有 ── 現行版で返却
  "resource_state":      { soc,                                  // battery
                           irradiance_w_m2,                      // generator
                           dr_active, dr_target/actual_reduction_kw,  // consumer
                           components: [...] }                   // `components.length ≥ 2` のとき、各 component に同構造のサブセットを再帰
}
```

##### ブロック設計の根拠

| ブロック | 役割 | 将来拡張時のメリット |
|---|---|---|
| `active_power` | kW 系の計測値・指令応動・出力制御を集約 | 既存フィールドの命名対称性を保ったまま安定 |
| `reactive_power` | kvar 系を `active_power` と並列構造で対称化 | OCCTO 系統連系規程 12.07（電圧調整機能）対応時、既存ブロックに影響なく追加 |
| `tso_dispatch_detail` | **出力制御以外**の TSO 指令（電圧・並列・その他）を一元化 | 市場応動と独立に並行管理（`active_sku: "fcr"` と TSO V 指令が同時保持されうる）|
| `capacity` | エネルギー量・電力可用量 | component_type 別のフィールド有無を 1 ブロックで吸収（battery: 4 フィールド全て、generator: 送電可能のみ、consumer: 受電可能のみ等）|
| `resource_state` | component_type 固有の状態 + `components[]`（`components.length ≥ 2` のとき）| 種別ごとの分岐を 1 ブロックに集約、複数 component のサイトは同じ構造で再帰 |

> **将来枠の扱い**: `reactive_power` / `tso_dispatch_detail` ブロックは現行版では **キー自体が存在しない**（`null` ではなく**ブロック非存在**）。`/specifications` の `site_capability.reactive_power_capable: true` / `site_capability.tso_dispatch_capable: true`（どちらも将来追加予定の能力フラグ）のリソースで実装完了後に返却対象となる。

> **静的属性は `/specifications` で取得**: `site_capability` / `site_constraints` / `components[]` 個別仕様（`voltage_class` / `measurement_point` / `site_*_max_kw` / `fcr_capable` / `dr_capable` / `contract_kw` / `generator_kind` 等）の**変更されない仕様情報**は `/status` `/status/details` では返却しない（[§9.3 `/specifications`](#93-仕様情報-specifications) 参照）。状態 API は運用状態（active 系・量的フィールド・実行期間中のスケジュールの指令結果）のみに集中する設計。

---

##### ① トップレベル（識別・運用状態）

| 項目名 | 型 | 適用 | 説明 |
|--------|------|------|------|
| `ems_id` | string | 全 | EMS 識別子（32 文字 hex）|
| `status` | integer | 全 | システム状態（0: in service, 9: out of service）|
| `has_warning` | integer | 全 | 警告フラグ（0/1、[§9.2.1](#921-status-概要) 同義）|
| `active_sku` | string\|null | 全 | 応動中 SKU（非応動時・`status: 9` の間は `null`、複合応動中は `"compound"`、[§7.2](#72-sku-フィールドの命名規則) 参照）|
| `last_dispatch_status` | string\|null | 全 | 実行期間中のスケジュールの指令結果（`dispatched` / `skipped_out_of_service` / `skipped_incompatible`）。実行期間中のスケジュールがなければ `null`（[§8.8](#88-enum-値定義)）。`components.length ≥ 2` のサイトでは、1 つの component でも実行対象となれば `dispatched`、全 component がスキップなら `skipped_incompatible`（`status: 9` の間は `skipped_out_of_service`）|
| `measure_timestamp` | string\|null | 全 | 計測時刻（ISO 8601 UTC）|
| `timestamp` | string | 全 | API 応答時刻（ISO 8601 UTC）|

##### ② `active_power` ブロック（有効電力、kW 系）

| 項目名 | 型 | 単位 | 適用 | 説明 |
|--------|------|------|------|------|
| `current_kw` | number\|null | kW | 全 | 連系点有効電力（受電+/送電-）|
| `baseline_kw` | number | kW | 全 | 有効電力ベースライン（実行中のスケジュールの `baseline_kw`。未指定、または実行中のスケジュールがなければ 0。`status: 9` の間は、指令を実行しないが実行期間中のスケジュールの値を返す（[§9.4](#94-有効電力制御-controlactive_power)）。consumer 単機サイトでは常に、`components.length ≥ 2` のサイトでは `negawatt-spot` の指令の実行中は、30 分スロットの `/baseline` 登録値で、未登録のスロットは 0。[§9.6](#96-ベースライン管理-baseline) 参照）|
| `delta_kw` | number\|null | kW | 全 | **実測差分** = `current_kw - baseline_kw`、`current_kw: null` 時は `null` |
| `dispatched_delta_kw` | number\|null | kW | 全 | 現在実行中のスケジュールから配信された指令Δ電力。実行中のスケジュールがない時（指令未配信時、指令の終了後）・FCR のみ実行中・`status: 9` の間は `null`（[§4.2](#42-電力フィールドの関係式)）|
| `fcr_active` | integer | - | 全 | FCR 自立運転モード有効化フラグ（0/1、`/specifications` の `site_capability.fcr_capable: true` のサイトでのみ意味を持つ）|
| `fcr_response_kw` | number\|null | kW | 全 | 現在約定中の FCR 応動可能量（双方向幅、絶対値）。FCR を含む指令（`sku: "fcr"`、または FCR を含む `compound`）の実行中に非null（`status: 9` の間は `null`）。FCR の実行中かどうかは 0 より大きいかで判定する。`components.length ≥ 2` のサイトはサイト合計値 |
| `output_control_limit` | integer\|null | % | battery または generator component を含むサイト | 有効電力出力制御上限（0〜100）。consumer 単機サイトは `null` |
| `output_control_reason` | string\|null | - | generator component を含むサイト | 出力制御の理由（[§8.8](#88-enum-値定義) 参照）|

サイトレベルの `active_power` ブロックは常に返し、`baseline_kw` / `fcr_active` を必ず含む（OpenAPI YAML の `required`。`/status` と同じ）。`components[]` 各要素の `active_power` は、該当する項目だけを返す。

##### ③ `reactive_power` ブロック（無効電力、kvar 系、**将来追加・現行版では未実装**）

無効電力の**計測値・制御値・モード状態・制御上限**を集約。OCCTO 系統連系規程 12.07（電圧調整機能）および特高 / 高圧連系の発電所応動を見据えた設計。**TSO 指令詳細はトップレベルの `tso_dispatch_detail` ブロックに分離**（出力制御 `output_control_*` 以外の TSO 指令を一元化するため、[§9.2.2](#922-statusdetails-詳細) の `tso_dispatch_detail` ブロック参照）。

###### 計測値（連系点実測）

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `current_kvar` | number\|null | kvar | 連系点無効電力実測値（遅れ+/進み-、IEC 60375 慣習）|
| `voltage_at_pcc_kv` | number\|null | kV | 連系点実測電圧 |
| `power_factor` | number\|null | - | 連系点実測力率（-1.0〜+1.0、参考値）|
| `apparent_power_kva` | number\|null | kVA | 連系点皮相電力（参考値）|

###### 制御値（無効電力指令への応動）

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `baseline_kvar` | number | kvar | 無効電力ベースライン |
| `delta_kvar` | number\|null | kvar | 実測差分 = `current_kvar - baseline_kvar`（無効電力単方向Δ）|
| `dispatched_delta_kvar` | number\|null | kvar | 直近 `/control/reactive_power`（将来追加）から配信された指令Δ無効電力。指令未配信時は `null` |

###### モード状態

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `voltage_control_active` | integer | - | 電圧制御モード有効化フラグ（0/1）。`tso_dispatch_detail.voltage_dispatch.mode` が `"V"` または `"PF"` で実行中の場合 1 |
| `voltage_response_kvar` | number\|null | kvar | 電圧応動可能量（双方向幅、絶対値）|

###### 制御上限

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `output_control_limit_kvar` | integer\|null | % | 無効電力出力制御上限（0〜100）|

> **本ブロック全体は現行版では未返却**。`/specifications` の `site_capability.reactive_power_capable: true`（将来追加予定の能力フラグ）に該当するリソースのみ実装後に返却される想定。`site_capability.reactive_power_capable: false` のリソースは実装後も `reactive_power` ブロック自体を返却しない（`null` ではなく**ブロック非存在**）。

##### ④ `tso_dispatch_detail` ブロック（出力制御以外の TSO 指令、**将来追加・現行版では未実装**）

特高 / 高圧連系の発電所 EMS制御装置が **TSO（一般送配電事業者）から専用線・OpenADR・電力会社 API 等で受信した指令** のうち、**出力制御（curtailment）以外**の指令詳細を一元集約。出力制御は `active_power.output_control_*` / `reactive_power.output_control_limit_kvar` 側で表現。

```
tso_dispatch_detail: {
  voltage_dispatch: { ... },   // 電圧・無効電力・力率指令 (Q/V/PF)
  sync_dispatch:    { ... },   // 並列・解列指令 (must-run / must-not-run)
  other_dispatch:   [ ... ]    // その他 TSO 個別指令（拡張枠）
}
```

###### `voltage_dispatch` サブブロック（電圧・無効電力・力率指令）

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `mode` | string\|null | - | 指令モード: `"Q"`（無効電力指令）/ `"V"`（電圧維持指令）/ `"PF"`（力率指令）/ `null`（指令なし）|
| `target_kvar` | number\|null | kvar | Q 指令の目標無効電力値（`mode: "Q"` のみ非null、遅れ+/進み-）|
| `target_voltage_kv` | number\|null | kV | V 指令の目標電圧値（`mode: "V"` のみ非null）|
| `target_power_factor` | number\|null | - | PF 指令の目標力率値（`mode: "PF"` のみ非null、-1.0〜+1.0）|
| `tolerance_kv` | number\|null | kV | V 指令時の許容偏差（`mode: "V"` のみ非null）|
| `received_at` | string\|null | - | TSO から指令を受領した時刻（ISO 8601 UTC）|
| `valid_from` | string\|null | - | 指令の有効開始時刻（ISO 8601 UTC）|
| `valid_until` | string\|null | - | 指令の有効終了時刻（ISO 8601 UTC、無期限の場合 `null`）|
| `dispatch_id` | string\|null | - | TSO 側の指令識別子（事後監査・問い合わせ用）|

###### `sync_dispatch` サブブロック（並列・解列指令、generator の thermal / pumped_storage 等）

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `state` | string\|null | - | `"must_run"`（運転継続義務）/ `"must_not_run"`（運転禁止）/ `"free"`（指示なし、自由運用）/ `null` |
| `received_at` | string\|null | - | 指令受領時刻（ISO 8601 UTC）|
| `valid_from` | string\|null | - | 指令の有効開始時刻 |
| `valid_until` | string\|null | - | 指令の有効終了時刻 |
| `dispatch_id` | string\|null | - | TSO 側の指令識別子 |
| `reason` | string\|null | - | 指令理由（`grid_stability` / `frequency_reserve` / `voltage_support` / `other` 等）|

###### `other_dispatch` サブブロック（その他 TSO 個別指令、拡張枠）

将来 TSO から発出される各種個別指令（系統事故時の電源確保指令・周波数低下時の特別措置等）を取り込むための配列フィールド。各要素は `dispatch_type`（指令種別）+ 個別属性のオブジェクト。

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `dispatch_type` | string | - | 指令種別識別子（個別実装時に enum として定義）|
| `received_at` | string | - | 受領時刻 |
| `valid_from` / `valid_until` | string\|null | - | 有効期間 |
| `dispatch_id` | string\|null | - | TSO 側識別子 |
| `payload` | object | - | 指令固有の属性（dispatch_type ごとに異なる）|

> **TSO 指令の受信経路**: 特高連系では専用線（OpenADR 2.0b プロファイル等）経由で EMS制御装置が受信。本 API では「**EMS制御装置が受信した最新の TSO 指令の内容**」をスナップショット返却するのみで、**API 経由で TSO 指令を直接送信することはしない**（`/control/active_power` は market-driven のアグリゲーター指令専用）。

> **`active_sku` / `output_control_*` との独立性**:
>
> - 市場応札（`active_sku: "fcr"` 等）と TSO 個別指令は**独立に並行して走る**ことがある。例: 火力発電所が FCR 応動中に TSO から電圧維持指令も同時受信
> - **出力制御 (curtailment)** は `active_power.output_control_limit` / `output_control_reason`（kW 系）と `reactive_power.output_control_limit_kvar`（kvar 系）で表現し、**`tso_dispatch_detail` には含めない**（出力制御は API スコープ内で扱う curtailment ロジック、TSO 指令詳細は curtailment 以外の系統サポート系指令）

> **本ブロック全体は現行版では未返却**。`/specifications` の `site_capability.tso_dispatch_capable: true`（将来追加予定の能力フラグ）に該当するリソース（特高 / 高圧連系の発電所）のみ実装後に返却される想定。

##### ⑤ `capacity` ブロック（容量・可用量）

| 項目名 | 型 | 単位 | 適用 | 説明 |
|--------|------|------|------|------|
| `import_energy_available` | number\|null | kWh | battery component を含むサイト | 受電可能電力量。`components.length ≥ 2` のサイトはサイト内 battery component の合計（`status: 9` の component は合計に含めない）|
| `export_energy_available` | number\|null | kWh | battery component を含むサイト | 送電可能電力量。同上 |
| `import_power_available` | number | kW | battery / consumer component を含むサイト | 連系点受電可能瞬時電力（generator 単機サイトでは返却しない。consumer は契約電力ベース）。サイト全体の値は、component の可用電力の合計（`status: 9` の component は合計に含めない）を、連系点の上限（`site_import_max_kw`）で頭打ちにした値（単機サイトでも連系点の上限で頭打ちにする）|
| `export_power_available` | number | kW | battery / generator component を含むサイト | 連系点送電可能瞬時電力（consumer 単機サイトでは返却しない。generator は天候・出力制御反映後）。サイト全体の値は、component の可用電力の合計（`status: 9` の component は合計に含めない）を、連系点の上限（`site_export_max_kw`）で頭打ちにした値（単機サイトでも連系点の上限で頭打ちにする）|

> **将来拡張**: `import_reactive_available_kvar` / `export_reactive_available_kvar` 等の無効電力可用量も同ブロックへ。

##### ⑥ `resource_state` ブロック（リソース種別固有）

| 項目名 | 型 | 単位 | 適用 | 説明 |
|--------|------|------|------|------|
| `soc` | number\|null | % | battery component を含むサイト（サイトレベル）| 現在の SOC。battery 単機サイトではサイトレベルに返す。`components.length ≥ 2` のサイトでは、サイトレベルには返さず（キーを省略）、`components[]` の battery component 内に返す |
| `irradiance_w_m2` | number\|null | W/m² | generator (kind=pv) component を含むサイト | 日射強度（日射計を備えるサイトのみ非null）|
| `dr_active` | integer\|null | - | consumer component を含むサイト | DR 削減モード実行中フラグ |
| `dr_target_reduction_kw` | number\|null | kW | consumer component を含むサイト | DR 指令削減量（非応動時 `null`。`components.length ≥ 2` のサイトでは consumer component の分のみで、battery の放電分を含まない）|
| `dr_actual_reduction_kw` | number\|null | kW | consumer component を含むサイト | 実履行量 = `baseline_kw - current_kw`（式どおりの値で、負値にもなる。非応動時 `null`。`components.length ≥ 2` のサイトでは consumer component の分のみで、battery の放電分を含まない）|
| `components` | array | - | `components.length ≥ 2` | component 個別の現在状態配列。`components.length ≥ 2` のサイトでは必須返却、単機サイトはサイトレベル値と同値のため省略可。返却時、各要素は `component_id` / `component_type` / `status` + 該当する `active_power` / `reactive_power`（将来）/ `capacity` / `resource_state` ブロックのサブセット |

> **単機サイトと `components.length ≥ 2` の返却構造の関係**:
>
> - 単機サイト（`components.length == 1`）: サイトレベル `active_power.current_kw` 等 = `components[0].active_power.current_kw` と等価。**`components[]` は省略可**（クライアントはサイトレベル参照を推奨）
> - `components.length ≥ 2`: サイトレベル = 各 component の集約値（連系点キルヒホッフ則）。component 個別値は `components[]` 内のみで、`components[]` 配列を必ず返却

---

##### サンプル（battery、FCR 応動中、現行版）

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "status": 0,
  "has_warning": 0,
  "active_sku": "fcr",
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T14:30:00Z",
  "timestamp": "2025-06-13T14:30:05Z",
  "active_power": {
    "current_kw": -45.2,
    "baseline_kw": 0.0,
    "delta_kw": -45.2,
    "dispatched_delta_kw": null,
    "fcr_active": 1,
    "fcr_response_kw": 1999.0,
    "output_control_limit": 100,
    "output_control_reason": null
  },
  "capacity": {
    "import_energy_available": 1504.8,
    "export_energy_available": 5183.2,
    "import_power_available": 1999.0,
    "export_power_available": 1999.0
  },
  "resource_state": {
    "soc": 72
  }
}
```

##### サンプル（火力発電所、FCR 応動 + TSO 電圧維持指令受信中、**将来実装イメージ**）

```json
{
  "ems_id": "a2b3c4d5e6f7890123456789abcdef01",
  "status": 0,
  "has_warning": 0,
  "active_sku": "fcr",
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": -100200.0,
    "baseline_kw": -100000.0,
    "delta_kw": -200.0,
    "dispatched_delta_kw": null,
    "fcr_active": 1,
    "fcr_response_kw": 30000.0,
    "output_control_limit": 100,
    "output_control_reason": null
  },
  "reactive_power": {
    "current_kvar": -25000.0,
    "voltage_at_pcc_kv": 154.2,
    "power_factor": 0.97,
    "apparent_power_kva": 103300.0,
    "baseline_kvar": -20000.0,
    "delta_kvar": -5000.0,
    "dispatched_delta_kvar": null,
    "voltage_control_active": 1,
    "voltage_response_kvar": 30000.0,
    "output_control_limit_kvar": 100
  },
  "tso_dispatch_detail": {
    "voltage_dispatch": {
      "mode": "V",
      "target_kvar": null,
      "target_voltage_kv": 154.0,
      "target_power_factor": null,
      "tolerance_kv": 0.5,
      "received_at": "2025-06-13T10:00:00Z",
      "valid_from": "2025-06-13T10:00:00Z",
      "valid_until": "2025-06-13T22:00:00Z",
      "dispatch_id": "TSO-V-20250613-0001"
    },
    "sync_dispatch": {
      "state": "must_run",
      "received_at": "2025-06-13T08:00:00Z",
      "valid_from": "2025-06-13T08:00:00Z",
      "valid_until": "2025-06-13T23:59:59Z",
      "dispatch_id": "TSO-SYNC-20250613-0042",
      "reason": "frequency_reserve"
    },
    "other_dispatch": []
  },
  "capacity": {
    "export_power_available": 130000.0
  },
  "resource_state": {}
}
```

> **市場応動（FCR）と TSO 指令（電圧維持・運転継続）が並行して走るケース**: 火力発電所が FCR 応動中に TSO から電圧維持・並列継続の両指令を受信。`active_sku: "fcr"` と `tso_dispatch_detail.voltage_dispatch.mode: "V"` / `sync_dispatch.state: "must_run"` が同時保持される。市場応動と TSO 指令は独立カテゴリとして並行管理される設計。

> **`reactive_power` / `tso_dispatch_detail` ブロックの返却条件**: 現行版では両ブロックとも返却されない。`/specifications` の `site_capability.reactive_power_capable`（`reactive_power` ブロック）/ `site_capability.tso_dispatch_capable`（`tso_dispatch_detail` ブロック）のうち、それぞれ対応するフラグが true のリソースで、実装完了後に返却対象となる（対象外のリソースでは**ブロック自体が存在しない** = `null` ではなくキー非存在）。

#### status 判定ルール（共通）

| 条件 | status |
|------|:------:|
| PCS 稼働中 かつ 通信正常（計測値だけが古い場合を含む。下記）| **0** in service |
| PCS 停止 または 通信断（30 秒以上）または メンテナンス中 | **9** out of service |

計測値の鮮度は `status` に反映しません。PCS が稼働中で通信も正常なら、計測値の更新だけが止まっている場合（計測欠損）も `status` は 0 のままです（`has_warning` は 1 になります。[§9.2.1](#921-status-概要)）。クライアント側で `measure_timestamp` と現在時刻の差分から計測値の鮮度を判定してください。

> **`components.length ≥ 2` のサイト**: 個別 component の鮮度を区別したい場合は、各 component の `status: 9` または `current_kw: null` で判定（計測時刻はサイトレベルの `measure_timestamp` のみ返却）。各 component の静的仕様属性は `/specifications.components[]` で取得。

#### 状態異常時の挙動

| 状態 | 返却 |
|------|------|
| `status: 9`（out of service）| 計測値は最後の有効値、または計測無効なら `null`、HTTP 200。`measure_timestamp` で鮮度確認 |
| 計測欠損（30 秒以上更新なし、PCS 稼働中・通信正常）| `status: 0` のまま、計測値は最後の有効値、HTTP 200。`measure_timestamp` の遅延でクライアント側が検知 |
| 通信断（30 秒以上）| `status: 9`、`current_kw: null`、HTTP 200 |
| `components.length ≥ 2` のサイトで一部 component のみ異常 | サイトレベル `status: 0`、該当 component のみ `status: 9` または `current_kw: null` |
| 未プロビジョン EMS ID | HTTP **404 Not Found** |
| 認証・権限のエラー | HTTP **401 / 403 / 498** |

サンプル: [付録 B.2](ems-openapi-v2-samples.md#b2-status-statusdetails)

---

### 9.3 仕様情報 `/specifications`

```
GET /specifications
```

サイトの **仕様情報**（サイトレベル能力フラグ・物理制約・component 個別仕様）を取得。**全リソースが統一スキーマ**（`site_capability` + `site_constraints` + `components[]`）で返却されます。

#### 仕様変更時の取り扱い

| 状況 | 挙動 |
|------|------|
| 仕様が更新された | 即時に `/specifications` の返却値が新仕様に切り替わる |
| 過去仕様の参照 | **本 API ではサポートしない**（EMS運用担当の管理台帳を参照）|
| 仕様変更時の通知 | レスポンスに `effective_from` を返却し、変更日時を明示 |

> 仕様変更がアグリゲーター運用に影響する場合（DR最大削減量の縮小など）、**EMS運用担当から事前通知**されます。本 API から能動的に変更通知を受け取る仕組みはありません。

#### レスポンス全体構造

```json
{
  // ── ① トップレベル ──
  "ems_id": "...",
  "effective_from": "...",
  "timestamp": "...",

  // ── ② サイトレベル能力フラグ ──
  "site_capability": {
    "fcr_capable": true,
    "dr_capable": false,
    "reverse_flow_allowed": true,
    "marketable": ["fcr", "s-frr", "frr", "rr", "compound", "jepx-da", "jepx-ttv"],
    "balancing_responsible": true,
    "non_firm_connection": true
  },

  // ── ③ サイト物理制約 ──
  "site_constraints": {
    "voltage_class": "extra_high",
    "measurement_point": "grid",
    "site_import_max_kw": 2000.0,
    "site_export_max_kw": 2000.0
  },

  // ── ④ component 個別仕様 ──
  "components": [
    {
      "component_id": "bat-1",
      "component_type": "battery",
      "rated_cap": 8360.0, "import_pwr_max": 1999.0, "export_pwr_max": 1999.0,
      "soc_op_max": 90, "soc_op_min": 10,
      "fcr_capable": true
    },
    {
      "component_id": "pv-1",
      "component_type": "generator",
      "generator_kind": "pv",
      "pv_capacity_kw": 1500.0, "rated_output_kw": 1300.0,
      "fcr_capable": false
    }
  ]
}
```

#### トップレベル項目

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `effective_from` | string | 仕様の有効開始時刻（ISO 8601 UTC、仕様変更時に更新）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

#### `site_capability` ブロック（サイトレベル能力フラグ）

| 項目名 | 型 | 説明 |
|--------|------|------|
| `fcr_capable` | boolean | サイトレベル FCR 応動可否（components 内に `fcr_capable: true` を 1 つ以上含む場合 `true`、OR 集約）|
| `dr_capable` | boolean | サイトレベル DR 応動可否（consumer component を含みその `dr_capable: true` の場合 `true`）|
| `reverse_flow_allowed` | boolean | 逆潮流可否（`site_export_max_kw > 0` で `true`）|
| `marketable` | `array<string>` | 市場応札適格 SKU の配列（応札可能な SKU のみを含む。下記参照）|
| `balancing_responsible` | boolean | 計画値同時同量責任の有無（FIP の電源と、計画値同時同量の責任を負う non_subsidized の電源で `true`。non_subsidized は契約による。EMS運用担当が登録時に判定）|
| `non_firm_connection` | boolean | ノンファーム連系（抑制補償なし）か（generator のノンファーム契約サイトで `true`、登録時に判定）|

> **将来追加予定の能力フラグ**: `reactive_power_capable`（無効電力応動可否、OCCTO 系統連系規程 12.07 準拠）・`tso_dispatch_capable`（TSO 個別指令受信可否、特高 / 高圧連系の発電所）。これらは現行版では未定義で、対応リソースが現れた時点で `site_capability` に追加し、`/status/details` の `reactive_power` / `tso_dispatch_detail` ブロック返却条件として使用する。

##### `marketable` 配列（市場応札適格 SKU の列挙）

`marketable` 配列には**応札可能な SKU のみ**を文字列として含める。応札不可な SKU は配列に出現しない（オブジェクト形式の boolean は使用しない）。

| 配列に含まれうる値 | 説明 |
|---|---|
| `"fcr"` | 一次調整力 |
| `"s-frr"` | 二次調整力① |
| `"frr"` | 二次調整力② |
| `"rr"` | 三次調整力① |
| `"rr-fit"` | 三次調整力② |
| `"compound"` | 複合商品 |
| `"jepx-da"` | JEPX スポット |
| `"jepx-ttv"` | JEPX 時間前 |
| `"negawatt-spot"` | ネガワット・スポット |

> **判定根拠**: 配列の内容は、components 構成・契約上の制度区分（FIT/FIP/non_subsidized）・連系区分（firm/non_firm）・容量要件を **EMS運用担当が登録時に総合判定**して設定する。**判定根拠（incentive_type 等）は API レスポンスに含めない**（運用台帳側で管理）。

> **精算ラベル**: 制度別の精算出力（`fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh` 等）は `/measurements/energy` で**維持**される。これらの非ゼロ有無により、各サイトの制度区分は事後的に判別可能。

#### `site_constraints` ブロック（サイト物理制約）

| 項目名 | 型 | 単位 | 説明 |
|--------|------|------|------|
| `voltage_class` | string | - | 連系点電圧階級（`low` / `high` / `extra_high`）|
| `measurement_point` | string | - | 計測点（`grid` = 受電点 / `device` = 機器点）。デフォルト `grid`（[§3.6](#36-計測点受電点--機器点) 参照）|
| `site_import_max_kw` | number | kW | 連系点最大受電電力 |
| `site_export_max_kw` | number | kW | 連系点最大送電電力（`0` で逆潮流不可）|

`site_capability` の 6 項目と `site_constraints` の 4 項目は全サイトで、`components[]` の `component_id` / `component_type` / `fcr_capable` は全 component で必ず返す（OpenAPI YAML の `required`）。

#### `components[]` 配列要素（component 個別仕様）

各 component（要素）の `component_type` ごとに出現するフィールドが異なる。「適用」列は当該フィールドが格納される component_type を示す（条件は説明欄参照）。

| 項目名 | 型 | 単位 | 適用 | 説明 |
|--------|------|------|------|------|
| `component_id` | string | - | 全 component | サイト内一意のコンポーネント識別子 |
| `component_type` | string | - | 全 component | 潮流の方向（`"battery"` = 双方向 / `"generator"` = 送電のみ（揚水のポンプ運転時を除く）/ `"consumer"` = 受電のみ、[§3.1](#31-統一リソースモデルcomponents-ベース) 参照）|
| `fcr_capable` | boolean | - | 全 component | 当該 component の FCR 応動可否 |
| `rated_cap` | number | kWh | battery | 定格容量 |
| `import_pwr_max` | number | kW | battery | 定格最大受電電力 |
| `export_pwr_max` | number | kW | battery | 定格最大送電電力 |
| `soc_op_max` | number | % | battery | 運用可能 SOC 上限 |
| `soc_op_min` | number | % | battery | 運用可能 SOC 下限 |
| `generator_kind` | string | - | generator | 種別（`thermal` / `pumped_storage` / `biomass` / `hydro` / `pv` / `wind` / `other`）|
| `rated_output_kw` | number | kW | generator | 定格出力（連系点送電方向の最大値）|
| `min_output_kw` | number | kW | generator | 最低出力（運転継続可能な下限値、ディスパッチ可能電源のみ意味あり）|
| `ramp_rate_kw_per_min` | number | kW/分 | generator | 出力変化速度上限（`fcr` / `s-frr` / `frr` 応動可否の判定材料）|
| `pv_capacity_kw` | number | kW | generator (kind=pv) | パネル定格容量 |
| `fuel_type` | string | - | generator (kind=thermal / biomass) | 燃料種別（`lng` / `coal` / `oil` / `wood_chip` 等）|
| `upper_reservoir_capacity_kwh` | number | kWh | generator (kind=pumped_storage) | 上池蓄積電力量 |
| `pump_input_max_kw` | number | kW | generator (kind=pumped_storage) | ポンプ運転時の最大受電電力 |
| `consumer_kind` | string | - | consumer | 需要家種別 |
| `contract_kw` | number | kW | consumer | 契約電力 |
| `max_demand_kw` | number | kW | consumer | 過去 1 年の最大需要 |
| `dr_capable` | boolean | - | consumer | 当該 consumer component の DR 応動可否 |
| `min_dr_reduction_kw` | number | kW | consumer | DR 最小削減量 |
| `max_dr_reduction_kw` | number | kW | consumer | DR 最大削減量 |
| `min_dr_duration_minutes` | integer | 分 | consumer | DR 最小継続時間 |
| `min_dr_cooldown_minutes` | integer | 分 | consumer | DR 発動間最小休止時間 |

> **制度区分情報の扱い**: 市場応札可否は `site_capability.marketable` 配列に含まれるかで判定し、精算分析は `/measurements/energy` の制度別分割集計フィールド（`fit_export_kwh` 等）で行う。

> **本仕様は単価情報を扱いません**: FIT 買取価格・FIP 基準価格・参照市場価格などの単価関連メタデータは本 API のスコープ外。精算用単価は別途 EMS運用担当または精算システムで管理してください。

サンプル: [付録 B.3](ems-openapi-v2-samples.md#b3-specifications)

---

### 9.4 有効電力制御 `/control/active_power`

```
POST /control/active_power
```

スケジュール設定（即座指示 `type: "immediate"` とコンポーネント指定の指令 `component_id` は **v2.3 で廃止**、[下記](#即座指示immediateの廃止)参照）。サイトの **`components[]` 構成** と **`site_capability`**（特に `marketable` 配列）に応じてバリデーションされ、SKU とサイトの components 構成に応じて指令フィールドの組み合わせが異なります。

#### 共通リクエスト項目

| 項目名 | 型 | 必須 | 適用種別 | 説明 |
|--------|------|:----:|----------|------|
| `type` | string | ○ | 全 | `schedule`（固定）|
| `start_time` | string | ○ | 全 | ISO 8601、現在時刻+1分〜+90日（1 分単位）。VPP API から配信されるスケジュールは下限の例外（[§8.2](#82-スケジュール登録パラメータ未来時刻)）|
| `end_time` | string | ○ | 全 | ISO 8601、start_time+1分〜+24時間（1 分単位）|
| `baseline_kw` | number | 任意 | 全 | ベースライン電力（generator では計画発電量を負値で指定。consumer 単機サイトへの指令（SKU を問わない）と、`components.length ≥ 2` のサイトへの `negawatt-spot` の指令では、指定しても無視し、各 30 分スロットの `/baseline` 登録値を使う）|
| `sku` | string\|null | 任意 | 全 | 市場応札 SKU。**市場応動時は対応する SKU を指定**（FCR なら `"fcr"`、JEPX なら `"jepx-da"` 等）、**非市場運用指令時は `null` または省略**（`null` は未指定と同じ扱い。[§7.2](#72-sku-フィールドの命名規則) / [§10.7](#107-非市場応札の運用指令sku-null) 参照）|
| `delta_kw` | number | **FCR 以外で必須（`site_kw` 指定時を除く）、FCR では指定不可** | 全 | **指令値** = 連系点基準の単方向Δ電力（DR 削減は負値、発電抑制は正値、battery 充電は正値・放電は負値）。需給調整市場の SKU では TSO の指令値で、原則として ΔkW 約定量が上限（[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）。`sku: "compound"` 時は FCR 以外の商品（`s-frr` / `frr` / `rr`）に対する指令値で、原則としてその ΔkW 約定量の最大値が上限（[§7.4](#74-複合商品-compound)）。`s-frr` の分は、LFC 信号を設備が専用線で TSO から直接受ける構成では含まれず（この場合、`sku: "s-frr"` の指令と、FCR 以外の商品が `s-frr` だけの `compound` の指令では、`delta_kw` は通常 0.0 のままになる）、アグリゲーターが `s-frr` の分を含む指令値を渡す場合は含める（[§7](#7-市場応札-sku-一覧) の注記）|
| `fcr_response_kw` | number | `sku: "fcr"` で必須 / `sku: "compound"` かつ FCR を含む場合に指定 / それ以外は指定不可 | `site_capability.fcr_capable: true` のサイト | **FCR 応動可能量**（双方向幅、0 より大きい値）。compound に含まれる場合もこのフィールドで FCR 部分を表現 |
| `compound_breakdown` | object | **任意**（`sku: "compound"` 時のみ、`sku != "compound"` では指定不可。`null` は未指定と同じ扱い）| 全 | 複合商品の ΔkW 約定量の内訳（[§7.4](#74-複合商品-compound) 参照）。出力の目標はトップレベル `delta_kw` / `fcr_response_kw` で決まり、本フィールドは維持する容量とクリップの上限の算出に使う。例: `{ "fcr_response_kw": 5000.0, "s-frr": -8000.0, "frr": -10000.0, "rr": -15000.0 }`。キーは 2 つ以上で、一次と FCR 以外の 1 商品だけの複合で内訳を渡す場合は、`fcr_response_kw` キーも含める（含めないとキー数が 1 になり、400 `compound_breakdown_invalid_key`）。`fcr_response_kw` を含む場合はトップレベル `fcr_response_kw` と一致、`s-frr` / `frr` / `rr` は 0 以外で互いに同符号（`delta_kw` の符号とは独立）。`\|delta_kw\|` との大小は検証しない |
| `contracted_kw` | number | **任意**（`sku` が `s-frr` / `frr` / `rr` / `rr-fit` で `delta_kw` を指定する場合のみ。それ以外では指定不可。`null` は未指定と同じ扱い）| 全 | **ΔkW 約定量**（連系点基準の単方向Δ電力）。0 以外で、符号で約定の方向を示す（`delta_kw` の符号とは独立で、約定の向きと逆向きの指令にも指定できる）。`\|delta_kw\|` との大小は検証しない（約定量の範囲を上回る指令にも指定できる）。指定した場合、EMS は期間中 `\|contracted_kw\|` 分の容量を供出可能状態で維持する（容量は `baseline_kw` を起点に数え、指令値で出力している分を含む。[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）。省略した場合は `\|delta_kw\|` を約定量とみなす（v2.3 までと同じ動作）。`compound` の約定量は `compound_breakdown`（任意）で渡す |
| `site_kw` | number | 任意（`delta_kw` の代わりに連系点の絶対値で指定する場合）| 全（主に `components.length ≥ 2`。単機サイトでは `delta_kw` の指令と同じ意味になる）| サイトレベル目標電力（連系点絶対値）。`delta_kw` と同時指定不可、`sku: "fcr"` / `"compound"` では指定不可 |

> **`components.length ≥ 2` のサイトの指令（サイトレベル制御）**: 指令はすべてサイト全体（連系点）の目標として扱い、各 component への配分は EMS 内部最適化で行う（配分結果は[下記](#サイトレベル制御の配分結果)）。目標は `delta_kw`（ベースラインからのΔ）、`site_kw`（連系点の絶対値）、FCR では `fcr_response_kw` で指定する。単 component サイトでは通常 `delta_kw` のみで足りる（`site_kw` も指定できるが、`delta_kw` の指令と同じ意味になる）。`baseline_kw` には連系点の基準値（consumer component の需要分を含むサイト全体の値）を指定する。省略すると 0 として逆潮流規制の判定（連系点目標 = `baseline_kw + delta_kw`）と、`site_kw` 指令の `dispatched_delta_kw` の算出を行うため、consumer component を含むサイトでは指定を推奨する（`negawatt-spot` の指令を除き、`/baseline` の登録値はサイトの `baseline_kw` には使わない、[§9.5.2](#952-スケジュール取得-get-controlactive_powerschedules)）。

#### 即座指示（`immediate`）の廃止

v2.2 まで提供していた `type: "immediate"`（即座指示）と `duration_minutes` は **v2.3 で廃止**しました。指定した場合は 400 `invalid_parameter` を返します。有効電力指令はすべて `type: "schedule"` で登録してください。実行中の指令を止める場合は、DELETE で取り消します（[§9.5.3](#実行中の指令分割された指令の取り消し)）。

> **廃止の理由**: immediate は `schedule_id` を持たないため、`GET /control/active_power/schedules` で確認できず、DELETE による途中停止もできませんでした。また、immediate 同士や schedule 実行中の immediate の扱いが未定義でした。指令を schedule に一本化することで、すべての指令が ID・時間帯・履歴を持ち、後勝ちルールで一貫して扱えるようになります。

#### コンポーネント指定の指令（`component_id`）の廃止

v2.2 まで提供していた `component_id` 指定の指令（コンポーネント指定制御）は **v2.3 で廃止**しました。リクエストに `component_id` を指定した場合は 400 `invalid_parameter` を返します。`components.length ≥ 2` のサイトへの指令はすべてサイトレベル制御です（上記）。当面はサイトレベル制御のみを提供します。

> **廃止の理由**: サイトレベルの指令と component 指定の指令が同じ時間帯に重なると、どちらを優先するか、残りの component にどう配分するか、`/serviceplan` でどう集計するかが複雑になり、連系点の目標が利用者から見て分かりにくくなるためです。

- 参照系の `component_id`（`/status/details` の `components[]`、`/measurements/active_power` の `components`、`dispatched_components[]` 等）は引き続き返却します。

#### VPP に登録中の EMS への直接の指令

VPP API のメンバーとして登録されている EMS（[vpp-api-v1.md §4](vpp-api-v1.md#4-メンバー管理-api)）は、指令を VPP API から受ける。本 API への直接の `POST /control/active_power` と `DELETE /control/active_power/schedules` は **409 `managed_by_vpp`** で拒否する（VPP で登録するスケジュールと、本 API へ直接登録するスケジュールは併存できない）。VPP API から配信される指令・取り消しは受け付ける。

- 参照系（`GET /control/active_power/schedules`、`/status`、`/measurements` など）と、`/baseline` の登録・取得、`/specifications` の参照は、VPP に登録中も本 API を直接呼び出せる。
- VPP へのメンバー登録の時点で残っている未完了のスケジュール（本 API へ直接登録したもの）は、VPP が取り消す（未実行は削除、実行中は打ち切り。[vpp-api-v1.md §4.2](vpp-api-v1.md#42-post-members登録)）。
- VPP からメンバーを削除した後は、本 API へ直接登録できる。

#### `status` による動作

| status | HTTPコード | 動作 |
|--------|-----------|------|
| **0** (in service) | 200 | スケジュール登録 |
| **9** (out of service) | 200 | スケジュール登録可（警告メッセージ付き）。`status: 9` の間は、実行期間中の指令を実行しない（`skipped_out_of_service`。実行中に `status: 9` になった場合も、その時点から実行しない）。`status: 0` に復帰した時点で実行期間中の指令は、復帰時点から残りの期間を実行する。`status: 9` の間に POST した指令のレスポンスの `dispatched_components[].dispatch_status` は `pending`（実行するかどうかは実行時刻の `status` で決まる）。`status: 9` の間、`/status/details` の `active_sku` は `null`、`baseline_kw` は実行期間中のスケジュールの値を返す |

#### バリデーション

##### 判定順

複数のエラー条件に該当するリクエストには、次の順に判定し、最初に該当したエラーを返します（同じ段の中は、記載した順）。下の各表の行の並びは、判定順を表しません。

| 順 | 判定の内容 | 返すエラー |
|:--:|------|------|
| 1 | 認証・権限と、EMS ID の存在（レートリミット超過の 429 と、システム異常の 503 も、ここで返す）| 401 / 498 / 403、404、429、503（[§11](#11-エラーコード体系)）|
| 2 | VPP に登録中の EMS への直接の指令 | 409 `managed_by_vpp`（[上記](#vpp-に登録中の-ems-への直接の指令)）|
| 3 | `Idempotency-Key` の形式の検証と照合 | まず形式を検証し、形式に合わない値は 400 `invalid_parameter`（照合の前に返す）。続いて照合し、保存済みの成功（200）のレスポンスがあるキーで内容が同じなら、保存済みのレスポンスを返す（4 以降の判定は行わない）。内容が違えば 409 `idempotency_conflict`。同じキーのリクエストを処理している間は 409 `idempotency_conflict`。保存するのは成功した 200 のレスポンスだけで、保存済みのレスポンスがないキー（それまでのリクエストがエラー（4xx / 5xx）だったキーを含む）は、4 以降をあらためて判定する（[冪等性](#冪等性)）|
| 4 | パラメータの形式・範囲（`type`、時刻、数値の範囲（±999999.9、小数の桁）、`sku` の値（定義にない文字列）、廃止済みのパラメータ）。`compound_breakdown` がオブジェクトでない場合と、`compound_breakdown` の値の型（数値以外）・範囲（±999999.9 を超える）・小数の桁も、キーの種類を問わず、ここで判定する。トップレベルの `fcr_response_kw` も、型の不正と範囲外（±999999.9 の外）は、0 以下の値でもここで判定する。専用の error_type がある条件のうち、`fcr_response_kw` ≤ 0、`contracted_kw` = 0、`compound_breakdown` のキーの種類・数、値の 0・符号、トップレベルとの一致は、ここでは判定せず、6・7 で判定する | 400 `invalid_parameter` |
| 5 | SKU（`site_capability.marketable` に含まれるか）| 400 `sku_not_marketable` |
| 6 | 指令項目の組み合わせ | `delta_kw_required` → `delta_kw_not_allowed_for_fcr` → `fcr_response_kw_required` → `fcr_response_kw_not_allowed` → `fcr_response_kw_must_be_positive` → `site_kw` の組み合わせの `invalid_parameter`（いずれも 400）|
| 7 | 約定量の項目 | `compound_breakdown_not_allowed` → `compound_breakdown_invalid_key` → `compound_breakdown_sign_mismatch` → `compound_breakdown_max_mismatch`、続いて `contracted_kw_not_allowed` → `contracted_kw_must_be_nonzero`（いずれも 400）|
| 8 | 実行できない指令 | 400 `not_supported` |
| 9 | DR 指示のチェック（consumer 単機サイト。[下記](#dr-指示の追加バリデーション)）| 422 `baseline_not_configured` → 400 `dr_reduction_below_minimum` / `dr_reduction_exceeds_maximum` → 400 `dr_duration_below_minimum` → 422 `dr_cooldown_active` |
| 10 | 逆潮流規制・送電上限（[下記](#逆潮流規制送電上限)）| 422 `reverse_power_flow_forbidden` |
| 11 | 後勝ちルールの適用（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）| 400 `schedule_split_too_narrow` |

- **`fcr_capable: false` のサイト**: `site_capability.fcr_capable: false` のサイトでは `fcr_response_kw` を指定できません。`sku: "fcr"` は 5 の `sku_not_marketable`、`sku: "compound"` に `fcr_response_kw` を指定した指令（FCR を含む `compound`）は 6 の `fcr_response_kw_not_allowed` を返します（`compound` が `marketable` に含まれる場合も同じ）。
- **`sku: "fcr"` / `"compound"` と `site_kw`**: `site_kw` の組み合わせの判定は 6 の最後なので、`sku: "compound"` に `site_kw` だけを指定した指令（`delta_kw` なし）は `delta_kw_required` を返します。`delta_kw` を足して `site_kw` と同時に指定すると、`invalid_parameter` を返します。
- **返さないエラー**: 汎用の 422 `precondition_missing` は、`/control/active_power` では返しません（前提条件の不足は、9・10 の個別の error_type で返します）。
- **`/baseline` が未登録の `site_kw` 指令**: consumer 単機サイトへの `site_kw` の指令で、開始時刻を含む 30 分スロットの `/baseline` が未登録の場合は、8 の需要増の判定（`site_kw` > `baseline_kw`）を行わず、9 の `baseline_not_configured` を返します。
- **`components.length ≥ 2` のサイト**: 9 は登録時に判定しません（consumer component への配分条件として扱います。[下記](#dr-指示の追加バリデーション)）。`negawatt-spot` の指令では 10 も判定しません。
- **`status: 9` の間の登録**: エラーではなく、`warning: "system_out_of_service"` つきの 200 で受理します（上記の判定はすべて行います。[`status` による動作](#status-による動作)）。

##### SKU 整合性チェック（`site_capability.marketable` ベース）

| 条件 | エラーコード | error_type | 説明 |
|------|:----:|------------|------|
| 指定 `sku` が `site_capability.marketable` 配列に含まれない | 400 | `sku_not_marketable` | サイトの components 構成・契約上の制度区分・容量要件を総合判定した結果、当該 SKU は応札不可（例: FIT 単独 PV で `jepx-da` 指定、PV のみで `fcr` 指定、consumer なしで `negawatt-spot` 指定 等）|
| `site_capability.fcr_capable: false` のサイトで `sku: "fcr"` 指定 | 400 | `sku_not_marketable` | `marketable` に `"fcr"` が含まれない（FCR 応動不可サイト）|
| `sku: "fcr"` で `fcr_response_kw` 未指定 | 400 | `fcr_response_kw_required` | FCR では `fcr_response_kw` が必須 |
| `sku: "fcr"` で `delta_kw` 指定 | 400 | `delta_kw_not_allowed_for_fcr` | FCR では `delta_kw` を指定できない |
| `sku: "compound"` で `delta_kw` 未指定 | 400 | `delta_kw_required` | 複合商品では `delta_kw`（FCR 以外の商品に対する指令値）が必須 |
| `sku != "fcr"` かつ `sku != "compound"` で `delta_kw` も `site_kw` も未指定 | 400 | `delta_kw_required` | 単独 SKU（FCR 以外）では `delta_kw`（または `site_kw`）が必須 |
| `site_kw` と `delta_kw` を同時指定、または `sku: "fcr"` / `"compound"` で `site_kw` を指定 | 400 | `invalid_parameter` | `site_kw` は FCR・複合商品以外で `delta_kw` の代わりに指定する |
| `sku != "fcr"` かつ `sku != "compound"` で `fcr_response_kw` 指定 | 400 | `fcr_response_kw_not_allowed` | スタンドアロン SKU（FCR / compound 以外）では `fcr_response_kw` を指定できない |
| `site_capability.fcr_capable: false` のサイトで、`sku: "compound"` に `fcr_response_kw` 指定 | 400 | `fcr_response_kw_not_allowed` | FCR 応動不可サイトでは `fcr_response_kw` を指定できない（`compound` が `marketable` に含まれる場合も同じ。FCR を含まない `compound` は指定できる）|
| `fcr_response_kw ≤ 0` | 400 | `fcr_response_kw_must_be_positive` | 双方向幅は 0 より大きい値（`compound` で指定する場合も同じ）|
| `sku != "compound"` で `compound_breakdown` 指定 | 400 | `compound_breakdown_not_allowed` | 複合商品以外では指定不可 |
| `compound_breakdown` のキーが `fcr_response_kw` / `s-frr` / `frr` / `rr` 以外を含む（`rr-fit` / `fcr` 等）| 400 | `compound_breakdown_invalid_key` | キーは複合商品対象の前日商品（一次〜三次①）に限定、FCR は `fcr_response_kw` キーで表記 |
| `compound_breakdown.fcr_response_kw` がトップレベル `fcr_response_kw` と不一致（トップレベルの `fcr_response_kw` が未指定の場合を含む）| 400 | `compound_breakdown_max_mismatch` | 内訳とトップレベルの値の整合性チェック（内訳の値が 0 以下の場合は、`compound_breakdown_sign_mismatch` を先に返す）|
| `compound_breakdown` のキー数が 2 未満 | 400 | `compound_breakdown_invalid_key` | 複合商品は2商品以上の組み合わせ必須（一次と FCR 以外の 1 商品だけの複合で、内訳に `fcr_response_kw` キーを含めない場合も、キー数が 1 になり該当する）|
| `compound_breakdown.fcr_response_kw` が 0 以下 | 400 | `compound_breakdown_sign_mismatch` | `fcr_response_kw` は双方向応動幅のため 0 より大きい値 |
| `compound_breakdown.{s-frr, frr, rr}` の符号が互いに不一致、または値が 0 | 400 | `compound_breakdown_sign_mismatch` | 約定量は 0 以外で、同じ方向（`delta_kw` の符号とは独立）|
| `sku` が `s-frr` / `frr` / `rr` / `rr-fit` 以外（`fcr` / `compound` / `jepx-da` / `jepx-ttv` / `negawatt-spot` / `null`）で `contracted_kw` 指定、または `site_kw` の指令で `contracted_kw` 指定 | 400 | `contracted_kw_not_allowed` | `contracted_kw` は、`s-frr` / `frr` / `rr` / `rr-fit` の指令で `delta_kw` を指定する場合だけ指定できる（`fcr` は `fcr_response_kw`、`compound` は `compound_breakdown`（任意）で約定量を渡す）|
| `contracted_kw` が 0 | 400 | `contracted_kw_must_be_nonzero` | 約定量は 0 以外（符号は `delta_kw` と一致しなくてよい）|

> **本仕様の整合性チェック**: `/control/active_power` での SKU 指定は **`site_capability.marketable` 配列に当該 SKU が含まれるか**だけで判定します（components 構成・制度区分・容量要件は登録時に総合判定済み）。`voltage_class` を理由とした SKU 拒否は **行いません**。
>
> **FIT 区分の generator 単機サイト**（`incentive_type: "fit"`）は指令の対象外です。市場応札 SKU の指令は `marketable: []` のため 400 `sku_not_marketable`、`sku: null` の運用指令（待機指令を除く）は 400 `not_supported` とします（[§3.3](#33-サイトの典型構成)）。待機指令は受け付け（VPP API からの待機指令の配信で `failed` にならないようにするため）、通常の待機指令と同じくスケジュールとして登録・表示します（`dispatched_delta_kw` は 0.0、実行期間中の `last_dispatch_status` は `dispatched`）。運転は指令のない状態と変わりません。
>
> **実行できない指令**: 次の単機サイトへの指令（待機指令を除く）は 400 `not_supported` とします。
>
> - consumer 単機サイトへの需要増の指令（正の `delta_kw`。`site_kw` 指令では `site_kw` > `baseline_kw`）
> - `dr_capable: false` の consumer 単機サイトへの指令
> - 変動電源（`generator_kind` が `pv` / `wind`）の generator 単機サイトへの増出力の指令（負の `delta_kw`。`site_kw` 指令では `site_kw` < `baseline_kw`）
>
> 能力の不足（定格を超える増出力など）は、単機サイト・`components.length ≥ 2` のサイトとも登録時には拒否せず、実行時に出せる範囲までクリップします（`not_supported` とするのは上記の指令と、前段の FIT 区分の generator 単機サイトへの運用指令だけ）。`marketable` に含まれない市場応札 SKU は、上記の場合も `sku_not_marketable` を返します。

> **バリデーション設計**: v2.0 では資源種別・`generator_kind`・制度区分・FCR 能力等の組み合わせ判定をサーバ側で個別実行せず、登録時に総合判定済みの `site_capability.marketable` を唯一の判定根拠とする。クライアントは事前に `/specifications` を取得することで `sku_not_marketable` を未然に防止できる。

> **応動量 0 の指令（`delta_kw: 0.0`）**: `delta_kw` の値が 0.0 であることを理由には、エラーにしない。
>
> - **意味**: 期間中は `baseline_kw` を目標に運転し（consumer 単機サイトと `negawatt-spot` は下記「DR の扱い」）、`active_sku` は指令の `sku`、`dispatched_delta_kw` は 0.0、`last_dispatch_status` は `dispatched` となる（約定中で指令量が 0 の時間帯の登録などに使う）。`sku: null` の場合は待機指令（[§10.7](#107-非市場応札の運用指令sku-null)）。
> - **取り消しとの違い**: 指令をなくす場合は、0.0 の指令ではなく DELETE で取り消す（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）。
> - **FCR を含む `compound`**: `delta_kw: 0.0` を指定できる。期間中は `baseline_kw ± fcr_response_kw` の範囲で FCR の応動を続ける（`dispatched_delta_kw` は 0.0）。`compound_breakdown`（約定量の内訳）は、`delta_kw: 0.0` の `compound` でも指定できる。
> - **`contracted_kw`**: `delta_kw: 0.0` の指令でも指定できる（約定中で指令量が 0 の時間帯に、約定量を渡す）。
>   - EMS は期間中 `baseline_kw` を目標に運転し、`|contracted_kw|` 分の容量を供出可能状態で維持する。維持の方法（SOC の確保など）は EMS の実装による。
>   - 維持できるかは登録時に判定せず、不足しても通知しない。
>   - `contracted_kw` は POST のレスポンスとスケジュール一覧で返し、`/status`・`/measurements/active_power`・`/serviceplan` では返さない。
>   - 上書きの POST は、上書きされるスケジュールの `contracted_kw` / `compound_breakdown` を引き継がないので、約定量を維持する場合は上書きのたびに指定する（分割で残った部分は元の値のまま）。
> - **指定できない場合**: `sku: "fcr"` は `delta_kw` を指定できない（上表）。値が 0.0 であること以外のバリデーション（`sku_not_marketable`、`not_supported` など）は、通常の指令と同じく適用する。
> - **DR の扱い**: FCR を含む `compound` を除き、DR 指示とはみなさない（下記）。consumer 単機サイトへの指令（SKU を問わない）と、`components.length ≥ 2` のサイトへの `negawatt-spot` の指令では、各 component に指令を与えない（配分量 0 kW）。consumer component を含むサイトでは、実行中も `dr_active` は 0、`dr_target_reduction_kw` / `dr_actual_reduction_kw` は `null` とする。FCR を含む `compound` は、`delta_kw: 0.0` でも FCR の応動が続く。consumer 単機サイトでは、単独の FCR 指令と同じく DR 指示として扱い（削減量のチェックだけ適用しない）、`fcr_response_kw` を consumer に配分する。この場合の `dr_active` などの値は、単独の FCR 指令と同じとする（[§10.4 の consumer の項](#consumer高速応答-drでの-fcr-応動)）。

##### DR 指示の追加バリデーション

**DR 指示**は、consumer 単機サイト（component が consumer 1 つのサイト）への、待機指令と `delta_kw: 0.0` の指令（応動量 0 の指令）を除く指令をいう（`sku` を問わない。FCR を含む `compound` は、`delta_kw: 0.0` でも DR 指示とする）。

- **削減量の評価**: 削減量は `delta_kw` の絶対値で評価し、`site_kw` 指令では `site_kw − baseline_kw`（`baseline_kw` は DR 開始時刻を含む 30 分スロットの `/baseline` 登録値）を `delta_kw` とみなす。
- **削減量のチェックを適用しない指令**: `delta_kw` を指定しない `sku: "fcr"` の指令と、FCR を含む `compound` の `delta_kw: 0.0` の指令には、削減量のチェック（`dr_reduction_below_minimum` / `dr_reduction_exceeds_maximum`）を適用しない。
- **DR 指示とみなさない指令**: `delta_kw: 0.0` の指令（`site_kw` が、開始時刻を含む 30 分スロットの `/baseline` 登録値と等しい指令を含む。FCR を含む `compound` を除く）は DR 指示とみなさず、エラーにしない。
- **取り消し**: DR 指示の取り消しは DELETE で行う（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）。
- **`baseline_kw`**: consumer 単機サイトでは、リクエストの `baseline_kw` は指定しても無視し、各 30 分スロットの `/baseline` 登録値を使う。

| 条件 | エラーコード | error_type | 説明 |
|------|:-----------:|------------|------|
| `\|delta_kw\| < min_dr_reduction_kw` | 400 | `dr_reduction_below_minimum` | 仕様の最小削減量を下回る（DR 指令時、絶対値で評価）|
| `\|delta_kw\| > max_dr_reduction_kw` | 400 | `dr_reduction_exceeds_maximum` | 仕様の最大削減量を超過（DR 指令時、絶対値で評価）|
| 指令の継続時間（`end_time - start_time`）< `min_dr_duration_minutes` | 400 | `dr_duration_below_minimum` | 仕様の最小継続時間を下回る |
| 新しい DR 指示と既存の DR 指示のスケジュールの間隔（先の DR の `end_time` から後の DR の `start_time` まで）が `min_dr_cooldown_minutes` 未満 | 422 | `dr_cooldown_active` | クールダウン期間中。判定は、スケジュールの時刻だけで行う。実行済み・未実行を問わず、DR 指示のスケジュールと比較する。ただし、新しい DR 指示と切れ目なく続く既存の DR 指示（前の `end_time` と次の `start_time` が同じ時刻）とは、クールダウンの間隔を比較しない。FCR だけの指令（consumer 単機サイトでは DR 指示として扱う）も、DR 指示として連続に含める。[§9.6.5](#965-dr-履行評価への接続) の回数の数え方での切れ目（`status: 9`、FCR だけの指令の時間など）は、クールダウンの判定には使わない。ひと続きの DR の前後にある、切れ目のある DR とだけ比較する。`components.length ≥ 2` のサイトで consumer component への配分条件として扱うクールダウンも、同じ扱いとする |
| POST 時点で、DR 開始時刻を含む 30 分スロットのベースライン値が `/baseline` 未登録 | 422 | `baseline_not_configured` | `/control/active_power` の POST より前に、アグリゲーターが `/baseline` で 30 分粒度の値を登録する必要あり（[§9.6](#96-ベースライン管理-baseline) 参照）|

> **待機指令・上書き・分割の扱い**: 待機指令（`sku: null` かつ `delta_kw: 0.0`）と `delta_kw: 0.0` の指令（FCR を含む `compound` を除く）は DR 指示とみなさず、上表のバリデーション（`dr_reduction_below_minimum` / `dr_duration_below_minimum` / `dr_cooldown_active` / `baseline_not_configured` 等）の対象外とする。FCR を含む `compound` の `delta_kw: 0.0` の指令は DR 指示で、削減量のチェックだけを適用しない。期間が重なる既存スケジュールは SKU を問わず後勝ちルールで上書きされるため（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）、今回の POST で上書き・分割・削除される既存スケジュール（分割で残る部分を含む）とはクールダウンの間隔を比較しない。後勝ちルールの分割で生じた DR 指示のスケジュールの生存ピースには `dr_duration_below_minimum` を適用しない（最小継続時間は新規登録時のみ判定）。

> **2 スロット目以降のベースライン値**: POST 時点で `baseline_not_configured` を判定するのは、DR 開始時刻を含む 30 分スロットだけである。DR 期間の 2 スロット目以降は、実行時点までに `/baseline` で登録する。「実行時点」は、各 30 分スロットの開始時刻（DR の最初のスロットは DR の開始時刻）とする。実行時点で未登録のスロットは欠損として扱い、DR 履行評価（`dr_delivered_kwh`）の対象外とする（そのスロットは、受電量側も含めて集計から除く。[§9.6.5](#965-dr-履行評価への接続)）。未登録のスロットは警告（`has_warning`）にならないため、`GET /baseline` で確認する。

> **`components.length ≥ 2` のサイト**: 上表は登録時には適用せず、EMS が consumer component に配分する際の条件として扱う。EMS は consumer component の DR 仕様（最小・最大削減量、最小継続時間、クールダウン、`/baseline` の登録）を満たす範囲でのみ consumer component に配分し、満たせない場合は配分しない（`dispatched_components` で `skipped_incompatible`）。そのため、`negawatt-spot` でも登録は 200 で受理され、DR 仕様を満たせない場合は全 component が `skipped_incompatible` となる（実行されない）。`/baseline` の登録やクールダウンの状態は登録後も変わるため、consumer component への配分の可否は実行時に確定する（`/baseline` が未登録かどうかは、各 30 分スロットの開始時刻（DR の最初のスロットは DR の開始時刻）の時点で判定する。`dispatched_components` は登録時点の予定値で、`/baseline` の登録状況は考慮しない）。200 で受理されても DR が実行されるとは限らず、実行結果は実行後の `/status/details`・`/measurements/active_power` で確認する。

> **`components.length ≥ 2` のサイトへの `negawatt-spot` の指令**: EMS は consumer component と battery component に配分する。
>
> - **配分先**: battery は放電による負荷補填のみで、連系点の受電が 0 を下回らない範囲とする（逆潮流させない）。battery を含まないサイトでは consumer component だけに配分する。
> - **連系点の基準**: リクエストの `baseline_kw` は指定しても無視し、各 30 分スロットの `/baseline` 登録値（連系点の受電の基準値、[§9.6](#96-ベースライン管理-baseline)）を連系点の基準とする（連系点目標 = `/baseline` 登録値 + `delta_kw`）。
> - **削減量の上限**: consumer component の `max_dr_reduction_kw` と battery の放電可能量（負荷補填の範囲）の合計とし、超える分は配分しない。
> - **DR 仕様の判定**: 最小削減量・最小継続時間・クールダウンは consumer component の DR 仕様で判定し、満たせない場合と `/baseline` が未登録のスロットでは配分しない（全 component が `skipped_incompatible`）。
> - **DR 履行量・回数・時間**: DR 履行量は連系点で評価する。DR 発動時間帯は、配分先を問わず、指令を実行した全期間とする（[§9.6.5](#965-dr-履行評価への接続)）。
> - **登録時の判定**: 登録時の逆潮流規制・送電上限の判定は行わない（実行時に連系点の受電を 0 未満にしない）。
> - **`baseline_kw` の値**: スケジュールとレスポンスの `baseline_kw` は、開始時刻を含むスロットの POST 時点の登録値（未登録なら 0）とする。
> - **取り消し**: DELETE で行う（[§9.5.3](#実行中の指令分割された指令の取り消し)）。
> - **`delta_kw: 0.0` の指令**: DR とみなさず、全 component への配分量は 0 kW とする（DR 仕様・クールダウンの判定と `dr_dispatched_count` の対象外）。
> - **状態の確認**: consumer component の `dr_target_reduction_kw` / `dr_actual_reduction_kw` は consumer の分だけで、battery の分を含まない。連系点での削減は、サイトの `delta_kw`（実測）と `dispatched_delta_kw` で確認する。

##### FIT-PV と battery 併設の禁止

FIT 認定の generator component と battery component を同一サイトに登録することは **サイト登録時** に拒否される（EMS運用担当によるサイト登録時のチェック）。`/control/active_power` 実行時のチェック対象ではないが、参考として記載。

| 条件 | エラーコード | 検査タイミング | 説明 |
|------|:-----------:|:----:|------|
| FIT 認定の generator component と battery component を同一サイトに登録（EMS運用担当によるサイト登録）| 400 | サイト登録時 | `fit_battery_coexistence_forbidden`（FIT 制度上、認定発電設備への蓄電池併設は禁止）|

##### 逆潮流規制・送電上限

`/specifications.site_capability.reverse_flow_allowed: false` のサイトは **系統への逆潮流（送電）が禁止**されています。典型的には **consumer を含み余剰送電契約のないサイト**（完全自家消費型）または **孤立島運転型サイト**が該当します（[§3.4](#34-逆潮流可否の判定) 参照）。逆潮流が可能なサイト（`reverse_flow_allowed: true`）でも、連系点からの送電量は `site_constraints.site_export_max_kw` を上限とします。

| 条件 | エラーコード | 説明 |
|------|:-----------:|------|
| `reverse_flow_allowed: false` のサイトで、連系点目標（`site_kw`、または `baseline_kw + delta_kw`）が送電方向（< 0）になる指令 | 422 | `reverse_power_flow_forbidden` |
| `reverse_flow_allowed: false` のサイトで `site_capability.marketable` に **含まれない** SKU（`jepx-da` / `jepx-ttv` 等）を指定 | 400 | `sku_not_marketable` |
| 連系点目標の送電量が `site_export_max_kw` を超える指令（`reverse_flow_allowed: true` のサイトを含む）| 422 | `reverse_power_flow_forbidden` |

> **連系点目標の算出**: 連系点目標は、指令の `baseline_kw` に `delta_kw` を加えた値（`site_kw` 指令は `site_kw`）で判定する。
>
> - **consumer 単機サイト**: `baseline_kw` は、開始時刻を含む 30 分スロットの `/baseline` 登録値（POST 時点）とする。
> - **`components.length ≥ 2` のサイトへの `negawatt-spot` の指令**: この判定の対象外とする（EMS が実行時に連系点の受電を 0 未満にしない）。
> - **FCR の応動レンジ**: FCR の応動レンジ（`baseline_kw ± fcr_response_kw`。`compound` で `delta_kw` が 0.0 以外の間は、指令値の水準を中心とする範囲）は判定に含めない（`compound` で `fcr_response_kw` が `|delta_kw|` を超える場合も同じで、判定は `baseline_kw + delta_kw` で行う）。
> - **約定量**: `contracted_kw` と `compound_breakdown` の値も判定に含めない（`not_supported` と DR の削減量のチェックを含め、判定は指令値で行う。約定量どおりの指令を登録できるかは、アグリゲーターが応札時に確認する）。

> **受電側の上限**: 連系点目標（`site_kw`、または `baseline_kw + delta_kw`）が `site_constraints.site_import_max_kw` を超える指令は、登録時には拒否せず、実行時に `site_import_max_kw` までクリップする。

> **逆潮流可否の判定経路**: クライアントは `/specifications.site_capability.reverse_flow_allowed` を取得・キャッシュして指令前にチェック可能。サーバ側も同じフラグでバリデーションを実施し、不整合があれば 422 でリジェクト。
>
> **連系区分の判定**: クライアントは `site_capability.reverse_flow_allowed` の真偽 + `site_capability.marketable` 配列内容のみで需要家連系・送電系応札可否を判定する（components 構成や旧来の resource_type に依存しない）。

#### 指令終了後の挙動

スケジュールの実行が終わると（`end_time` 到達。DELETE による打ち切りを含む）、その時刻から実行されるスケジュールがなければ、対象リソースは以下の表の状態に移行します。待機を明示する指令は不要です。

| リソース種別 | 移行先 |
|-------------|--------|
| `battery` | 指令なし（EMS制御装置の自律運転）|
| `generator` | 発電抑制の指令を解除（指令なし。EMS制御装置の自律運転。PV・風力などの変動電源は自然出力に戻る。TSO 由来の出力制御（`output_control_limit`）は継続）|
| `consumer` | DR 解除（`dr_active = 0`、消費は需要家の自然挙動に戻る）|
| `components.length ≥ 2` のサイト | サイトレベルの目標を解除。各 component は上記の種別ごとの状態（battery: 自律運転、generator: 発電抑制の指令を解除、consumer: DR 解除）に移行 |

その時刻から実行される別のスケジュールがある場合は、そのスケジュールに従います。

#### 冪等性

リクエストヘッダー `Idempotency-Key` を付与すると、成功（200）したリクエストと同じキー・同じ内容の再送に対して、保存済みのレスポンスを返します（24 時間保持）。

##### スコープ

- **EMS ID 単位** で管理（同一キーでも別 EMS なら独立）
- **24 時間** で自動失効（同一キーが期限後再利用可能）
- 最大 **128 文字**（ASCII 印刷可能文字、`-` `_` `.` を含む。先頭と末尾は空白以外で、空白だけの値は不可。途中の空白は可。形式に合わない値は 400 `invalid_parameter`。形式の検証は、[判定順](#判定順) の 3 の照合の前に行う）

##### 動作

| 条件 | 動作 |
|------|------|
| 保存済みのレスポンスがないキーのリクエスト（初回のリクエスト、それまでのリクエストがエラー（4xx / 5xx）だったキーの再送）| 通常どおり判定・処理し、成功（200）した場合だけレスポンスを保存する（エラーだったキーの再送は、新規リクエストと同じ扱い。本文が前回と異なっていてもよい）|
| 保存済みの成功（200）のレスポンスがあるキー＋同一リクエスト本文の再送 | 保存済みのレスポンスを返却（処理は実行されない）|
| 保存済みの成功（200）のレスポンスがあるキー＋**異なる**リクエスト本文 | **409 Conflict**（`idempotency_conflict`）を返却（リクエスト本文は処理されない）|
| 同じキーのリクエストを処理している間に届いた、同じキーのリクエスト | **409 Conflict**（`idempotency_conflict`）を返却（リクエスト本文は処理されない）|
| 保存済みの成功（200）のレスポンスがあるキーの再送で、再送の時点で当該 EMS が VPP に登録中 | 保存済みのレスポンスではなく、**409 Conflict**（`managed_by_vpp`）を返却（[判定順](#判定順) で、VPP 登録の確認（2）がキーの照合（3）より先のため。成功した POST の後に VPP へ登録された場合が該当する）|
| 24 時間経過後の再送 | 新規リクエストとして処理 |

保存するのは成功した 200 のレスポンスだけで、エラー（4xx / 5xx）のレスポンスは保存しません。エラーだったリクエストを同じ `Idempotency-Key` で再送すると、保存済みのレスポンスを返さず、あらためて判定します（エラーの原因を解消してから、同じキーで再送できます。例: 422 `baseline_not_configured` を受けて `/baseline` を登録した後の再送）。再送が 200 になると、そのレスポンスを保存し、それ以降の同じキーのリクエストは上の表の 2・3 行目の扱いになります。

「同一リクエスト本文」かどうかは、本文を JSON として解釈した値で比較します（キーの順序と空白の違いは、同じ本文とみなします）。数値は値として比較します（`1500` と `1500.0` は同じ値です）。リクエストの表で「`null` は未指定と同じ扱い」としている項目（`sku` / `compound_breakdown` / `contracted_kw`）は、`null` と省略を同じ内容とみなします。既定値のある項目（`baseline_kw` の省略 = 0）の省略と、既定値の明示（`0.0`）も、同じ内容とみなします。

#### `/control/active_power` のレスポンス項目

200 OK のレスポンスの項目です。値が `null` の項目は、必須項目（`ems_id` / `control_type` / `schedule_id` / `baseline_kw` / `sku` / `start_time` / `end_time` / `timestamp`。`sku` は運用指令では `null` を返す）を除き、キーごと省略されることがあります（[§5.1](#51-データ形式)）。

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `message` | string | 処理結果のメッセージ（人間可読、英語）|
| `control_type` | string | `schedule`（固定）|
| `schedule_id` | string | 今回の指令で登録された区間の主となる `schedule_id`（[§9.5.1](#controlactive_power-レスポンスでの-schedule_id-伝達) の表）|
| `delta_kw` | number\|null | 指令値（リクエストの `delta_kw`）。`sku: "fcr"` の指令と `site_kw` の指令では `null` |
| `site_kw` | number\|null | サイトレベル目標電力（連系点絶対値）。`site_kw` の指令の場合だけ返す（それ以外は `null`）|
| `fcr_response_kw` | number\|null | FCR 応動可能量（双方向幅、絶対値）。`sku: "fcr"` の指令と、FCR を含む `compound` の指令で非 null（それ以外は `null`）|
| `contracted_kw` | number\|null | ΔkW 約定量。リクエストで指定した場合だけ非 null（未指定は `null`）|
| `compound_breakdown` | object\|null | 複合商品の約定量の内訳。`sku: "compound"` の指令で指定した場合だけ非 null（[§7.4](#74-複合商品-compound)）|
| `baseline_kw` | number | 指令のベースライン電力。リクエストの `baseline_kw`（省略時は 0）。consumer 単機サイトへの指令（SKU を問わない）と、`components.length ≥ 2` のサイトへの `negawatt-spot` の指令では、開始時刻を含む 30 分スロットの `/baseline` 登録値（POST 時点の値。未登録なら 0）|
| `sku` | string\|null | 指令の SKU（市場応札を伴わない運用指令は `null`）|
| `start_time` / `end_time` | string | 登録したスケジュールの実行時間帯（ISO 8601 UTC）|
| `affected_schedules` | array | 後勝ちルールによる重複解決の影響を受けたスケジュールの一覧。既存スケジュールと重ならない場合は省略（要素の項目は [§9.5.1](#controlactive_power-レスポンスでの-schedule_id-伝達) の表）|
| `dispatched_components` | array | 各 component への配分結果。`components.length ≥ 2` のサイトへの指令のレスポンスにだけ含まれる（要素の項目は [下記](#サイトレベル制御の配分結果) の表）|
| `warning` | string | 警告つきで受理した場合だけ返す。`system_out_of_service` は、`status: 9` の間に登録したことを示す（[`status` による動作](#status-による動作)）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

#### サイトレベル制御の配分結果

`components.length ≥ 2` のサイトへの指令のレスポンスには `dispatched_components` 配列が含まれ、EMS 内部最適化で各 component に配分された結果が返却されます。`dispatched_components` は登録時点の配分計算値（予定値）で、実行時の配分は各 component の状態により変わることがあります。配分対象だが配分量が 0 kW となった component は `pending`（`delta_kw: 0.0`、FCR 指令では `fcr_response_kw: 0.0`）、指令に対応できない component は `skipped_incompatible` です。`skipped_incompatible` の component は、指令に含まれる項目（`delta_kw`・`fcr_response_kw`。`site_kw` 指令では `delta_kw`、FCR を含む `compound` では両方）を `0.0`、それ以外を `null` で返します。

> **サイトレベルの目標を出し切れない場合**: サイトレベルの目標（`delta_kw`、`site_kw`、`fcr_response_kw`）を各 component の能力で出し切れない場合は、実行時に出せる範囲までクリップする。各 component の出力能力による達成可否は登録時に判定しない（将来時点の発電量・SOC 等は登録時に確定しないため。逆潮流規制などの上記バリデーションは登録時に行う）。不足分は補わず、連系点は目標からずれる。`delta_kw` / `site_kw` の指令の場合、不足は `/status` の `dispatched_delta_kw` と実測 `delta_kw` の差で確認できる。

`dispatched_components` 配列要素:

| 項目名 | 型 | 説明 |
|--------|------|------|
| `component_id` | string | 配分対象 component の識別子 |
| `component_type` | string | 配分対象 component の種別 |
| `delta_kw` | number\|null | 当該 component への Δ電力配分（battery / generator / consumer 共通）。FCR 指令時は `null` |
| `fcr_response_kw` | number\|null | 当該 component への FCR 応動可能量の配分（FCR・FCR を含む compound 指令時のみ非 null）|
| `dispatch_status` | string | 配信結果（[Enum値定義](#dispatch_status指令結果)参照）|

#### `negawatt-spot` 利用フロー（要約）

詳細は [§10.6 ネガワット・スポット市場](#106-ネガワットスポット市場negawatt-spotdr) を参照。

```mermaid
sequenceDiagram
    participant A as アグリゲーター
    participant API as EMS API<br/>(/baseline, /control/active_power, /measurements/energy)
    participant M as ネガワット市場
    participant EMS as EMS制御装置<br/>(需要家側)

    A->>M: 1. 市場応札
    M-->>A: 落札通知
    A->>API: 2. POST /baseline<br/>(30 分粒度のベースライン値<br/>/control/active_power の POST 前に登録)
    API-->>A: 200 OK + registered[]
    A->>API: 3. POST /control/active_power<br/>type=schedule<br/>sku=negawatt-spot<br/>delta_kw=-削減量
    API-->>A: 200 OK + schedule_id
    API->>EMS: スケジュール配信
    Note over EMS: 4. 実行時刻に削減指令を実行
    A->>API: 5. POST /measurements/energy
    EMS-->>API: 連系点の受電量
    API-->>A: dr_delivered_kwh<br/>= Σ max(0, baseline_kwh - import_kwh)<br/>（30 分コマごとに計算して合計）<br/>baseline_kwh = /baseline 登録値 × DR 指示を実行した時間
```

サンプル: [付録 B.4](ems-openapi-v2-samples.md#b4-controlactive_power)

---

### 9.5 有効電力スケジュール管理 `/control/active_power/schedules`

#### 9.5.1 スケジュール重複時の動作（後勝ちルール）

##### 適用範囲（重複判定の前提）

後勝ちルールは **SKU を問わず**（`sku: null` を含む）適用する。期間が重なる既存のスケジュールは、後に登録したスケジュールが上書きし（下記 5 ケース処理）、同じ時刻に実行されるスケジュールは常に 1 つだけとなる。

| ケース | 動作 |
|------|------|
| 期間が重なる + **同一 SKU**（`null` 同士を含む）| **後勝ちで上書き**（5 ケース処理。時間帯が完全一致する場合は `schedule_id` を継承）|
| 期間が重なる + **`jepx-da` ⇄ `jepx-ttv`** | **後勝ちで上書き**（同一の kWh ディスパッチカテゴリとして同一 SKU とみなし、完全一致時は `schedule_id` を継承。[§10.3](#103-jepx-時間前市場jepx-ttv) 参照）|
| 期間が重なる + **異なる SKU**（例: `frr` ⇄ `rr`、`compound` ⇄ `frr`、`fcr` ⇄ `jepx-da`、`null` ⇄ `frr`）| **後勝ちで上書き**（5 ケース処理。時間帯が完全一致しても `schedule_id` は継承せず、`deleted` + `created`）|

> **重複判定の単位**: 重複判定はサイト（EMS ID）単位で行う。v2.3 で `component_id` 指定の指令を廃止したため、`components.length ≥ 2` のサイトでもスケジュールはすべてサイトレベル。

> **異なる SKU を並行させない理由**: 異なる SKU の指令を並行して実行できるようにすると、指令値の合算・基準値（`baseline_kw`）の選び方・一部の SKU だけの取り消しなどの規則が必要になり、運用指令（`sku: null`）と市場応動が同時に走ってリソースが二重に駆動される事故も招く。同一期間内では「最後に登録されたものが意図」と解釈し、1 つの指令だけを実行する。

> **同じ時間帯の複数の約定**: 1 サイトで同じ時間帯に、複数の約定の指令を別々のスケジュールとして並行して実行することはできない（非対応。例: `fcr` と `jepx-da`、TSO の指令が別々に行われる組み合わせ）。FCR は、`baseline_kw` にほかの運転計画（JEPX の約定に基づく充放電など）を含めて指定できる（応動レンジは `baseline_kw ± fcr_response_kw`）。別々の指令に同時に応動させる場合は、約定ごとに別のサイトで応動させる（VPP API では、約定ごとに別の VPP に分けて登録する）。同じ商品（同じ SKU）の約定が複数ある場合と、三次調整力②を二次調整力②または三次調整力①と同じ提供期間に約定した単独発電機は、1 つの指令として登録する（約定量の渡し方は SKU によって異なり、`compound` の複数約定では規定しない。[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）。

##### 5 ケース処理

5 つのケースはいずれも **同一の interval splitting アルゴリズム** の入力位相違いであり、独立した処理ではない。下記 gantt 図で時間軸上の関係を、flowchart でアルゴリズム本体を示す。

###### ケース別の時系列図

```mermaid
gantt
    title スケジュール重複時の 5 ケース（既存 → 新規 → 結果）
    dateFormat HH:mm
    axisFormat %H:%M

    section ケース1 完全一致
    既存 id=A 1000kW              :done, 14:00, 1h
    新規 1500kW                   :crit, 14:00, 1h
    結果 id=A 継承 1500kW         :active, 14:00, 1h

    section ケース2 中間部分重複
    既存 id=B 1000kW              :done, 14:00, 4h
    新規 1500kW                   :crit, 15:00, 2h
    結果1 id=B split 1000kW       :active, 14:00, 1h
    結果2 id=C 新規 1500kW        :active, 15:00, 2h
    結果3 id=B-2 新規 1000kW      :active, 17:00, 1h

    section ケース3 前半重複
    既存 id=D 1000kW              :done, 14:00, 4h
    新規 1500kW                   :crit, 13:00, 2h
    結果1 id=E 新規 1500kW        :active, 13:00, 2h
    結果2 id=D split 1000kW       :active, 15:00, 3h

    section ケース4 後半重複
    既存 id=F 1000kW              :done, 14:00, 4h
    新規 1500kW                   :crit, 17:00, 2h
    結果1 id=F split 1000kW       :active, 14:00, 3h
    結果2 id=G 新規 1500kW        :active, 17:00, 2h

    section ケース5 完全包含
    既存 id=H 1000kW              :done, 15:00, 1h
    新規 1500kW                   :crit, 14:00, 3h
    結果 id=I 新規 1500kW         :active, 14:00, 3h
```

色の意味: **グレー** = 操作前の既存 / **赤** = クライアントの新規 POST / **青** = 操作後 DB に残るスケジュール。

###### 処理アルゴリズム

```mermaid
flowchart TD
    Start[POST /control/active_power<br/>type=schedule] --> Find[SKU を問わず<br/>期間が重複する既存を抽出]
    Find --> Empty{重複あり？}
    Empty -->|No| CreateOnly[新 schedule_id 発番<br/>affected_schedules は省略]
    Empty -->|Yes| Loop[各 existing について処理]

    Loop --> SameKey{同一 SKU※ かつ<br/>start/end 完全一致？}
    SameKey -->|Yes| Inherit[既存 ID を新規に継承<br/>action: inherited<br/>生存ピース 0 個]
    SameKey -->|No| Split[interval splitting<br/>existing から new と重ならない<br/>0 〜 2 個の生存ピースを切り出す]
    Split --> SurvCount{生存ピース数}
    SurvCount -->|0| Deleted[existing 削除<br/>action: deleted]
    SurvCount -->|1| OneSurv[生存ピースは existing.id 継承<br/>action: split]
    SurvCount -->|2| TwoSurv[1 番目: existing.id 継承 action=split<br/>2 番目: 新 ID 発番 action=created]

    Inherit --> Resp[affected_schedules 構築]
    Deleted --> Resp
    OneSurv --> Resp
    TwoSurv --> Resp
    CreateOnly --> End
    Resp --> End[200 OK 返却<br/>新規スケジュール本体 + affected_schedules]
```

※ `jepx-da` ⇄ `jepx-ttv` は同一 SKU とみなす（[§10.3](#103-jepx-時間前市場jepx-ttv)）。`created_at` は、ID を継承した場合（`inherited`）は上書きの POST 時刻に更新し、分割で残った部分（`split`、および中間部分重複で新規発番された後ろの部分）は元のスケジュールの値を引き継ぐ。`contracted_kw` / `compound_breakdown` は、ID を継承した場合も新しい POST の値で置き換える（省略すれば `null`。既存スケジュールの値は引き継がない）。分割で残った部分は元のスケジュールの値のままとする。

###### ケース別アクション対応

| ケース | 既存の生存ピース数 | `affected_schedules` の構成 | `schedule_id` の挙動 |
|--------|:-:|---|---|
| **1. 完全一致**（同 SKU。`jepx-da` ⇄ `jepx-ttv` を含む。異なる SKU の完全一致は 5. と同じく `deleted` + `created`）| 0（全置換）| `inherited`（既存 ID）+ 新規本体に同 ID 適用 | **既存 ID を継承**、新 ID 発番なし |
| **2. 中間部分重複** | 2（前後）| `split`（既存 ID、前ピース）+ `created`（新規本体）+ `created`（後ピース新 ID）| 前ピースは既存 ID 継承、後ピースと新規本体は新 ID |
| **3. 前半重複** | 1（後半残存）| `created`（新規本体）+ `split`（既存 ID、後半残存）| 後半残存は既存 ID 継承、新規本体は新 ID |
| **4. 後半重複** | 1（前半残存）| `split`（既存 ID、前半残存）+ `created`（新規本体）| 前半残存は既存 ID 継承、新規本体は新 ID |
| **5. 完全包含**（既存 ⊂ 新規）| 0 | `deleted`（既存 ID 破棄）+ `created`（新規本体に新 ID）| 既存 ID 破棄、新 ID 発番 |

###### 不変条件（実装テスト用）

```
∀ schedule S1, S2 (S1 ≠ S2):
    [S1.start, S1.end) ∩ [S2.start, S2.end) = ∅          # SKU を問わず重複なし
∀ schedule S:
    S.start < S.end ∧ end - start ≥ 1 分                  # 0 時間禁止、最小粒度
```

> **生存ピース < 1 分の挙動**: `start_time` / `end_time` は 1 分単位（[§8.2](#82-スケジュール登録パラメータ未来時刻)）のため、interval splitting で 1 分未満の生存ピースは通常は発生しない。万一発生する場合は **400 エラー `schedule_split_too_narrow`** を返却し、新規 POST 自体を拒否する（防御用）。

##### `/control/active_power` レスポンスでの schedule_id 伝達

`/control/active_power` のレスポンスには `schedule_id`（プライマリ）と `affected_schedules` 配列を返却する。複数のスケジュールに影響するケースでは、`affected_schedules` に**全ての**新規・既存・削除 schedule_id を含める。既存スケジュールと重ならない場合、`affected_schedules` は省略する。

| 項目名 | 型 | 説明 |
|--------|------|------|
| `schedule_id` | string | 今回の指令で**新規登録された区間**の主となる schedule_id（中間部分重複の場合は中間部分の新規 ID、完全一致の場合は引き継いだ既存 ID）|
| `affected_schedules` | array | 重複解決の影響を受けた全スケジュールの一覧 |
| `affected_schedules[].schedule_id` | string | 影響を受けた schedule_id |
| `affected_schedules[].action` | string | `created`（新規発番）/ `inherited`（既存ID継承）/ `split`（既存IDを分割で再利用）/ `deleted`（削除）|
| `affected_schedules[].start_time` | string | 当該スケジュールの開始時刻（action=deleted 時は削除前の値）|
| `affected_schedules[].end_time` | string | 当該スケジュールの終了時刻（action=deleted 時は削除前の値）|

**例：中間部分重複（既存 14:00-18:00 sch_201 に対し新規 15:00-17:00 を登録）**:

```json
{
  "schedule_id": "sch_210",
  "affected_schedules": [
    { "schedule_id": "sch_201", "action": "split",   "start_time": "2025-06-13T14:00:00Z", "end_time": "2025-06-13T15:00:00Z" },
    { "schedule_id": "sch_210", "action": "created", "start_time": "2025-06-13T15:00:00Z", "end_time": "2025-06-13T17:00:00Z" },
    { "schedule_id": "sch_211", "action": "created", "start_time": "2025-06-13T17:00:00Z", "end_time": "2025-06-13T18:00:00Z" }
  ],
  ...
}
```

> アグリゲーターは `affected_schedules` を確認することで、`GET /control/active_power/schedules` を追加で呼ばずに重複解決後の状態を把握できる。

##### 実行中スケジュールへの上書き POST

後勝ち上書きは**実行中のスケジュールにも適用可能**。新規 `start_time` は現在時刻+1分以降（[§8.2](#82-スケジュール登録パラメータ未来時刻)。VPP API から配信されるスケジュールを除く）のため、実行中スケジュールは interval splitting により**新規 `start_time` までの部分（既存 ID 継承、実行済みの実績を含む）と置換部分**に分割される。TSO の指令による当日の変更などに使う。実行中の指令の取り消し（指令をなくす）は、DELETE で行う（[§9.5.3](#実行中の指令分割された指令の取り消し)）。

#### 9.5.2 スケジュール取得 `GET /control/active_power/schedules`

##### 取得範囲

スケジュールの取得対象は **過去 30 日 〜 未来 90 日** の範囲（`start_time` 基準）。それ以外（30 日超過の過去・90 日超過の未来）は取得不可（レスポンスの `schedules` 配列に含まれない）。

| 範囲 | 値 | 備考 |
|------|----|----|
| 過去側 | 現在時刻 - 30 日 | 完了済みスケジュールも 30 日以内なら取得可。30 日以上前は履歴系 API（`/measurements/active_power` 60 日 / `/measurements/energy` 12 か月）で実績取得 |
| 未来側 | 現在時刻 + 90 日 | 登録可能範囲（[§8.2](#82-スケジュール登録パラメータ未来時刻)、最大 90 日先）と一致 |

##### クエリパラメータ

| パラメータ | 必須 | 説明 |
|----------|:----:|------|
| `start_time_from` | 任意 | 取得対象スケジュールの最早 `start_time`（ISO 8601、現在時刻 - 30 日 以降）|
| `start_time_to` | 任意 | 取得対象スケジュールの最遅 `start_time`（ISO 8601、現在時刻 + 90 日 以前）|

> `start_time_from` / `start_time_to` を範囲外で指定した場合は 400 エラー（`schedule_query_out_of_range`）。`start_time_from` が `start_time_to` より後の場合は 400 `invalid_parameter`。省略時はデフォルト範囲（過去 30 日 〜 未来 90 日）全体を返却。
>
> **ページネーション非対応**: 本 API はページネーションをサポートしない。取得範囲は最大 120 日（過去30日 + 未来90日）に制限されており、その範囲内のすべてのスケジュールを単一レスポンスで返却する。1 EMS あたりのスケジュール件数は実運用上数百件以下を想定。

##### レスポンスのトップレベル項目

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `schedules` | array | 取得範囲に含まれるスケジュールの配列（要素の項目は下記）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

##### スケジュール要素の項目定義

| 項目名 | 型 | 適用 | 説明 |
|--------|------|------|------|
| `schedule_id` | string | 全 | スケジュール識別子（v2 で `id` から改名）|
| `scope` | string | `components.length ≥ 2` | 現行版では `site` 固定（v2.3 で `component_id` 指定の指令を廃止したため。単機サイトでは省略）|
| `component_id` / `component_type` | string\|null | - | 現行版では返却しない（v2.3 で `component_id` 指定の指令を廃止）|
| `start_time` / `end_time` | string | 全 | 実行時間帯（ISO 8601 UTC）|
| `site_kw` | number\|null | `site_kw` 指令時 | サイトレベル目標電力（連系点絶対値）|
| `delta_kw` | number\|null | 全 | Δ 電力指令（連系点基準）。FCR 以外の SKU で値あり（`site_kw` 指令では `null`）、`sku: "fcr"` のときは `null`。`sku: "compound"` 時は FCR 以外の SKU に対する指令値（[§7.4](#74-複合商品-compound)）|
| `fcr_response_kw` | number\|null | `site_capability.fcr_capable: true` のサイト | FCR 応動可能量（双方向幅、絶対値。0 より大きい値）。`sku: "fcr"` または `sku: "compound"` で FCR を含むときに非null、それ以外は `null` |
| `compound_breakdown` | object\|null | 全（任意）| 複合商品の約定量の内訳（キー: `fcr_response_kw` / `s-frr` / `frr` / `rr` の組み合わせ）。`sku: "compound"` で `compound_breakdown` を指定した場合のみ非null、それ以外は `null`。詳細は [§7.4](#74-複合商品-compound) 参照 |
| `contracted_kw` | number\|null | 全 | ΔkW 約定量（登録時に指定した場合のみ非null、それ以外は `null`。[§9.4](#バリデーション)）|
| `baseline_kw` | number | 全 | 指令のベースライン電力（consumer 単機サイトへの指令（SKU を問わない）と、`components.length ≥ 2` のサイトへの `negawatt-spot` の指令では開始時刻を含む 30 分スロットの `/baseline` 登録値（POST 時点の値。未登録なら 0。当日調整で `/baseline` を再登録しても更新されない。実行時と `/status` は各スロットの最新の登録値を使う）、それ以外は本指令の `baseline_kw` 入力値、未指定なら 0）|
| `sku` | string\|null | 全 | 応札商品 SKU |
| `created_at` | string | 全 | スケジュール登録時刻（後勝ちルールで ID を継承した場合は上書きの POST 時刻、分割で残った部分は元のスケジュールの値。[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）|
| `cancelled_at` | string\|null | 全 | 取り消しの受付時刻。DELETE で `end_time` が短縮された（打ち切られた）スケジュールだけに設定し、それ以外（時間帯指定で後ろの部分が残ったスケジュールを含む）は `null`（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）|

#### 9.5.3 スケジュール削除 `DELETE /control/active_power/schedules?schedule_id={schedule_id}`

> **注意**: v1.x のクエリパラメータは `?id=` でしたが、v2 で **`?schedule_id=`** に変更（VPP API と整合）。

指令の**取り消し**（指令をなくす）は DELETE で行います。未実行のスケジュールは削除し、実行中のスケジュールは打ち切ります。取り消した時間帯は、ほかのスケジュールがなければ指令のない状態（EMS制御装置の自律運転）になります（[§9.4 指令終了後の挙動](#指令終了後の挙動)）。

> **待機・変更との違い**: リソースを `baseline_kw` で**待機**させる場合は、待機指令（`sku: null`、`delta_kw: 0.0`）を POST します（[§10.7](#107-非市場応札の運用指令sku-null)）。待機指令は「`baseline_kw` を目標に運転する」指令であり、取り消し（指令なし・自律運転）とは異なります。指令値の**変更**は、後勝ちルールによる上書き POST で行います（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）。

##### クエリパラメータ

`schedule_id` 指定と時間帯指定（`start_time` / `end_time`）のどちらか一方を指定します。両方を指定した場合、どちらも指定しない場合は 400 `invalid_parameter`。

| パラメータ | 必須 | 説明 |
|----------|:----:|------|
| `schedule_id` | `schedule_id` 指定で必須 | 取り消すスケジュールの ID |
| `end_time` | 時間帯指定で必須 | 取り消す時間帯の終了時刻（ISO 8601 UTC、1 分単位。取り消しの時刻より後、現在時刻 + 90 日 + 24 時間 以前。スケジュールの `end_time` の上限と同じ）|
| `start_time` | 任意（時間帯指定のみ）| 取り消す時間帯の開始時刻（ISO 8601 UTC、1 分単位）。省略した場合と、取り消しの時刻より前の場合は、取り消しの時刻から |

**取り消しの時刻**は、リクエストの受付時刻+1分を分単位に切り上げた時刻です（`/control/active_power` の `start_time` の下限と同じ決め方、[§8.2](#82-スケジュール登録パラメータ未来時刻)。例: 15:20:30 に受け付けた場合は 15:22:00）。取り消しの時刻より前の部分は取り消せません。

次の場合は 400 `invalid_parameter` を返します。

- **時刻の不正**: `end_time` が取り消しの時刻以前、`end_time` が現在時刻 + 90 日 + 24 時間 より後、秒以下が 0 でない、`start_time` ≥ `end_time`（取り消しの時刻への繰り上げ後を含む）
- **パラメータの組み合わせの不正**: `start_time` だけの指定、`schedule_id` と時刻の併用

##### 取り消しの判定順

複数のエラー条件に該当するリクエストには、次の順に判定し、最初に該当したエラーを返します（`/control/active_power` の[判定順](#判定順)と同じ考え方）。

| 順 | 判定の内容 | 返すエラー |
|:--:|------|------|
| 1 | 認証・権限と、EMS ID の存在（レートリミット超過の 429 と、システム異常の 503 も、ここで返す）| 401 / 498 / 403、404、429、503（[§11](#11-エラーコード体系)）|
| 2 | VPP に登録中の EMS への直接の DELETE | 409 `managed_by_vpp` |
| 3 | パラメータの組み合わせと時刻（上記）| 400 `invalid_parameter` |
| 4 | `schedule_id` の存在（`schedule_id` 指定のみ）| 404 `schedule_not_found` |
| 5 | 実行済みのスケジュール（`schedule_id` 指定のみ）| 409 `schedule_not_deletable` |

- 取り消してから 24 時間以内の再送（下表）は、4・5 のエラーにせず 200 を返します。
- 時間帯指定では 4・5 を判定しません（時間帯にかかるスケジュールがなくても 200）。

##### `schedule_id` 指定の動作

| 条件 | 動作 | `action` | HTTP |
|------|------|:--------:|:----:|
| 未実行（`start_time` ≥ 取り消しの時刻）| スケジュールを削除 | `deleted` | 200 |
| 実行中・開始直前（`start_time` < 取り消しの時刻 < `end_time`）| **打ち切り**: `end_time` を取り消しの時刻に短縮（`schedule_id` は継承、実行済みの部分は残る）。`cancelled_at` に受付時刻を記録（打ち切り済みのスケジュールを再度打ち切った場合は、最後の取り消しの受付時刻）| `split` | 200 |
| 取り消してから 24 時間以内の再送（`cancelled_at` が設定済みで `end_time` ≤ 取り消しの時刻のスケジュール、または DELETE で削除した `schedule_id`）| 何もしない（再送として扱う）| - | 200（`affected_schedules` は空配列）|
| 実行済みのスケジュール（`end_time` ≤ 取り消しの時刻。完了済みのスケジュールと、打ち切りから 24 時間を過ぎた打ち切り済みのスケジュール。実行中で、残りが取り消しの時刻に満たないスケジュールを含む）| 取り消し不可（履歴として残す）| - | 409 `schedule_not_deletable` |
| 指定 `schedule_id` が存在しない（削除から 24 時間を過ぎたものを含む） | - | - | 404 `schedule_not_found` |

> **VPP に登録中の EMS**: VPP API のメンバーとして登録されている EMS への直接の DELETE は 409 `managed_by_vpp` で拒否する（取り消しは VPP API の DELETE で行う。[§9.4](#vpp-に登録中の-ems-への直接の指令)）。VPP API から配信される取り消しは、次のように扱う。
>
> - **届く形**: VPP が決めた取り消しの時刻を `start_time` に指定した時間帯指定の DELETE として届く。クライアントの DELETE に伴う取り消しでは、VPP API の受付時刻+1分を分単位に切り上げた時刻（[vpp-api-v1.md §7.2](vpp-api-v1.md#72-delete-controlactive_powerschedules削除)）、上書き・実行時の再評価・POST 時の配信失敗に伴う取り消しでは、VPP が決めた時刻である。
> - **取り消しの時刻**: 本 API の取り消しの時刻（受付時刻+1分）を適用せず、指定された `start_time` から取り消す。
> - **配信時点で `start_time` を過ぎている場合**: 配信時点を分単位に切り上げた時刻（配信時点が分の境界ちょうどの場合は、その翌分）から取り消す。その時刻が `end_time` 以降の場合は、何も取り消さず 200 を返す（`affected_schedules` は空配列）。スケジュール登録の例外（[§8.2](#82-スケジュール登録パラメータ未来時刻)）と同じ考え方である。
> - **上書き・再評価・配信失敗に伴う取り消し**: VPP API が上書き、実行時の再評価、POST 時の配信失敗に伴って配信する取り消し（打ち切りを含む。[vpp-api-v1.md §6](vpp-api-v1.md#6-有効電力制御-controlactive_power)）も同じ扱いとする。

##### 時間帯指定の動作

`start_time`〜`end_time` にかかるスケジュールを、SKU を問わずまとめて取り消します。後勝ちルールで分割され複数の `schedule_id` にまたがった指令（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）の取り消しに使います。切り出しは後勝ちルールの interval splitting と同じです（新規のスケジュールは登録しません）。

| 既存スケジュールと時間帯の関係 | 動作 | `action` |
|------|------|------|
| 時間帯に完全に含まれる | 削除 | `deleted` |
| 前の部分が残る | `end_time` を時間帯の開始時刻に短縮（ID 継承、`cancelled_at` を記録）| `split` |
| 後ろの部分が残る | `start_time` を時間帯の終了時刻に変更（ID 継承）| `split` |
| 前後の部分が残る（中間を取り消し）| 前: `end_time` を短縮（ID 継承、`cancelled_at` を記録）、後ろ: 新 ID を発番 | `split` + `created` |

時間帯にかかるスケジュールがない場合も 200 を返します（`affected_schedules` は空配列）。

##### レスポンス

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `message` | string | 処理結果のメッセージ（人間可読、英語）|
| `schedule_id` | string | 指定した `schedule_id`（`schedule_id` 指定の場合のみ）|
| `affected_schedules` | array | 取り消しの影響を受けた全スケジュールの一覧（`schedule_id` / `action` / `start_time` / `end_time`。形式は [§9.5.1](#controlactive_power-レスポンスでの-schedule_id-伝達) と同じで、`action` は `deleted` / `split` / `created`。`deleted` の時刻は削除前の値、`split` / `created` の時刻は取り消し後の値）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

例: 2025-06-20 14:00〜18:00 に実行中のスケジュール `sch_401` を、15:20:30 に `DELETE /control/active_power/schedules?schedule_id=sch_401` で取り消した場合（15:22 で打ち切り）

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule cancelled successfully",
  "schedule_id": "sch_401",
  "affected_schedules": [
    { "schedule_id": "sch_401", "action": "split", "start_time": "2025-06-20T14:00:00Z", "end_time": "2025-06-20T15:22:00Z" }
  ],
  "timestamp": "2025-06-20T15:20:30Z"
}
```

##### 実行中の指令・分割された指令の取り消し

- 実行中の指令は、`schedule_id` 指定の DELETE で打ち切ります。打ち切ったスケジュールは、短縮後の `end_time` と `cancelled_at`（取り消しの受付時刻）を持つスケジュールとして `GET /control/active_power/schedules` に残ります（[§9.5.2](#952-スケジュール取得-get-controlactive_powerschedules)）。
- 分割された指令や、複数のスケジュールをまとめて取り消す場合は、時間帯指定の DELETE を使います（後勝ちで分割済みの指令を取り消す例は [付録 B.5.7](ems-openapi-v2-samples.md#b57-delete-実行中の指令の取り消し時間帯指定)）。
- 取り消しは SKU・サイトの種類を問わず同じ方法です（consumer 単機サイトの DR 指示、`components.length ≥ 2` のサイトの `negawatt-spot` を含む）。打ち切った DR 指示のスケジュールのクールダウン（[§9.4](#dr-指示の追加バリデーション)）は、短縮後の `end_time` から数えます。
- 取り消しは取り消しの時刻からしか効かないため、DELETE を受け付けた時刻によっては、取り消したい指令の開始直後の一部（最大 2 分未満）が実行されることがあります。
- **実行済みの部分は削除できません。** 完了済みのスケジュールと、打ち切り済みのスケジュールの打ち切りまでの部分のうち、実行済みの部分は、DELETE でも上書き POST でも削除・変更されず、履歴として `GET /control/active_power/schedules` で取得できます（過去 30 日、[§9.5.2](#952-スケジュール取得-get-controlactive_powerschedules)）。削除されるのは、未実行のスケジュール（実行中のスケジュールは未実行の部分）だけです。
- `end_time` より後のスケジュールは取り消されず、そのまま実行されます。
- `status: 9`（out of service）の間も取り消せます。

サンプル: [付録 B.5](ems-openapi-v2-samples.md#b5-controlactive_powerschedules)、取り消し: [付録 B.5.7](ems-openapi-v2-samples.md#b57-delete-実行中の指令の取り消し時間帯指定) / [B.5.9](ems-openapi-v2-samples.md#b59-get-取り消し後の一覧)

---

### 9.6 ベースライン管理 `/baseline`

DR 履行評価に用いる **consumer component を含むサイトの 30 分粒度ベースライン値（kW、連系点の受電の基準値）** を登録・取得する。

#### 9.6.1 設計方針

本 API は **CBL（Customer Baseline Load）の算定ロジックを持たない**。アグリゲーターが業界ガイドラインに基づき算定した 30 分コマ単位のベースライン値を本 API に事前登録し、サーバー側は登録値を**そのまま精算に用いる**（値ストア型）。

> **スコープ**: 本 API は `consumer` component を含むサイトの **DR 履行評価用** ベースライン値（連系点の受電の基準値）のみを管理する。`generator` の計画発電量・`battery` の運転計画は `/control/active_power` のスケジュール（`baseline_kw` パラメータ）で指定するため、本 API の対象外（[§9.4](#94-有効電力制御-controlactive_power) 参照。`components.length ≥ 2` のサイトで登録する連系点の受電の基準値には、battery・generator の運転の影響を含める）。`/status` `/serviceplan` `/measurements/active_power` の `baseline_kw` フィールドは、consumer 単機サイトでは常に、`components.length ≥ 2` のサイトでは `negawatt-spot` の指令の実行中は本 API の登録値、それ以外は当該スロットを覆う `/control/active_power` schedule の `baseline_kw`（未指定なら 0。`status: 9` の間もスケジュールの値、[§9.2.1](#921-status-概要)）を返す。

> **用語整理 — 「ベースライン」と「基準値」**: 需給調整市場（EPRX）の取引規程およびビジネスプロトコル標準規格における「**基準値**（基準値計画）」と、本仕様書の「**ベースライン**（`baseline_kw`）」は同根の概念。リソース性質により内部の算定根拠が異なる:
>
> - **消費リソース（DR / consumer）**: 基準値 = CBL（過去データ推計、`High 4 of 5（当日調整あり）` 等）→ 本 API（`/baseline`）の登録値
> - **発電リソース（generator）**: 基準値 = 計画発電量（事業者が決定、負値で送電方向）→ `/control/active_power` schedule の `baseline_kw`
> - **蓄電池（battery）**: 基準値 = 計画運転値（事業者が決定）→ `/control/active_power` schedule の `baseline_kw`
>
> 需給調整市場で消費リソースが応札する場合（`frr` / `rr` 等での DR 参加）、consumer 単機サイトでは、アグリゲーターが TSO に提出する基準値計画と同じ値を、本 API の `/baseline` に登録する（`components.length ≥ 2` のサイトでは、`negawatt-spot` 以外の指令の基準値は指令の `baseline_kw`）。

| 項目 | 本仕様の扱い |
|------|--------------|
| 算定方式の選択（`High 4 of 5` / `同等日採用法` / `事前計測` / `Regression` 等）| **アグリゲーター責任**（API は受け付けない）|
| 当日調整（DR 実施時間の 5 時間前 〜 2 時間前の 6 コマの実績で、DR 時間帯のベースライン値を補正）| **アグリゲーター責任**（補正した DR 時間帯のスロットを後勝ちで再 POST）|
| 算定根拠データの保存 | アグリゲーター側で管理（API では `/measurements/energy` で過去 12 か月分の `import_kwh` を提供）|
| 30 分粒度の値の保管・取得・精算評価 | **本 API の責任** |

> **公開ガイドラインとの整合**: ERAB ガイドライン（経産省）の標準ベースライン `High 4 of 5（当日調整あり）`、ネガワット取引ガイドラインの「ベースラインは 30 分コマ毎に設定」、需給調整市場の 30 分コマ精算と整合する設計。算定方式の選択をアグリゲーター側に委ねることで、業界制度改定（粒度変更・補正方式変更等）に EMS API の改修を伴わずに追従できる。

#### 9.6.2 共通制約

| 項目 | 値 | 備考 |
|------|----|----|
| 時間粒度 | **30 分固定** | `start_time` / `end_time` は UTC で `00 分` または `30 分` 境界に必須アライン（外れたら 400 `baseline_unaligned`）|
| `end_time - start_time` | **正確に 30 分** | 範囲指定の連続登録は配列要素を複数渡す |
| 対象 component | `consumer` component を含むサイトのみ | それ以外は 404 `baseline_not_applicable` |
| 登録単位 | 連系点の受電の基準値 `baseline_kw`（consumer 単機サイトでは consumer の需要の基準値と同じ）| `components.length ≥ 2` のサイトでは、battery・generator を含むサイト全体の連系点の受電の基準値を登録する。DR 履行評価（連系点）、consumer component への DR の配分条件、`negawatt-spot` の指令の連系点の基準に使い、それ以外の指令のサイトの `baseline_kw` には使わない（[§9.4](#94-有効電力制御-controlactive_power)）|
| バルク上限 | **1 リクエストあたり最大 336 件**（1 週間分 = 48 × 7）| 超過時 400 `baseline_bulk_too_large` |
| 保管期間 | **過去 12 か月（365 日）**、未来 90 日 | `/measurements/energy` と一貫 |
| 冪等性キー | POST で `Idempotency-Key` ヘッダーを指定できる（任意）| `/control/active_power` と同じ扱い（最大 128 文字、24 時間保持。同じキーで内容が異なる場合は 409 `idempotency_conflict`。[§5.1](#51-データ形式)）|

#### 9.6.3 POST `/baseline` — 登録（一括）

```
POST /baseline
```

##### リクエスト

| 項目 | 型 | 必須 | 説明 |
|------|------|:----:|------|
| `ems_id` | string | ○ | 対象 EMS 識別子 |
| `baselines` | array | ○ | 30 分スロット配列（1 〜 336 件）|
| `baselines[].start_time` | string | ○ | スロット開始時刻（ISO 8601 UTC、30 分境界）|
| `baselines[].end_time` | string | ○ | スロット終了時刻（start_time + 30 分）|
| `baselines[].baseline_kw` | number | ○ | ベースライン電力（kW、小数第 1 位まで、`0 ≤ baseline_kw ≤ site_import_max_kw`）|
| `baselines[].method_note` | string | 任意 | 算定方式の自由記述メモ（例: `"High 4 of 5 (adj)"`）、監査用、最大 64 文字、精算には用いない |

##### バリデーション

| 条件 | エラーコード | `error_type` |
|------|:-----------:|--------------|
| `start_time` / `end_time` が 30 分境界に未アライン | 400 | `baseline_unaligned` |
| `end_time - start_time ≠ 30 分` | 400 | `baseline_unaligned` |
| `baseline_kw < 0` または `> site_import_max_kw` | 400 | `baseline_out_of_range` |
| `baselines[]` 件数 > 336 | 400 | `baseline_bulk_too_large` |
| `baselines[]` が空配列（0 件）| 400 | `invalid_parameter` |
| 同じリクエスト内に同じスロット（同じ `start_time`）が重複 | 400 | `invalid_parameter` |
| スロットが保管期間の外（`start_time` が現在時刻 - 365 日 より前、または現在時刻 + 90 日 より先）| 400 | `invalid_parameter` |
| ボディの `ems_id` がパスの `ems_id` と異なる | 400 | `invalid_parameter` |
| 対象サイトに `consumer` component なし | 404 | `baseline_not_applicable` |
| **当該スロットで DR の実行が開始済み**（当該スロットの開始時刻以降で、そのスロットを含む DR が実行中または完了済み。対象は実行した DR だけで、(1) consumer 単機サイトへの DR 指示（FCR だけの指令を含む。[§9.4](#dr-指示の追加バリデーション) の DR 指示の定義どおり）、(2) `components.length ≥ 2` のサイトの、実行した `negawatt-spot` の指令（配分先を問わない）、(3) `components.length ≥ 2` のサイトで consumer component に削減を配分したほかの SKU の指令。`delta_kw: 0.0` の指令（FCR を含む `compound` を除く。応動量 0 の指令で、DR 指示ではない）と、サイトの `status: 9` などで実行されなかった指令のスロットは、ロックしない）| 422 | `baseline_locked_after_dr` |

##### 登録の判定順

複数のエラー条件に該当するリクエストには、次の順に判定し、最初に該当したエラーを返します（上の表の行の並びは、判定順を表しません）。

| 順 | 判定の内容 | 返すエラー |
|:--:|------|------|
| 1 | 認証・権限と、EMS ID の存在（レートリミット超過の 429 と、システム異常の 503 も、ここで返す）| 401 / 498 / 403、404、429、503（[§11](#11-エラーコード体系)）|
| 2 | 対象サイトに `consumer` component があるか | 404 `baseline_not_applicable` |
| 3 | `Idempotency-Key` の形式の検証と照合 | まず形式を検証し、形式に合わない値は 400 `invalid_parameter`（照合の前に返す）。続いて照合し、保存済みの成功（200）のレスポンスがあるキーで内容が同じなら、保存済みのレスポンスを返す（4 以降の判定は行わない）。内容が違えば 409 `idempotency_conflict`。同じキーのリクエストを処理している間は 409 `idempotency_conflict`（扱いは `/control/active_power` と同じ。[§9.4 冪等性](#冪等性)）|
| 4 | リクエスト全体の形式（ボディの `ems_id` とパスの不一致、必須項目の欠落、型・桁・文字数の不正、`baselines[]` の件数）| 400 `invalid_parameter`（`baselines[]` が空配列の場合を含む）、件数が 336 を超える場合は 400 `baseline_bulk_too_large`。同じ段の中は、記載した順に判定する（`invalid_parameter` → `baseline_bulk_too_large`）|
| 5 | `baselines[]` の各要素（配列の先頭から順に、要素ごとに右の順で検証し、最初に見つかった違反を返す）| 400 `baseline_unaligned` → 400 `invalid_parameter`（前の要素と同じスロットの重複、保管期間の外）→ 400 `baseline_out_of_range` → 422 `baseline_locked_after_dr` |

- VPP に登録中の EMS でも `/baseline` は直接呼び出せるため、409 `managed_by_vpp` の判定はありません（[§9.4](#vpp-に登録中の-ems-への直接の指令)）。
- 5 でエラーになった場合も、何も登録しません（下記）。

> **全件を検証してから登録する**: `baselines[]` の全件を検証してから登録する。1 件でも上表の条件に該当するスロットがあれば（`baseline_locked_after_dr` を含む）、リクエスト全体を拒否し、何も登録しない（一部のスロットだけが登録されることはない）。

> **遡及修正の禁止**: 当該スロットで DR の実行が始まった後は（DR の実行中を含む）、精算根拠の改ざんを防ぐためベースライン値の登録・修正を拒否する（422）。当日調整の再 POST は **DR 開始 2 時間前〜DR 開始時刻まで** に行う（[§9.6.6](#966-運用フロー参考)）。ロックはスロット単位のため、DR 期間の 2 スロット目以降は、そのスロットの開始時刻まで登録・修正できる。

> **ロックの対象**: DR の実行が開始済みのスロットをロックする。対象は実行した DR だけで、次のとおり。
>
> - (1) consumer 単機サイトへの DR 指示（FCR だけの指令を含む。[§9.4](#dr-指示の追加バリデーション) の DR 指示の定義どおり）
> - (2) `components.length ≥ 2` のサイトの、実行した `negawatt-spot` の指令（配分先を問わない）
> - (3) `components.length ≥ 2` のサイトで consumer component に削減を配分したほかの SKU の指令
>
> consumer 単機サイトの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は DR 指示なので、実行した場合はロックする（DR 履行量・回数・時間には含めない）。それ以外の `delta_kw: 0.0` の指令（FCR を含む `compound` を除く。応動量 0 の指令で、DR 指示ではない）と、サイトの `status: 9` などで実行されなかった指令のスロットは、ロックしない。`components.length ≥ 2` のサイトでは、FCR を含む `compound` の `delta_kw: 0.0` の指令もロックしない（consumer component への削減の配分がないため）。
>
> ロックの対象は、DR 履行量の対象（[§9.6.5](#965-dr-履行評価への接続)）より広い（consumer 単機サイトの FCR だけの指令はロックするが、DR 履行量・回数・時間には含めない）。

##### 重複登録（後勝ち）

同一スロットへの再登録は **後勝ちで上書き**（`/control/active_power` と一貫した規約）。アグリゲーターは当日調整時に、補正した DR 時間帯のスロットだけを再 POST すればよい（「5 時間前 〜 2 時間前」の 6 コマは補正量の算定に使う実績で、再 POST の対象ではない）。

##### レスポンス

```json
{
  "ems_id": "...",
  "registered": [
    { "start_time": "...", "end_time": "...", "baseline_kw": 1500.0, "method_note": "...", "action": "created" },
    { "start_time": "...", "end_time": "...", "baseline_kw": 1480.0, "method_note": "...", "action": "overwritten" }
  ],
  "timestamp": "..."
}
```

| 項目 | 型 | 説明 |
|------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `registered` | array | 登録したスロットの配列（リクエストの `baselines[]` の全件）|
| `registered[].start_time` / `end_time` | string | スロットの開始・終了時刻（ISO 8601 UTC）|
| `registered[].baseline_kw` | number | 登録したベースライン電力（kW）|
| `registered[].method_note` | string | 算定方式のメモ（リクエストで指定した場合のみ）|
| `registered[].action` | string | `created`（新規）/ `overwritten`（既存値を上書き）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

#### 9.6.4 GET `/baseline` — 取得

```
GET /baseline?start_time={ISO8601}&end_time={ISO8601}
```

##### クエリパラメータ

| パラメータ | 必須 | 説明 |
|----------|:----:|------|
| `start_time` | ○ | 取得対象スロットの最早開始時刻（30 分境界、UTC）|
| `end_time` | ○ | 取得対象スロットの最遅終了時刻（30 分境界、UTC、`start_time` より未来）|

##### 制約

| 条件 | エラーコード |
|------|:-----------:|
| `start_time` < 現在時刻 - 365 日 | 404 `data_not_available`（保管期間外）|
| 取得期間が保管期間より先（現在時刻 + 90 日 より後）| 200（登録済みのスロットがないので、`baselines` は空配列）|
| consumer component を含まないサイト | 404 `baseline_not_applicable` |
| `start_time` ≥ `end_time` | 400 `invalid_parameter` |
| `start_time` / `end_time` が 30 分境界に未アライン | 400 `baseline_unaligned` |
| `end_time - start_time > 7 日`（= 336 件超）| 410 `baseline_query_too_large` |

##### レスポンス

```json
{
  "ems_id": "...",
  "baselines": [
    { "start_time": "...", "end_time": "...", "baseline_kw": 1500.0, "method_note": "...", "registered_at": "..." }
  ],
  "timestamp": "..."
}
```

| 項目 | 型 | 説明 |
|------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `baselines` | array | 取得期間内の登録済みスロットの配列 |
| `baselines[].start_time` / `end_time` | string | スロットの開始・終了時刻（ISO 8601 UTC、30 分境界）|
| `baselines[].baseline_kw` | number | ベースライン電力（kW）|
| `baselines[].method_note` | string | 算定方式のメモ（登録時に指定した場合のみ）|
| `baselines[].registered_at` | string | 登録時刻（ISO 8601 UTC）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

未登録スロットは `baselines` 配列に含めない（呼び出し側は欠損として扱う）。

> **削除 API は提供しない**: ベースライン値の誤登録は POST の後勝ち上書きで訂正する（DR の実行が開始済みのスロットは 422 で拒否、訂正不可）。完全削除のニーズは想定しない（再登録すれば足りるため）。

#### 9.6.5 DR 履行評価への接続

DR 履行量の算定式（[§10.6](#106-ネガワットスポット市場negawatt-spotdr) と一貫）:

```
dr_delivered_kwh = Σ_{30分コマ i} max(0, baseline_kwh_i - import_kwh_i)

  baseline_kwh_i = baseline_kw_i × h_i
  baseline_kw_i  = コマ i の /baseline の登録値（kW）
  h_i            = コマ i の中で DR 指示を実行した時間（h。複数のスケジュールに分かれていても合計する。コマ全体で実行した場合は 0.5）
  import_kwh_i   = その時間の連系点の受電量（kWh）
```

`baseline_kw_i` は `/baseline` の登録値、`import_kwh_i` は連系点の受電量（`components.length ≥ 2` のサイトでもサイトの値）で、DR 発動時間帯について集計する。

- **評価の単位**: UTC の 30 分コマ（00 分 / 30 分境界）ごとに `max(0, ·)` を計算し、その合計を `dr_delivered_kwh` とする（DR の期間全体や取得期間全体で 1 回だけ `max(0, ·)` を取るのではない）。受電量が基準を上回ったコマの値は 0 で、ほかのコマの履行量を打ち消さない。
- **同じコマの中の複数のスケジュール**: 後勝ちの上書きや時間帯指定の DELETE で `schedule_id` が分かれても、同じコマの中の DR 指示の時間はまとめて 1 回計算する（スケジュールごとに `max(0, ·)` を取らない）。`h_i` は、そのコマの中で DR 指示を実行した時間の合計で、計測欠損の時間、サイトの `status: 9` の時間、`/baseline` が未登録のスロットの時間は除く（下記）。
- **DR 指示のスケジュールと DR 発動時間帯**: 対象のスケジュールと DR 発動時間帯は次のとおり（打ち切った DR は短縮後の `end_time` まで）。
    - consumer 単機サイト: 対象は DR 指示（[§9.4](#dr-指示の追加バリデーション)）のスケジュールで、DR 発動時間帯は、そのスケジュールを実行した時間帯（`start_time` から `end_time` まで）とする。ただし、`dr_active` を変えない FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`。[§10.4](#consumer高速応答-drでの-fcr-応動)）は、DR 指示として検証するが、DR 履行量・回数・時間には含めない。
    - `components.length ≥ 2` のサイトの `negawatt-spot` の指令: DR 発動時間帯は、配分先を問わず、指令を実行した全期間とする。`delta_kw: 0.0` の指令と、全 component が `skipped_incompatible` で実行されなかった時間帯は含めない。
    - `components.length ≥ 2` のサイトのほかの SKU の指令: DR 発動時間帯は、consumer component の `dr_active` が 1 の時間（EMS が consumer component に 0 以外の削減（`delta_kw`）を配分している時間）だけとする。`delta_kw: 0.0` の指令と、consumer component に配分しなかった指令は含めない。FCR の応動（`fcr_response_kw` の配分）は `dr_active` を変えないので含めない。
    - `baseline_locked_after_dr` の対象（[§9.6.3](#963-post-baseline--登録一括)）は、ここでの対象より広い（consumer 単機サイトの FCR だけの指令はロックするが、DR 履行量・回数・時間には含めない）。
- **`/measurements/energy` のレコードとの対応**: `data[]` の各レコードの値は、上の式のうち、そのレコードの集計区間に入る部分の合計とする。`interval_seconds: 1800` のレコードはコマ別の値、`3600` / `86400` のレコードは含まれる 30 分コマの値の合計、省略時（期間全体 1 レコード）は取得期間内の全コマの値の合計で、コマ別の `data[]` の合計と一致する（値は小数第 1 位に丸めるため、丸めの分だけずれることがある。[§9.8](#レスポンス構造data-統一)）。取得期間の端やレコードの境界が 30 分コマの途中にある場合は、そのコマのうちレコードの集計区間に入る部分だけで `max(0, ·)` を計算する。このため、`start_time` が 30 分境界でない取得では、1 つのコマが 2 つのレコードに分かれ、`Σ data[]` が省略時の値と一致しないことがある（履行量の確認では `start_time` を 30 分境界に合わせる。[§9.8](#レスポンス構造data-統一)）。
- **battery の放電・逆潮流**: battery の放電で受電が減った分は履行量に含まれ、送電（逆潮流）分は含まれない。
- **`/measurements/energy` の `baseline_kwh` との違い**: ここでの `baseline_kwh_i` は `/baseline` の登録値の積分で、`components.length ≥ 2` のサイトの `/measurements/energy` の `baseline_kwh`（サイトの `baseline_kw` の積分、[§9.8](#98-電力量履歴-measurementsenergy)）とは異なる。
- **コマの一部だけにかかる DR**: DR の発動時間帯が 30 分コマの一部だけにかかる場合（コマの途中で始まる・終わる場合）は、そのコマでは、かかった時間 `h_i`（h）を `baseline_kw_i` に掛ける（例: コマのうち 12 分だけにかかる場合は `baseline_kw_i × 0.2`）。`import_kwh_i` も同じ時間帯だけを集計する。DELETE で打ち切った DR（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）はその一例で、短縮後の `end_time` までを DR 発動時間帯とする。開始前に取り消した DR は集計しない。
- **計測欠損・停止中の時間帯**: DR 発動時間帯のうち、計測欠損の時間帯とサイトの `status: 9` の時間帯は、DR 履行量（`dr_delivered_kwh`）の集計から除く（その時間帯は、`baseline_kw_i` 側も `import_kwh_i` 側も積分しない。`h_i` に含めない）。受電量を 0 とみなして履行量を算定することはしない。`import_kwh` などほかの電力量フィールドの欠損時の扱い（0 として集計。[§9.8](#98-電力量履歴-measurementsenergy)）は変えない。
    - `status: 9` は、サイトの `status` で判定する（`components.length ≥ 2` のサイトで、一部の component だけが `status: 9` の時間は除かない。[§9.2](#状態異常時の挙動)）。回数・時間の `status: 9` も同じ。
    - 計測欠損の時間帯は、瞬時電力履歴（[§9.7](#97-瞬時電力履歴-measurementsactive_power)）でレコードが欠けている時間とする（最小粒度は `interval_seconds: 1` の 1 秒の計測レコード）。`/status` の鮮度の目安（`measure_timestamp` の 30 秒以上の遅延。[§9.2.1](#921-status-概要)）は、リアルタイム値の鮮度をクライアントが判定するための目安で、この集計の判定には使わない。
    - 除外があったことは `/measurements/energy` のレスポンスからは分からない。除外の有無は `/measurements/active_power` の欠損と `status` で確認する（計測欠損はレコードの欠け。`status: 9` の時間帯は、DR 指示のスケジュールの実行期間中に `dispatched_delta_kw` が `null` のレコードで分かる。[§9.7](#97-瞬時電力履歴-measurementsactive_power)）。瞬時電力履歴の保管は 60 日なので、それより前の期間は、除外の有無を確認できない。
- **`/baseline` が未登録のスロット**: 実行時点で `/baseline` が未登録のスロット（DR 期間の 2 スロット目以降。[§9.4](#dr-指示の追加バリデーション)）は、そのスロットを DR 履行量の集計から除く（`baseline_kw_i` を 0 とみなさず、そのスロットの受電量も含めない）。「実行時点」は、各 30 分スロットの開始時刻（DR の最初のスロットは DR の開始時刻）とする。
- **回数（`dr_dispatched_count`）**: 取得期間内に実行した時間がある DR を数える（[§9.8](#98-電力量履歴-measurementsenergy)）。
    - 切れ目なく続く DR 指示は、`schedule_id` が分かれていても 1 回と数える（後勝ちの上書きで指令値を変えた場合と、分割で残った部分）。前の DR 指示の `end_time` と次の DR 指示の `start_time` が同じ時刻なら、連続とみなす。
    - 間に DR 指示でない時間（指令なし、待機指令、`delta_kw: 0.0` の指令、DELETE で取り消した時間）があれば、別の回と数える。
    - サイトの `status: 9` の時間は、DR を実行していない時間で、切れ目になる。DR の途中でサイトが `status: 9` になり、復帰した場合は、`status: 9` の時間の前後を別の回と数える（2 回）。
    - consumer 単機サイトで、DR の間に FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）が挟まる場合、FCR だけの指令の時間は、回数・時間の上では DR でない時間として扱う（前後の DR は別の回と数える）。
    - サイトの `status: 9` で実行されなかった DR は数えない。
    - `components.length ≥ 2` のサイトでは、DR 発動時間帯（上記）のひと続きを 1 回と数える（DR 発動時間帯が 1 秒もない指令は数えない。切れ目なく続くかどうかは、この DR 発動時間帯に対して判定する）。`negawatt-spot` 以外の SKU の指令で、1 つの指令の中で consumer component の `dr_active` が 1 → 0 → 1 と変わる場合は、`dr_active` が 0 の時間が切れ目になり、2 回と数える。`negawatt-spot` の指令で、全 component が `skipped_incompatible` の時間は、DR 発動時間帯に含めないので（上記）、切れ目になる。
- **時間（`dr_total_dispatched_minutes`）**: 取得期間内に DR 指示を実行した時間（DR 発動時間帯。サイトの `status: 9` の時間を除く）を秒で合計し、60 で割って小数点以下を切り捨てる。
- **回数・時間に含める時間**: 計測欠損の時間帯と `/baseline` が未登録のスロットは、DR を実行していれば回数・時間に含める（除くのは DR 履行量だけ）。

`/control/active_power` の DR 指示（`sku=negawatt-spot` 等）の POST 時点で、DR 開始時刻を含む 30 分スロットのベースライン値が未登録の場合、**422 `baseline_not_configured`** を返却し、登録を拒否する（待機指令と `delta_kw: 0.0` の指令は対象外。ただし、FCR を含む `compound` の `delta_kw: 0.0` の指令は DR 指示のため対象。`components.length ≥ 2` のサイトでは登録時に判定せず、consumer component への配分条件として扱う。[§9.4](#dr-指示の追加バリデーション)）。クライアントはこのエラーを受けてベースライン登録 → 再 POST を実施する。

#### 9.6.6 運用フロー（参考）

```mermaid
sequenceDiagram
    autonumber
    participant A as アグリゲーター
    participant API as EMS API
    participant DR as DR実行時刻

    Note over A: 自社で High 4 of 5 等を算定<br/>（過去データは /measurements/energy で取得）
    A->>API: POST /baseline<br/>(48 スロット一括等)
    API-->>A: 200 OK + registered[]

    Note over A,API: 約定登録
    A->>API: POST /control/active_power<br/>sku=negawatt-spot
    API-->>A: 200 OK (baseline 登録済を確認)

    Note over A: DR 開始 2h 前〜開始まで: 当日調整<br/>（5h〜2h 前の 6 コマの実績で補正）
    A->>API: POST /baseline<br/>(DR 時間帯のスロットのみ後勝ち再登録)
    API-->>A: 200 OK + registered[]（action=overwritten）

    Note over DR: DR 実行
    Note over A,API: 履行評価
    A->>API: POST /measurements/energy
    API-->>A: dr_delivered_kwh<br/>= Σ max(0, baseline_kwh - import_kwh)<br/>（30 分コマごとに計算して合計）<br/>baseline_kwh = /baseline 登録値 × DR 指示を実行した時間
```

> **VPP 経由運用の場合**: 上図の `POST /baseline` は本 EMS API 直接呼び出しのまま（VPP API はベースライン値を保管しない、[vpp-api-v1.md §6 baseline_kw について](vpp-api-v1.md#61-baseline_kw-について) 参照）。アグリゲーターは本 API で値を登録した後、`GET /baseline` で取得した 30 分スロット値を VPP `/control/active_power` の `member_baselines[]` に詰めて指令する。この場合、上図の `POST /control/active_power` は **VPP `/control/active_power`** に置き換わる。

サンプル: [付録 B.6](ems-openapi-v2-samples.md#b6-baseline)

---

### 9.7 瞬時電力履歴 `/measurements/active_power`

```
POST /measurements/active_power
```

電力値（kW）と系統周波数の時系列データを取得。種別ごとの返却有無は下表で確認。

#### 共通リクエスト項目

| 項目名 | 型 | 必須 | 説明 |
|--------|------|:----:|------|
| `request_id` | string | 任意 | リクエスト識別子（レスポンスに返却）|
| `start_time` | string | ○ | 取得開始時刻（ISO 8601、**過去 60 日以内**。それ以前は 404）|
| `end_time` | string | ○ | 取得終了時刻（ISO 8601）|
| `interval_seconds` | integer | 任意 | サンプリング間隔（秒）。**`1`（高頻度サンプル）/ `60` / `1800`（30 分）/ `3600`（1 時間）/ `86400`（日次）の 5 値のみ**指定可（それ以外は 400 `invalid_parameter`）。**省略時は `60`**（60 秒間隔の時系列）。本 API の `interval_seconds` は、瞬時値の**サンプリング間隔**である（[§9.8](#98-電力量履歴-measurementsenergy) の集計粒度とは意味が異なる。`1800` 以上は 30 分コマ・日次トレンドの参照用）|

#### レスポンスのトップレベル項目（`/measurements/active_power`）

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `request_id` | string\|null | リクエストの `request_id`（未指定は `null`）|
| `start_time` / `end_time` | string | 取得期間（ISO 8601 UTC）|
| `interval_seconds` | integer | サンプリング間隔（秒。リクエストで省略した場合は 60）|
| `data` | array | 時系列レコードの配列（要素の項目は下記。最大 44,640 件）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

#### data 要素フィールド対応表

凡例: 「適用」列は当該フィールドが返却されるサイト構成を示す。サイトレベル値は同一サイト内の component 集約として返却され、component 個別値は `components[]` 内に格納される（`components.length ≥ 2` のとき）。

| 項目名 | 型 | 単位 | 適用 | 説明 |
|--------|------|:----:|------|------|
| `current_kw` | number（`components[]` 内は number\|null）| kW | 全 | 連系点絶対電力（受電+/送電-、`components.length ≥ 2` のサイトはサイト連系点合計）。サイト全体の `current_kw` が欠損の時刻は、レコードごと含めない。サイトの値はあるが、一部の component だけ計測欠損の場合は、`components[]` 内のその component の `current_kw` を `null` で返す（`/status/details` と同じ）|
| `delta_kw` | number（`components[]` 内は number\|null）| kW | 全 | **実測差分** = `current_kw - baseline_kw`（連系点単方向Δ）。`components.length ≥ 2` のサイト: サイトレベルおよび `components[]` 内 battery / generator / consumer に格納。サイトレベルの値は、欠損の時刻のレコードを返さないので `null` にならない。計測欠損の component の `delta_kw` は `null` |
| `dispatched_delta_kw` | number\|null | kW | 全 | **その時点で実行中のスケジュールから配信されていた指令Δ電力**（時系列達成度分析用）。実行中のスケジュールがない時刻 / FCR のみ実行中 / `status: 9` の間は `null`（FCR は `fcr_response_kw` で表現）。値の詳細は [§4.2](#42-電力フィールドの関係式)。`delta_kw / dispatched_delta_kw` で時系列達成度を算出可能（`dispatched_delta_kw` が 0 の時間帯と、FCR を含む `compound` では達成度を算出しない）|
| `fcr_response_kw` | number\|null | kW | 全（FCR を含む指令の実行中に非null。`status: 9` の間は `null`）| FCR 応動可能量（双方向幅、絶対値）。`/specifications` の `site_capability.fcr_capable: true` のサイトでのみ意味を持つ。`components.length ≥ 2` のサイト: サイトレベル合計 + `components[]` 内 fcr_capable component に格納 |
| `compound_breakdown` | object\|null | - | 全（`compound` の指令の実行中で、`compound_breakdown` を指定した場合に非null）| 複合商品の約定量の内訳（キー: `fcr_response_kw` / `s-frr` / `frr` / `rr` の組み合わせ）。それ以外は `null`（[§7.4](#74-複合商品-compound) 参照）|
| `baseline_kw` | number | kW | 全 | ベースライン電力（精算用、generator は計画発電量を負値で表現、未設定時は 0。値の決め方は [§9.2.2](#922-statusdetails-詳細) と同じ）。`components[]` 内の値は、サイトの `baseline_kw` を EMS が各 component に割り当てた内部の基準値（参考値）|
| `soc` | number\|null | % | battery component を含むサイト（サイトレベル）| SOC（battery 単機サイトではサイトレベルに返す。`components.length ≥ 2` のサイトでは、サイトレベルには返さず（キーを省略）、`components[]` 内 battery component に格納）|
| `irradiance_w_m2` | number\|null | W/m² | generator (kind=pv) component を含むサイト | 日射強度（任意）。`components.length ≥ 2` のサイトでは `components[]` 内 generator component に格納 |
| `dr_active` | integer\|null | - | consumer component を含むサイト | DR 応動状態。`components.length ≥ 2` のサイトでは `components[]` 内 consumer component に格納 |
| `dr_target_reduction_kw` | number\|null | kW | consumer component を含むサイト（応動中のみ非null）| DR 指令削減量。`components.length ≥ 2` のサイトは同上 |
| `dr_actual_reduction_kw` | number\|null | kW | consumer component を含むサイト（応動中のみ非null）| DR 実履行量。`components.length ≥ 2` のサイトは同上 |
| `active_sku` | string\|null | - | 全 | 応動中 SKU（非応動時 `null`、**複合応動中は `"compound"`**、[§7.2](#72-sku-フィールドの命名規則) 参照）|
| `output_control_limit` | integer\|null | % | battery または generator component を含むサイト | EMS制御装置が TSO から取得した出力制御指令値（参照のみ）。`components.length ≥ 2` のサイトは `components[]` 内 battery / generator component に格納 |
| `actual_frequency` | number\|null | Hz | 全 | 系統周波数。周波数を計測していないサイトと、取得できなかった時刻では `null` を返す |
| `components` | array | - | `components.length ≥ 2` | `components.length ≥ 2` のサイトでは必須返却。単機サイトはサイトレベル値と同値のため省略可。返却時、各 component の上記フィールドサブセット |
| `timestamp` | string | - | 全 | レコード時刻（ISO 8601 UTC）|

**取得最大時系列ポイント数**: **44,640 件**（`ceil((end_time - start_time) / interval_seconds)`）

> 44,640 = 31 日 × 24 時間 × 60 ポイント/時（60 秒間隔）を基準として設定。期間と `interval_seconds` の組み合わせで決まり、超過時は 410 エラー（`data_points_exceeded`）。VPP API [§8.1](vpp-api-v1.md#81-post-measurementsactive_power瞬時電力履歴) と同じ上限。

**主要な組み合わせ例**:

| 期間 | interval_seconds | 時系列ポイント数 | 可否 |
|------|-----------------|----------------|------|
| 31日 | 60（デフォルト）| 44,640 | ✅ |
| 31日 | 1800 | 1,488 | ✅ |
| 31日 | 86400 | 31 | ✅ |
| 12時間 | 1 | 43,200 | ✅ |
| 1日 | 1 | 86,400 | ❌ 410エラー |
| 31日 | 1 | 2,678,400 | ❌ 410エラー |

**期間制限**: 取得期間（`end_time - start_time`）は最大 **31 日**。超過時は 410 エラー（`period_too_long`。[§8.3.1](#831-measurementsactive_power瞬時電力履歴) 参照）。

**取得期間中の out_of_service 扱い**: 期間中に `status: 9` だった時刻のレコードは、計測値が存在する場合は含まれます。計測欠損時刻はレコードに含まれません（サイト全体の `current_kw` が `null` のレコードは返しません。連続性保証なし、欠損補完はクライアント側で実施）。サイトの値はあるが、一部の component だけ計測欠損の場合は、レコードを返し、`components[]` 内のその component の `current_kw` / `delta_kw` を `null` で返します（`/status/details` と同じ）。

サンプル: [付録 B.7](ems-openapi-v2-samples.md#b7-measurementsactive_power)

---

### 9.8 電力量履歴 `/measurements/energy`

```
POST /measurements/energy
```

期間内累積電力量（kWh）を取得。

#### 経路追跡フィールドの命名規約

サイト内のエネルギーフロー（PV → battery、battery → grid 等）は **各 component に配置された経路追跡フィールド**で表現します。命名規約は以下の通り:

| パターン | 意味 |
|---|---|
| `<component>.from_<src>_kwh` | **当該 component** が `<src>`（grid / generator 等）から受け取った量 |
| `<component>.to_<dst>_kwh` | **当該 component** が `<dst>`（grid / battery / load 等）へ送った量 |

> **v1.x → v2.0**: v1.x の battery 専用 `charge_from_<src>_kwh` / `discharge_to_<dst>_kwh` プレフィックスは v2.0 で廃止。全 component で `from_` / `to_` の 2 パターンに統一（[§12 #6](#v20-2026-05-12) 参照）。

> **送信元 / 送信先のもう一方は「当該 component 自身」**: フィールドの配置先 component が暗黙の起点。例: `generator.to_battery_kwh` は **「この generator component から battery component へ」** の送電量、`battery.from_generator_kwh` は **「battery component が generator component から受けた」** 充電量。同一フローを両側から記録（同値）。

> **対称性チェック**: 同一サイト内で `Σ generator[i].to_battery_kwh == Σ battery[j].from_generator_kwh`（複数 component がある場合も総和は一致）。同様に `generator.to_load_kwh + battery.to_load_kwh + grid_to_load_kwh = consumer.consumption_kwh`（エネルギー保存則）。

#### 共通リクエスト項目

| 項目名 | 型 | 必須 | 説明 |
|--------|------|:----:|------|
| `request_id` | string | 任意 | リクエスト識別子 |
| `start_time` | string | ○ | 取得開始時刻（ISO 8601、**過去 12 か月（365 日）以内**。それ以前は 404）|
| `end_time` | string | ○ | 取得終了時刻（ISO 8601、最大 31 日。`start_time` から **最小 60 秒以降**）|
| `interval_seconds` | integer | 任意 | 集計粒度（秒）。**`1800`（30 分コマ）/ `3600`（1 時間）/ `86400`（日次）の 3 値のみ**指定可（それ以外は 400 `invalid_parameter`）。**省略時は期間全体を 1 レコードとして返却**。レスポンスは指定有無によらず常に `data[]` 形式（[後述](#レスポンス構造data-統一)）|

> **保管期間とサンプルレート**: 電力量履歴は精算・月次レポート用途のため、**最小取得期間 60 秒**（`end_time - start_time`。[§8.3.2](#832-measurementsenergy電力量履歴)）から取得でき、**12 か月**保管します（瞬時電力履歴 60 日と異なる長期保管）。

#### レスポンス構造（data[] 統一）

`/measurements/energy` のレスポンスは、`interval_seconds` の指定有無によらず**常に `data[]` 配列**で返却する（`/measurements/active_power` [§9.7](#97-瞬時電力履歴-measurementsactive_power) と同じ考え方。クライアントは常に `data[]` を読めばよい）:

| `interval_seconds` | `data[]` の内容 |
|---|---|
| 省略時 | **期間全体を 1 レコード**（レコードの `start_time` / `end_time` = リクエスト指定値）|
| `1800` / `3600` / `86400` | 期間を集計粒度ごとに区切った複数レコード（30 分コマ別 / 1 時間別 / 日次）|

> **v2.1 からの非互換変更**: v2.1 以前は kWh 系フィールドを top-level に直接配置していたが、v2.2 でレスポンス構造を `/measurements/active_power` と統一し、常に `data[]` 配列内に配置する形へ変更した（[§12 v2.2](#v22-2026-07-25) 参照）。

30 分コマ単位の精算検証（インバランス明細確認・JEPX コマ別約定量との突合・FIP プレミアム対象量の 30 分区分算定）や日次レポートは `interval_seconds` を指定して取得する。

**区切り方**: `start_time` を起点として `interval_seconds` ごとに区切る（任意時刻起点可）。最終レコードが `end_time` に満たない場合は端数期間で集計し `end_time` で打ち切る。

> **精算コマとの突合**: 30 分コマ精算と突合する場合は、`start_time` を 30 分境界（UTC 00 分 / 30 分）にアラインして指定することを推奨（API 側での強制アラインは行わない）。

**トップレベル項目**:

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `request_id` | string\|null | リクエストの `request_id`（未指定は `null`）|
| `start_time` / `end_time` | string | 取得期間（ISO 8601 UTC）|
| `interval_seconds` | integer | 集計粒度（秒）。リクエストで指定した場合だけ返す |
| `dr_dispatched_count` | integer | 期間内 DR 発動回数（期間サマリ。consumer component を含むサイトのみ。下記「イベント系フィールドの扱い」）|
| `dr_total_dispatched_minutes` | integer | 期間内 DR 発動の合計時間（分。期間サマリ。同上）|
| `data` | array | 集計レコードの配列（要素の項目は下記。最大 1,488 件）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

**data[] 各レコードの構成**:

| 項目名 | 型 | 説明 |
|--------|------|------|
| `start_time` / `end_time` | string | 当該レコードの集計区間（ISO 8601 UTC。最終レコードのみ端数期間になり得る）|
| 電力量（kWh）系フィールド | number | 定義・適用条件は次項「レスポンス項目」のとおり（`import_kwh` / `export_kwh` / `baseline_kwh` / `self_consumed_kwh` / `grid_to_load_kwh` / `consumption_kwh` / `imbalance_kwh` / `fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh` / `curtailed_kwh` 系 / `dr_delivered_kwh`）。値は**当該レコードの集計区間の集計値** |
| `components[]` | array | `components.length ≥ 2` のサイトでは各レコード内に返却（経路追跡フィールド含む）|

**イベント系フィールドの扱い**: `dr_dispatched_count` / `dr_total_dispatched_minutes` は**期間サマリとしてトップレベルのみ**に返却し、`data[]` 各レコードには含めない（発動がコマを跨いだ場合の計上ルールの曖昧さを持ち込まないため。`components[]` 内にも配置しない）。回数は、取得期間内に実行した時間がある DR の数とする（切れ目なく続く DR 指示は、`schedule_id` が分かれていても 1 回。間に DR 指示でない時間があれば別の回。サイトの `status: 9` の時間、consumer 単機サイトの FCR だけの指令の時間、`components.length ≥ 2` のサイトの `negawatt-spot` 以外の SKU の指令で consumer component の `dr_active` が 0 の時間、`components.length ≥ 2` のサイトの `negawatt-spot` で全 component が `skipped_incompatible` の時間も、切れ目になる）。時間は、取得期間内に DR 指示を実行した時間を秒で合計し、60 で割って小数点以下を切り捨てた値とする。サイトの `status: 9` で実行されなかった DR とその時間、consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は含めない。計測欠損の時間帯と `/baseline` が未登録のスロットは、DR を実行していれば回数・時間に含める（[§9.6.5](#965-dr-履行評価への接続)）。

**集計整合性**: 同一期間・同一条件において、省略時（期間全体 1 レコード）の各 kWh フィールド値 = `interval_seconds` 指定時の `Σ data[]` が成立する（イベント系フィールドを除く）。ただし、kWh の値はレコードごとに小数第 1 位に丸めるため、省略時の値と `Σ data[]` は、丸めの分だけずれることがある（全 kWh フィールド共通）。計測欠損・`out_of_service` 時間帯は 0 として集計されるため、`data[]` は欠損レコードのスキップなく全区間分を返却する（瞬時電力履歴の欠損スキップ方式とは異なる）。ただし、`dr_delivered_kwh` は、計測欠損とサイトの `status: 9` の時間帯、`/baseline` が未登録のスロットを集計から除く（受電量を 0 とみなして履行量を算定しない。除外の有無は `/measurements/active_power` の欠損と `status` で確認する。瞬時電力履歴の保管は 60 日なので、それより前の期間は、除外の有無を確認できない。[§9.6.5](#965-dr-履行評価への接続)）。`dr_delivered_kwh` は UTC の 30 分コマごとに `max(0, ·)` を計算した値の合計なので（同じコマの中の DR 指示の時間は、`schedule_id` が分かれていても合計して 1 回計算する）、省略時の値はコマ別の `data[]` の合計と一致し、`interval_seconds: 3600` / `86400` のレコードは含まれる 30 分コマの値の合計になる（`start_time` が 30 分境界でない取得では、1 つのコマが 2 つのレコードに分かれるため、一致しないことがある）。

**最大レコード数**: 1,488 件（期間上限 31 日 × `interval_seconds: 1800`。期間制限 410 の範囲内で自動的に収まる）。

サンプル: [付録 B.8](ems-openapi-v2-samples.md#b8-measurementsenergy)（全例が `data[]` 形式。コマ別は [B.8.10](ems-openapi-v2-samples.md#b810-コマ別時系列取得interval_seconds-1800)）

#### レスポンス項目

凡例: 「適用」列は当該フィールドが返却されるサイト構成を示す。`components.length ≥ 2` のサイトのサイトレベル値は同一サイト内の component 集約として返却され、component 個別値は `components[]` 内に格納される。

> **フィールドの配置**: 下表の kWh 系フィールドおよび `components[]` は、**`data[]` 各レコード内**に配置される（省略時は期間全体の 1 レコード）。top-level に配置されるのはイベント系（`dr_dispatched_count` / `dr_total_dispatched_minutes`、期間サマリ）と `timestamp`（API 応答時刻）・識別子系のみ（[前述](#レスポンス構造data-統一) 参照）。

| 項目名 | 型 | 単位 | 適用 | 説明 |
|--------|------|:----:|------|------|
| `import_kwh` | number | kWh | 全 | 期間内累積受電電力量（連系点で受電したエネルギー）。battery: PCS 損失込み。generator: 夜間補機電力等で通常 0 に近い（揚水のポンプ運転時を除く）。consumer: 連系点での消費総量。`components.length ≥ 2` のサイト: サイト連系点での受電累積（系統 → サイト方向）|
| `export_kwh` | number | kWh | 全 | 期間内累積送電電力量。consumer 単機は通常 0（自家発電併設時のみ非 0）。`components.length ≥ 2` のサイト: サイト連系点での送電累積（サイト → 系統方向、`= generator.{fit\|fip\|non_subsidized}_export_kwh + battery.to_grid_kwh`）。`components[]` 内の generator component の `export_kwh` は、連系点の送電量ではなく、その generator の発電量（= 連系点への直接送電 + `to_battery_kwh` + `to_load_kwh`。[集計ルール](#助成区分別送電量fit--fip--non_subsidized_export_kwh)）|
| `baseline_kwh` | number | kWh | generator / consumer component を含むサイト | 期間内ベースライン累積（精算用、未設定なら 0）。consumer 単機サイトは CBL（`/baseline`）の積分。generator 単機サイトは計画発電量の積分で正値（`baseline_kw` が負のスロットの絶対値。揚水のポンプ運転など正のスロットは含めない）。`components.length ≥ 2` のサイトはサイトの `baseline_kw`（連系点基準、符号付き。送電方向の計画は負）の積分。`components[]` 内には返さない |
| `self_consumed_kwh` | number | kWh | サイトレベル | **自家消費量** = `generator.to_load_kwh` + `battery.to_load_kwh`（generator 由来 + battery 由来両方を含む）|
| `grid_to_load_kwh` | number | kWh | サイトレベル | サイト連系点経由で系統から負荷へ直接供給された量。`import_kwh - battery.from_grid_kwh` の関係。consumer component を含まないサイトでは常に 0 |
| `consumption_kwh` | number | kWh | consumer component を含むサイト | 負荷部の総消費量 = `grid_to_load_kwh + generator.to_load_kwh + battery.to_load_kwh`。`components.length ≥ 2` のサイトでは `components[]` 内 consumer component に格納 |
| `imbalance_kwh` | number | kWh | `site_capability.balancing_responsible: true` のサイト | 計画値同時同量のインバランス（FIP の電源と、計画値同時同量の責任を負う non_subsidized の電源。non_subsidized は契約による）|
| `fit_export_kwh` | number | kWh | FIT 区分の generator component を含むサイト | FIT 対象として系統に直接送電した量。battery 併設不可のため単機 FIT は `export_kwh` と一致 |
| `fip_export_kwh` | number | kWh | FIP 区分の generator component を含むサイト | FIP 対象として generator から連系点に直接送電した量（battery 経由は別計上）|
| `non_subsidized_export_kwh` | number | kWh | non_subsidized 区分の generator component を含むサイト | 助成なしで系統に直接送電した量 |
| `curtailed_kwh` | number | kWh | generator component を含むサイト | 出力制御により抑制された発電電力量の合計。`components.length ≥ 2` のサイトでは `components[]` 内 generator component に格納 |
| `fit_curtailed_kwh` | number | kWh | FIT 区分の generator component を含むサイト | FIT 制度に基づく抑制量 |
| `non_firm_curtailed_kwh` | number | kWh | `site_capability.non_firm_connection: true` のサイト | ノンファーム連系による系統混雑時の抑制量 |
| `manual_curtailed_kwh` | number | kWh | generator component を含むサイト | EMS運用担当による手動制御の抑制量 |
| `dr_delivered_kwh` | number | kWh | consumer component を含むサイト | DR 履行量。UTC の 30 分コマごとに max(0, `/baseline` の登録値 × そのコマの中で DR 指示を実行した時間 − その時間の `import_kwh`) を計算し、その合計を返す（連系点で評価。DR 発動時間帯のみ集計。同じコマの中の DR 指示の時間は、`schedule_id` が分かれていても合計して 1 回計算する。計測欠損とサイトの `status: 9` の時間帯、`/baseline` が未登録のスロットは集計から除く。consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は含めない。[§9.6.5](#965-dr-履行評価への接続)）。`interval_seconds: 3600` / `86400` のレコードは、含まれる 30 分コマの値の合計。`components.length ≥ 2` のサイトでもサイトレベルに格納し（`components[]` 内には返さない）、battery の放電で受電が減った分を含む |
| `dr_dispatched_count` | integer | - | consumer component を含むサイト（レスポンスのトップレベルだけ。`data[]` に含めない）| 期間内 DR 発動回数（取得期間内に実行した時間がある DR の数。切れ目なく続く DR 指示は、`schedule_id` が分かれていても 1 回（後勝ちの上書きで指令値を変えた場合と、分割で残った部分）。間に DR 指示でない時間があれば別の回。サイトの `status: 9` の時間、consumer 単機サイトの FCR だけの指令の時間、`components.length ≥ 2` のサイトの `negawatt-spot` 以外の SKU の指令で consumer component の `dr_active` が 0 の時間、`components.length ≥ 2` のサイトの `negawatt-spot` で全 component が `skipped_incompatible` の時間も、切れ目になる。これらの切れ目は回数の数え方で、クールダウンの判定（[§9.4](#dr-指示の追加バリデーション)）には使わない。打ち切った DR も 1 回。開始前に取り消した DR、`delta_kw: 0.0` の指令、サイトの `status: 9` で実行されなかった DR、consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は数えない。[§9.6.5](#965-dr-履行評価への接続)）|
| `dr_total_dispatched_minutes` | integer | 分 | consumer component を含むサイト（レスポンスのトップレベルだけ。`data[]` に含めない）| 期間内 DR 発動の合計時間（分。取得期間内に DR 指示を実行した時間を秒で合計し、60 で割って小数点以下を切り捨てる。打ち切った DR は開始から短縮後の `end_time` までの実行した時間。サイトの `status: 9` で実行されなかった時間は含めず、計測欠損と `/baseline` が未登録の時間は含める。consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）は含めない。[§9.6.5](#965-dr-履行評価への接続)）|
| `components` | array | - | `components.length ≥ 2` | `components.length ≥ 2` のサイトでは必須返却。単機サイトはサイトレベル値と同値のため省略可。返却時、各 component の上記フィールドサブセット + `component_id` + `component_type`。さらに battery component には経路追跡フィールド（`from_generator_kwh` / `from_grid_kwh` / `to_grid_kwh` / `to_load_kwh`）、generator component には経路追跡フィールド（`to_battery_kwh` / `to_load_kwh`）を含む（後述）|
| `timestamp` | string | - | 全 | API 応答時刻（ISO 8601 UTC）|

> **制度別・理由別の kWh の配置**: `components.length ≥ 2` のサイトでは、`fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh` と `fit_curtailed_kwh` / `non_firm_curtailed_kwh` / `manual_curtailed_kwh` は、`curtailed_kwh` と同じく `components[]` 内 generator component に格納する（サイトレベルには返さない）。`imbalance_kwh` は、サイトレベル（generator component の合計）と generator component の両方に返す。

> **損失について（battery）**: 連系点基準のため、`import_kwh - export_kwh` は蓄電池内部のエネルギー収支とは一致しません（PCS 効率・自己放電・補機電力の分が損失として計上）。

> **制度区分の生値は返却しない**: v2.0 では `/measurements/energy` のレスポンスに制度区分の生値（旧 `incentive_type` / `connection_type` 相当）を含めない。サイト能力は `/specifications.site_capability`（特に `marketable` / `balancing_responsible` / `non_firm_connection`）で取得し、精算上の助成区分は `fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh` の非ゼロ有無で事後判別する。

#### PV+battery+負荷サイトのエネルギーフロー

```mermaid
graph LR
    PV[PV component<br/>pv-1]
    BAT[battery component<br/>bat-1]
    LOAD[consumer component<br/>load-1]
    GRID[電力系統]
    
    PV -->|fip_export_kwh| GRID
    PV -->|to_battery_kwh| BAT
    PV -->|to_load_kwh| LOAD
    
    BAT -->|to_grid_kwh| GRID
    BAT -->|to_load_kwh| LOAD
    
    GRID -->|from_grid_kwh| BAT
    GRID -->|grid_to_load_kwh| LOAD
    
    style GRID fill:#fcf
    style PV fill:#ffd
    style BAT fill:#dff
    style LOAD fill:#fdd
```

##### battery component の経路追跡フィールド

| 項目名 | 型 | 単位 | 説明 |
|--------|------|:----:|------|
| `from_generator_kwh` | number | kWh | battery が同サイト内 generator から充電された量（PV / wind / biomass / hydro 等の全 generator_kind 合計）|
| `from_grid_kwh` | number | kWh | battery が系統から充電された量 |
| `to_grid_kwh` | number | kWh | battery から連系点経由で系統に送電された量 |
| `to_load_kwh` | number | kWh | battery から同サイト内 load に放電された量（自家消費の一部）|

##### generator component の助成区分別フィールド

> 下表の「出現条件」は EMS運用担当側の登録判定として参考記載。クライアントは出現したフィールドの非ゼロ値で実質的な助成区分を判別する。

| 項目名 | 型 | 単位 | 出現条件（登録時の助成区分）| 説明 |
|--------|------|:----:|:------------------:|------|
| `fit_export_kwh` | number | kWh | FIT のみ | FIT 対象として系統に直接送電した量。FIT サイトには battery 併設不可のため `to_battery_kwh` は出現しない |
| `fip_export_kwh` | number | kWh | FIP のみ | FIP 対象として generator から連系点に直接送電した量（battery 経由は別計上）|
| `non_subsidized_export_kwh` | number | kWh | non_subsidized のみ | 助成なしで系統に直接送電した量 |
| `to_battery_kwh` | number | kWh | FIP / non_subsidized | **当該 generator component から** 同サイト内 battery を充電した量（`battery.from_generator_kwh` と対称、同値）|
| `to_load_kwh` | number | kWh | 全 | **当該 generator component から** 同サイト内 load に直接供給した量 |
| `curtailed_kwh` | number | kWh | 全 | 出力制御により抑制された発電電力量 |
| `imbalance_kwh` | number | kWh | FIP / non_subsidized | 計画値同時同量のインバランス（`site_capability.balancing_responsible: true` のサイトのみ。non_subsidized は、計画値同時同量の責任を負う契約の場合）|

> **二重計上回避**: `fip_export_kwh` / `non_subsidized_export_kwh` は **generator から連系点への直接送電のみ** を表します。battery が系統に送電した分は `battery.to_grid_kwh` で別計上されます。site レベルの送電量は `site.export_kwh = generator.{fit|fip|non_subsidized}_export_kwh + battery.to_grid_kwh` の合計として算出します。

##### 助成区分別の運用制約（参考）

EMS運用台帳側の判定基準。出現するフィールドや `site_capability.balancing_responsible` で判別可能。

| 助成区分 | battery 併設 | `site_capability.balancing_responsible` | 主な応札 SKU |
|---------------|:-----------:|:--------------------:|---------|
| FIT | **不可** | `false` | （FIT 固定買取、市場応札 SKU は `marketable: []`）|
| FIP | 可能 | `true` | `jepx-da` / `jepx-ttv` / `rr-fit` 経由予測誤差吸収 / 需給調整 等（`pv` / `wind` は `jepx-da` / `jepx-ttv` のみ、[§7.3](#73-sku--generator_kind-対応表)）|
| non_subsidized | 可能 | `true`（または `false`、契約による）| `jepx-da` / `jepx-ttv` / 需給調整全般 |

#### 集計ルール

##### 助成区分別送電量（fit / fip / non_subsidized_export_kwh）

連系点での送電量 `export_kwh` を制度別に分解する。

**単機 generator の場合**:

| 助成区分（登録時判定）| 関係式 |
|-----------------|--------|
| FIT | `fit_export_kwh = export_kwh`（FIT は battery 併設不可のため、generator → 連系点のみ）|
| FIP | `fip_export_kwh = export_kwh` |
| non_subsidized | `non_subsidized_export_kwh = export_kwh` |

**generator + battery のサイトの場合**:

```
generator.{fit|fip|non_subsidized}_export_kwh
  = generator から連系点への「直接」送電量のみ
  ≠ generator.export_kwh

generator.export_kwh
  = generator.{fit|fip|non_subsidized}_export_kwh   （連系点直接送電）
  + generator.to_battery_kwh                          （サイト内 battery 充電供給）
  + generator.to_load_kwh                             （サイト内 load 直接供給）

site.export_kwh
  = generator.{fit|fip|non_subsidized}_export_kwh   （generator 直接送電）
  + battery.to_grid_kwh                     （battery 経由送電）
```

> **二重計上回避**: `fip_export_kwh` / `non_subsidized_export_kwh` は generator → 連系点の直接送電のみを示す。battery 経由は `battery.to_grid_kwh` で別計上（同サイト内 generator 由来分は `battery.from_generator_kwh` でトレース可能）。

##### 出力制御抑制量（curtailed_kwh、理由別内訳）

出力制御指令期間における「発電可能量 − 実発電量」の積分。

```
curtailed_kwh = ∫ max(0, potential_kw − actual_kw) dt    （出力制御適用期間のみ）

  potential_kw  = 当該時刻に発電可能だった電力（天候・燃料・水量等から算出）
                  PV: 日射強度 × パネル容量 × 効率
                  風力: 風速 × 風車特性カーブ
                  火力/バイオマス: 燃料投入量から導出
                  水力: 流入量・水位から導出
  actual_kw     = 当該 generator の実発電電力（generator 単機サイトは |current_kw|、
                  components.length ≥ 2 のサイトは generator component の値）
```

**理由別内訳**: `output_control_reason` に基づき分類

| フィールド | 該当条件（抑制発生時の `output_control_reason`）|
|----------|:--------------------------------------------:|
| `fit_curtailed_kwh` | `fit_curtailment` |
| `non_firm_curtailed_kwh` | `non_firm_congestion` |
| `manual_curtailed_kwh` | `manual` |
| その他 | `other` 区分は `curtailed_kwh` 合計のみに反映、内訳には含まれない |

**整合関係**:

```
curtailed_kwh ≥ fit_curtailed_kwh + non_firm_curtailed_kwh + manual_curtailed_kwh
（差分は output_control_reason="other" の抑制量）
```

##### 計画値同時同量インバランス（imbalance_kwh）

30 分コマ単位で「実発電量 − 計画発電量」の符号付き積分。

```
imbalance_kwh = Σ_{30分コマ i} (actual_kwh_i − planned_kwh_i)

  actual_kwh_i  = 当該コマの実発電量（送電量。generator 単機サイトは ∫max(0, −current_kw) dt over slot i、
                  components.length ≥ 2 のサイトは generator component の発電量）
  planned_kwh_i = 当該コマの計画発電量
                = max(0, −baseline_kw_i) × 0.5（時間積分）
                  （generator 単機サイトは /serviceplan の baseline_kw。負値が計画発電量で、揚水のポンプ運転など
                   正値のスロットは 0。components.length ≥ 2 のサイトは、EMS がサイトの baseline_kw から
                   generator component に配分した値）
```

**符号の意味**:

| 値 | 状態 | TSO 側の補正方向 |
|----|------|-----------------|
| `imbalance_kwh > 0` | 実発電が計画超過（過剰送電）| 抑制方向 |
| `imbalance_kwh = 0` | 計画通り | 補正不要 |
| `imbalance_kwh < 0` | 実発電が計画不足（不足送電）| 増発方向 |

**適用条件**: `site_capability.balancing_responsible: true` のサイトのみ計上（FIP の電源と、計画値同時同量の責任を負う non_subsidized の電源。non_subsidized は契約による）。FIT 電源は計画値同時同量責任がないため、`imbalance_kwh` は **返却されない**（フィールド自体が出現しない）。

**複数 component サイトの場合**: サイトレベル `site.imbalance_kwh` は generator component の集約値。具体的には:

```
site.imbalance_kwh = Σ generator_components.imbalance_kwh
（balancing_responsible: true のサイトの generator component を加算）
```

**レスポンス形式**: `/measurements/energy` は常に `data[]` 配列で返却します（省略時は期間全体の累積値 1 レコード）。`imbalance_kwh` は各レコードの集計区間単位で返却され、30 分コマ単位のインバランス明細確認は `interval_seconds: 1800` で取得できます（[レスポンス構造](#レスポンス構造data-統一) 参照）。期間制限は最大 31 日。

**取得期間中の out_of_service 扱い**: 期間中に `status: 9` だった時間帯の電力量は **0 として集計** されます（停止中は計測なしとみなす）。インバランスについても、out_of_service 期間は `actual_kwh_i = 0` として計算するため、計画があった場合は `planned_kwh_i` 分だけ負のインバランスが発生します。DR 履行量（`dr_delivered_kwh`）は例外で、計測欠損とサイトの `status: 9` の時間帯を集計から除きます（その時間帯は、`/baseline` の登録値側も受電量側も積分しません。除外の有無は `/measurements/active_power` の欠損と `status` で確認します。[§9.6.5](#965-dr-履行評価への接続)）。`dr_dispatched_count` / `dr_total_dispatched_minutes` も、`status: 9` で実行されなかった DR とその時間を含めません。

サンプル: [付録 B.8](ems-openapi-v2-samples.md#b8-measurementsenergy)

---

### 9.9 運転計画 `/serviceplan`

```
GET /serviceplan
```

指定時刻を起点に 30 分刻みの in service / out of service 運転計画を **48 件固定**（30 分 × 48 = 24 時間分）取得。

#### クエリパラメータ

| パラメータ | 必須 | 形式 | 説明 |
|-----------|:----:|------|------|
| `start_time` | 任意 | ISO 8601 | 取得開始時刻（省略時は現在時刻を含む 30 分コマを起点とする）。30 分境界でない値は、その時刻を含む 30 分コマの開始時刻に切り捨てる。指定できる範囲は現在時刻 - 30 日 〜 現在時刻 + 90 日（スケジュール一覧と同じ。[§9.5.2](#952-スケジュール取得-get-controlactive_powerschedules)）で、範囲外は 400 `invalid_parameter`。範囲の判定は、30 分境界への切り捨ての後の値で行う。このため、下限（現在時刻 - 30 日）の近くの値は、切り捨てで範囲外（400）になることがある |

#### レスポンスのトップレベル項目（`/serviceplan`）

| 項目名 | 型 | 説明 |
|--------|------|------|
| `ems_id` | string | EMS 識別子（32 文字 hex）|
| `start_time` | string | 起点の 30 分コマの開始時刻（ISO 8601 UTC。`plans[0].start_time` と同じ）|
| `plans` | array | 30 分スロットの配列（48 件固定。要素の項目は下記）|
| `timestamp` | string | API 応答時刻（ISO 8601 UTC）|

#### plans 配列要素フィールド対応表

| 項目名 | 型 | 適用 | 説明 |
|--------|------|------|------|
| `start_time` / `end_time` | string | 全 | 30 分スロットの開始/終了時刻 |
| `status` (0/9) | integer | 全 | 運転計画状態 |
| `baseline_kw` | number | 全 | スロットのベースライン電力（指令の `baseline_kw`。サイト全体（連系点）の基準値で、generator は計画発電量を負値で表現。consumer 単機サイトへの指令（SKU を問わない）と、`components.length ≥ 2` のサイトへの `negawatt-spot` の指令のスロットは `/baseline` の登録値。スケジュールがないスロット（consumer 単機サイトでは `/baseline` が未登録のスロット）は 0）|
| `scheduled_delta_kw` | number\|null | `delta_kw` 指令のスケジュールが存在するスロット | 予定Δ電力（battery: 充放電指令、consumer: DR 負値削減指令、generator: 発電抑制指令、FCR 以外の SKU で値あり、未予定時 `null`）。`components.length ≥ 2` のサイトはサイトレベルの指令値（`delta_kw`）|
| `scheduled_fcr_response_kw` | number\|null | FCR を含む指令のスケジュールが存在するスロット（`site_capability.fcr_capable: true` のサイト）| 予定 FCR 応動可能量（双方向幅、絶対値）。FCR を含む指令（`fcr`、FCR を含む `compound`）が予定されているスロットで非 null。`components.length ≥ 2` のサイトはサイトレベルの指令値 |
| `scheduled_site_kw` | number\|null | `site_kw` 指令スケジュールが存在するスロット | サイトレベル制御の予定 |
| `scheduled_sku` | string\|null | 全 | 予定 SKU（未予定時 `null`）|

> **`scheduled_delta_kw` と `scheduled_fcr_response_kw` の使い分け**: [§4.2](#42-電力フィールドの関係式) / [§9.4](#94-有効電力制御-controlactive_power) と整合。`scheduled_sku: "fcr"` のとき `scheduled_fcr_response_kw` のみ非 null、`scheduled_sku: "compound"` で FCR を含む場合は **両方非 null**（FCR 以外の商品に対する指令値 + FCR 双方向応動幅）、それ以外の単独 SKU では `scheduled_delta_kw` のみ非 null（`site_kw` 指令のスロットは `scheduled_site_kw` のみ非 null）。

> **スロット内で指令が切り替わる場合**: 30 分スロットの途中で指令が切り替わる場合（上書き・取り消し等）は、スロット開始時点で実行予定の指令の値を返す。スロット途中の変化は `GET /control/active_power/schedules` で確認する。

> **`components.length ≥ 2` のサイト**: 予定はサイトレベルの指令値をそのまま返す（`site_kw` 指令は `scheduled_site_kw`、`delta_kw` 指令は `scheduled_delta_kw`、FCR は `scheduled_fcr_response_kw`）。component ごとの配分予定は返さない（配分は実行時に EMS が決定する。[§9.4](#サイトレベル制御の配分結果)）。

サンプル: [付録 B.9](ems-openapi-v2-samples.md#b9-serviceplan)

---

## 10. 市場別利用フロー

各市場 SKU を用いた典型的な API 利用シーケンスを示します。応札・約定後にどの API をどのタイミングで呼び出すかを示します。

> **有効電力指令はすべて `type: "schedule"`**: 市場応札に基づく指令も、市場を伴わない運用指令もスケジュール登録で行います（`type: "immediate"` は v2.3 で廃止、[§9.4](#即座指示immediateの廃止) 参照）。

### 10.0 アクター（主体）定義

本セクションの各シーケンス図で参照されるアクターと、その背景となる関係性を以下に示します。**「TSO」と「EMS制御装置」は別主体**である点に注意してください。

| アクター | 実体 | 役割 | 登場箇所 |
|---------|------|------|---------|
| **アグリゲーター** | VPPアグリゲーターのクライアントシステム（外部）| 市場応札・約定登録・実績収集 | 全シーケンス図 |
| **市場** | JEPX、EPRX（電力需給調整力取引所。需給調整市場の運営機関）、ネガワット市場等 | 応札受付・約定通知 | [§10.2](#102-jepx-スポット市場jepx-da前日約定)〜10.6 |
| **TSO** | 一般送配電事業者の系統制御センター（東電PG・関電PG等の系統側設備）| アグリゲーターへの指令の送信、EMS制御装置への LFC 信号（二次調整力①。専用線。設備が専用線で直接受ける構成の場合）と出力制御指令の送信、系統周波数維持 | **§10.5 のシーケンス図で明示的に登場**。他の SKU では API 経路外で関与（FCR の周波数信号、出力制御指令の配信元等） |
| **EMS API** | ENECloud EMS クラウドサーバー（本仕様の API 実装）| クライアント要求の受付、スケジュール管理、各リソースへ配信 | 全シーケンス図 |
| **EMS制御装置** | 蓄電所・発電所・需要家サイトの **現地 EMS コントローラー**（自設備内、PCS の上位制御）| EMS API からの指令実行、PCS への制御指令、計測値返却、**FCR 自立運転（周波数偏差検知 → PCS への充放電指令）** の実装 | 全シーケンス図 |
| **電力系統** | 物理的な電力網（周波数・電圧の場）| 周波数変動の発生場、エネルギーフローの場 | [§10.4](#104-一次調整力fcr) FCR のシーケンス図で `GRID` として登場（EMS制御装置が周波数を直接検知するため）|

```mermaid
graph LR
    subgraph 外部["外部アクター"]
        AGG[アグリゲーター]
        MKT[市場<br/>JEPX/EPRX]
        TSO[TSO]
    end

    subgraph 本仕様["本仕様 API"]
        API[EMS API<br/>クラウド]
    end

    subgraph リソース側["リソース側 自設備"]
        EMS[EMS制御装置<br/>EMS Controller]
        PCS[PCS<br/>パワーコンディショナ]
        RES[蓄電池 / PV / 負荷]
    end

    GRID[電力系統]

    AGG <-->|REST/JSON| API
    AGG <-->|応札/約定通知| MKT
    TSO -->|指令| AGG
    TSO -.LFC 信号・出力制御指令<br/>本 API の範囲外.-> EMS
    API <-->|内部配信/計測収集| EMS
    EMS -->|充放電/出力制御指令| PCS
    PCS <-->|機器制御| RES
    RES <-->|電力潮流| GRID
    TSO -.系統管理.- GRID
    GRID -.周波数信号<br/>EMS が直接検知.-> EMS
```

> **重要**: TSO（一般送配電事業者。本書では、取引規程を引用する箇所などで「一般送配電事業者」とも表記する）は **EMS API ではなくアグリゲーターに対して** 指令を送ります（簡易指令システムなどによる二次調整力②・三次調整力の指令）。アグリゲーターがその指令を本 API 経由で各リソースに配信します。例外は、二次調整力①の LFC 信号（設備が専用線で直接受ける構成の場合）と出力制御指令で、TSO から EMS制御装置へ直接届きます（本 API の範囲外。[§7](#7-市場応札-sku-一覧) の注記、[§4.2](#42-電力フィールドの関係式)）。FCR の周波数応動は、EMS制御装置（リソース側）が **電力系統の周波数を直接検知して自動応動** します。


### 10.1 市場別フロー早見表

| SKU | 応動方式 | 応札タイミング | 約定後の登録 | 当日修正 | 主な指令フィールド | 指令フィールドに指定する値 |
|-----|---------|--------------|-------------|---------|------------------|-------------|
| `jepx-da` | 計画ディスパッチ | 前日 10:00 | `schedule`（30分コマ単位）| × | `delta_kw` | 連系点Δ電力（負値=送電）|
| `jepx-ttv` | 計画ディスパッチ | 受渡 1 時間前まで | `schedule`（既存上書き or 新規）| ○ | `delta_kw` | 同上 |
| `fcr` | **自動応動**（周波数偏差検知）| 前日応札 | `schedule`（約定量）| × | `fcr_response_kw` + `sku: "fcr"` | 一次の ΔkW 約定量（kW。上下両方向の応動幅として扱う）|
| `s-frr` | LFC 型（LFC 信号への追従は本 API の範囲外）| 前日応札 | `schedule`（約定の時間帯。LFC 信号を設備が専用線で直接受ける構成では、`delta_kw` は通常 0.0）| △（アグリゲーターが指令値を渡す場合のみ）| `delta_kw` | LFC 信号を設備が専用線で直接受ける構成では通常 0.0、アグリゲーターが指令値を渡す場合はその値（どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法による。[§7](#7-市場応札-sku-一覧) の注記）。約定量は `contracted_kw` で渡せる（任意）|
| `frr` | 指令型（TSO の指令に従って出力を変える商品）| 前日応札 → 当日 TSO の指令 | `schedule`（暫定）→ `schedule` で上書き | ○（指令のたび）| `delta_kw` | TSO の指令値（原則として ΔkW 約定量（落札量）が上限。指令を受けるまでは 0.0）|
| `rr` / `rr-fit` | 指令型 | 同上 | 同上 | ○（指令のたび）| `delta_kw` | 同上 |
| `compound` | FCR は自動応動、`frr` / `rr` は指令型、`s-frr` は LFC 型 | 前日応札 → 当日 TSO の指令 | `schedule`（暫定）→ `schedule` で上書き（`frr` / `rr` を含む場合と、アグリゲーターが `s-frr` の分を含む指令値を渡す場合）| ○（指令のたび。`frr` / `rr` を含む場合と、アグリゲーターが `s-frr` の分を含む指令値を渡す場合）| `delta_kw` + `fcr_response_kw`（FCR を含む場合）+ `compound_breakdown`（任意）| `delta_kw` は、アグリゲーターが本 API で渡す、FCR 以外の商品に対する指令値（指令を受けるまでは 0.0。`s-frr` の分は、LFC 信号を設備が専用線で直接受ける構成では含まれず、アグリゲーターが `s-frr` の分を含む指令値を渡す場合は含める。[§7](#7-市場応札-sku-一覧) の注記）、`fcr_response_kw` は一次の約定量、`compound_breakdown` は約定量の内訳（[§7.4](#74-複合商品-compound)）|
| `negawatt-spot` | DR 削減 | 前日 or 直前 | `schedule` | ○ | `delta_kw`（負値）| 削減量 |
| `null`（省略可）| 非市場運用指令 | （市場応札なし）| `schedule` | ○ | `delta_kw`（充電+/放電-/待機0）等 | 連系点Δ電力（充電は正値、放電は負値、待機は 0.0。`site_kw` を指定する場合は連系点の絶対値。[§10.7](#107-非市場応札の運用指令sku-null)）|

### 10.2 JEPX スポット市場（`jepx-da`、前日約定）

```mermaid
sequenceDiagram
    autonumber
    participant A as アグリゲーター
    participant J as JEPX
    participant API as EMS API
    participant EMS as EMS制御装置<br/>(リソース側)

    Note over A,J: 前日 9:00 〜 10:00（応札）
    A->>J: 入札（売り/買い、コマ・kW・価格）
    J-->>A: 10:30 約定通知

    Note over A,API: 約定後（前日中）
    A->>API: POST /control/active_power<br/>type=schedule, sku=jepx-da<br/>delta_kw=約定量, baseline_kw<br/>start_time/end_time=該当コマ
    API-->>A: 200 OK + schedule_id
    API->>EMS: スケジュール配信（実行時刻まで保持）

    Note over EMS: 翌日（実行日）の各コマ
    EMS->>EMS: スケジュール開始時刻に充放電/出力制御を実行（30 分コマ単位）

    Note over A,API: 実行後（精算用）
    A->>API: POST /measurements/active_power<br/>start_time/end_time=該当コマ
    API->>EMS: 計測値取得
    EMS-->>API: 時系列実績
    API-->>A: 実績データ（current_kw / delta_kw / baseline_kw）
    A->>API: POST /measurements/energy
    API-->>A: 累積エネルギー（import_kwh / export_kwh）
```

#### API 呼び出しまとめ（`jepx-da`）

| ステップ | API | 主なパラメータ | 目的 |
|---------|-----|--------------|------|
| 1. 約定登録 | `POST /control/active_power` | `type=schedule`, `sku=jepx-da`, `delta_kw=約定量`, `baseline_kw`, `start_time`, `end_time` | 翌日コマのスケジュール登録 |
| 2. 状態確認 | `GET /status/details` | - | 実行直前の SOC・能力確認 |
| 3. 実行 | （EMS 自動）| - | 開始時刻に自動実行（スケジュールは登録時に配信済み）|
| 4. 実績取得 | `POST /measurements/active_power` | `start_time`, `end_time`, `interval_seconds` | 時系列実績 |
| 5. エネルギー集計 | `POST /measurements/energy` | `start_time`, `end_time`（`interval_seconds: 1800` でコマ別）| 精算用累積値・コマ別 kWh（約定量との突合）|

> **generator の `baseline_kw`**: generator を含むサイトでも `baseline_kw` を使う（計画発電量を負値で指定し、`delta_kw` はその計画からの差とする。省略すると 0 として扱う）。

> **PV・風力の単機サイト**: 増出力（負の `delta_kw`）は `not_supported` のため、約定量（計画発電量）は `baseline_kw`（負値）で指定し、`delta_kw` は 0.0（約定量より発電を抑える場合は正値）とする。

> **30 分コマ単位**: JEPX スポットは 30 分コマ単位で約定するため、各コマごとに別 schedule を登録します（または連続コマを 1 つの schedule に統合）。

---

### 10.3 JEPX 時間前市場（`jepx-ttv`）

```mermaid
sequenceDiagram
    autonumber
    participant A as アグリゲーター
    participant J as JEPX 時間前
    participant API as EMS API
    participant EMS as EMS制御装置<br/>(リソース側)

    Note over A: 既存の jepx-da 約定あり
    A->>API: POST /control/active_power<br/>type=schedule, sku=jepx-da<br/>(前日登録済み)
    API-->>A: schedule_id=sch_301

    Note over A,J: 当日（受渡 1 時間前まで）
    A->>J: 追加入札・修正
    J-->>A: 約定更新通知

    Note over A,API: 上書き登録
    A->>API: POST /control/active_power<br/>type=schedule, sku=jepx-ttv<br/>delta_kw=修正後の量<br/>start_time/end_time=同一コマ
    Note right of API: 同一時間帯のスケジュール存在<br/>→ 後勝ちルールで上書き<br/>（schedule_id の継承は<br/>時間帯の完全一致時のみ）
    API-->>A: 200 OK + schedule_id=sch_301（同じ ID）
    API->>EMS: 更新スケジュール配信（既存指令を上書き）

    Note over EMS: 実行時刻
    EMS->>EMS: 修正後の量で充放電/出力制御を実行

    Note over A,API: 実績収集
    A->>API: POST /measurements/active_power
    API->>EMS: 計測値取得
    EMS-->>API: 実績
    API-->>A: 実績データ
```

#### 同一コマでの SKU 切替

`jepx-da` の約定後に時間前市場（`jepx-ttv`）で修正する場合、`sku` を `jepx-ttv` に変更して上書き登録します。後勝ちルールにより、時間帯が完全一致する場合は `schedule_id` が引き継がれ、`created_at` が上書き時の時刻に更新されます（修正履歴の確認に使えます）。時間帯が一致しない場合は、分割・新規発番の結果を `affected_schedules` で確認します。

> **§9.5.1 重複ルールとの関係**: 後勝ちルール（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）は SKU を問わず適用される。`jepx-da` と `jepx-ttv` は同一の kWh ディスパッチカテゴリとして同じ SKU とみなすので、同一期間への `jepx-ttv` 再 POST は既存 `jepx-da` スケジュールを上書きし、完全一致なら `schedule_id` を引き継ぐ。同一コマに両者が併存することはなく、二重ディスパッチは発生しない。異なる SKU の組み合わせ（`compound` ⇄ 単独 SKU、調整力 ⇄ JEPX 等）も [§9.5.1](#951-スケジュール重複時の動作後勝ちルール) 通り後勝ちで上書きされる（`schedule_id` の継承は同一 SKU と `jepx-da` ⇄ `jepx-ttv` の完全一致時のみ）。

---

### 10.4 一次調整力（FCR）

**最大の特徴**: 当日の応動は **EMS制御装置（リソース側）が電力系統の周波数を直接検知して自動応動** します。TSO からの個別指令やアグリゲーターからのリアルタイム指令は **不要** です。

```mermaid
sequenceDiagram
    autonumber
    participant A as アグリゲーター
    participant M as 需給調整市場<br/>EPRX
    participant API as EMS API
    participant EMS as EMS制御装置<br/>(リソース側)
    participant GRID as 電力系統

    Note over A,M: 前日応札・落札
    A->>M: 応札（FCR、kW、時間帯）
    M-->>A: 落札通知

    Note over A,API: 落札後（約定登録）
    A->>API: POST /control/active_power<br/>type=schedule, sku=fcr<br/>fcr_response_kw=一次の約定量（双方向幅）<br/>baseline_kw, start_time, end_time
    API-->>A: 200 OK + schedule_id
    API->>EMS: スケジュール配信（実行時刻まで保持）

    Note over EMS,GRID: 当日（EMS制御装置による自立運転）
    GRID-->>EMS: 系統周波数（物理信号）
    EMS->>EMS: EMS制御装置が周波数偏差を検知<br/>EMS運用担当事前設定の<br/>(freq_ref, deadband, droop) で<br/>充放電指令を算出 → PCS に出力
    EMS->>GRID: PCS が充放電を実行<br/>（周波数調整に寄与）

    Note over A,API: 応動状態のモニタリング
    A->>API: GET /status/details
    API->>EMS: 計測値取得
    EMS-->>API: active_sku=fcr（応札中）<br/>fcr_active=1（自立運転有効）<br/>fcr_response_kw / current_kw（実応動量）
    API-->>A: active_sku, fcr_active, fcr_response_kw, current_kw

    Note over A,API: 事後（精算用）
    A->>API: POST /measurements/active_power
    API-->>A: 応動実績データ
```

#### FCR 固有の注意点

| 項目 | 内容 |
|------|------|
| 応動パラメータ（`freq_ref` / `deadband` / `droop`）| **EMS運用担当による事前設定のみ**（`/fcr/config` は v2 で廃止）|
| アグリゲーターの当日操作 | 不要（自動応動）|
| 指令フィールド | **`fcr_response_kw`**（一次の ΔkW 約定量。上下両方向の応動幅として扱う。絶対値で、0 より大きい値）。`delta_kw` は使用しない |
| 応動レンジ | `[baseline_kw - fcr_response_kw, baseline_kw + fcr_response_kw]` の範囲で周波数偏差に応じて自動応動 |
| 状態確認 | `/status/details` の `fcr_response_kw` / `active_sku`（応札状態）と `fcr_active`（自立運転モード有効化状態）の両方 |
| 応動実績 | `/measurements/active_power` の連続時系列で評価 |
| 対象リソース | `battery` component、`fcr_capable: true` の `consumer` component（高速応答 DR）、`generator` component（`thermal` / `pumped_storage` / 条件付きで `biomass`・`hydro`、[§7.3](#73-sku--generator_kind-対応表) 参照）、または上記を含む `components.length ≥ 2` のサイト |

> **fcr_capable: false で `sku: "fcr"` 指定** → `400 Bad Request` を返却（`sku_not_marketable`。`sku: "compound"` に `fcr_response_kw` を指定した場合は `fcr_response_kw_not_allowed`。[§9.4 判定順](#判定順)）。

> **定格を超える側の応動レンジ**: 応動レンジ（`baseline_kw ± fcr_response_kw`）のうち、リソースが連系点で出力できる範囲（定格）を超える側は、EMS が実行時にクリップする（連系点の制約（逆潮流不可、`site_export_max_kw` / `site_import_max_kw`）を超える側も同じ。登録時の判定には応動レンジを含めないので、登録時にはエラー（400 / 422）にしない。[§9.4](#バリデーション)）。例: 定格 ±2,000 kW の蓄電所で `baseline_kw: 2000.0`（2,000 kW で充電）、`fcr_response_kw: 4000.0` とすると、応動レンジは −2,000 〜 +6,000 kW になる。上げ方向（放電側）は −2,000 kW まで 4,000 kW 応動し、下げ方向（+2,000 kW を超える側）は応動しない。上げ方向の幅を定格の 2 倍まで取る入札の形で、下げ方向の応動が評価されないことが前提になる（アセスメントでの扱いは、属地エリアの一般送配電事業者に確認する）。期間中は、周波数が基準値の間も `baseline_kw` で充電を続けるため、商品ブロックの時間分の空き容量（SOC）が要る。VPP API 経由では、メンバーの FCR の能力上限が上げ側・下げ側の応動可能幅の小さいほうになるため、この形は配分されない（VPP API §6）。

#### consumer（高速応答 DR）での FCR 応動

`fcr_capable: true` の consumer は、需要応答（DR）を周波数偏差に追従させて高速応動させる「高速応答 DR」として FCR 市場に参入できます。応動の流れ・指令フィールドは battery / generator と同一です:

- 応札・約定・登録: 上記シーケンス図と共通（`POST /control/active_power` で `sku: "fcr"`、`fcr_response_kw` に約定量を指定）
- 当日: EMS制御装置が周波数偏差を検知し、自動的に消費電力を増減（受電方向 +/− `fcr_response_kw` の範囲）
- 状態確認: `/status/details` の `active_sku: "fcr"` および `fcr_active: 1`。FCR の応動では `dr_active` を変えない（FCR 指令の実行中も `dr_active` は 0、`dr_target_reduction_kw` / `dr_actual_reduction_kw` は `null`）
- baseline_kw: consumer 単機サイトでは指定しても無視され、`/baseline` の登録値（通常消費の正値）が使われる
- consumer 単機サイトへの FCR 指令も DR 指示にあたるため、`baseline_not_configured`・クールダウン・最小継続時間のチェックを受ける（削減量のチェックは除く。[§9.4](#dr-指示の追加バリデーション)）

> 通常の DR（`negawatt-spot` 等）と異なり、**手動応動指令ではなく周波数による自動応動**である点が特徴。設備の応答速度要件（数秒以内）を満たす必要があるため、`fcr_capable: true` 認定が必須。

#### `active_sku` と `fcr_active` の関係

両フィールドは **異なるレイヤー** を表します:

| フィールド | レイヤー | 意味 |
|----------|---------|------|
| `active_sku: "fcr"` | 計画レイヤー | FCR 約定時間帯にあること（schedule 内）。FCR を含む `compound` の実行中は `"compound"` が返るため、FCR の実行中かどうかは `fcr_response_kw` が 0 より大きいことで判定する |
| `fcr_active: 1` | 装置動作レイヤー | FCR 自立運転モードが **EMS制御装置** で有効化されていること（周波数偏差検知ロジックが稼働中）|

**通常パターンと例外**:

| シナリオ | `active_sku` | `fcr_active` | 説明 |
|---------|:-----------:|:-----------:|------|
| 約定時間外 | `null` | `0` | FCR 応札なし |
| 約定時間内・自立運転正常 | `"fcr"` | **`1`** | 通常稼働、EMS制御装置が周波数偏差応動可能 |
| 約定時間内・EMS制御装置の自立運転 disabled | `"fcr"` | **`0`** | 例外: 設備異常・メンテで自立運転無効 |
| 約定時間外でテスト的に自立運転enabled | `null` | `1` | 試験運転（EMS運用担当マニュアル操作）|

両者は **論理的に独立**。約定中でも装置側で自立運転モードが無効になる例外シナリオがあるため、両方をモニタリングしてください。

---

### 10.5 二次〜三次調整力（`s-frr` / `frr` / `rr` / `rr-fit`）

**特徴**: 指令型（TSO の指令に従って出力を変える商品。`s-frr` は LFC 型）。落札後に**暫定スケジュール**を登録し、TSO の指令を受けるたびに schedule を上書きします。`delta_kw` は TSO の指令値（`baseline_kw` からの差）で、落札量（ΔkW 約定量）は原則としてその上限です。指令は **TSO からアグリゲーター宛** に送られ、アグリゲーターが本 API 経由でリソースへ配信します。二次調整力①（`s-frr`）は約定の時間帯を登録します。LFC 信号を設備が専用線で TSO から直接受ける構成では、その分はアグリゲーターの指令値に含まれないため、`delta_kw` は通常 0.0 のままで、上書きしません。アグリゲーターが二次調整力①の指令値を渡す場合は、その値で上書きします。どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法によります（LFC 信号への追従は本 API の範囲外。[§7](#7-市場応札-sku-一覧) の注記）。

```mermaid
sequenceDiagram
    autonumber
    participant A as アグリゲーター
    participant M as 需給調整市場<br/>EPRX
    participant TSO as TSO
    participant API as EMS API
    participant EMS as EMS制御装置<br/>(リソース側)

    Note over A,M: 前日応札・落札
    A->>M: 応札（商品・kW・時間帯）
    M-->>A: 落札通知

    Note over A,API: 落札後（暫定スケジュール登録）
    A->>API: POST /control/active_power<br/>type=schedule, sku=s-frr|frr|rr|rr-fit<br/>delta_kw=0.0（暫定。指令を受けるまでは指令量 0）<br/>contracted_kw=落札量（任意）<br/>start_time/end_time=提供期間
    API-->>A: 200 OK + schedule_id（暫定）

    Note over TSO,A: 当日（TSO の指令。提供期間中に複数回あり得る）
    TSO->>A: 指令通知（指令値・時間帯）<br/>※ TSO はアグリゲーターに通知（API 経由ではない）

    Note over A,API: 上書き登録（s-frr はアグリゲーターが指令値を渡す場合のみ）
    A->>API: POST /control/active_power<br/>type=schedule, sku=s-frr|frr|rr|rr-fit<br/>delta_kw=指令値<br/>contracted_kw=落札量（任意。暫定と同じ値を再指定）<br/>start_time=指令の到達時刻（出力の変化に時間がかかるリソースは、その分だけ前）<br/>end_time=提供期間の終了時刻
    Note right of API: 後勝ちルールで上書き<br/>（schedule_id の継承は<br/>時間帯の完全一致時のみ）
    API-->>A: 200 OK
    API->>EMS: スケジュール配信

    Note over EMS: 実行時刻
    EMS->>EMS: 指令値に従い充放電/出力制御を実行

    Note over A,API: 事後報告
    A->>API: POST /measurements/active_power
    API->>EMS: 計測値取得
    EMS-->>API: 実績データ
    API-->>A: 応動実績
```

> **暫定スケジュールの残り**: 指令の時間帯が暫定スケジュールと異なる場合、上書きされなかった暫定スケジュールの前後の部分は分割されて残り、`delta_kw: 0.0` の指令（約定中で指令量 0）として実行される（`contracted_kw` / `compound_breakdown` で渡した約定量の容量の維持も続く）。約定そのものがなくなった時間帯だけ、DELETE（時間帯指定）で取り消す（[§9.5.3](#実行中の指令分割された指令の取り消し)）。指令量が 0 の時間帯は、`delta_kw: 0.0` の指令（応動量 0 の指令、[§9.4](#バリデーション)）で登録する。

> **指令値と約定量**: 需給調整市場では、取引会員は ΔkW 約定量の範囲内で一般送配電事業者の指令に従う（取引規程 各別冊 第 33 条第 3 項）。本 API の `delta_kw` には、約定量ではなく指令値を指定する。指令を受けるまでの暫定スケジュールは `delta_kw: 0.0` で登録し、指令を受けるたびに、その指令値で上書きする。暫定スケジュールを落札量で登録すると、指令を受ける前から落札量を出力する。
>
> **consumer 単機サイトでの上書き**: consumer 単機サイトでは、暫定スケジュール（`delta_kw: 0.0`）は DR 指示ではないが、指令値での上書きは DR 指示なので、最小継続時間（`dr_duration_below_minimum`）やクールダウン（`dr_cooldown_active`）などのチェックを受ける（[§9.4](#dr-指示の追加バリデーション)）。提供期間の終わり近くの指令は、最小継続時間を満たせず登録できない場合がある。クールダウンは、スケジュールの時刻だけで判定し、新しい DR 指示と切れ目なく続く既存の DR 指示（前の `end_time` と次の `start_time` が同じ時刻。FCR だけの指令も、DR 指示として連続に含める）とは間隔を比較しないので、連続する商品ブロックの指令は登録できる。ひと続きの DR の前後にある、切れ目のある DR との間隔が短い再指令は、登録できない場合がある。
>
> **指令の有効期間（簡易指令システム）**:
>
> - **指令の期限**: 指令は、二次調整力②は到達時刻の 5 分前まで、三次調整力①は 15 分前まで、三次調整力②は対象の 30 分コマの 60 分前までに行われる。
> - **二次調整力②・三次調整力①**: 指令は、到達時刻から提供期間の終了時刻（連続して約定した場合は最終商品ブロックの終了時刻）まで有効で、次の指令がない間は直前の指令値を継続する。
> - **三次調整力②**: 指令は 30 分コマ単位で、指令がない 30 分コマは前の 30 分コマの指令値を継続する。
> - **指令量を 0 とみなす場合**: 次の時間帯は指令量を 0 とみなす: (a) 提供期間の最初の指令が行われなかった場合は、提供期間の開始から、その後の最初の指令の到達時刻までの時間帯（提供期間中に指令が一度も行われなければ、提供期間の全体。本 API では、暫定スケジュールの `delta_kw: 0.0` がそのまま実行される時間帯）、(b) 最初の指令の到達時刻（二次調整力②は商品ブロック開始後 5 分、三次調整力①は開始後 15 分）より前の時間帯（取引規程別冊（二次調整力②）・（三次調整力①）第 35 条第 1 項(1)・第 39 条(3)、別冊（三次調整力②）第 26 条(2)・第 35 条第 1 項。前の提供期間にほかの商品の約定がある場合は、その指令が続く）。
> - **上書きの `end_time`**: 指令を上書きするときは、`end_time` を提供期間の終了時刻とし、次の指令を受けるまで `delta_kw: 0.0` に戻さない。
>
> **`start_time` と到達時刻**: EMS は `start_time` から、目標（`baseline_kw + delta_kw`）へ向けて出力を変え始める（`start_time` より前には動かさない）。
>
> - **出力の変化に時間がかかるリソース**: 出力の変化に時間がかかるリソース（`ramp_rate_kw_per_min` のある generator など）で、到達時刻に指令値へ達している必要がある場合は、変化にかかる時間の分だけ `start_time` を到達時刻より前にする。
> - **前にした時間帯の上書き**: 前にした時間帯も後勝ちルールで上書きされる（暫定スケジュールの `delta_kw: 0.0`、または直前の指令値が、その分だけ早く終わる。最初の指令で `start_time` が商品ブロックの開始時刻より前になる場合は、その前の時間帯のスケジュールも上書きされる。前の商品ブロックが FCR を含む `compound` の場合は、その FCR の応動と約定量の維持も、その分だけ早く終わる）。
> - **前にできる時間**: `start_time` の下限は現在時刻+1分なので（[§8.2](#82-スケジュール登録パラメータ未来時刻)）、前にできる時間は、指令を受けてから到達時刻までの時間（最短で、二次調整力②は 5 分、三次調整力①は 15 分）より短い。
> - **アセスメントでの扱い**: 到達時刻より前に出力を変え始めた場合のアセスメントでの扱いは、属地エリアの一般送配電事業者に確認する。
> - **三次調整力②**: 三次調整力②の指令では、対象の 30 分コマの開始時刻を到達時刻として扱う。
> - **24 時間を超える指令**: `end_time` が `start_time` + 24 時間を超える場合（連続して約定した場合など）は、24 時間以内の指令に分けて登録する（[§8.2](#82-スケジュール登録パラメータ未来時刻)）。
>
> **約定量の渡し方**: 約定量は、`compound` では `compound_breakdown`（[§7.4](#74-複合商品-compound)）、単独の SKU（`s-frr` / `frr` / `rr` / `rr-fit`）では `contracted_kw`（任意、[§9.4](#バリデーション)）で EMS に渡せる（EMS がその容量を維持する）。約定量を渡している場合は、上書きの指令にも指定する（指定しない場合、その時間帯は `|delta_kw|` を約定量とみなす。`compound` では `|delta_kw|` と `fcr_response_kw` の大きいほう）。約定量を渡さない場合、約定量分の容量はアグリゲーターが計画（SOC・発電計画など）で確保する。現行の取引規程では、需給調整市場の商品の ΔkW は上げ方向（供給増・消費減）だけなので（取引規程 各別冊 第 26 条(1)）、これらの SKU の `contracted_kw` と `compound_breakdown` の `s-frr` / `frr` / `rr` は、通常は負値になる。ただし、本 API は約定量の符号を制限しない（正値も受け付ける。正値は下げ方向（受電増・発電減）の約定量を表し、EMS は下げ方向にその容量を維持する。下げ方向の約定を扱う場合に使う）。
>
> **約定量の範囲を超える指令**: 「指令値は約定量の範囲内」は、余力活用に関する契約を締結していないリソースの場合である。
>
> - **余力活用に関する契約があるリソース**: 余力活用に関する契約を締結しているリソースには、ΔkW 約定量の範囲を上回る指令・下回る指令がある（範囲を下回る指令は、本 API では約定の向きと逆向きの指令になる。取引規程別冊（三次調整力①）第 35 条第 4 項・第 39 条(3)）。
> - **登録**: どちらの指令にも、`contracted_kw` / `compound_breakdown` を付けたまま登録できる（指令値と約定量の符号・大小は検証しない）。
> - **EMS の動作**: EMS は指令値どおりに運転し、約定の向きに約定量分の容量を維持する。
> - **維持する容量の数え方**: 維持する容量は `baseline_kw` を起点に数える（約定の向きに `baseline_kw` から約定量分まで出力を変えられる状態を保つ。指令値で出力している分はその内数で、指令値が約定量を上回る間は追加の確保を行わない。`compound` の複合 ΔkW 約定量も同じ）。
> - **FCR を含む `compound`**: これとは別に、約定と逆の向きに、`baseline_kw` を起点に `fcr_response_kw` 分の応動幅を保つ（FCR は上下両方向に応動するため）。
>
> **約定量を合計して 1 つの指令にする場合**: 次の 2 つの場合は、1 つの指令として登録し、`contracted_kw` には約定量の合計を指定する。
>
> - 同一リソースが同一提供期間に、同じ商品（`s-frr` / `frr` / `rr` / `rr-fit` のうち同じ SKU）の約定を複数持つ場合（指令の範囲は約定量の合計となる）
> - 単独発電機が、三次調整力②を二次調整力②または三次調整力①と同じ提供期間に約定した場合。三次調整力②の約定は、二次調整力②（または三次調整力①）が約定しているものとして 1 本の指令にまとめられ、指令の範囲は三次調整力②の約定量を加えた値になる（取引規程 各別冊 第 35 条・第 39 条(3)）。指令を受ける商品の SKU で登録する（例: 二次調整力② 3,000 kW と三次調整力② 57,000 kW を約定した単独発電機は、`sku: "frr"`、`contracted_kw: -60000.0` とし、`delta_kw` に二次調整力②として受けた指令値を指定する）。リスト・パターンは、同じ提供期間に三次調整力②と二次調整力②・三次調整力①の両方へ入札・差替えができないので、この扱いはない
>
> `fcr` の約定を複数持つ場合は、`fcr_response_kw` に約定量の合計を指定して 1 つの指令として登録する（`fcr` には `contracted_kw` を指定できない）。`compound` の約定を複数持つ場合の約定量の渡し方は、本仕様では規定しない。
>
> **約定量を合計しない場合**: 同じ提供期間の二次調整力②と三次調整力①の同時約定は複合商品として扱われるので、`compound` で登録する（約定量は合計ではなく最大値。[§7.4](#74-複合商品-compound)）。三次調整力②を、複合商品または一次調整力と同じ提供期間に約定した場合の約定量の渡し方は、本仕様では規定しない（`compound` と `fcr` には `contracted_kw` を指定できない）。指令が別々に行われる約定を 1 サイトで並行して実行することはできない（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール) の「同じ時間帯の複数の約定」）。
>
> **指令の形式**: 一般送配電事業者の指令には、出力変化量指令（基準からの変化量）と出力調整指令（数値指令。目標出力そのもの）がある。出力変化量指令の指令量は `delta_kw` に指定する。出力調整指令（数値指令）の指令値は、発電計画電力を引いた値を `delta_kw` に指定するか、`site_kw` に指定する（`site_kw` の指令では `contracted_kw` を指定できない）。`baseline_kw` は、一般送配電事業者に提出した発電計画電力・基準値に合わせる（consumer 単機サイトは `/baseline` の登録値）。二次調整力①の LFC 信号への追従は、本 API の範囲外とする（[§7](#7-市場応札-sku-一覧) の注記）。

#### 商品別の差異

| SKU | 対応リソース | 特記事項 |
|-----|------------|---------|
| `s-frr` | battery / generator（thermal / pumped_storage / biomass、条件付きで hydro（[§7.3](#73-sku--generator_kind-対応表)））/ consumer の component を含むサイト | 二次調整力①、応答時間中速。LFC 信号への追従は本 API の範囲外。`delta_kw` は、LFC 信号を設備が専用線で直接受ける構成では通常 0.0、アグリゲーターが指令値を渡す場合はその値（[§7](#7-市場応札-sku-一覧) の注記）|
| `frr` | battery / generator（thermal / pumped_storage / biomass、調整可能型 hydro）/ consumer の component を含むサイト | 二次調整力②、応答時間遅め |
| `rr` | battery / generator（thermal / pumped_storage / biomass、調整可能型 hydro）/ consumer の component を含むサイト | 三次調整力① |
| `rr-fit` | battery / generator（thermal / pumped_storage / biomass、調整可能型 hydro）/ consumer の component を含むサイト | 三次調整力②。指令は 30 分コマ単位で、60 分前までに行われる |

> generator の参加可否は `generator_kind` × `incentive_type` で決定（[§7.3](#73-sku--generator_kind-対応表) 参照）。`incentive_type: "fit"` は全 SKU で参加不可。

---

### 10.6 ネガワット・スポット市場（`negawatt-spot`、DR）

**特徴**: 需要家（consumer component を含むサイト）の DR を市場応札する。事前に **30 分粒度のベースライン値** を `/baseline` に登録することが必須（[§9.6](#96-ベースライン管理-baseline) 参照）。CBL 算定アルゴリズム（`High 4 of 5（当日調整あり）` 等）はアグリゲーター側で実装する。

```mermaid
sequenceDiagram
    autonumber
    participant A as アグリゲーター
    participant API as EMS API
    participant M as ネガワット市場
    participant EMS as EMS制御装置<br/>(需要家側)

    Note over A,M: 応札・約定
    A->>M: 応札（削減量・時間帯）
    M-->>A: 落札通知

    Note over A: アグリ側で CBL を算定<br/>（過去データは /measurements/energy で取得）
    A->>API: POST /baseline<br/>30分粒度の baseline_kw 配列<br/>(DR 実施時間帯をカバー)
    API-->>A: 200 OK + registered[]

    Note over A,API: 約定登録（schedule）
    A->>API: POST /control/active_power<br/>type=schedule, sku=negawatt-spot<br/>delta_kw=-削減量(負値)<br/>start_time/end_time
    API-->>A: 200 OK + schedule_id
    API->>EMS: スケジュール配信（DR実行時刻まで保持）

    Note over A,API: 当日調整（DR 開始 2h 前〜開始まで。5h〜2h 前の実績で補正）
    A->>API: POST /baseline<br/>DR 時間帯のスロットのみ後勝ち再登録
    API-->>A: 200 OK + registered[]（action=overwritten）

    Note over EMS: 実行時刻
    EMS->>EMS: 削減指令を実行（負荷停止/縮退、battery 放電による負荷補填等）

    Note over A,API: 履行実績の取得
    A->>API: POST /measurements/energy
    API->>EMS: 計測値取得
    EMS-->>API: 連系点の受電量
    API-->>A: dr_delivered_kwh<br/>= Σ max(0, baseline_kwh - import_kwh)<br/>（30 分コマごとに計算して合計）<br/>baseline_kwh = /baseline 登録値 × DR 指示を実行した時間
```

> **DR 履行量の評価の単位**: `dr_delivered_kwh` は、UTC の 30 分コマごとに `max(0, baseline_kwh − import_kwh)` を計算し、その合計を返す（`baseline_kwh` は、そのコマの `/baseline` 登録値 × そのコマの中で DR 指示を実行した時間（h）。コマ全体で実行した場合は × 0.5）。後勝ちの上書きや時間帯指定の DELETE で `schedule_id` が分かれても、同じコマの中の DR 指示の時間はまとめて 1 回計算する。計測欠損とサイトの `status: 9` の時間帯、`/baseline` が未登録のスロットは集計から除く（[§9.6.5](#965-dr-履行評価への接続)）。

> **DR の回数・時間**: `dr_dispatched_count` は、切れ目なく続く DR 指示を、`schedule_id` が分かれていても 1 回と数える（間に DR 指示でない時間があれば別の回。サイトの `status: 9` の時間、consumer 単機サイトの FCR だけの指令の時間、`components.length ≥ 2` のサイトの `negawatt-spot` 以外の SKU の指令で consumer component の `dr_active` が 0 の時間、`components.length ≥ 2` のサイトの `negawatt-spot` で全 component が `skipped_incompatible` の時間も、切れ目になる）。`dr_total_dispatched_minutes` は、DR 指示を実行した時間（サイトの `status: 9` の時間を除く）を秒で合計し、60 で割って小数点以下を切り捨てる（[§9.6.5](#965-dr-履行評価への接続)）。

#### 連系区分による応札可否

| サイト構成 | `negawatt-spot` 応札 |
|-----------|:-------------------:|
| consumer 単機 | ○ |
| consumer + battery のサイト | ○（battery 放電による負荷補填も可能）|
| consumer + PV のサイト | ○ |
| consumer を含まないサイト | ✗（消費削減リソースなし）|

> **`components.length ≥ 2` のサイト**: `/baseline` には、battery・generator を含むサイト全体の連系点の受電の基準値を登録する。EMS は consumer component と battery（放電による負荷補填）に配分し、DR 履行量は連系点で評価する（battery の放電で受電が減った分を含み、逆潮流分は含まない。[§9.4](#dr-指示の追加バリデーション)）。`negawatt-spot` の指令の DR 発動時間帯は、配分先を問わず、指令を実行した全期間で、ほかの SKU の指令では、consumer component の `dr_active` が 1 の時間だけとする（[§9.6.5](#965-dr-履行評価への接続)）。consumer component の `dr_target_reduction_kw` / `dr_actual_reduction_kw` は consumer の分だけで、battery の分を含まない。連系点での削減は、サイトの `delta_kw`（実測）と `dispatched_delta_kw` で確認する。

#### `active_sku` と `dr_active` / `dr_actual_reduction_kw` の関係

DR には 3 つのレイヤーがあります:

| レイヤー | フィールド | 意味 |
|---------|----------|------|
| 計画 | `active_sku` | DR 関連 SKU の応札時間帯（`"negawatt-spot"` / `"frr"` 等）|
| 装置動作 | `dr_active` | サイト/装置が削減モードを実行中か |
| 実履行 | `dr_actual_reduction_kw` | 実際の削減量（kW、リアルタイム）|

**通常パターンと例外**:

| シナリオ | `active_sku` | `dr_active` | `dr_actual_reduction_kw` | 説明 |
|---------|:-----------:|:----------:|:-----------------------:|------|
| 約定時間外 | `null` | `0` | `null` | DR 応札なし |
| 約定時間内・正常・削減成功 | `"negawatt-spot"` | `1` | `200` | 通常稼働、指令通り削減 |
| 約定時間内・正常・削減不足 | `"negawatt-spot"` | `1` | `120` | 削減モード ON だが履行不足（指令 200 / 実 120）|
| 約定時間内・装置故障 | `"negawatt-spot"` | `0` | `null` | 例外: 装置が削減モードに入らず |
| 約定時間内・指令量 0（暫定スケジュール `delta_kw: 0.0` の実行中）| `"frr"` など | `0` | `null` | `delta_kw: 0.0` の指令は DR 指示とみなさない（[§9.4](#dr-指示の追加バリデーション)）|
| 約定時間外で試験削減 | `null` | `1` | `100` | EMS運用担当マニュアル試験 |

`active_sku` と `dr_active` は **論理的に独立**。両方をモニタリングして履行状態を判断してください。

---

### 10.7 非市場応札の運用指令（`sku: null`）

**`sku: null` は市場応札を伴わない全ての運用指令で使用**します。アグリゲーターが市場約定なしに充電・放電・待機等の動作を指示する場合や、自家消費・自家最適化、テスト運転などが含まれます。

#### 主な用途

| 用途 | 例 | 指令例 |
|------|----|----|
| **充電指令**（市場約定なし）| アグリゲーターが SOC 確保のため充電を指示 | `delta_kw: 500.0`（受電方向）|
| **放電指令**（市場約定なし）| アグリゲーターが放電を指示 | `delta_kw: -500.0`（送電方向）|
| **待機指令** | Δ の指令を与えない（`baseline_kw` を目標に運転）| `delta_kw: 0.0` |
| 自家消費・自家最適化 | 需要家側 EMS / BAS / FEMS による自家消費最適化 | `site_kw: ...` または `delta_kw: ...` |
| 試験運転 | EMS運用担当のマニュアル試験 | 任意の制御値 |

> **受け付けない場合**: FIT 区分の generator 単機サイトへの `sku: null` の運用指令（待機指令を除く）は 400 `not_supported` となる（[§9.4](#バリデーション)）。VPP API のメンバーとして登録中の EMS への直接の指令は、`sku` を問わず 409 `managed_by_vpp` となる（[§9.4](#vpp-に登録中の-ems-への直接の指令)）。

#### シーケンス

```mermaid
sequenceDiagram
    autonumber
    participant A as アグリゲーター /<br/>需要家側 EMS・BAS・FEMS
    participant API as EMS API
    participant EMS as EMS制御装置<br/>(リソース側)

    Note over A: 市場約定なしの<br/>運用指令<br/>(充電/放電/待機/最適化等)
    A->>API: POST /control/active_power<br/>type=schedule, sku=null<br/>delta_kw（充電+/放電-/待機0）<br/>start_time/end_time
    API-->>A: 200 OK + schedule_id
    API->>EMS: スケジュール配信

    Note over EMS: 実行時刻
    EMS->>EMS: 指令を実行
```

#### 待機指令の表現

「待機」を明示する場合は以下の表現が利用可能:

| 方法 | 指令内容 | 効果 |
|------|---------|------|
| 明示的な待機指令 | `type: schedule, sku: null, delta_kw: 0.0` | 期間内 `baseline_kw` を目標に運転 |
| 指令なし（待機指令とは異なる）| schedule 未登録 | 該当期間は何の指令も受けず、EMS制御装置の自律運転で動作（`baseline_kw` は 0。consumer 単機サイトは `/baseline` の登録値）|

> **明示的待機の用途**: 直前まで他の SKU で応動していた場合に、確実に「指令クリア → 待機」を保証したいときに使用。後勝ちルールで既存スケジュールを上書きします。指令をなくして自律運転に戻す場合（取り消し）は、待機指令ではなく DELETE を使います（[§9.5.3](#実行中の指令分割された指令の取り消し)）。`baseline_kw` を省略すると 0 として扱われるため、待機中も基準値を維持する場合（generator を含むサイト等）は元の指令と同じ `baseline_kw` を指定します。

#### 用途例

| 用途 | パターン |
|------|---------|
| 自家消費型サイトの需要家側 EMS / BAS / FEMS 連携 | `components.length ≥ 2` のサイトで `site_kw` 指令、`sku=null` |
| EMS 内部最適化 | `sku=null` の連続スケジュール登録 |
| 試験運転 | `sku=null` でマニュアル運転 |

---

### 10.8 SKU 切替を伴う複合運用

実運用では複数 SKU を時間帯別に切り替えて運用します。例として 1 日のスケジュール構成:

```mermaid
gantt
    title 1日の SKU 切替例（蓄電所。時刻は JST）
    dateFormat HH:mm
    axisFormat %H:%M

    section 早朝
    jepx-da (充電)         :a1, 02:00, 4h
    section 昼間
    jepx-da (放電)         :a2, 11:00, 4h
    section 夕方ピーク
    rr (約定。TSO の指令で放電) :a3, 15:00, 3h
    section 夜間
    fcr (応動可能)         :a4, 18:00, 3h
```

各時間帯で別 schedule を登録します。時間帯が重なる場合は、SKU を問わず後勝ちルールで上書きします（同じ時間帯に複数の SKU を並行して実行することはできません。[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）。`/control/active_power/schedules` GET で全スケジュールを一覧取得可能。

---

## 11. エラーコード体系

| コード | 説明 | 対象 API | 具体例 |
|--------|------|---------|--------|
| **400** | リクエスト不正 | パラメータを持つ API | パラメータ不足、値が範囲外、種別×SKU 不整合 |
| **401** | 認証失敗 | 全般 | JWT 不正、Refresh Token 不正 |
| **403** | アクセス権限不足 | 全般 | リソースへのアクセス権なし |
| **404** | データなし／非対応／未登録 | 履歴系 API、`/baseline`、`/control/active_power/schedules` DELETE 等 | 指定時刻のデータなし、未プロビジョン EMS ID、対象サイトに consumer component なし、存在しない `schedule_id` の取り消し（`schedule_not_found`）|
| **409** | 取り消し不可／VPP 管理中／冪等キー競合 | `/control/active_power/schedules` DELETE、`/control/active_power`、`/baseline` POST | 完了済みスケジュールの取り消し、VPP に登録中の EMS への直接の指令・取り消し、Idempotency-Key 内容不一致、処理中の同じキー |
| **410** | データ量制限超過 | 履歴系 API、`/baseline` GET | 取得期間が長すぎる（>31 日、`period_too_long`）、時系列ポイント数が 44,640 を超過（`data_points_exceeded`）、`/baseline` GET の取得期間が 7 日を超過（`baseline_query_too_large`）|
| **422** | 前提条件未満 | DR 系、逆潮流系、`/baseline` POST | ベースライン未登録で DR 指示、DR クールダウン期間中、逆潮流規制違反、DR の実行が開始済みのスロットへのベースライン登録・修正 |
| **429** | レートリミット超過 | 全般 | 1 時間 1000 回超過 |
| **498** | 認証キー期限切れ | 全般 | Access Token（JWT）期限切れ。`/auth/refresh` では Refresh Token の期限切れ・無効化 |
| **503** | システム異常 | 全般 | 一時的に処理できない（時間をおいて再送する）|

### エラーオブジェクト共通項目

| 項目名 | 型 | 必須 | 説明 |
|--------|------|:----:|------|
| `code` | integer | ○ | HTTP エラーコード |
| `message` | string | ○ | エラーメッセージ（人間可読、英語）|
| `details` | string | ○ | 詳細情報（人間可読、英語）|
| `error_type` | string | 任意 | エラー種別識別子。下記「`error_type` 一覧」参照 |
| `parameter` | string | 任意 | エラー対象パラメータ名（バリデーションエラー時）|
| `received_value` | any | 任意 | 受信した値（バリデーションエラー時）|
| `valid_range` | string | 任意 | 有効範囲（バリデーションエラー時）|
| `required_action` | string | 任意 | 推奨対処（API URL や対処手順を記載）|

### コード別追加フィールド

| 項目名 | 型 | 適用コード | 説明 |
|--------|------|:---------:|------|
| `expires_at` | string | 401, 498 | トークン有効期限 |
| `limit` | integer | 429 | レートリミット上限値 |
| `remaining` | integer | 429 | 残りリクエスト数 |
| `reset_time` | string | 429 | レートリミットリセット時刻 |
| `retry_after` | integer | 429, 503 | 再試行までの推奨待機秒数 |
| `schedule_id` | string | 404, 409（スケジュール系）| 対象スケジュール識別子 |
| `start_time` / `end_time` / `current_time` | string | 409（スケジュール系）/ 422（`baseline_not_configured`）| 関連時刻（422 では未登録の 30 分スロット。`current_time` は 409 のみ）|
| `idempotency_key` | string | 409（冪等性競合）| 競合した冪等性キー |

### `error_type` 一覧

| `error_type` | HTTP | 適用箇所 | 説明 |
|--------------|:----:|---------|------|
| `invalid_parameter` | 400 | 全般 | パラメータ不正（形式・範囲・許容値外。例: `interval_seconds` が許容値以外、`/control/active_power` で廃止項目（`type: "immediate"`・`duration_minutes`・`component_id`）を指定、`site_kw` と `delta_kw` を同時指定、`sku: "fcr"` / `"compound"` で `site_kw` を指定、`compound_breakdown` がオブジェクトでない、`compound_breakdown` の値の型（数値以外）・範囲（±999999.9 を超える）・小数の桁の不正、`Idempotency-Key` の形式不正（[§9.4 冪等性](#冪等性)）、`start_time` / `end_time` が範囲外または秒以下が 0 でない（[§8.2](#82-スケジュール登録パラメータ未来時刻)）、DELETE で `schedule_id` と時間帯（`start_time` / `end_time`）を両方指定または両方省略、DELETE の時刻が範囲外（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）、`POST /baseline` の重複スロット・保管期間外のスロット・`ems_id` の不一致・空の `baselines[]`、`GET /baseline` の `start_time` ≥ `end_time`（[§9.6](#96-ベースライン管理-baseline)）、`GET /serviceplan` の `start_time` が範囲外（[§9.9](#99-運転計画-serviceplan)）、スケジュール一覧の `start_time_from` > `start_time_to`（[§9.5.2](#952-スケジュール取得-get-controlactive_powerschedules)））|
| `authentication_error` | 401 | 全般 | JWT 不正、Refresh Token 不正 |
| `token_expired` | 498 | 全般 | Access Token 期限切れ（`/auth/refresh` では Refresh Token の期限切れ・無効化）|
| `permission_denied` | 403 | 全般 | リソースへのアクセス権なし |
| `rate_limit_exceeded` | 429 | 全般 | レートリミット超過（1 時間 1000 回）|
| `precondition_missing` | 422 | （予約。現行版ではどの API も返さない）| 前提条件未満（汎用、より具体的なエラータイプがある場合はそちらを優先）|
| `not_supported` | 400 | 全般 | 対象リソースで非対応の操作。`/control/active_power` では、consumer 単機サイトへの需要増の指令、`dr_capable: false` の consumer 単機サイトへの指令、`pv` / `wind` の generator 単機サイトへの増出力の指令、FIT 区分の generator 単機サイトへの `sku: null` の運用指令（いずれも待機指令を除く）。`marketable` に含まれない市場応札 SKU は `sku_not_marketable` を優先（[§9.4](#94-有効電力制御-controlactive_power)）|
| `data_not_available` | 404 | 履歴系 API（`/measurements/*`）、`/baseline` GET | 指定 `start_time` が保管期間外（`/measurements/active_power`: 60 日、`/measurements/energy`: 12 か月、`/baseline` GET: 12 か月）|
| `period_too_long` | 410 | 履歴系 API（`/measurements/*`）| 取得期間（`end_time - start_time`）が 31 日を超過 |
| `data_points_exceeded` | 410 | `/measurements/active_power` | 時系列ポイント数が 44,640 を超過 |
| `baseline_not_configured` | 422 | `/control/active_power`（DR 指示）| POST 時点で、DR 開始時刻を含む 30 分スロットのベースライン値が `/baseline` に未登録（待機指令と `delta_kw: 0.0` の指令は対象外。ただし、FCR を含む `compound` の `delta_kw: 0.0` の指令は DR 指示のため対象。`components.length ≥ 2` のサイトでは登録時に判定しない、[§9.4](#94-有効電力制御-controlactive_power)）|
| `baseline_unaligned` | 400 | `/baseline` POST/GET | `start_time` / `end_time` が 30 分境界に未アライン、または `end_time - start_time ≠ 30 分` |
| `baseline_out_of_range` | 400 | `/baseline` POST | `baseline_kw < 0` または `baseline_kw > site_import_max_kw` |
| `baseline_bulk_too_large` | 400 | `/baseline` POST | 1 リクエストの `baselines[]` 件数が 336（1 週間分）を超過 |
| `baseline_not_applicable` | 404 | `/baseline` POST/GET | 対象サイトに `consumer` component が存在しない |
| `baseline_locked_after_dr` | 422 | `/baseline` POST | 当該スロットで DR の実行が開始済み（実行中・完了済み）（精算根拠の遡及修正は不可）。対象は実行した DR だけで、consumer 単機サイトへの DR 指示（FCR だけの指令を含む）、`components.length ≥ 2` のサイトの、実行した `negawatt-spot` の指令（配分先を問わない）、`components.length ≥ 2` のサイトで consumer component に削減を配分したほかの SKU の指令。`delta_kw: 0.0` の指令（FCR を含む `compound` を除く。応動量 0 の指令で、DR 指示ではない）と、サイトの `status: 9` などで実行されなかった指令のスロットは、ロックしない。`components.length ≥ 2` のサイトでは、FCR を含む `compound` の `delta_kw: 0.0` の指令もロックしない（consumer component への削減の配分がないため）。ロックの対象は、DR 履行量の対象より広い（[§9.6.3](#963-post-baseline--登録一括)）|
| `baseline_query_too_large` | 410 | `/baseline` GET | `end_time - start_time > 7 日`（= 336 件超）|
| `reverse_power_flow_forbidden` | 422 | `/control/active_power` | `reverse_flow_allowed: false` のサイトでの送電方向の指令、または連系点目標の送電量が `site_export_max_kw` を超える指令（[§9.4](#94-有効電力制御-controlactive_power) 逆潮流規制・送電上限）|
| `idempotency_conflict` | 409 | `/control/active_power`、`/baseline` POST | Idempotency-Key 内容不一致（保存済みの成功（200）のレスポンスがあるキーで、本文が異なる）。または、同じキーのリクエストを処理している間に届いた、同じキーのリクエスト（[§9.4 冪等性](#冪等性)）|
| `managed_by_vpp` | 409 | `/control/active_power`、`/control/active_power/schedules` DELETE | VPP API のメンバーとして登録中の EMS への直接の指令・取り消し（VPP API から行う。[§9.4](#vpp-に登録中の-ems-への直接の指令)）|
| `fit_battery_coexistence_forbidden` | 400 | EMS運用担当によるサイト登録時 | FIT 認定 generator component + battery component の同一サイト登録禁止 |
| `sku_not_marketable` | 400 | `/control/active_power` | 指定 `sku` がサイトの `site_capability.marketable` 配列に含まれない（components 構成 / 制度区分 / 容量要件 / FCR 能力等を総合判定した結果、応札不可）。`generator_kind` × `sku` 不整合、FIT 電源の市場応札、`fcr_capable: false` リソースの FCR 指定等を 1 つに集約 |
| `fcr_response_kw_required` | 400 | `/control/active_power` | FCR では `fcr_response_kw` が必須 |
| `delta_kw_not_allowed_for_fcr` | 400 | `/control/active_power` | FCR では `delta_kw` を指定できない |
| `delta_kw_required` | 400 | `/control/active_power` | FCR・compound 以外で `delta_kw` も `site_kw` も未指定、または compound で `delta_kw` 未指定 |
| `fcr_response_kw_not_allowed` | 400 | `/control/active_power` | `sku != "fcr"` かつ `sku != "compound"` で `fcr_response_kw` を指定した（`compound` は複合に FCR を含む場合のみ指定可、[§7.4](#74-複合商品-compound) 参照）。または、`site_capability.fcr_capable: false` のサイトで `sku: "compound"` に `fcr_response_kw` を指定した（[§9.4 判定順](#判定順)）|
| `schedule_query_out_of_range` | 400 | `/control/active_power/schedules` GET | 取得範囲が過去 30 日 〜 未来 90 日 を超過 |
| `schedule_split_too_narrow` | 400 | `/control/active_power` | 後勝ちルールによる interval splitting で生存ピース < 1 分が発生（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール) 不変条件違反。時刻は 1 分単位のため通常は発生しない）|
| `schedule_not_found` | 404 | `/control/active_power/schedules` DELETE | 指定した `schedule_id` が存在しない（DELETE で削除してから 24 時間以内の `schedule_id` への再送は 200）|
| `schedule_not_deletable` | 409 | `/control/active_power/schedules` DELETE | 実行済みのスケジュール（`end_time` ≤ 取り消しの時刻。完了済みと、打ち切りから 24 時間を過ぎた打ち切り済み。実行中で、残りが取り消しの時刻に満たないスケジュールを含む）は取り消し不可（履歴として残す）。それ以外の実行中のスケジュールは打ち切り、取り消してから 24 時間以内の再送は 200（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）|
| `fcr_response_kw_must_be_positive` | 400 | `/control/active_power` | `fcr_response_kw` に 0 以下の値を指定 |
| `dr_reduction_below_minimum` | 400 | `/control/active_power` (DR) | `\|delta_kw\| < min_dr_reduction_kw`|
| `dr_reduction_exceeds_maximum` | 400 | `/control/active_power` (DR) | `\|delta_kw\| > max_dr_reduction_kw` |
| `dr_duration_below_minimum` | 400 | `/control/active_power` (DR) | `end_time - start_time < min_dr_duration_minutes`（新規登録時のみ判定。後勝ちルールの分割で生じた生存ピースは対象外）|
| `dr_cooldown_active` | 422 | `/control/active_power` (DR) | 新しい DR 指示と既存の DR 指示のスケジュールの間隔が `min_dr_cooldown_minutes` 未満（判定は、スケジュールの時刻だけで行う。今回の POST で上書き・分割・削除される既存スケジュールとは比較しない。新しい DR 指示と切れ目なく続く既存の DR 指示（前の `end_time` と次の `start_time` が同じ時刻）とも比較せず、ひと続きの DR の前後にある、切れ目のある DR とだけ比較する。FCR だけの指令（consumer 単機サイトでは DR 指示として扱う）も、DR 指示として連続に含める。§9.6.5 の回数の数え方での切れ目（`status: 9`、FCR だけの指令の時間など）は、判定には使わない。`components.length ≥ 2` のサイトで consumer component への配分条件として扱うクールダウンも、同じ扱いとする。[§9.4](#dr-指示の追加バリデーション)）|
| `compound_breakdown_not_allowed` | 400 | `/control/active_power` | `sku != "compound"` で `compound_breakdown` 指定 |
| `compound_breakdown_max_mismatch` | 400 | `/control/active_power` | `compound_breakdown.fcr_response_kw` がトップレベルの `fcr_response_kw` と不一致（トップレベルが未指定の場合を含む。`s-frr` / `frr` / `rr` の最大値と `\|delta_kw\|` の大小は、v2.4 から検証しない）|
| `compound_breakdown_invalid_key` | 400 | `/control/active_power` | `compound_breakdown` のキーが `fcr_response_kw` / `s-frr` / `frr` / `rr` 以外、またはキー数 < 2（一次と FCR 以外の 1 商品だけの複合で、内訳に `fcr_response_kw` キーを含めない場合を含む）|
| `compound_breakdown_sign_mismatch` | 400 | `/control/active_power` | `compound_breakdown.fcr_response_kw` が 0 以下、または `compound_breakdown.{s-frr, frr, rr}` の符号が互いに不一致、または値が 0 |
| `contracted_kw_not_allowed` | 400 | `/control/active_power` | `sku` が `s-frr` / `frr` / `rr` / `rr-fit` 以外、または `site_kw` の指令で `contracted_kw` 指定 |
| `contracted_kw_must_be_nonzero` | 400 | `/control/active_power` | `contracted_kw` が 0 |

> DR 系の `error_type`（`dr_*`）は DR 指示（consumer 単機サイトへの、待機指令と `delta_kw: 0.0` の指令を除く指令。FCR を含む `compound` は `delta_kw: 0.0` でも DR 指示、[§9.4](#94-有効電力制御-controlactive_power)）にのみ適用する。待機指令と、FCR を含む `compound` 以外の `delta_kw: 0.0` の指令は対象外。`components.length ≥ 2` のサイトでは登録時に判定せず、consumer component への配分条件として扱う（[§9.4](#94-有効電力制御-controlactive_power)）。

> 複数のエラー条件に該当する場合の判定順は、`/control/active_power` は [§9.4 判定順](#判定順)、スケジュールの DELETE は [§9.5.3 取り消しの判定順](#取り消しの判定順)、`POST /baseline` は [§9.6.3 登録の判定順](#登録の判定順) を参照。

エラーレスポンスサンプル: [付録 B.10](ems-openapi-v2-samples.md#b10-エラーレスポンス)

---

## 12. 変更履歴

### v2.4 (2026-12-04)

複合商品（`compound`）の複合 ΔkW 約定量を、需給調整市場の定義（一次を含む全商品の ΔkW 約定量の最大値）に合わせます（VPP API v1.6 と同時改版）。主な変更は次のとおりです。

- `fcr_response_kw` が `|delta_kw|` を超える指定（一次が最大の複合約定）を受け付けます。
- 需給調整市場の SKU（`s-frr` / `frr` / `rr` / `rr-fit` / `compound`）では、`delta_kw` は約定量ではなく指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値。原則として約定量が上限）であることを明記しました。
- `compound_breakdown` を ΔkW 約定量の内訳として扱います。
- 単独の SKU の約定量を渡す `contracted_kw`（任意）を追加します。

**リクエストの形式に非互換変更はありません。** v2.3 で受け付けていたリクエストは、下の例外を除いて v2.4 でも受け付けます。ただし、レスポンスの値・型と、v2.3 で規定していなかった動作について、次の点が v2.3 と異なります。

**(1) v2.3 で拒否していた指定を受け付けるもの**

- v2.3 で 400 としていた一部の指定（#1〜#3）を受け付けるようになり、`compound_breakdown_value_exceeds_total` は返さなくなります。
- 時間帯指定の DELETE の `end_time` の上限を、現在時刻 + 90 日 から 現在時刻 + 90 日 + 24 時間 に広げました（v2.3 で 400 としていた指定を受け付けます。§9.5.3）。

**(2) v2.3 で受け付けていた指定、または規定していなかった指定を、新しくエラーとするもの（上の「例外」）**

- 内訳の `s-frr` / `frr` / `rr` の値 0 は、v2.3 で規定していなかったものを 400 と定めました（#3）。
- 内訳に `fcr_response_kw` キーがあり、トップレベルの `fcr_response_kw` が未指定の場合も、同じく 400 と定めました（#9）。
- v2.3 で規定していなかった次の指定を、エラーと定めました（#11）: `fcr_capable: false` のサイトへの FCR を含む `compound`、`Idempotency-Key` の形式不正（400 `invalid_parameter`）、`POST /baseline` の重複スロット・保管期間外のスロット・`ems_id` の不一致・`baselines[]` の空配列、`GET /baseline` の `start_time` ≥ `end_time`、`GET /serviceplan` の範囲外の `start_time`、スケジュール一覧の `start_time_from` > `start_time_to`、consumer 単機サイトへの `site_kw` 指令で `/baseline` が未登録の場合（422 `baseline_not_configured`）。
- `baseline_locked_after_dr` の対象に、`components.length ≥ 2` のサイトの `negawatt-spot` の指令（配分先を問わない）を加えました（#11。v2.3 では、consumer component に配分した DR だけが対象でした。v2.3 で 200 だった `POST /baseline` が 422 になることがあります）。
- 同じ `Idempotency-Key` のリクエストを処理している間に届いた同じキーのリクエストは、409 `idempotency_conflict` を返します（#11）。

**(3) レスポンスの値・型と、動作が変わるもの**

主なものは次のとおりです（全項目は #1〜#11）。

- `dr_actual_reduction_kw` は、`baseline_kw - current_kw` の式どおりの値を返します（#10。v2.3 の §8 は 0 〜 `max_dr_reduction_kw` としていました。消費が基準を上回ると負値になります）。
- `/measurements/energy` の `dr_delivered_kwh` は、計測欠損とサイトの `status: 9` の時間帯を集計から除くよう改めました（#11。v2.3 までは「0 として集計」としていたため、欠損・停止を含む DR では、返す値が v2.3 より小さくなります）。あわせて、評価の単位を定めました（UTC の 30 分コマごとに `max(0, ·)` を計算し、その合計を返します。同じコマの中の DR 指示の時間は、`schedule_id` が分かれていても合計して 1 回計算します。v2.3 では単位を規定していませんでした。DR の期間全体で 1 回だけ `max(0, ·)` を取る実装と比べると、受電量が基準を上回るコマがある DR では、返す値が大きくなることがあります）。
- `dr_dispatched_count` / `dr_total_dispatched_minutes` の数え方を定めました（#11。切れ目なく続く DR 指示は `schedule_id` が分かれていても 1 回、時間は秒で合計して 60 で割り、小数点以下を切り捨てます。v2.3 では規定していませんでした）。`dr_dispatched_count` は、v2.3 の実装より小さい値になることがあります（上書きや分割で `schedule_id` が分かれた、切れ目なく続く DR を 1 回と数えるため）。サイトの `status: 9` などの切れ目がある場合は、1 つの指令が 2 回以上になり、v2.3 の実装より大きい値になることもあります。
- `/measurements/active_power` の `actual_frequency` は、周波数を計測していないサイトと、取得できなかった時刻では `null` を返します（#11。型を `number|null` としました）。
- 可用電力（`import_power_available` / `export_power_available`）のサイト全体の値は、component の合計（`status: 9` の component を除く）を連系点の上限で頭打ちにした値で、単機サイトも同じです。可用エネルギー（`import_energy_available` / `export_energy_available`）のサイト全体の値は、battery component の合計（`status: 9` の component を除く）です（#11。v2.3 では規定していませんでした）。
- consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）では、`dr_active` を変えません（#10。v2.3 は「`1` になる場合あり（実装依存）」としていました）。DR 履行量・回数・時間にも含めません（#11）。
- `components.length ≥ 2` のサイトの `negawatt-spot` 以外の SKU の指令は、consumer component の `dr_active` が 1 の時間だけを DR 発動時間帯とします（#11。v2.3 では規定していませんでした）。
- `dispatched_delta_kw` は `status: 9` の間 `null` を返し、`/status` の `dr_active` の型は `integer|null` です（#11。v2.3 の表には記載がありませんでした）。
- `Idempotency-Key` で保存するのは、成功した 200 のレスポンスだけと定めました（#11。v2.3 は初回のレスポンスを保存するとだけ書いており、エラーのレスポンスを含むかを明記していませんでした。エラーも保存していた実装では、同じキーの再送の結果が変わります）。

#### 追加

| # | 変更 | 影響 |
|---|------|------|
| 1 | §7 / §7.4 / §9.4 / §11 / OpenAPI YAML: `sku: "compound"` で `fcr_response_kw` が `\|delta_kw\|` を超える指定を受け付ける（v2.3 までは 400 `compound_breakdown_value_exceeds_total`）。複合 ΔkW 約定量（リソースが供出可能状態で維持する容量）は一次を含む全商品の最大値とし（#3。`compound_breakdown` を省略した場合は `\|delta_kw\|` と `fcr_response_kw` の大きいほう）、FCR とほかの SKU が同方向で重畳した場合のクリップもこの値で行う（`\|delta_kw\|` のほうが大きい場合は `\|delta_kw\|`。`delta_kw` が内訳と逆符号の指令では `\|delta_kw\|` と `fcr_response_kw` の大きいほう。v2.3 までは `\|delta_kw\|`）| 追加（一次が最大の複合約定を登録できる）|
| 2 | §9.4 / §9.6 / §11 / OpenAPI YAML: FCR を含む `compound` でも `delta_kw: 0.0`（応動量 0 の指令）を指定できる（v2.3 までは #1 の制限により 400）。期間中、`fcr_response_kw` による FCR の応動は続く（consumer 単機サイトでは、単独の FCR 指令と同じく DR 指示として扱う）。`delta_kw: 0.0` の `compound` でも `compound_breakdown` を指定できる（v2.3 までは省略）| 追加 |
| 3 | §7 / §7.4 / §8 / §9.4 / §9.5.1 / §9.5.2 / §9.7 / §11 / OpenAPI YAML: `compound_breakdown` を ΔkW 約定量の内訳と定義し、`s-frr` / `frr` / `rr` の最大値（絶対値）を `\|delta_kw\|` と一致させる検証を廃止した（指令値が約定量より小さい指令も、余力活用に関する契約で約定量の範囲を上回る指令も、約定量の内訳つきで登録できる。`compound_breakdown_max_mismatch` は、内訳の `fcr_response_kw` がトップレベルと不一致の場合だけ返す）。指定した場合、EMS は `s-frr` / `frr` / `rr` の最大値と `fcr_response_kw` の大きいほうを複合 ΔkW 約定量として、維持する容量とクリップの上限に使う（クリップの上限は、`\|delta_kw\|` のほうが大きい場合は `\|delta_kw\|`）。各値を `\|delta_kw\|` 以下とする検証は廃止し、`compound_breakdown_value_exceeds_total` は返さない（error_type から削除）。`s-frr` / `frr` / `rr` を `delta_kw` と同符号とする検証は廃止し、互いに同符号であればよい（約定量は指令値の符号と独立。約定の向きと逆向きの指令（余力活用に関する契約）にも内訳を付けられる）。`s-frr` / `frr` / `rr` の値は 0 以外であることを明記（符号を判定できないため。0 は 400 `compound_breakdown_sign_mismatch`。約定のない商品のキーは含めない）| 追加（v2.3 で受け付けていた指定は、内訳の最大値が `\|delta_kw\|` と一致するため、動作は変わらない。内訳の値 0 の扱いは、v2.3 では規定していなかった）|
| 4 | §4.2 / §8 / §9.4 / §9.5.1 / §9.5.2 / §10.5 / §11 / OpenAPI YAML: `/control/active_power` のリクエストに `contracted_kw`（ΔkW 約定量、任意）を追加。`sku` が `s-frr` / `frr` / `rr` / `rr-fit` で `delta_kw` を指定する指令で、指令値とは別に約定量を渡す（0 以外。符号で約定の方向を示す。`delta_kw` との符号・大小の関係は検証しないので、`delta_kw: 0.0` の指令、約定の向きと逆向きの指令、約定量の範囲を上回る指令にも指定できる）。指定した場合、EMS は `\|contracted_kw\|` 分の容量を供出可能状態で維持する。登録時の逆潮流・送電上限などの判定は指令値で行い、`contracted_kw` は含めない。POST のレスポンスとスケジュール一覧でも返す（未指定は `null`）。上書きの POST は既存スケジュールの `contracted_kw` / `compound_breakdown` を引き継がないので、上書きのたびに指定する。エラーコード `contracted_kw_not_allowed` / `contracted_kw_must_be_nonzero` を追加 | 追加（省略した場合は `\|delta_kw\|` を約定量とみなし、v2.3 と同じ動作）|

#### 明確化

| # | 変更 |
|---|------|
| 5 | ・§4.2 / §7 / §7.4 / §8 / §9.4 / §9.5.1 / §9.5.2 / §9.9 / §10.1 / §10.5: `delta_kw` の説明を「市場約定量」「複合 ΔkW 約定量」から「指令値」に改めた（§4.2 の符号の表の見出しと「約定内容」の列も「指令値」「指令内容」に改めた）。<br>・需給調整市場の SKU では TSO の指令値で、ΔkW 約定量は原則としてその上限である（取引規程別冊（複合約定）第 33 条、別冊（二次調整力②）・（三次調整力①）第 35 条。`compound` では FCR 以外の商品に対する指令値）。<br>・§10.5 の暫定スケジュールは `delta_kw: 0.0` で登録するよう改めた（落札量で登録すると、指令を受ける前から落札量を出力するため）。<br>・§7.4 の内数の例の複合 ΔkW 約定量を、一次を含む全商品の最大値で計算するよう訂正し、本 API での表現（`delta_kw`・`fcr_response_kw`・`compound_breakdown` の分け方、一次が最大の約定の例）を追記。<br>・§7.4 の指令型の商品の応動レンジを `baseline_kw + delta_kw` に訂正し、クリップの対象（`baseline_kw` からの `delta_kw` の方向の変化量）を明記。<br>・§7.4 の内数の説明（「無効 ΔkW 約定量」の説明を、アセスメントⅠ・Ⅱとの関係の説明に置き換え）と、商品区分跨ぎの指令タイミング（出典と、商品ごとのタイミング）を取引規程に合わせて訂正。<br>・§10.5 に、指令の有効期間（指令量を 0 とみなす条件）、三次調整力②の指令方法、約定量の範囲を超える指令・逆向きの指令（余力活用に関する契約）、同じ SKU の複数約定と、単独発電機が三次調整力②を二次調整力②・三次調整力①と同じ提供期間に約定した場合は、約定量を合計して 1 つの指令として登録すること（§9.5.1 にも追記）、合計しない場合の扱い（二次調整力②と三次調整力①の同時約定は `compound`。三次調整力②と複合商品・一次調整力の同時約定は規定しない）、約定量として維持する容量は `baseline_kw` を起点に数えること、指令の形式（出力変化量指令・出力調整指令）を追記。<br>・§9.4 の登録時の連系点目標の判定は、`fcr_response_kw` が `\|delta_kw\|` を超える場合も `baseline_kw + delta_kw` で行うことを明記 |
| 6 | §7 / §7.4 / §10.1 / §10.5: 二次調整力①（`s-frr`）は専用線オンラインで LFC 制御周期ごとに指令される商品であり、LFC 信号への追従は本 API の範囲外であることを明記（`sku: "s-frr"` の指令と `s-frr` を含む `compound` の指令は従来どおり受け付ける。専用線の接続と応動は本仕様では規定しない）。`s-frr` の指令は約定の時間帯を登録する（約定量の指定は任意）。`delta_kw` は、アグリゲーターが本 API で渡す指令値で、LFC 信号を設備が専用線で一般送配電事業者から直接受ける構成では、二次調整力①の分は含まれず（`sku: "s-frr"` の指令と、FCR 以外の商品が `s-frr` だけの `compound` の指令では、通常 0.0 のまま）、アグリゲーターが二次調整力①の分を含む指令値を渡す場合は含める（どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法による）。約定量の内訳（`compound_breakdown`）と複合 ΔkW 約定量には、どの場合も二次調整力①を含める |
| 7 | 冒頭 / §1: 組み合わせる VPP API の版を v1.6 に更新 |
| 8 | §10.4: FCR の応動レンジのうち、リソースの定格を超える側は EMS が定格でクリップすることを明記し、基準を充電側に置いて上げ方向の幅を定格の 2 倍まで取る入札の例（`baseline_kw: 2000.0`、`fcr_response_kw: 4000.0`）を追記 |
| 9 | ・§7.4 / §9.4 / §10.1 / §10.4 / §10.5 / §11 / 付録 B / OpenAPI YAML: 内訳の `fcr_response_kw` キーは、トップレベルの `fcr_response_kw` が未指定の場合も不一致（400 `compound_breakdown_max_mismatch`）とし、値が 0 以下の場合は `compound_breakdown_sign_mismatch` を先に返すことを明記。<br>・§7.4 のクリップの上限を表に整理し、FCR の応動は指令値の水準（`baseline_kw + delta_kw`）を中心に重なることを明記。<br>・§10.1 に `compound` の行を追加。<br>・§10.4 の応動レンジは、定格のほか連系点の制約を超える側も実行時にクリップし、登録時にはエラーにしないことを明記。<br>・§10.5 に、EMS は `start_time` から出力を変え始めること（到達時刻に間に合わせる場合は `start_time` を前にする）、三次調整力②の到達時刻の扱い、`end_time` が 24 時間を超える場合の分割、約定量を合計して `contracted_kw` に指定するのは `s-frr` / `frr` / `rr` / `rr-fit` の複数約定であること、`fcr` の複数約定は `fcr_response_kw` に合計を指定すること、`compound` の複数約定の約定量の渡し方は規定しないこと、FCR を含む `compound` では約定と逆の向きに `fcr_response_kw` 分の応動幅を保つことを追記。<br>・付録 B（サンプル集）に、暫定スケジュールの登録と指令による上書き、`contracted_kw`、一次が最大の `compound`、追加したエラーの例を加え、二次調整力②・三次調整力①の例を指令値を登録する流れに合わせた。<br>・OpenAPI YAML の `CompoundBreakdown` に、キーの種類・2 キー以上・`fcr_response_kw` > 0 の制約を、`contracted_kw` に 0 以外の制約を追加。<br>・§4.2 / §10.5 に、約定量（`contracted_kw`、内訳の `s-frr` / `frr` / `rr`）の符号は制限せず、正値（下げ方向の約定量）も受け付けることを明記 |
| 10 | ・全体の見直しによる訂正・明確化。<br>・§2 / §9.1 / §11: `/auth/refresh` も Refresh Token の期限切れ・無効化で 498（`token_expired`）を返すことに統一し、§9.1 に 429 を追加。<br>・§3.1: `not_supported` の対象は単機サイトであることを明確化。<br>・§3.6: 計測点の表の見出しと記述を訂正。<br>・§4.2: FCR の応動レンジに、`compound` の指令中は指令値の水準が中心になることを注記。<br>・§5.1 / §9.6.2 / §11: `Idempotency-Key` は `POST /baseline` にも適用する（OpenAPI YAML と一致させた）。<br>・§8.1: `contracted_kw` の適用条件を §9.4 と一致させた。<br>・§8.6 / §9.2: `dr_actual_reduction_kw` は式どおりの値（負値あり）とし、範囲の制限を外した。<br>・§8.8: `incentive_type` / `connection_type` は API で返さないことを注記。<br>・§9.5.1: ケース 3 の図の時間を訂正（15:00 から 3 時間）。<br>・§9.5.2 / §9.7: 内訳の説明から「内数ロジック」を削除。<br>・§9.7: 計測欠損の時刻はレコードごと含めない（サイトレベルの `current_kw` / `delta_kw` は `null` にならない。サイトの値はあるが、一部の component だけ計測欠損の場合は、その component の `current_kw` / `delta_kw` を `null` で返す。YAML も一致させた）。<br>・§10 冒頭: 二次調整力①の LFC 信号（設備が専用線で直接受ける構成では）と出力制御指令は TSO から EMS制御装置へ直接届くことを、説明・図・表に反映。<br>・需給調整市場の運営機関の表記を EPRX に訂正。<br>・§10.1 / §10.4: `fcr_response_kw` に指定する値を「一次の ΔkW 約定量」に統一し、consumer の FCR 応動では `dr_active` を変えないと定めた。<br>・§10.3: 後勝ちルールの説明を SKU を問わない現行の規定に合わせた。<br>・§10.5: consumer 単機サイトでは、暫定スケジュールへの上書きが DR 指示のチェックを受けることを注記。<br>・§10.6: 非応動時の `dr_actual_reduction_kw` を `null` に訂正。<br>・付録 A: v2.4 での変更を追記。<br>・OpenAPI YAML: `Component` に `fuel_type` を追加、応答コード（403 / 404 / 429 / 503）を §11 の「全般」に合わせて補い、内訳の `s-frr` / `frr` / `rr` に 0 以外の制約を追加。<br>・表記の統一（`delta_kw: 0.0` など）|
| 11 | 全体の見直しによる追記・整理。<br>・**新しく定めた仕様（判定順）**: §9.4 にバリデーションの判定順を追加した（認証・権限 → `managed_by_vpp` → `Idempotency-Key` → `invalid_parameter` → `sku_not_marketable` → 指令項目の組み合わせ → `compound_breakdown_*` / `contracted_kw_*` → `not_supported` → DR 指示のチェック → `reverse_power_flow_forbidden` → `schedule_split_too_narrow`）。consumer 単機サイトへの `site_kw` 指令で `/baseline` が未登録の場合は `baseline_not_configured` を返す。<br>・**新しく定めた仕様（`fcr_capable: false` と `fcr_response_kw`）**: §9.4 / §10.4 / §11: `fcr_capable: false` のサイトで `sku: "compound"` に `fcr_response_kw` を指定した場合は 400 `fcr_response_kw_not_allowed`。<br>・**新しく定めた仕様（受電側の上限）**: §9.4: 連系点目標が `site_import_max_kw` を超える指令は、登録時には拒否せず、実行時にクリップする。<br>・**新しく定めた仕様（`/baseline`）**: §8.4 / §9.6.3 / §9.6.4 / §11: `POST /baseline` は全件を検証してから登録する（1 件でも不正なら全体を拒否）。同じリクエスト内の重複スロット、保管期間（過去 12 か月・未来 90 日）の外のスロット、ボディとパスの `ems_id` の不一致は 400 `invalid_parameter`。`GET /baseline` の保管期間外の 404 の `error_type` は `data_not_available`、`start_time` ≥ `end_time` は 400 `invalid_parameter`。<br>・**新しく定めた仕様（`/serviceplan` の `start_time`）**: §9.9: 30 分境界でない値は、その時刻を含む 30 分コマの開始時刻に切り捨てる。指定できる範囲は過去 30 日〜未来 90 日で、範囲外は 400 `invalid_parameter`（範囲の判定は、切り捨ての後の値で行う。このため、下限の近くの値は、切り捨てで範囲外（400）になることがある。§8.9 に範囲の表を追加）。<br>・**新しく定めた仕様（DR 履行量）**: §8.7 / §9.6.5 / §9.8: `dr_delivered_kwh` は、計測欠損とサイトの `status: 9` の時間帯を集計から除く（`import_kwh` などほかの量の「0 として集計」は変えない。`status: 9` はサイトの `status` で判定し、一部の component だけが停止している時間は除かない）。評価の単位は、UTC の 30 分コマとする（30 分コマごとに max(0, `/baseline` の登録値 × そのコマの中で DR 指示を実行した時間 − その時間の受電量) を計算して合計する。後勝ちの上書きや時間帯指定の DELETE で `schedule_id` が分かれても、同じコマの中の DR 指示の時間はまとめて 1 回計算する。DR がコマの一部だけにかかる場合は、実行した時間（h）を `baseline_kw` に掛ける。DELETE による打ち切りはその一例）。`interval_seconds` 省略時の値はコマ別の `data[]` の合計と一致し、`3600` / `86400` のレコードは含まれる 30 分コマの値の合計（`start_time` が 30 分境界でない取得では一致しないことがある。kWh は小数第 1 位に丸めるため、全 kWh フィールドで、省略時の値と `Σ data[]` は丸めの分だけずれることがある）。計測欠損の時間帯は、瞬時電力履歴でレコードが欠けている時間（1 秒単位）とし、除外の有無は `/measurements/active_power` で確認する（瞬時電力履歴の保管は 60 日なので、それより前の期間は確認できない）。実行時点（各 30 分スロットの開始時刻。DR の最初のスロットは DR の開始時刻）で `/baseline` が未登録のスロットは、受電量側も含めて集計から除く。consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`。`dr_active` を変えない指令）は、DR 履行量・回数・時間に含めない。`components.length ≥ 2` のサイトの DR 発動時間帯は、`negawatt-spot` の指令では、配分先を問わず、指令を実行した全期間、ほかの SKU の指令では、consumer component の `dr_active` が 1 の時間だけとする。<br>・**新しく定めた仕様（DR の回数・時間）**: §8.7 / §9.6.5 / §9.8 / §10.6: `dr_dispatched_count` は、取得期間内に実行した時間がある DR を数え、切れ目なく続く DR 指示は、`schedule_id` が分かれていても 1 回とする（前の DR 指示の `end_time` と次の DR 指示の `start_time` が同じ時刻なら連続。間に DR 指示でない時間があれば別の回。サイトの `status: 9` の時間、consumer 単機サイトの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）の時間、`components.length ≥ 2` のサイトの `negawatt-spot` 以外の SKU の指令で consumer component の `dr_active` が 0 の時間、`components.length ≥ 2` のサイトの `negawatt-spot` で全 component が `skipped_incompatible` の時間も、切れ目になる。DR の途中でサイトが `status: 9` になって復帰した場合と、1 つの指令の中で `dr_active` が 1 → 0 → 1 と変わった場合は 2 回）。`dr_total_dispatched_minutes` は、DR 指示を実行した時間を秒で合計し、60 で割って小数点以下を切り捨てる。どちらも、サイトの `status: 9` で実行されなかった DR とその時間を含めず、計測欠損の時間と `/baseline` が未登録の時間は、DR を実行していれば含める（§10.6 と図の表記もそろえた）。<br>・**新しく定めた仕様（ベースラインのロックの対象）**: §9.6.3 / §11: `baseline_locked_after_dr` の対象は、DR の実行が開始済みのスロットで、対象は実行した DR だけとし、consumer 単機サイトへの DR 指示（FCR だけの指令を含む）、`components.length ≥ 2` のサイトの、実行した `negawatt-spot` の指令（配分先を問わない）、`components.length ≥ 2` のサイトで consumer component に削減を配分したほかの SKU の指令とする。`delta_kw: 0.0` の指令（FCR を含む `compound` を除く。応動量 0 の指令で、DR 指示ではない）と、サイトの `status: 9` などで実行されなかった指令のスロットは、ロックしない。ロックの対象は DR 履行量の対象より広い（consumer 単機サイトの FCR だけの指令はロックするが、DR 履行量・回数・時間には含めない）。<br>・**新しく定めた仕様（冪等性）**: §2 / §5.1 / §9.4 / §9.6.3 / §11: `Idempotency-Key` で保存するのは成功した 200 のレスポンスだけとし、保存済みのレスポンスがないキー（それまでのリクエストがエラー（4xx / 5xx）だったキーを含む）の再送は、あらためて判定する。キーの先頭と末尾は空白以外とする（空白だけの値は不可）。形式の検証（400 `invalid_parameter`）は、判定順の 3 段目の照合の前に行う。「同一リクエスト本文」は、JSON として解釈した値で比較する（キーの順序・空白の違いは同じとみなす。数値は値として比較し、`1500` と `1500.0` は同じ。リクエストの表で「`null` は未指定と同じ扱い」としている項目（`sku` / `compound_breakdown` / `contracted_kw`）は、`null` と省略を同じ内容とみなす。既定値のある項目（`baseline_kw` の省略 = 0）の省略と、既定値の明示（`0.0`）も、同じ内容とみなす）。同じキーのリクエストを処理している間に届いた同じキーのリクエストは、409 `idempotency_conflict` を返す（§9.4 と §9.6.3 の判定順の 3 段目にも記載）。<br>・**新しく定めた仕様（DELETE と `/baseline` の判定順）**: §9.5.3 に DELETE の判定順（認証・権限 → `managed_by_vpp` → `invalid_parameter` → `schedule_not_found` → `schedule_not_deletable`）、§9.6.3 に `POST /baseline` の判定順（認証・権限 → `baseline_not_applicable` → `Idempotency-Key` → リクエスト全体の形式（`invalid_parameter` / `baseline_bulk_too_large`。空配列は `invalid_parameter`）→ 各要素を配列の順に `baseline_unaligned` → `invalid_parameter` → `baseline_out_of_range` → `baseline_locked_after_dr`）を追加した。`POST /baseline` の 4 段目（リクエスト全体の形式）は、記載した順（`invalid_parameter` → `baseline_bulk_too_large`）に判定する。§11 の末尾の注記に、3 つの判定順へのリンクをそろえた。<br>・**新しく定めた仕様（可用電力）**: §8.6 / §9.2: サイト全体の `import_power_available` / `export_power_available` は、component の可用電力の合計を連系点の上限（`site_import_max_kw` / `site_export_max_kw`）で頭打ちにした値（単機サイトでも連系点の上限で頭打ちにする。`status: 9` の component は合計に含めない）。可用エネルギー（`import_energy_available` / `export_energy_available`）のサイト全体の値は、battery component の合計（`status: 9` の component は合計に含めない）。<br>・**新しく定めた仕様（`actual_frequency`）**: §8.6 / §9.7 / OpenAPI YAML: 周波数を計測していないサイトと、取得できなかった時刻では `null` を返す（型は `number\|null`。OpenAPI YAML は nullable とした）。<br>・**新しく定めた仕様（その他）**: §9.5.2: `start_time_from` が `start_time_to` より後の場合は 400 `invalid_parameter`。<br>・**追記**: §9.4 に `POST /control/active_power` のレスポンスの項目表を追加。§9.5.2 / §9.6.3 / §9.6.4 / §9.7 / §9.8 / §9.9 のレスポンス表に型の列とトップレベル項目の表を追加し（§9.7 は型と単位を分離）、§9.5.3 の DELETE のレスポンス表に `ems_id` / `message` / `timestamp` を追加。§8.1: `baseline_kw` の省略時は 0。§8.3.1: 時系列ポイント数の上限（44,640 件、410 `data_points_exceeded`）と `period_too_long`。§8.4: `/baseline` の保管期間と GET の最大 7 日。§8.5: `fuel_type`。§8.7 / §9.8: `dr_dispatched_count` / `dr_total_dispatched_minutes` はレスポンスのトップレベルだけに返し、`dr_dispatched_count` は `delta_kw: 0.0` の指令を数えない。§9.2 / §9.7: `dispatched_delta_kw` は `status: 9` の間 `null`。§9.7: 達成度を算出しない条件（§9.2 と同じ）。§9.8: `components[]` 内の generator の `export_kwh` は発電量であること。§10.2: generator の `baseline_kw`。§10.7: FIT 区分の generator 単機サイトと VPP に登録中の EMS への指令のエラー。§11: HTTP コード表の 404 にスケジュールの DELETE、410 に `/baseline` GET と `data_points_exceeded` を追加。§9.1: `/auth/refresh` のエラーに 503 を追加（OpenAPI YAML にも追加）。OpenAPI YAML: 応答値の範囲（`current_kw`、可用電力・可用エネルギー、`dr_target_reduction_kw`、`irradiance_w_m2`、`actual_frequency`）を §8.6 に合わせて追加し、常に返す数値（`POST /control/active_power` のレスポンスとスケジュール要素の `baseline_kw`、瞬時電力履歴のサイトレベルの `current_kw` / `baseline_kw`）を required に追加、`StatusResponse` の required と properties を 1 つのスキーマにまとめた（受理する JSON は変わらない）。<br>・**訂正**: §3.3: サイト分類表の `compound` の列を需給調整の列に合わせ、単独需要家の JEPX の列を「✗」に訂正。§7.3: hydro の `frr` に「調整可能型」を注記。§7.4: 内数の例のリソース能力の行を、蓄電池の例に訂正（出力変化速度の記述は、一次の約定量と合わないため外した）。§9.2: 計測値だけが古い場合の `status` は 0 であることを明確化し、使っていない凡例を削除、`/status` の `dr_active` の型を `integer\|null` に訂正。§9.3: 構造例の `site_import_max_kw` を 2000.0 に訂正。§9.5.1: 表の「同一期間」を「期間が重なる」に訂正。§9.5.2: スケジュールの `baseline_kw` の説明を「指令のベースライン電力」に訂正。§9.8: 「最小 60 秒間隔で集計」を「最小取得期間 60 秒」に、`balancing_responsible` をサイトのフラグとして記述するよう訂正。§9.9: 適用列に残っていた component 指定の指令の記述を削除。§10.2: 「開始時刻に自動配信」を「開始時刻に自動実行」に訂正。§10.8: 図の「深夜」を「夜間」に訂正。§10.5: 商品別の表の `rr` / `rr-fit` の対応リソースを §7.3 に合わせ、hydro を「調整可能型 hydro」に訂正。<br>・**用語・表記**: 「GC 型」「GC 指令」を「指令型（TSO の指令に従って出力を変える商品）」「TSO の指令」に統一（§7.4 / §9.5.1 / §10.1 / §10.5）。SKU の表記（`jepx-da` など小文字）、`delta_kw: 500.0`、「EMS制御装置」「EMS運用担当」「EMS運用台帳」、節参照のリンクを統一。段落の直後に続く箇条書きの前に空行を入れた（表示の崩れの防止）。<br>・**整理**: §7 / §7.4 / §9.4 / §9.5.3 / §9.6.5 / §10.5 / §12 の長い段落を箇条書きに分けた（内容は変えていない）。<br>・**全量レビューによる追記・訂正**: §1: 本 API の位置づけ（アグリゲーター向けの API で、主な用途は、アグリゲーターからの指令の受け渡し（需給調整市場の指令値、JEPX の約定に基づく充放電・発電の計画、DR 指示）、需給調整市場の約定量の受け渡し、アセスメント・精算に必要な実績の提供。TSO からアグリゲーターや設備への指令の伝達方法は範囲外）を追記。§7.4 / §9.4 / §11: 一次と FCR 以外の 1 商品だけの複合で内訳を渡す場合は、`fcr_response_kw` キーも含めることを明記（含めないとキー数が 1 になり、400 `compound_breakdown_invalid_key`）。§9.4: 判定順の 4 段目に、`compound_breakdown` がオブジェクトでない場合と、値の型・範囲・小数の桁の不正は 400 `invalid_parameter` であることを明記。§9.4 / §10.5 / §11: クールダウンは、新しい DR 指示と切れ目なく続く既存の DR 指示（前の `end_time` と次の `start_time` が同じ時刻）とは間隔を比較しない。§8.7 / §9.6.5 / §9.8 / §10.6: 回数の切れ目に、`components.length ≥ 2` のサイトの `negawatt-spot` で全 component が `skipped_incompatible` の時間を追記（DR 発動時間帯の定義で除いていたもの）。§9.7 / OpenAPI YAML: サイトの値はあるが、一部の component だけ計測欠損の場合は、その component の `current_kw` / `delta_kw` を `null` で返す（サイトレベルの `current_kw` / `delta_kw` は number）。§3.5 / §9.3 / §9.8: `balancing_responsible` は、FIP の電源と、計画値同時同量の責任を負う non_subsidized の電源で `true`（non_subsidized は契約による）にそろえた。§9.8: 抑制量の式の `actual_kw` の定義を訂正（絶対値を二重に取らない）。§11: `precondition_missing` は予約（現行版ではどの API も返さない）、`not_supported` の HTTP コードを 400 / 404 から 400 に訂正。§9.1: `/auth/refresh` の 403 の説明を訂正。§9.6.3 / 付録 B: `POST /baseline` のレスポンスの例に `method_note` を追加。§3.3: サイト分類表の注記に、現行の需給調整市場の商品の ΔkW は上げ方向だけであることを追記。§7.3: hydro の `rr` / `rr-fit` に「調整可能型」を注記。§10.1: `compound` の応動方式を「FCR は自動応動、`frr` / `rr` は指令型、`s-frr` は LFC 型」に訂正。§10.8: 図の需給調整市場の商品の時間帯を 3 時間ブロックに訂正。OpenAPI YAML: 422 のレスポンス名を `PreconditionFailed` から `UnprocessableEntity` に改名、`CompoundBreakdown` の `additionalProperties` を `false` に変更（受理する JSON は変わらない）、レスポンスの `interval_seconds` に enum を追加。<br>・**全量レビューによる追記・訂正（2）**: §9.5.3: 時間帯指定の DELETE の `end_time` の上限を、現在時刻 + 90 日 から 現在時刻 + 90 日 + 24 時間 に広げた。§9.6.4: `GET /baseline` の未来側（現在時刻 + 90 日 より後）は、200 で空配列を返す。§9.4 / §8.7 / §9.8 / §10.5 / §11: クールダウンの判定は、スケジュールの時刻だけで行う（FCR だけの指令（consumer 単機サイトでは DR 指示として扱う）も、DR 指示として連続に含める。§9.6.5 の回数の数え方での切れ目（`status: 9`、FCR だけの指令の時間など）は、判定には使わない。`components.length ≥ 2` のサイトで consumer component への配分条件として扱うクールダウンも同じ）。§9.4: 冪等性の本文の比較で、`sku` も `null` と省略を同じ内容とみなし、既定値のある項目（`baseline_kw` の省略 = 0）の省略と既定値の明示（`0.0`）も同じ内容とみなす。§9.4: 判定順の 4 段目に、トップレベルの `fcr_response_kw` の型の不正と範囲外（±999999.9 の外）は 0 以下の値でも 4 段目で判定すること、`compound_breakdown` の値の型・範囲・桁はキーの種類を問わず 4 段目で判定することを追記。§8.2 / §9.5.3: VPP API から届く取り消しの形を整理し（クライアントの DELETE に伴うものは VPP API の受付時刻+1分を分単位に切り上げた時刻、上書き・実行時の再評価・POST 時の配信失敗に伴うものは VPP が決めた時刻を `start_time` に指定した時間帯指定の DELETE）、配信時点を分単位に切り上げた時刻は、配信時点が分の境界ちょうどの場合はその翌分とした。§9.5.3 / §11: 409 `schedule_not_deletable` の対象に、実行中で、残りが取り消しの時刻に満たないスケジュールを含むことを明記（条件は変えていない）。§9.6.3: `components.length ≥ 2` のサイトでは、FCR を含む `compound` の `delta_kw: 0.0` の指令もロックしない（consumer component への削減の配分がないため）。§7.4 / §8.1: 暫定スケジュール（`delta_kw: 0.0`）で約定量を省略すると、約定量は 0（FCR を含む `compound` は `fcr_response_kw`）とみなされ、EMS は指令型の商品の分の容量を維持しないことを追記。§1 / §7 / §12 / 付録 A: `delta_kw` が約定量ではなく指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値）であるのは需給調整市場の SKU（`s-frr` / `frr` / `rr` / `rr-fit` / `compound`）の場合であることを明確化（JEPX・DR の SKU では計画・指示そのものを登録する）。§3.1: 予測投函型 SKU の登録方法の説明を §10.2 に合わせた。§3.3: サイト分類表の完全自家消費型と工場+蓄電の需給調整の欄を「✓」にそろえ、逆潮流不可サイトの買い約定に基づく充電・受電の計画は `sku: null`（運用指令）で登録することを追記。§4.2 / §9.4: `dispatched_delta_kw` の「0」の表記を `0.0` に統一。§9.2: 将来枠のブロックの返却条件のフラグの置き場所（`site_capability`）を訂正。§9.6.1: consumer 単機サイトでは、アグリゲーターが TSO に提出する基準値計画と同じ値を `/baseline` に登録する、という記述に訂正。§10.1: `compound` の上書きの条件に、アグリゲーターが `s-frr` の分を含む指令値を渡す場合を追記。§10.5: 商品別の表の `s-frr` の hydro を「条件付きで hydro（§7.3）」に訂正。§10.6: `dr_active` の表に、約定時間内・指令量 0（暫定スケジュール `delta_kw: 0.0` の実行中）の行を追加。OpenAPI YAML: 瞬時電力履歴のサイトレベルの `delta_kw`、電力量履歴の `import_kwh` / `export_kwh`、`GET /baseline` の `registered_at` を required に追加。`CompoundBreakdown` に `s-frr` / `frr` / `rr` が互いに同符号である制約を追加し、`ControlActivePowerRequest` で廃止済みの `duration_minutes` / `component_id` と、`site_kw` と `delta_kw` の同時指定をスキーマでも拒否する（いずれも本文で 400 としている指定で、API の動作は変わらない）。<br>・**全量レビューによる追記・訂正（3）**: §9.4: 冪等性の表に、保存済みの成功（200）のレスポンスがあるキーの再送でも、再送の時点で当該 EMS が VPP に登録中なら 409 `managed_by_vpp` を返すことを追記（判定順の 2 段目が 3 段目より先のため。判定順は変えていない）。§9.1: `/auth/refresh` のエラー表に `error_type` を併記し、403（トークンは有効だが、契約・利用権限が停止中）と 498（トークンの期限切れ・無効化）の違いを明記。レスポンスの表に必須の列を追加（`expires_at` は任意。OpenAPI YAML と一致させた）。§9.2 / §9.7: `components.length ≥ 2` のサイトでは、サイトレベルの `soc` を返さず（キーを省略）、`components[]` の battery component 内に返すことを明記。§9.2: サイトレベルの `active_power` ブロックと、その `baseline_kw` / `fcr_active` は必ず返す。将来実装イメージのサンプルの `dispatched_delta_kvar` を定義に合わせて `null` に訂正。§9.3: `site_capability` の 6 項目、`site_constraints` の 4 項目、各 component の `fcr_capable` は必ず返す。§8.7 / §9.8: `components.length ≥ 2` のサイトでは、制度別の送電量（`fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh`）と理由別の抑制量（`fit_curtailed_kwh` / `non_firm_curtailed_kwh` / `manual_curtailed_kwh`）を `components[]` 内 generator component に格納し、`imbalance_kwh` はサイトレベルと generator component の両方に返すことを明記。§10.5: 指令量を 0 とみなす時間帯の (a) を明確化（提供期間の開始から、その後の最初の指令の到達時刻まで。指令が一度も行われなければ提供期間の全体）。OpenAPI YAML: リクエストの時刻（`ControlActivePowerRequest`、`POST /baseline` の各要素、履歴 API のリクエスト、クエリパラメータ）に末尾 `Z` の `pattern` を追加（§5.1 の「全て UTC、末尾 `Z` 必須」）。レスポンスの `contracted_kw` に 0 以外の制約、`/baseline` の `baseline_kw`・`min_output_kw`・`max_dr_reduction_kw` / `min_dr_reduction_kw` に `maximum: 999999.9` を追加。`/specifications` の上記の項目と、`/status/details` のサイトレベルの `active_power`（`baseline_kw` / `fcr_active`）を required に追加 |

---

### v2.3 (2026-11-23)

`type: "immediate"`（即座指示）と `component_id` 指定の指令（コンポーネント指定制御）の廃止（VPP API v1.5 と同時改版）。有効電力指令を schedule に、`components.length ≥ 2` のサイトの指令をサイトレベル制御に一本化します。`components.length ≥ 2` のサイトの `negawatt-spot` では battery による負荷補填を可能とし、DR 履行量を連系点で評価するよう変更します（非互換）。スケジュール重複の後勝ちルールは SKU を問わず適用し、異なる市場応札 SKU の指令の併存を廃止します（非互換）。指令の取り消しは DELETE に一本化し、実行中のスケジュールの打ち切りと時間帯指定の取り消しを追加します（非互換）。VPP に登録中の EMS への直接の指令・取り消しは 409 `managed_by_vpp` で拒否します（非互換）。`fcr_response_kw` は 0 より大きい値のみとします（非互換。`delta_kw: 0.0` は応動量 0 の指令として受け付けます）。あわせて、記載の誤り・不整合・不明確な点を修正します。

明確化のうち、エラー条件の変更（#8 / #9 / #11 / #21 / #23 / #27 / #29 / #40 / #47 / #52 / #53）、OpenAPI YAML のスキーマの構造の変更（#14）、値が `null` のレスポンス項目のキーの省略（#24）、`affected_schedules` の省略（#45）、複数 component のサイトの `baseline_kwh` の符号（#54）、generator 単機サイトの `import_power_available`・consumer 単機サイトの `export_power_available` の省略（#58）は、v2.2 に準拠したクライアントの一部のリクエストやレスポンスの解析に影響する場合があります。指令終了後の動作の変更（#7）は、指令終了後のリソースの運転に影響します。

#### 非互換変更（v2.2 → v2.3）

| # | 変更 | 影響 |
|---|------|------|
| 1 | §9.4 / §11 / OpenAPI YAML: `type: "immediate"`（即座指示）と `duration_minutes` を**廃止**。指定時は 400 `invalid_parameter`。`type` は `"schedule"` のみ、`start_time` / `end_time` は常に必須。POST レスポンス（OpenAPI YAML）の `control_type` は `"schedule"` 固定、`duration_minutes` は返却しない。out of service 中の即座指示に対する 503 も廃止 | **クライアント修正必要**（immediate を使用していた場合は schedule へ移行）|
| 2 | §9.4 / §9.5.2 / OpenAPI YAML: `component_id` 指定の指令（コンポーネント指定制御）を**廃止**。指定時は 400 `invalid_parameter`。`components.length ≥ 2` のサイトへの指令はすべてサイトレベル制御（`delta_kw` / `site_kw` / `fcr_response_kw`）となり、各 component への配分は EMS が行う（配分結果 `dispatched_components[]` は、従来の `site_kw` 指令に限らず `components.length ≥ 2` のサイトへのすべての指令で返却）。`GET /control/active_power/schedules` の `scope` は `site` 固定、`component_id` / `component_type` は返却しない（§9.5.2）| **クライアント修正必要**（component 指定の指令を使用していた場合はサイトレベルの指令へ移行）|
| 3 | 冒頭 / §1（組み合わせる VPP API の版を v1.5 に更新）/ §4.2 / §6 / §8.1 / §9.4 / §9.5.1 / §9.9 / §10 / §11 / 付録 A.2 / A.3 / B.4 / B.4.4 / B.5.4: 即座指示・component 指定の指令の廃止に合わせて記載を更新（API 一覧・パラメータ範囲・status 別動作（不要になった `type` 列の削除を含む）・エラーコード、`/serviceplan` はサイトレベルの指令値を返し component ごとの配分予定は返さない、§9.5.1 に重複判定の単位（サイト単位）を明記）。付録 B.4 の注記を更新し、B.4.4（component 指定の指令）を `delta_kw` によるサイトレベル指令に、B.5.4 を site のみに差し替え | 追随 |
| 4 | §7 / §8.1 / §8.4 / §8.7 / §9.2 / §9.4 / §9.5.2 / §9.5.3 / §9.6 / §9.8 / §9.9 / §10.6 / §11 / OpenAPI YAML / 付録 A.3 / B.4.9 / B.5.4 / B.8: `components.length ≥ 2` のサイトへの `negawatt-spot` の指令は、consumer component に加えて battery component（放電による負荷補填。逆潮流させない）にも配分するよう変更。DR 履行量（`dr_delivered_kwh`）は連系点で評価し（battery の放電で受電が減った分を含む）、`components.length ≥ 2` のサイトではサイトレベルで返す（`components[]` 内の consumer component の `dr_delivered_kwh`・`baseline_kwh` は返さない）。あわせて `/baseline` の登録値を連系点の受電の基準値とし（consumer 単機サイトでは意味は従来と同じ。上限は `contract_kw` から `site_import_max_kw` に変更）、`negawatt-spot` の指令ではリクエストの `baseline_kw` を無視して各スロットの `/baseline` の登録値を連系点の基準とする（`/status` 等の `baseline_kw` もこの指令の実行中は `/baseline` の登録値。登録時の逆潮流規制・送電上限の判定は行わない）。削減量の上限は consumer component の `max_dr_reduction_kw` と battery の放電可能量の合計、最小削減量・最小継続時間・クールダウンは consumer component の DR 仕様で判定する。スケジュールとレスポンスの `baseline_kw` は開始時刻を含むスロットの POST 時点の登録値（未登録なら 0）とする。DR 仕様を満たせない場合と `/baseline` が未登録のスロットでは battery にも配分しない。取り消しは DELETE で行う（#61）。付録 B.4.9 に配分の例を追加 | `components.length ≥ 2` のサイトで DR を行う場合は修正が必要（`/baseline` に連系点の値を登録し、`dr_delivered_kwh` をサイトレベルから取得）|
| 60 | §4.2 / §7.2 / §7.4 / §9.2 / §9.4 / §9.5.1 / §9.5.3 / §9.6.1 / §9.7 / §9.9 / §10.2 / §10.3 / §10.4 / §10.5 / §10.8 / §11 / OpenAPI YAML: スケジュール重複の後勝ちルールを **SKU を問わず**（`sku: null` を含む）適用するよう変更（v2.2 までは異なる市場応札 SKU 同士は別 `schedule_id` で併存）。同じ時刻に実行される指令は 1 つだけとなり、1 サイトで同じ時間帯に複数の約定（`compound` と単独 SKU、`rr` と `frr`、`fcr` と `jepx-da` 等）の指令を並行して実行することはできない（FCR は `baseline_kw` にほかの運転計画を含めて指定できる）。`schedule_id` の継承は同一 SKU（`jepx-da` ⇄ `jepx-ttv` を含む）かつ時間帯の完全一致時のみで、異なる SKU の完全一致は `deleted` + `created`。これに伴い、並行時の代表のスケジュール・指令値の合計・`site_kw` 指令の併存制限・並行する SKU の一部の取り消しの記載を削除し、`dr_duplicate_dispatch`（409）は返さない（error_type から削除）| **クライアント修正必要**（同じ時間帯に異なる SKU の指令を登録すると、後の登録が先の指令を上書きする）|
| 61 | §6 / §8 / §8.7 / §9.4 / §9.5.1 / §9.5.2 / §9.5.3 / §9.6.5 / §9.8 / §9.9 / §10.5 / §10.7 / §11 / OpenAPI YAML / 付録 A.2 / B.4.7 / B.5.6〜B.5.9: 指令の取り消しを DELETE に一本化。`DELETE /control/active_power/schedules` を実行中のスケジュールにも適用し、取り消しの時刻（受付時刻+1分を分単位に切り上げた時刻）で打ち切る（`end_time` を短縮、`schedule_id` は継承。v2.2 までは実行中・開始 1 分前以内は 409）。時間帯指定（`start_time` / `end_time`）の DELETE を追加し、時間帯にかかるスケジュールを SKU を問わずまとめて削除・短縮・分割する。DELETE のレスポンスに `affected_schedules`、スケジュールの各要素に `cancelled_at`（打ち切られたスケジュールの取り消しの受付時刻）を追加。`schedule_not_deletable`（409）は、取り消していないスケジュールが取り消しの時刻までに終了する場合（完了済みを含む）だけに返す。取り消した時間帯は指令なし（自律運転）となり、待機指令（`baseline_kw` を目標に運転）とは区別する。取り消しは SKU・サイトの種類を問わず同じ方法（consumer 単機サイトの DR 指示、`components.length ≥ 2` のサイトの `negawatt-spot` を含む）。付録 B.4.7 を待機指令への切り替えの例に改め、B.5.6〜B.5.9 を DELETE の例（未実行の削除、時間帯指定による実行中の指令の取り消し、エラー、取り消し後の一覧）に差し替え。取り消してから 24 時間以内の `schedule_id` 指定の再送は 200（`affected_schedules` は空配列）。実行済みの部分（完了済み・打ち切り済みのスケジュール）は削除できず、履歴として残る（それらへの DELETE は 409）。時刻・パラメータの組み合わせの不正は 400 `invalid_parameter`。打ち切った DR は短縮後の `end_time` まで集計し、1 回と数える（§8.7 / §9.6.5 / §9.8）。VPP API から配信される取り消しには取り消しの時刻の下限を適用せず、VPP が指定した時刻から取り消す | 実行中のスケジュールの DELETE が 409 から 200（打ち切り）に変わる。待機指令の上書きで指令を止めていた場合は引き続き動作するが、その間は待機（`baseline_kw` を保持）であり、自律運転に戻すには DELETE を使う |
| 62 | §1 / §9.4 / §9.5.3 / §11 / OpenAPI YAML: VPP API のメンバーとして登録中の EMS への直接の `POST /control/active_power` と `DELETE /control/active_power/schedules` を 409 `managed_by_vpp`（新設）で拒否（VPP で登録するスケジュールと直接登録するスケジュールは併存できない。VPP API から配信される指令・取り消しだけを受け付ける。v2.2 までは直接の指令が VPP 配信済みのスケジュールを後勝ちで上書きした）。参照系、`/baseline` の登録・取得、`/specifications` の参照は従来どおり直接呼び出せる。VPP へのメンバー登録の時点で残っている未完了のスケジュールは VPP が取り消す（VPP API v1.5）| **クライアント修正必要**（VPP 配下の EMS へ本 API で直接指令していた場合は、VPP API 経由に変更）|
| 63 | §4.2 / §7.2 / §7.4 / §8.1 / §9.2.2 / §9.4 / §9.5.2 / §9.6.5 / §10.4 / §10.5 / §11 / OpenAPI YAML / 付録 A.2 / A.3 / B.4.1: `fcr_response_kw` は 0 より大きい値のみとし、0 以下は 400 `fcr_response_kw_must_be_positive`（`compound` で指定する場合も同じ。`compound_breakdown.fcr_response_kw` の 0 以下は `compound_breakdown_sign_mismatch`。v2.2 までは負値のみエラー）。`delta_kw` の値が 0.0 であることを理由にはエラーにせず、応動量 0 の指令として扱う（期間中は `baseline_kw` を目標に運転、`active_sku` は指令の `sku`、`dispatched_delta_kw` は 0。DR 指示とはみなさず、consumer 単機サイトでも `dr_reduction_below_minimum` にしない。consumer を含むサイトでは実行中も `dr_active` は 0。値が 0.0 であること以外のバリデーションは通常どおり適用し、FCR を含む `compound` では指定できない）。GC の最終指令量が 0 の時間帯は `delta_kw: 0.0` で登録する（§10.5）。指令の取り消しは DELETE で行う（#61）| **クライアント修正必要**（`fcr_response_kw: 0.0` を指定していた場合。取り消しは DELETE に変更）|

#### 追加

| # | 変更 | 影響 |
|---|------|------|
| 5 | §9.4 / OpenAPI YAML / 付録 B.4.8: `dispatched_components[]` に `fcr_response_kw`（FCR 応動可能量の配分）を追加し、`delta_kw` は FCR 指令時に `null` とする。付録 B.4.8 に `components.length ≥ 2` のサイトへの FCR 指令の配分例を追加 | 追加 |

#### 明確化

| # | 変更 |
|---|------|
| 6 | §9.4 / §9.5.1: 実行中の指令を止める方法を §9.4 から参照（取り消しは DELETE、#61）。§9.5.1 の実行中のスケジュールへの上書きで残る部分の説明を「新規 `start_time` までの部分（実行済みの実績を含む）」に修正 |
| 7 | §9.4 / §10.7: 「即座指示の `duration_minutes` 終了後の挙動」を「指令終了後の挙動」に改め、スケジュールの実行が終わると（`end_time` 到達）、その時刻から実行されるスケジュールがなければ指令なし（EMS 制御装置の自律運転）に移行し、あればそれに従うことを明記。指令終了後・スケジュール未登録時の動作を「ベースライン電力で運転」から「指令なし（自律運転）」に修正し、generator の移行先を発電抑制の指令の解除による自律運転（PV・風力などの変動電源は自然出力。TSO 由来の出力制御は継続）と明記。§10.7 の「暗黙的な待機」を「指令なし（待機指令とは異なる）」に改め、その間の `baseline_kw` は 0（consumer 単機サイトは `/baseline` の登録値）と明記 |
| 8 | §9.4 / §11: DR の最小継続時間チェック（`dr_duration_below_minimum`）は `end_time - start_time` で、新規登録時のみ判定することを明記 |
| 9 | §8.8 / §9.4 / §9.6 / §10.4 / §11 / 付録 A.3 / B.4.4: 「DR 指示」の定義（consumer 単機サイトへの、待機指令と `delta_kw: 0.0` の指令を除く指令、`site_kw` 指令での削減量の評価方法）を追記。待機指令（`sku: null` かつ `delta_kw: 0`）と `delta_kw: 0.0` の指令は DR 指示の追加バリデーション（`baseline_not_configured` を含む）の対象外とすることを明記。`dr_cooldown_active` は登録済みの DR スケジュールとの間隔で判定する（実行済み・未実行を問わず比較し、今回の POST で上書き・分割・削除される既存スケジュール（分割で残る部分を含む）とは比較しない）ことを明記し、§11 の DR 系エラーにこの除外条件を注記。`components.length ≥ 2` のサイトでは、DR 指示の追加バリデーションを登録時に適用せず、実行時に DR 仕様を満たす範囲でのみ consumer component に配分すること（満たせない場合は `skipped_incompatible`、`negawatt-spot` 等で全 component が `skipped_incompatible` となりうること）、登録時点の `dispatched_components` は `/baseline` の登録状況を考慮しないことを明記。§8.8 の `skipped_incompatible` の説明を拡張し、配分量 0 kW の component（`delta_kw: 0.0`。FCR は `fcr_response_kw: 0.0`）は `pending` であることを明記。§10.4 に、consumer 単機サイトへの FCR 指令にも DR 指示のチェックがかかることを明記 |
| 10 | §4.2 / §9.2.1 / §9.2.2 / §9.7: `dispatched_delta_kw` を「現在実行中のスケジュールから配信された指令Δ電力」と定義し直し、実行中のスケジュールがない時・FCR のみ実行中・`status: 9` の間に `null` となること、`site_kw` 指令・待機指令・`delta_kw: 0.0` の指令の場合の値を明記（§4.2）。返却元に `/measurements/active_power` を明記 |
| 11 | §4.2 / §8.1 / §9.4 / §11 / 付録 A.3 / OpenAPI YAML: `site_kw` は `delta_kw` の代わりに指定すること（同時指定不可、`sku: "fcr"` / `"compound"` では指定不可、単機サイトでも指定可だが冗長）を明記し（OpenAPI YAML の operation 説明・`site_kw` プロパティにも記載）、`delta_kw` の必須条件を「FCR 以外（`site_kw` 指定時を除く）」に修正。逆潮流規制の判定対象を連系点目標（`site_kw`、または `baseline_kw + delta_kw`）に修正。`start_time` / `end_time` が 1 分単位であることを明記 |
| 12 | §9.4 / OpenAPI YAML: サイトレベルの目標を各 component の能力で出し切れない場合は、登録時に拒否せず実行時に出せる範囲までクリップし、不足分は補わないことを明記。`delta_kw` / `site_kw` の指令の場合、不足は `/status` の `dispatched_delta_kw` と実測 `delta_kw` の差で確認。`dispatched_components` は登録時点の予定値であることを明記 |
| 13 | §10.7: 運用指令の「主な用途」の表を整理（放電指令の例の表現を修正し、一時的な手動オーバーライドの行を削除し、待機指令の動作を「Δ の指令を与えない（`baseline_kw` を目標に運転）」に訂正）|
| 14 | OpenAPI YAML: `Sku` スキーマで `null` を許容（本文 §10.7 の `sku: null` 運用指令・待機指令とスキーマを一致）。`ControlActivePowerResponse` の `schedule_id` / `start_time` / `end_time` を必須・非 null に修正（すべての指令がスケジュールのため）。`ControlActivePowerRequest` の `site_kw` に範囲を追加。`CompoundBreakdown` で `null` を許容（本文 §9.5.2 の「compound 以外は `null`」と一致）。「v2.2 では」の記載を「現行版では」に修正。`StatusDetailsResponse.last_dispatch_status` の enum に `null` を追加。`/status`・`/status/details` のスキーマを本文 §9.2 に合わせて修正（`/status` の `components` を削除、`/status/details` の `components` を `resource_state` 内へ移動、`active_power` 内の `active_sku` / `compound_breakdown` と、本文にない `resource_state.actual_frequency` / `SiteCapability.adjustable` を削除）。レスポンスの `site_kw` を `site_kw` 指令時のみ返却（単機サイトを含む）に修正。`StatusValues` の説明から component レベルでの使用の記載を削除 |
| 15 | 付録 B.4.5: 配分結果を §7.3 の SKU 対応（PV は `frr` 非対応）と目標値（-500 kW）に合わせて修正 |
| 16 | §9.5.1: 異なる SKU（`null` と市場応札 SKU を含む）の完全一致は `deleted` + `created` となること（`jepx-da` ⇄ `jepx-ttv` の完全一致は `schedule_id` を継承、§10.3 と一致）を明記 |
| 17 | §9.9: `site_kw` 指令のスロットでの非 null 項目、30 分スロットの途中で指令が切り替わる場合はスロット開始時点の予定を返すことを明記 |
| 18 | §9.5.2: `delta_kw` の説明で、`compound` 時の値を「合計容量」から「複合 ΔkW 約定量（FCR 以外の SKU の単方向 Δ の最大値）」に訂正（§7.4 と一致）。§1: VPP との差分フィールドから v1.1 で廃止済みの `dispatched_members[]` を削除 |
| 19 | 付録 B: B.5.1 のクエリパラメータ名を `start_time_from` / `start_time_to` に訂正。同じ ems_id・`schedule_id` のサンプル間の不一致を解消（B.5.5 の時間帯・`created_at`、B.5.2 / B.9.3 の SKU、B.9.1 のスロット時刻）。B.4.6 をほかのスケジュールと重ならない別の日付の例に変更。B.7 冒頭の要素数の上限を 44,640 件に訂正（§9.7 と一致） |
| 20 | §9.4 / §9.6 / §11 / 付録 A.3: `baseline_not_configured` の判定時点を `/control/active_power` の POST 時点に統一（`/baseline` は POST より前に登録する） |
| 21 | §9.4 / §11 / 付録 B.10.5: 逆潮流規制の節を「逆潮流規制・送電上限」とし、送電上限（`site_export_max_kw`）は `reverse_flow_allowed: true` のサイトにも適用することを明記。`sku_not_marketable` の HTTP ステータスを 400 に訂正。逆潮流不可サイトの典型例を §3.4 に合わせて訂正（付録 B.10.5 のエラー例の `details` も同様）|
| 22 | §9.4 / 付録 B.4.4: `components.length ≥ 2` のサイトの `baseline_kw` は連系点の基準値（consumer の需要分を含む）であり、consumer component を含むサイトでは指定を推奨することを明記 |
| 23 | §8.2 / §9.4 / §11 / OpenAPI YAML: `start_time` / `end_time` の範囲外・秒以下が 0 でない時刻は 400 `invalid_parameter` となること、リクエストの `compound_breakdown: null` は未指定と同じ扱いであることを明記 |
| 24 | §5.1 / §9.2: 値が `null` のレスポンス項目は、必須項目を除きキーごと省略されることがあることを明記（§9.2 の凡例「全」の説明も同様）|
| 25 | §8.1 / §9.4: 指令項目の適用欄を component 単位からサイト単位の表記に修正（`fcr_response_kw` は `site_capability.fcr_capable: true` のサイト） |
| 26 | §4.2 / §7.3 / §9.2 / §9.3 / §10.3 / §10.5 / §10.8 / 付録 B / OpenAPI YAML: 「v2.0 本仕様では」の記載を「現行版では」に修正。§10.3 / §10.5 / §10.8・YAML の operation 説明の後勝ちルールの記載を §9.5.1 に合わせて修正（`schedule_id` の継承は時間帯の完全一致時のみ）。§4.2 / §7.3 から §9.4 バリデーションへのリンク先を修正。§10.5 に、GC で確定した時間帯の外に残る暫定スケジュールの部分の取り消し方法を注記 |
| 27 | §8.1 / §9.2 / §9.4 / §9.6 / §10.4 / §11 / OpenAPI YAML: consumer 単機サイトではリクエストの `baseline_kw` を無視し、各 30 分スロットの `/baseline` 登録値を使うことを明記。`site_kw` の DR 指示の削減量は DR 開始時刻を含むスロットの登録値で評価すること、`sku: "fcr"` の指令には削減量のチェックを適用しないこと、2 スロット目以降が実行時点で未登録の場合は DR 履行評価で欠損として扱うことを明記。§9.2 / §9.6 の `baseline_kw` の返却値の説明を、`/baseline` の登録値を使うのは consumer 単機サイトに限ると訂正（§10.4 の consumer 単機サイトへの FCR 指令の説明も同様）。YAML の `ControlActivePowerRequest.baseline_kw` に説明（サイト全体の値、省略時は 0、consumer 単機サイトでは無視）を追加 |
| 28 | （#60 に統合。`site_kw` 指令の併存制限と、`fcr` と `compound` が並行する場合の FCR の応動量の記載は、後勝ちルールを SKU を問わず適用することにしたため削除）|
| 29 | §9.2.1 / §9.2.2 / §9.4 / §9.6.1: `status: 9` から `status: 0` に復帰した時点で実行期間中の指令は、残りの期間を実行することを明記。逆潮流規制・送電上限の判定に FCR の応動レンジは含めないことを明記。`status: 9` の間は実行期間中の指令を実行しないこと（実行中に `status: 9` になった場合を含む）、その間に POST した指令のレスポンスは `pending` であること、`active_sku` は `null`、`baseline_kw` は実行期間中のスケジュールの値であること（§9.2・§9.6.1 の返却値も同様）を明記 |
| 30 | §1 / §7.1 / §9.4 / 付録 A.2: 本 API の直接呼び出しの範囲（`/baseline` 登録・取得・`/specifications` 参照・スケジュール参照・保守診断）を VPP API・README・トップページと一致させ、この制限は VPP API を利用する場合であることを明記。VPP API 側に記載のない「応札量集計と最低応札量チェック」への参照を削除。付録 A.2 互換対応 #1 の `components[]` の追加先を `/status/details` の `resource_state` に訂正 |
| 31 | §9.9 / 付録 B.9: `/serviceplan` の `start_time` 省略時の起点を OpenAPI YAML と一致させた |
| 32 | OpenAPI YAML: `ComponentStatusDetails` に `status` を追加（本文・付録 B と一致） |
| 33 | §9.2.2 / 付録 B: 同じ ems_id・同じ時刻で両立しない状態のサンプルの時刻を変更（§9.2.2・B.2.10 の FCR 応動中と B.2.3 の DR 応動中を 14:30、B.2.12 の status 9 と B.4.6 を 11:30）。B.5.1 の一覧の `sch_001` を B.4.1 の FCR の指令（14:00〜16:00）に訂正し、`sch_002`（B.4.6）と `sch_003`（B.9.1 と一致）を追加。B.5.4 に `sch_032`（B.4.8）を追加。B.5.6 の削除対象を開始前の `sch_002` に変更。consumer 単機サイトの `active_sku` を `negawatt-spot` に訂正（B.2.3 / B.7.5）。B.7.2 の `interval_seconds` を 60 に訂正（v2.2 以降、300 は指定不可）。B.10.4 の見出しを「DR 指示の POST 時」に訂正 |
| 34 | §6 / §7.2 / §10.4: `active_sku` を `/status` で確認するとしていた記載を `/status/details` に訂正（並行時の代表のスケジュールの定義は #60 で削除）|
| 35 | §6 / §7.2 / §9.2.2 / §9.7 / §10.4: FCR を含む指令の実行中の判定を、`active_sku` ではなく `fcr_response_kw` が 0 より大きいことで行うよう修正（FCR を含む `compound` の実行中は `active_sku` が `"compound"` のため）。`fcr_response_kw` が非null となる条件を、FCR を含む指令の実行中に変更 |
| 36 | §9.5.1 / §9.5.2 / §10.3: `created_at` の扱い（ID 継承時は上書き時刻、分割で残った部分は元の値）を明記 |
| 37 | §9.2 / §9.4 / §9.5.2 / §9.7: consumer 単機サイトのスケジュールの `baseline_kw` は開始時刻を含む 30 分スロットの登録値（POST 時点の値で、当日調整後の `/status` の値と異なりうる）、未登録のスロットの `/status` の値は 0 であることを明記。`/measurements/active_power` の `components[]` 内の `baseline_kw` の意味を明記 |
| 38 | §8.8 / §9.2.2 / §9.4 / OpenAPI YAML: `dispatched` を「実行時刻を迎え実行対象となった」、`pending` を「登録済・実行時刻前」と定義し、`/control/active_power` のレスポンスは `pending` または `skipped_incompatible`（`status: 9` の間も `pending`）となること（結果は実行期間中に `/status/details` で確認すること）を明記。`last_dispatch_status` を「実行期間中のスケジュールの指令結果（なければ `null`）」と定義し、YAML の enum から `pending` を削除。`components.length ≥ 2` のサイトのサイトレベルの `last_dispatch_status`（1 つでも実行対象なら `dispatched`、全 component がスキップなら `skipped_incompatible`）と、`skipped_incompatible` の component の値（指令の項目は `0.0`（`site_kw` 指令では `delta_kw`、FCR を含む `compound` では両方）、それ以外は `null`）を明記 |
| 39 | §9.2.1 / §9.4 / §11: DR 期間の 2 スロット目以降の `/baseline` の未登録は `GET /baseline` で確認することを明記（`has_warning` の説明も同様）。§11 の `start_time` / `end_time` を 422（`baseline_not_configured`）でも返すことを明記 |
| 40 | §9.6 / §9.6.6 / §10.6 / §11 / 付録 B.6 / OpenAPI YAML: 当日調整の時期を「DR 開始 2 時間前〜開始まで」に訂正し、再 POST するのは 5〜2 時間前の 6 コマの実績で補正した DR 時間帯のスロットであることに訂正（付録 B.6.2 / B.6.3 の例も同様）。`baseline_locked_after_dr` の条件を、DR の完了後から、スロット単位の DR の実行開始後（DR の実行中を含む。consumer 単機サイトへの DR 指示、または consumer component に配分した DR）に変更し、DR 期間の 2 スロット目以降はそのスロットの開始時刻まで登録・修正できることを明記（B.6.5 の `details` も同様） |
| 41 | OpenAPI YAML: エラーオブジェクトの `details` を必須に追加（本文 §11 と一致） |
| 42 | 付録 B: スケジュール一覧・運転計画のサンプルに、状態サンプルで実行中の指令（B.2.1 の `sch_000`、B.2.2 の `sch_019`）を追加し、B.5.2〜B.5.5 の取得範囲を明記。スケジュールがないのに `baseline_kw` が 0 でなかった状態サンプルを訂正（B.2.7 の FIT-PV は指令の対象外のため `baseline_kw: 0`、B.2.9 / B.7.4 は待機指令の実行中の例に変更して時間帯の表現を訂正）。B.4.2 / B.5.3 / B.9.2 の発電所（`marketable` は `jepx-da` / `jepx-ttv`）の SKU を `rr-fit` から `jepx-ttv` に訂正。B.7.2 の注記の指令量の説明を訂正。B.2.2 / B.3.2 の発電所の定格出力・出力制御上限・`export_power_available` を、計画発電量・送電量と矛盾しない値に訂正。B.2.1 の注記の `last_dispatch_status` の位置と説明（実行期間中のスケジュールの指令結果）を訂正。B.5.5 が B.5.1 の一覧の抜粋であることを明記。B.4.3 のリクエストから、consumer 単機サイトでは無視される `baseline_kw` を削除し、その旨を注記。B.7.6 の component の `baseline_kw` をサイトの値に合わせ、サイトの `delta_kw` を追加。電力量履歴（B.8）の応答時刻を `end_time` より後に修正し、B.8.6 に DR の配分がなかった理由を注記。サンプルの時刻が UTC であることを冒頭に明記。B.9 冒頭に、一部のスロットのみ表示していることを注記 |
| 43 | §3.1 / §8.2 / §9.4 / §9.5.1 / OpenAPI YAML: FIP / non_subsidized の PV は `delta_kw`（正値）で出力を抑制できることを明記し、`adjustable: false` の表・図・応札可否の説明にも反映。`adjustable` は分類上の概念で API のフィールドではないことを注記。VPP API から配信されるスケジュールには `start_time` の下限（現在時刻+1分）を適用しないことを明記。配信時点で `start_time` を過ぎている場合は、分単位に切り上げた時刻から登録する（残りが 1 分未満なら登録しない）ことを明記（§9.4 / §9.5.1 / YAML にも注記） |
| 44 | §9.8: `grid_to_load_kwh` の関係式を `battery.from_grid_kwh` に訂正 |
| 45 | §9.5.1 / §9.7 / OpenAPI YAML: 既存スケジュールと重ならない POST では `affected_schedules` を省略することを明記（処理アルゴリズムの図も同様）。`/measurements/active_power` の `compound_breakdown` は、`compound` の指令の実行中（指定時）に返すことを明記 |
| 46 | §9.9: `scheduled_fcr_response_kw` が非 null となる条件を、FCR を含む指令が予定されているスロットに訂正。§9.9 の `baseline_kw` の説明をサイト全体の基準値に修正 |
| 47 | §3.1 / §3.3 / §3.4 / §9.4 / §11 / 付録 A.3: FIT 区分の generator 単機サイトへの `sku: null` の運用指令（待機指令を除く）は 400 `not_supported` とし（市場応札 SKU は `sku_not_marketable`）、待機指令は受け付けて通常の待機指令と同じく登録・表示することを明記（§3.1 の FIT の説明、§3.3 / §3.4 の FIT 電源の注記、付録 A.3 #7 も同様）|
| 48 | §4.2 / §6 / §9.4 / 付録 A.3: §4.2 の指令フィールドの表を単機サイト単位の表記に修正。§6 の `active_sku` を共通項目に移動。`baseline_kw` 省略時の影響（`site_kw` 指令の `dispatched_delta_kw`）を明確化。付録 A.3 #5 に `compound` の `fcr_response_kw` を追記 |
| 49 | 付録 B: 蓄電池（`a1b2…`）の SOC を可用電力量と整合する値に、可用電力を FCR 応動量（1,999 kW）以上に訂正（B.2.1 / B.2.10、§9.2.2 の例も同様）。B.7.1 の SOC の変化量、B.8.2 の `baseline_kwh`、B.8.5 の需要家の電力量・DR 履行量（B.2.3 / B.7.5 の削減実績と整合）・`baseline_kwh`（B.2.11 の未登録スロットと整合）を、ほかの値と整合する値に訂正し、B.8.5 に DR 履行量の集計範囲を注記。B.8.4 の運転パターンの説明を訂正。B.7.2 / B.7.5 の時系列が抜粋であることを明記。B.7.3 にサイトの `delta_kw` を追加。B.2.12 の SOC を B.2.1 の充電と整合する値に、B.3.6 の蓄電池の `rated_cap` を B.2.4 の可用電力量と整合する値に訂正。B.8.6〜B.8.9 の電力量を、設備規模・§9.8 の式・PCS の損失（battery の受電量 > 送電量）と整合する値に訂正し（B.8.6 / B.8.7 のサイトの `baseline_kwh` を含む）、B.8.8 に DR 履行量の集計範囲とサイトの `baseline_kwh` の前提を注記。B.5.5 の応答時刻を B.5.1 と一致させた。B.4.1 の注記の `fcr_response_kw` の表記、B.2.12 の `dispatched_delta_kw: null` の理由を訂正。B.2.6 / B.8.7 のサイトの想定を FIP-PV+蓄電（発電事業者連系）に訂正。B.3.6 の `effective_from` を応答時刻より前の日時に訂正 |
| 50 | §9.5.1: 「代表 schedule_id」を「主となる schedule_id」に変更 |
| 51 | §3.3 / §4.2: 上げ調整・下げ調整の向きを需給調整市場の定義（上げ = 発電増・需要減で `delta_kw` は負、下げ = 発電減・需要増で `delta_kw` は正）に統一（§3.3 の説明と §4.2 の約定例で向きが逆になっていたため）。§4.2 の約定例で、受電増の例のリソースを「consumer + battery のサイト」に修正 |
| 52 | §4.2 / §7 / §7.4 / §9.4 / §9.5.2 / §10.4 / §11 / OpenAPI YAML: `compound_breakdown` の内数ロジックの最大値の判定を、`s-frr` / `frr` / `rr` の絶対値の最大 = `\|delta_kw\|` で行う（`fcr_response_kw` は含めない）ことに訂正（`delta_kw` の定義と一致）。`fcr_response_kw` は `compound` では `\|delta_kw\|` 以下であることを明記し、§7.4 の内数の例で複合ΔkW約定量の計算から FCR を除外、FCR の応動レンジをトップレベルの `fcr_response_kw` で表記。§11 の `compound_breakdown_max_mismatch` に、`compound_breakdown.fcr_response_kw` とトップレベルの `fcr_response_kw` の不一致を、`compound_breakdown_value_exceeds_total` に `compound` でトップレベルの `fcr_response_kw` が `\|delta_kw\|` を超える場合を追記 |
| 53 | §3.1 / §4.2 / §9.4 / §11: consumer 単機サイトへの需要増の指令、`dr_capable: false` の consumer 単機サイトへの指令、変動電源（`pv` / `wind`）の generator 単機サイトへの増出力の指令（いずれも待機指令を除く）は 400 `not_supported` とし（`marketable` に含まれない市場応札 SKU は `sku_not_marketable` を優先）、§11 に `not_supported` となる場合を列挙。能力の不足は単機サイトでも登録時に拒否せず、実行時にクリップすることを明記 |
| 54 | §9.8 / OpenAPI YAML: `baseline_kwh` の定義を、consumer 単機サイトは CBL の積分、generator 単機サイトは計画発電量の積分（正値。揚水のポンプ運転のスロットは含めない）、`components.length ≥ 2` のサイトはサイトの `baseline_kw` の符号付きの積分と明記。インバランスの実発電量を送電量（ポンプ運転の受電を含めない）とし、`components.length ≥ 2` のサイトの計画発電量は EMS が generator component に配分した値とすることを明記 |
| 55 | §4.2 / §6 / §9.2 / §9.9: `fcr_response_kw` の返却元を `/status/details` に訂正。`/baseline` を DR 履行評価用と明記。`/status` の説明の「直近指令結果」を「実行期間中のスケジュールの指令結果」に訂正。`/serviceplan` の `baseline_kw` は、スケジュールがない（consumer 単機サイトでは `/baseline` が未登録の）スロットで 0 となることを明記 |
| 56 | §3.3 / §3.4 / §6 / §7.4 / §9.8: §3.3 の FIP 単独 PV の需給調整・`rr-fit` の応札可否を「✗」に訂正（§7.3 で `pv` は需給調整・`rr-fit` の対象外）。§3.4 の典型構成の数を 13 に訂正し、発電事業者連系の備考を「応札可能な SKU は `marketable` に従う」に訂正。§6 の電力量履歴の経路追跡フィールドの列挙の重複を解消し、`grid_to_load_kwh` / `consumption_kwh` を追加。§7.4 の商品区分跨ぎの例で、二次② の指令期間を 12:00-15:00 に訂正し、時刻図をこの時間帯に合わせて修正。§9.8 のサイトの送電量の式を全助成区分の表記に揃え、generator component の `to_battery_kwh` / `to_load_kwh` を経路追跡フィールドに訂正。§9.8 の助成区分の表の FIP の主な応札 SKU に、`pv` / `wind` は `jepx-da` / `jepx-ttv` のみであることを注記 |
| 57 | §9.2.1 / §9.5.1 / §11: `schedule_split_too_narrow` は、時刻が 1 分単位のため通常は発生しないことを明記（防御用に残す）。§9.2.1 の `dr_active` の説明を適用条件（consumer component を含むサイト）に合わせて訂正 |
| 58 | §3.1 / §3.3 / §4.1 / §8.6 / §9.2.1 / §9.2.2 / §9.3 / §9.7 / §9.8 / 付録 B: generator の送電のみ・常に負の記載に、揚水のポンプ運転時を除くことを注記。`import_power_available` は generator 単機サイト、`export_power_available` は consumer 単機サイトでは返却しないことを明記し、§8.6 の適用に consumer（上限 `contract_kw`）を追加。§9.2.2 / §9.7 の `fcr_response_kw` は `status: 9` の間 `null` であることを明記。§3.3 の凡例の「–」の意味を補い、完全自家消費型・単独需要家（DR）・工場+自家発電の `rr-fit` を「△」に訂正し、単独需要家（DR）の需給調整欄に fcr は高速応答 DR で双方向であることを補記。B.8.8 に `grid_to_load_kwh` と consumer の `consumption_kwh` を追加。付録 B の誤字を訂正 |
| 59 | §6 / §7.2 / §8.1 / §8.6 / §9.2.2 / §9.5.1 / §10.2 / §10.3 / §10.4 / §10.6 / 付録 B.4.2 / B.8.10: §10.2 の API 呼び出しまとめで SOC を確認する API を `GET /status/details` に訂正。§8.6 の見出しを `/status`・`/status/details`・`/measurements/active_power` の計測値の範囲に訂正し、§8.1 にあった `soc` の範囲を §8.6 に移動。§9.2.2 の達成度分析の対象から FCR を除外（FCR のみの実行中は `dispatched_delta_kw` が `null`）。§6 / §7.2 に `/measurements/active_power` が返す `compound_breakdown` を追記し、§7.2 で `/status/details` にも含まないことを明記。§9.5.1 の分割の例と §10.3 のシーケンス図の `schedule_id` を付録 B と重ならない値に変更。§10.2 / §10.4 / §10.6 のシーケンス図の表記（「待機」→「保持」）を修正。付録 B.8.10 に `pv-1` の計画発電量とその前提を注記。§10.2 に、PV・風力の単機サイトでは約定量（計画発電量）を `baseline_kw` で指定し、`delta_kw` は 0.0（抑制時は正値）とすることを注記（付録 B.4.2 の注記も同様。B.4.2 には、同じ時間帯に `jepx-da` のスケジュールを登録していない前提を注記）|

---

### v2.2 (2026-07-25)

`/measurements/energy` のレスポンス構造統一とコマ別時系列対応（VPP API v1.3 と同時改版）。目的: (a) `/measurements/active_power` と同じ「**常に `data[]` 返却**」の考え方への統一（履歴 2 API でレスポンスの読み方を揃える） (b) 30 分コマ単位の精算検証（インバランス明細確認・JEPX コマ別約定量との突合・FIP プレミアム対象量の 30 分区分算定）を、コマごとの繰り返し呼び出し（レートリミット 1000 回/h と衝突）なしで実現。

#### 非互換変更（v2.1 → v2.2）

| # | 変更 | 影響 |
|---|------|------|
| 1 | §9.8: レスポンスを**常に `data[]` 配列**に統一。v2.1 以前の「kWh 系フィールド・`components[]` の top-level 直接配置」を廃止し、`interval_seconds` 省略時は期間全体を 1 レコードとして `data[]` に格納（レコードの `start_time` / `end_time` = リクエスト指定値）。イベント系（`dr_dispatched_count` / `dr_total_dispatched_minutes`）と `timestamp`・識別子系のみ top-level | **クライアント修正必要**（kWh フィールドの参照パスが top-level → `data[0].*` に変更）|
| 2 | §9.7: `interval_seconds` の許容値を **`1` / `60` / `1800` / `3600` / `86400` の 5 値に離散化**（v2.1 以前は 1〜3600 の自由値。デフォルト 60 は不変）。`86400`（日次）を新規許容、それ以外の中間値（120・15 等）は 400 `invalid_parameter` | **クライアント修正必要**（5 値以外を指定していた場合）|

#### 追加

| # | 変更 | 影響 |
|---|------|------|
| 3 | §9.8: `interval_seconds`（`1800` / `3600` / `86400` の 3 値、任意）を追加。指定時は集計粒度ごとの複数レコード（各レコード = 集計区間 + kWh 系フィールド + `components[]`）。省略時（期間全体 1 レコード）と `Σ data[]` の集計整合性を保証 | 追加 |
| 4 | §6 / §8.3.1 / §8.3.2: API 一覧・パラメータ範囲仕様に `interval_seconds` の許容値と最大レコード数（energy 1,488 件）を追記、§9.7 / §8.1（VPP）の組み合わせ例を許容 5 値ベースに更新 | 追随 |
| 5 | 付録 B.8: 全サンプルを `data[]` 形式に更新、B.8.10 コマ別時系列取得サンプルを追加 | 追随 |

#### 訂正

| # | 変更 |
|---|------|
| 6 | §11: `error_type` 一覧に `invalid_parameter`（400）を追記（本文では従来から使用していたが一覧に記載漏れ。VPP API §9 とも整合）|

---

### v2.1 (2026-06-11)

VPP API v1.2 との整合性レビューに基づく修正。

| # | 変更 | 影響 |
|---|------|------|
| 1 | §9.5.1: `jepx-da` ⇄ `jepx-ttv` を**同一の kWh ディスパッチカテゴリ**として後勝ち上書き対象に変更（従来規則では異 SKU として併存となり、同一コマ二重ディスパッチの恐れがあったため）。§10.3 の注記も整合修正 | スケジュール重複挙動の変更 |
| 2 | §9.5.1: 実行中スケジュールへの上書き POST を可能と明記（DELETE の 409 制約とは独立、GC 指令の当日変更に対応）| 明確化 |
| 3 | §9.5.2: スケジュール取得範囲の未来側を 30 日 → **90 日** に拡大（登録可能範囲 §8.2 と一致）| 取得範囲拡大（非破壊）|
| 4 | §11: `data_not_available`（404）/ `period_too_long`（410）/ `data_points_exceeded`（410）を error_type 一覧に追加（履歴系 API、VPP API と同名）| 追加 |
| 5 | §8.8: `dispatch_status` に VPP API 独自の追加値が存在する旨を注記 | 注記 |
| 6 | §3.6: VPP `/status.members[]` で `measurement_point` が返却されるとの記述を訂正（VPP は静的属性を返却しない、`/specifications` で取得・キャッシュ）| 訂正 |
| 7 | §7.2: `active_sku` の文脈を「`/status`（consumer component を含むサイト）」→「`/status/details`（全種別）」に訂正（battery の FCR 応動中等でも返却されるため）| 訂正 |

---

### v2.0 (2026-05-12)

v1.x（蓄電所のみ対応）からの差分を以下に示す。v2.0 は破壊的変更を含む。

#### 主要変更点（概要）

| 項目 | v1.x | v2.0 |
|------|------|------|
| 対象リソース | 蓄電所のみ | 蓄電所 + 発電所 + 需要家、およびそれらを組み合わせたサイト |
| 符号規則 | 充電(+) / 放電(-) | **連系点基準: 受電(+) / 送電(-)** |
| 用語 | 充電/放電・発電/消費 | **import/export に統一** |
| `/status` | 蓄電池固定スキーマ | **統一 `components[]` モデル**（`/status` 概要 + `/status/details` 詳細の 2 階層、`site_capability` で能力フラグ表現）|
| 電力量 | `charge_kwh` / `discharge_kwh` | `import_kwh` / `export_kwh`（全種別共通）|
| DR 制御 | なし | `/control/active_power` に DR 指令（`delta_kw` 負値で削減指示）、`/baseline` 新設（30 分粒度のベースライン値 GET/POST、[§9.6](#96-ベースライン管理-baseline)）|
| SKU | `fcr` のみ | `fcr` + `s-frr` / `frr` / `rr` / `rr-fit` / `compound` / `jepx-da` / `jepx-ttv` / `negawatt-spot` |
| 助成制度 | なし | サイト単位の応札可否を `site_capability.marketable` 配列で表現（FIT / FIP / non_subsidized の生区分は API スキーマに含めず、EMS運用台帳で管理）|
| ノンファーム連系 | なし | `site_capability.non_firm_connection` フラグ |
| `/fcr/config` | あり | **廃止**（EMS運用担当設定のみ）|

詳細は後段の各カテゴリ（#1 〜 #19）を参照。

#### 1. Base URL とバージョニング
- Base URL を `/v1/ems/{id}/` から **`/v2/ems/{id}/`** に変更
- `/auth/refresh` の URL は変更なし

#### 2. 対象リソースの拡張（蓄電所 → 全リソース統一モデル、2 階層分類）
- v1.x は蓄電所（battery）のみ対応。v2.0 で **発電所 / 需要家** に加え、これらを組み合わせた `components.length ≥ 2` のサイトを正式対応
- 全リソースを「**1 連系点 + 1 つ以上の component**」という統一モデル（`components[]` 配列）で表現
- リソースを **2 階層** で分類（[§3.1](#31-統一リソースモデルcomponents-ベース) 参照）:
  - **第 1 階層: 調整可否** — EMS API からの能動指令対象か否か
  - **第 2 階層: `component_type`**（潮流の方向）— `battery`（双方向）/ `generator`（送電）/ `consumer`（受電）
- サイト単位の指令は `site_kw`、component 単位の指令は `component_id` で指定

#### 3. サイト分類フラグの新設（`site_capability` / `site_constraints`）
- サイトレベルの能力・制約を 2 ブロックに集約（§9.3 `/specifications`）
  - **`site_capability`**: `fcr_capable` / `dr_capable` / `reverse_flow_allowed` / **`marketable`**（応札可能 SKU の string array）/ `balancing_responsible` / `non_firm_connection`
  - **`site_constraints`**: `voltage_class` / `measurement_point` / `site_import_max_kw` / `site_export_max_kw`
- 制度区分情報（FIT / FIP / non_subsidized、ファーム / ノンファーム）は EMS 運用担当の登録台帳で管理。クライアントは `site_capability.marketable` 配列に応札可能 SKU が含まれるかで応札可否を判定
- 逆潮流可否は **`site_capability.reverse_flow_allowed`** で表現（`consumer` component を含むサイト等は `false`、`site.export_kwh = 0` / `battery.to_grid_kwh = 0` を強制）

#### 4. エンドポイント体系の刷新
- `/status` を **概要 (`GET /status`) + 詳細 (`GET /status/details`)** の 2 階層に分割
  - 概要: 一覧監視・ダッシュボード向けの最小フィールド集合（フラット構造）
  - 詳細: **`active_power` / `reactive_power`（将来枠）/ `tso_dispatch_detail`（将来枠）/ `capacity` / `resource_state`** の意味グループ別階層構造
- **`/specifications`** を新設（静的属性専用エンドポイント、`effective_from` 付き）
- 静的属性（`fcr_capable` / `dr_capable` / `voltage_class` / `measurement_point` / `contract_kw` / `site_import_max_kw` / `site_export_max_kw` / `generator_kind` 等）は `/status` `/status/details` から除外し `/specifications` に集約
- 命名統一: `/control/power` → **`/control/active_power`**、`/control/schedules` → **`/control/active_power/schedules`**、`/measurements/power` → **`/measurements/active_power`**（将来の無効電力系 `/control/reactive_power` 等に備えた対称命名）
- 表示名: 「電力値履歴」→ **「瞬時電力履歴」**（kW = 瞬時電力、kWh = 電力量との対比を明確化）

#### 5. 廃止エンドポイント・廃止フィールド
- **`/fcr/config` 廃止**: FCR 応動パラメータはEMS運用担当による事前設定のみ（`fcr_capable` フラグ・`fcr_active` フィールド・SKU `fcr` の機能は維持）
- `generation_limit_kw` 廃止: `delta_kw` または `output_control_limit`%（0〜100）で代替
- `charge_kwh` / `discharge_kwh` / `generation_kwh` / `consumption_kwh` / `chg_pwr_max` / `dis_pwr_max` / `generation_kw` / `consumption_kw` / `generation_capacity_available_kw` を廃止

#### 6. フィールド命名統一
- **`power_kw` → `delta_kw`**（命名一貫性: `current_kw`：絶対値 / `delta_kw`：差分 / `baseline_kw`：基準値）。VPP API も同一フィールド名を採用（VPP v1.1 で `total_*` プレフィックスを廃止）し、両 API で命名・JSON 構造が完全統一
- `delta_kw` を battery 限定から **全種別（battery / consumer / generator / `components.length ≥ 2` のサイト）の市場約定指令フィールド**（連系点基準のΔ電力）に拡張
- `/serviceplan` の `scheduled_power_kw` → `scheduled_delta_kw`
- 蓄電池の `charge_*` / `discharge_*` を **`import_*` / `export_*`** に統一（連系点基準、VPP API と整合）
- エネルギーフロー経路追跡は **`<component>.from_<src>_kwh` / `<component>.to_<dst>_kwh`** の 2 パターンに統一（例: `battery.from_generator_kwh` / `battery.from_grid_kwh` / `battery.to_grid_kwh` / `battery.to_load_kwh` / `generator.to_battery_kwh` / `generator.to_grid_kwh` / `generator.to_load_kwh`）

#### 7. 新フィールド
- **`fcr_response_kw`**: FCR の双方向応動可能量（絶対値・正値、`delta_kw` と排他）。応動レンジ = `[baseline_kw - fcr_response_kw, baseline_kw + fcr_response_kw]`
- **`dispatched_delta_kw`**: 直近の `/control/active_power` から配信された指令Δ電力。`/status` / `/measurements/active_power` の両方で返却し、実測 `delta_kw` との並列比較で達成度モニタリングを実現
- **`has_warning`**（0/1）: EMS制御装置が検知した運用警告フラグ（SOC運用範囲外、計測欠損、応動失敗等）
- **`output_control_limit`**（%）/ **`output_control_reason`**（`fit_curtailment` / `non_firm_congestion` / `manual` / `other`）: 出力制御の上限とその理由区分
- **`compound_breakdown`**: 複合商品の容量内訳（参考情報、例: `{ "fcr_response_kw": 5000, "s-frr": -8000, "frr": -10000, "rr": -15000 }`）。応動制御はトップレベル `delta_kw` / `fcr_response_kw` が担い、本フィールドは全 SKU 内訳の記録用。`/control/active_power` / `/control/active_power/schedules` / `/measurements/active_power` で扱う
- **`affected_schedules`**: `/control/active_power` レスポンスで、重複解決に伴う複数 schedule_id を `created` / `inherited` / `split` / `deleted` のアクション付きで返却
- **`grid_to_load_kwh`**（サイトレベル）: 系統 → 負荷の直接供給量。`import_kwh - battery.from_grid_kwh` の関係でエネルギー保存則検証が容易
- **`consumer.consumption_kwh`**: 負荷部の総消費量 = `grid_to_load_kwh + generator.to_load_kwh + battery.to_load_kwh`
- **`fit_export_kwh` / `fip_export_kwh` / `non_subsidized_export_kwh`**: 助成制度別の売電量内訳
- **`fit_curtailed_kwh` / `non_firm_curtailed_kwh` / `manual_curtailed_kwh`**: 抑制量の理由別内訳
- **`imbalance_kwh`**: FIP 計画値同時同量のインバランス量
- DR 集計フィールド: `dr_delivered_kwh` / `dr_dispatched_count` / `dr_total_dispatched_minutes`

#### 8. SKU 拡張
- v1.x の `fcr` 単独から、需給調整市場 4 商品＋ FIT 専用市場＋ JEPX 系＋ DR ＋複合商品まで拡張
- 新 SKU: **`s-frr`**（二次調整力①）/ **`frr`**（二次調整力②）/ **`rr`**（三次調整力①）/ **`rr-fit`**（三次調整力②、FIT 電源予測誤差吸収用 TSO 側商品、FIT 発電所は応札しない）/ **`compound`**（複合約定、内数ロジック）/ **`jepx-da`**（スポット）/ **`jepx-ttv`**（時間前）/ **`negawatt-spot`**（ネガワット）
- `sku: null` = 市場応札を伴わない運用指令（充電・放電・待機・自家消費・テスト運転等）として明示

#### 9. 複合商品（`compound`）対応（取引規程別冊「複合約定」/ 取引規程 第7章 第35条 準拠）
- 一次調整力 / 二次調整力① / 二次調整力② / 三次調整力① のうち 2 商品以上を 1 約定で兼ねる前日商品
- 内数ロジック: 複合ΔkW約定量 = max(各商品約定量)、各値 ≤ `|delta_kw|`、キーは `fcr` / `s-frr` / `frr` / `rr` 限定、キー数 2 以上、符号一致
- 関連 error_type: `compound_breakdown_not_allowed` / `compound_breakdown_max_mismatch` / `compound_breakdown_value_exceeds_total` / `compound_breakdown_invalid_key` / `compound_breakdown_sign_mismatch`

#### 10. 発電所種別（`generator_kind`）と需給調整市場対応
- `generator_kind` enum: **`pv` / `wind` / `biomass` / `hydro` / `thermal`（火力）/ `pumped_storage`（揚水）**
- §7.3「SKU × generator_kind 対応表」を新設
- generator の specifications に種別固有項目を追加: `rated_output_kw` / `min_output_kw` / `ramp_rate_kw_per_min` / `fuel_type` / `upper_reservoir_capacity_kwh` / `pump_input_max_kw`
- generator 単位の `fcr_capable`: thermal / pumped_storage / hydro 等のディスパッチ可能電源は `true` 候補、pv / wind / biomass は基本 `false`

#### 11. DR（デマンドレスポンス）対応
- `/control/active_power` で DR 指令（`delta_kw` 負値で削減指示、DR 削減量 = `-delta_kw`）
- `/status` `/status/details` に `dr_active` / `dr_target_reduction_kw` / `dr_actual_reduction_kw` / `active_sku`
- 関連 error_type: `dr_reduction_below_minimum` / `dr_reduction_exceeds_maximum` / `dr_duration_below_minimum` / `dr_cooldown_active` / `dr_duplicate_dispatch`

#### 12. 電圧階級・連系区分
- `voltage_class`: `low` / `high` / `extra_high` の 3 区分（voltage_class 自体による SKU 直接制約は設けない方針）
- ノンファーム連系: `site_capability.non_firm_connection` フラグ
- FIP 計画値同時同量: `site_capability.balancing_responsible` フラグ

#### 13. スケジュール重複ルール（後勝ち上書き＋市場応札 SKU 並列）
- 方針: **異なる市場応札 SKU 同士のみ別 `schedule_id` で併存可能、それ以外はすべて後勝ち上書き**
  - 同一 SKU 同士（市場応札 SKU、`null` 同士いずれも）→ 後勝ち上書き
  - `null` ⇄ 市場応札 SKU → 後勝ち上書き（運用指令と市場応動の同時走行による二重駆動を防止）
  - 異なる市場応札 SKU 同士（`compound` ⇄ 単独 SKU 含む）→ 別 `schedule_id` で併存
- 重複ケース 5 種類（完全一致／中間部分重複／前半重複／後半重複／完全包含）を明記、`affected_schedules` 配列で結果を返却
- `schedule_id` 継承時は新 ID を発番せず既存 ID を引き継ぐ

#### 14. 履歴 API の保管期間・サンプルレート
- `/measurements/active_power`: 保管期間 **60 日**、`interval_seconds` 最小 **1 秒**、最大時系列ポイント数 **44,640 件**、取得期間 最大 **31 日**
- `/measurements/energy`: 保管期間 **12 か月（365 日）**、最小取得期間 **60 秒**、レスポンスは期間内累積値の単一返却（v2.2 で常に `data[]` 形式に統一、[§12 v2.2](#v22-2026-07-25) 参照）
- `GET /control/active_power/schedules`: 取得範囲を **過去 30 日 〜 未来 30 日**（`start_time` 基準）に制限、範囲超過時は `schedule_query_out_of_range`（ページネーション非対応）

#### 15. 運用品質
- **`Idempotency-Key`** ヘッダーによる冪等性保証（24 時間保持、`/control/active_power` POST に適用）
- 全日時 **UTC 統一**（ISO 8601 `Z` サフィックス）
- 計測値の鮮度判定: `measure_timestamp` と現在時刻の差分でクライアント側が実施
- `duration_minutes` 終了後の挙動明示
- HTTP ヘッダー規約セクション新設
- **Refresh Token のライフサイクル管理**: 最終使用時刻 (`last_used_at`) を記録し、**90 日間未使用で自動無効化**（紛失・流出時の長期残存リスク低減）。明示的な無効化時は登録メールへ通知（Webhook は将来対応）

#### 16. 電力種別の明示（有効電力ベース）
- 本仕様の電力・電力量フィールドはすべて **有効電力 (Active Power, kW) ベース**
- 無効電力 (kvar) / 皮相電力 (kVA) / 力率は本 API のスコープ外。`/status/details` に `reactive_power` / `tso_dispatch_detail` ブロックの将来枠を設置（[§9.2.2](#922-statusdetails-詳細) 参照、`/specifications.site_capability.reactive_power_capable` / `tso_dispatch_capable` の登場とともに有効化予定）

#### 17. エラーコード体系
- `422 Unprocessable Entity` 新設（業務ルール違反）
- `error_type` 識別子を網羅整備:
  - SKU 応札不可: **`sku_not_marketable`**（資源種別・`generator_kind`・FIT/FIP/non_subsidized 区分・FCR 能力等の組み合わせ不適合を 1 つに集約。判定根拠は `site_capability.marketable` 配列）
  - スケジュール系: `schedule_not_found` / `schedule_not_deletable` / `schedule_query_out_of_range` / `schedule_split_too_narrow`
  - 複合商品系: §9 参照
  - DR 系: §11 参照
  - FCR 系: `fcr_response_kw_required` / `delta_kw_not_allowed_for_fcr` / `delta_kw_required` / `fcr_response_kw_not_allowed` / `fcr_response_kw_must_be_positive`

#### 18. リソース種別別マトリクス表
- §9.2.1 / §9.2.2 / §9.3 / §9.4 / §9.7 / §9.8 の各フィールド表を **種別を列にした統合マトリクス**で記述
- 凡例: **✓** = 必ず返却 / **–** = 返却しない / **△** = 条件付き返却

#### 19. 将来枠
- **`/baseline`**: v2.0 で **30 分粒度のベースライン値 GET/POST** として確定（[§9.6](#96-ベースライン管理-baseline)）。CBL 算定アルゴリズムはアグリゲーター側責任、API は値ストア。consumer サイト限定（generator / battery の計画値は `/control/active_power` のスケジュールで指定）
- **`/status/details` の `reactive_power` ブロック**: 無効電力系（`current_kvar` / `baseline_kvar` / `delta_kvar` / `dispatched_delta_kvar` / `voltage_at_pcc_kv` / `power_factor` / `voltage_control_active` / `voltage_response_kvar` / `output_control_limit_kvar` 等）は将来追加
- **`/status/details` の `tso_dispatch_detail` ブロック**: 出力制御以外の TSO 指令詳細（`voltage_dispatch` Q/V/PF、`sync_dispatch` 並列・解列、`other_dispatch` 拡張枠）は将来追加

### v1.11 (2026-04-04)
- v1 系最終版（蓄電所のみ対応）

---

## 付録 A: 移行ガイド

### A.1 Base URL 移行

| v1.x | v2.0 |
|------|------|
| `/v1/ems/{id}/...` | `/v2/ems/{id}/...` |

`/auth/refresh` の URL は変更なし。

### A.2 既存蓄電所クライアントの差分（破壊的変更含む）

#### 必須対応（破壊的変更）

| # | 内容 | v1.x | v2.0 |
|---|------|------|------|
| 1 | URL バージョン | `/v1/ems/{id}/` | `/v2/ems/{id}/` |
| 2 | スケジュール削除のクエリパラメータ | `?id={schedule_id}` | **`?schedule_id={schedule_id}`** |
| 3 | SKU 整合チェックの厳格化 | 任意 SKU 指定可 | `fcr_capable: false` で `fcr` 指定 → 400 |
| 4 | `/fcr/config` 廃止 | GET/POST 可能 | API 提供なし |
| 5 | フィールド名の import/export 統一 | `charge_*` / `discharge_*` / `chg_*` / `dis_*` | `import_*` / `export_*` |
| 6 | 電力量履歴のフィールド統一 | `charge_kwh` / `discharge_kwh` | `import_kwh` / `export_kwh` |
| 7 | FCR 応動量フィールドの分離 | `power_kw`（FCR時は応動可能量を流用）| **`fcr_response_kw`**（双方向幅専用、`sku: "fcr"` で必須） |
| 7-2 | **電力指令フィールド名の改名** | `power_kw` / `scheduled_power_kw`（v1.x の battery 限定フィールド）| **`delta_kw` / `scheduled_delta_kw`**（v2.0 で全種別に拡張、命名一貫性のため改名）|
| 7-3 | **error_type 名の改名** | `power_kw_required` / `power_kw_not_allowed_for_fcr` | **`delta_kw_required` / `delta_kw_not_allowed_for_fcr`** |
| 8 | `generation_limit_kw` 廃止 | `/control/active_power` で `generation_limit_kw` 指定可、`/status` `/measurements/active_power` `/serviceplan` で返却 | **削除**。`delta_kw`（Δ表現）または `output_control_limit`（%）で代替 |
| 9 | スケジュール重複時の動作 | 単純上書き | 後勝ちルール（5 ケース）+ `affected_schedules` レスポンス |
| 10 | `/measurements/active_power` 保管期間 | 仕様未定 | **60 日**（それ以前は 404）、`interval_seconds` 最小 **1 秒** |
| 11 | `/measurements/energy` 保管期間 | 仕様未定 | **12 か月（365 日）**、最小取得期間 **60 秒**。レスポンスは常に `data[]` 形式（v2.2 で `/measurements/active_power` と統一。省略時は期間全体 1 レコード、`interval_seconds` 指定でコマ別・日次）|
| 12 | `/control/active_power/schedules` GET 取得範囲 | 仕様未定 | **過去 30 日 〜 未来 90 日**（`start_time` 基準）、超過は 400 |

> **v2.3 での変更**: v2.2 まで提供していた即座指示（`type: "immediate"` + `duration_minutes`）は v2.3 で廃止した（指定時 400 `invalid_parameter`）。`type: "schedule"` + `start_time`（現在時刻+1分以降）/ `end_time` で登録する。実行中の指令を止める場合は、DELETE で取り消す（指令をなくす。受付の 1 分先以降）か、待機指令または `delta_kw: 0.0` の指令で上書きする（`baseline_kw` を保持。現在時刻+1分以降。[§9.5.3](#実行中の指令分割された指令の取り消し)）。このほか v2.3 では、同じ時間帯の指令は SKU を問わず後勝ちで上書きされる（[§9.5.1](#951-スケジュール重複時の動作後勝ちルール)）、実行中のスケジュールの DELETE は 409 ではなく打ち切りになる（[§9.5.3](#953-スケジュール削除-delete-controlactive_powerschedulesschedule_idschedule_id)）、VPP に登録中の EMS への直接の指令・取り消しは 409 `managed_by_vpp` で拒否する（[§9.4](#vpp-に登録中の-ems-への直接の指令)）、`fcr_response_kw: 0.0` は 400 とする（`delta_kw: 0.0` は応動量 0 の指令として受け付ける。[§9.4](#バリデーション)）。

> **v2.4 での変更**: リクエストの形式に非互換変更はなく、v2.3 で受け付けていたリクエストは、下の「新しく 400 とした指定」などの例外を除いて v2.4 でも受け付ける。ただし、レスポンスの値・型と、v2.3 で規定していなかった動作に、v2.3 と異なる点がある（[§12 v2.4](#v24-2026-12-04)）。あわせて、需給調整市場の SKU（`s-frr` / `frr` / `rr` / `rr-fit` / `compound`）の登録の流れを改めた（[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）。
>
> - 値が変わる項目: `dr_delivered_kwh` は、計測欠損とサイトの `status: 9` の時間帯を集計から除く（欠損・停止を含む DR では、v2.3 より小さい値になる）。`dr_actual_reduction_kw` は式どおりの値で、負値になり得る。`/measurements/active_power` の `actual_frequency` は、周波数を計測していないサイトと、取得できなかった時刻では `null` を返す（型は `number|null`）。`dr_dispatched_count` は、v2.3 の実装より小さい値になり得る（上書きや分割で `schedule_id` が分かれた、切れ目なく続く DR を 1 回と数えるため）。サイトの `status: 9` などの切れ目がある場合は、1 つの指令が 2 回以上になり、v2.3 の実装より大きい値になることもある。consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）では、`dr_active` を変えない（v2.3 は「`1` になる場合あり（実装依存）」としていた）。`dispatched_delta_kw` は、`status: 9` の間 `null` を返す。`/status` の `dr_active` の型は `integer|null`（consumer component を含まないサイトは `null`。v2.3 の表には記載がなかった）。瞬時電力履歴（`/measurements/active_power`）の `components[].current_kw` / `components[].delta_kw` は、その component だけ計測欠損の場合に `null` になり得る（サイトレベルの `delta_kw` は `number` で、`null` にならない。[§9.7](#97-瞬時電力履歴-measurementsactive_power)）。
> - `dr_delivered_kwh` の評価の単位を定めた: UTC の 30 分コマごとに `max(0, ·)` を計算し、その合計を返す（期間全体で 1 回の `max(0, ·)` ではない。受電量が基準を上回ったコマは 0 で、ほかのコマの履行量を打ち消さない。同じコマの中の DR 指示の時間は、`schedule_id` が分かれていても合計して 1 回計算する）。実行時点（各 30 分スロットの開始時刻。DR の最初のスロットは DR の開始時刻）で `/baseline` が未登録のスロットは集計から除く（[§9.6.5](#965-dr-履行評価への接続)）。
> - `dr_dispatched_count` / `dr_total_dispatched_minutes` の数え方を定めた: 回数は、切れ目なく続く DR 指示を、`schedule_id` が分かれていても 1 回と数える（間に DR 指示でない時間があれば別の回。サイトの `status: 9` の時間、consumer 単機サイトの FCR だけの指令の時間、`components.length ≥ 2` のサイトの `negawatt-spot` 以外の SKU の指令で consumer component の `dr_active` が 0 の時間、`components.length ≥ 2` のサイトの `negawatt-spot` で全 component が `skipped_incompatible` の時間も、切れ目になる。DR の途中でサイトが `status: 9` になって復帰した場合は 2 回）。時間は、DR 指示を実行した時間を秒で合計し、60 で割って小数点以下を切り捨てる。どちらも、サイトの `status: 9` で実行されなかった DR と、consumer 単機サイトへの FCR だけの指令（`sku: "fcr"`、FCR を含む `compound` の `delta_kw: 0.0`）を含めず、計測欠損の時間と `/baseline` が未登録の時間は、DR を実行していれば含める（[§9.6.5](#965-dr-履行評価への接続)）。
> - `baseline_locked_after_dr` の対象: 実行した DR だけを対象とする。consumer 単機サイトへの DR 指示（FCR だけの指令を含む）、`components.length ≥ 2` のサイトの、実行した `negawatt-spot` の指令（配分先を問わない）、`components.length ≥ 2` のサイトで consumer component に削減を配分したほかの SKU の指令の、実行が開始済みのスロット（DR 履行量の対象より広い。[§9.6.3](#963-post-baseline--登録一括)）。`delta_kw: 0.0` の指令（FCR を含む `compound` を除く。応動量 0 の指令で、DR 指示ではない）と、サイトの `status: 9` などで実行されなかった指令のスロットは、ロックしない。`components.length ≥ 2` のサイトでは、FCR を含む `compound` の `delta_kw: 0.0` の指令もロックしない（consumer component への削減の配分がないため）。v2.3 では consumer component に配分した DR だけが対象だったため、`components.length ≥ 2` のサイトの `negawatt-spot` の指令では、v2.3 で 200 だった `POST /baseline` が 422 になることがある。
> - 可用電力のサイト値の読み方: サイト全体の `import_power_available` / `export_power_available` は、component の可用電力の合計（`status: 9` の component は含めない）を、連系点の上限（`site_import_max_kw` / `site_export_max_kw`）で頭打ちにした値（単機サイトでも頭打ちにする）。component の値の合計や定格と一致するとは限らない。可用エネルギー（`import_energy_available` / `export_energy_available`）のサイト全体の値は、battery component の合計で、`status: 9` の component は含めない（v2.3 では、いずれも規定していなかった。[§9.2](#921-status-概要)）。
> - `Idempotency-Key`: 保存するのは成功した 200 のレスポンスだけ。エラー（4xx / 5xx）だったリクエストを同じキーで再送すると、保存済みのレスポンスを返さず、あらためて判定する。空白だけのキーは指定できない（形式に合わない値は 400 `invalid_parameter`）。本文の比較は、JSON として解釈した値で行い、数値は値として比較する（`1500` と `1500.0` は同じ）。リクエストの表で「`null` は未指定と同じ扱い」としている項目（`sku` / `compound_breakdown` / `contracted_kw`）は、`null` と省略を同じ内容とみなす。既定値のある項目（`baseline_kw` の省略 = 0）の省略と、既定値の明示（`0.0`）も、同じ内容とみなす。同じキーのリクエストを処理している間に届いた同じキーのリクエストは、409 `idempotency_conflict`（[§9.4 冪等性](#冪等性)）。
> - 判定順を定めた API: `POST /control/active_power`（[§9.4](#判定順)）に加えて、DELETE（[§9.5.3](#取り消しの判定順)）と `POST /baseline`（[§9.6.3](#登録の判定順)）。`POST /baseline` の `baselines[]` が空配列の場合は 400 `invalid_parameter`。`GET /serviceplan` の `start_time` の範囲は、30 分境界への切り捨ての後の値で判定する。
> - 新しく 400 とした指定: 内訳の `s-frr` / `frr` / `rr` の値 0、内訳に `fcr_response_kw` キーがありトップレベルが未指定の指定、`fcr_capable: false` のサイトへの FCR を含む `compound`、`Idempotency-Key` の形式不正、`POST /baseline` の重複スロット・保管期間外のスロット・`ems_id` の不一致・`baselines[]` の空配列、`GET /baseline` の `start_time` ≥ `end_time`、`GET /serviceplan` の範囲外の `start_time`（下限の近くの値は、30 分境界への切り捨てで範囲外になることがある）、スケジュール一覧の `start_time_from` > `start_time_to`。このほか、consumer 単機サイトへの `site_kw` 指令で `/baseline` が未登録の場合は、422 `baseline_not_configured` を返す（[§12 v2.4](#v24-2026-12-04)）。
> - 時間帯指定の DELETE の `end_time` は、現在時刻 + 90 日 + 24 時間 まで指定できる。
> - 需給調整市場の SKU（`s-frr` / `frr` / `rr` / `rr-fit` / `compound`）では、`delta_kw` は約定量ではなく指令値（TSO の指令に基づき、アグリゲーターが本 API で渡す値）。落札後の暫定スケジュールは `delta_kw: 0.0` で登録し、指令を受けるたびに指令値で上書きする。v2.3 の手順どおり暫定スケジュールを落札量で登録していると、指令を受ける前から落札量を出力する。
> - 約定量は、単独の SKU では `contracted_kw`、`compound` では `compound_breakdown` で渡せる（どちらも任意。上書きの POST では引き継がれないので、上書きのたびに指定する）。
> - 二次調整力①（`s-frr`）は約定の時間帯を登録する。`delta_kw` は、LFC 信号を設備が専用線で一般送配電事業者から直接受ける構成では通常 0.0 のままで、アグリゲーターが二次調整力①の指令値を渡す場合はその値を指定する（どちらになるかは、属地エリアの一般送配電事業者との協議で決まる指令方法による。LFC 信号への追従は本 API の範囲外。[§7](#7-市場応札-sku-一覧) の注記）。
> - `compound` で `fcr_response_kw` が `|delta_kw|` を超える指定を受け付ける。`compound_breakdown_value_exceeds_total` は返さない。

#### 互換対応（追加フィールドあり、無視可）

| # | 内容 | 対応 |
|---|------|------|
| 1 | `/status/details` に `resource_state.components[]` 配列追加 | `components.length ≥ 2` のサイトで component ごとの状態を返す（単機サイトは省略可）。既存フィールド（`current_kw`、`soc` 等）は `active_power` / `capacity` / `resource_state` ブロックに配置 |
| 2 | `/specifications` に `site_capability` / `site_constraints` ブロック追加 | 能力フラグ・物理制約・市場応札適格性（`marketable[]`）を集約 |
| 3 | `delta_kw`（v1.x の `power_kw` をリネーム）/ `soc` の意味・単位 | フィールド名のみ変更（v1.x の `power_kw` → v2.0 の `delta_kw`、§A.2 #7-2 参照）。値の符号方向・単位・意味は変更なし |
| 4 | エラーレスポンスに `required_action` 追加 | 無視可 |

### A.3 新規対応クライアント

発電所・需要家、または `components.length ≥ 2` のサイトを扱うクライアントは、以下を実装してください:

1. レスポンスから `components[]` を走査し、各 `component_type`（`battery` / `generator` / `consumer`）に応じた処理を実装
2. `/specifications.site_capability.marketable` 配列で当該サイトの応札可能 SKU を取得し、指令前にチェック（含まれない SKU を指定すると `sku_not_marketable` エラー）
3. consumer component を含むサイト（`site_capability.dr_capable: true`）の **DR 履行評価**: アグリゲーター側で `High 4 of 5（当日調整あり）` 等の CBL 算定を実装し、30 分粒度のベースライン値を `/baseline` に登録（[§9.6](#96-ベースライン管理-baseline)）。`/control/active_power` の POST 時点で DR 開始時刻を含むスロットが未登録だと `baseline_not_configured` (422) で登録拒否（`components.length ≥ 2` のサイトでは連系点の受電の基準値を登録する。登録時に拒否せず、実行時点で未登録の場合は consumer component に配分しない（`negawatt-spot` では battery を含めて配分しない）。[§9.4](#dr-指示の追加バリデーション)）
4. 符号規則（連系点基準: 受電+/送電-）に従って表示・集計を実装
5. **市場約定指令の使い分け**: FCR では `fcr_response_kw`（双方向幅、絶対値。0 より大きい値）が必須で `delta_kw` は指定不可。FCR以外では `delta_kw`（単方向Δ。需給調整市場の SKU では約定量ではなく TSO の指令値で、約定量は `contracted_kw` / `compound_breakdown` で渡す。[§10.5](#105-二次三次調整力s-frr--frr--rr--rr-fit)）が必須で `fcr_response_kw` は指定不可（`sku: "compound"` で FCR を含む場合は `fcr_response_kw` も指定する。`delta_kw` の代わりに `site_kw`（連系点の絶対値）も指定可。主に `components.length ≥ 2` のサイト用、`sku: "fcr"` / `"compound"` では不可）
6. **generator の発電抑制指令**: `baseline_kw` に計画発電量を負値で指定し、`delta_kw` に正値の抑制量を指定（v1.x の `generation_limit_kw` は v2 で廃止）
7. **FIT 電源の制限**: FIT 単独 PV は `site_capability.marketable` が空配列のため全市場 SKU で応札不可。`sku: null` の運用指令も 400 `not_supported`（待機指令は受け付ける。[§9.4](#94-有効電力制御-controlactive_power)）
8. 不安定なネットワーク環境では `Idempotency-Key` ヘッダー付与を推奨
9. 計測値の鮮度確認には `measure_timestamp` と現在時刻の差分を計算（典型的には 30 秒以上の遅延を計測欠損とみなす。DR 履行量の集計の計測欠損とは別。[§9.6.5](#965-dr-履行評価への接続)）
10. 複数 component サイトでは、指令はサイトレベル制御（`delta_kw` / `site_kw` / `fcr_response_kw`）で行い、各 component への配分は EMS に任せる（`component_id` 指定の指令は v2.3 で廃止）
11. `/control/active_power` レスポンスの `affected_schedules` を確認してスケジュール重複解決後の状態を把握

---

## 付録 B: サンプル集

リクエスト／レスポンスのサンプルは、分量が大きいため別ファイルに分離しています。

→ **[EMS OpenAPI v2 サンプル集](ems-openapi-v2-samples.md)**

| 節 | 内容 |
|---|---|
| [B.1](ems-openapi-v2-samples.md#b1-認証) | 認証 |
| [B.2](ems-openapi-v2-samples.md#b2-status-statusdetails) | `/status` `/status/details` |
| [B.3](ems-openapi-v2-samples.md#b3-specifications) | `/specifications` |
| [B.4](ems-openapi-v2-samples.md#b4-controlactive_power) | `/control/active_power` |
| [B.5](ems-openapi-v2-samples.md#b5-controlactive_powerschedules) | `/control/active_power/schedules` |
| [B.6](ems-openapi-v2-samples.md#b6-baseline) | `/baseline` |
| [B.7](ems-openapi-v2-samples.md#b7-measurementsactive_power) | `/measurements/active_power` |
| [B.8](ems-openapi-v2-samples.md#b8-measurementsenergy) | `/measurements/energy` |
| [B.9](ems-openapi-v2-samples.md#b9-serviceplan) | `/serviceplan` |
| [B.10](ems-openapi-v2-samples.md#b10-エラーレスポンス) | エラーレスポンス |
