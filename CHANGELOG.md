# 変更履歴

本リポジトリで公開している 3 つの仕様の版と主要変更点の索引です。
各版の詳細（非互換変更・追加・訂正の一覧）は、各仕様書の変更履歴章を参照してください。

- EMS OpenAPI v2 — [§12 変更履歴](docs/ems-openapi-v2.md#12-変更履歴)
- VPP API v1 — [§12 変更履歴](docs/vpp-api-v1.md#12-変更履歴)
- EMS OpenAPI v1（旧版）— [変更履歴](docs/ems-openapi-v1.md#変更履歴)

EMS OpenAPI v2 と VPP API v1 は**組み合わせて運用**します。両者にまたがる変更は同時改版し（v2.1 ↔ v1.2、v2.2 ↔ v1.3、v2.3 ↔ v1.5、v2.4 ↔ v1.6）、
**片方のみで完結する変更はその API 単独で改版**します（v1.4 がこれに該当）。同じ行に両方の版が記載されている場合は同時改版、片方が「—」の場合はもう一方の版はその時点の最新版のまま据え置きです。

**現行の推奨組み合わせ: EMS OpenAPI v2.4 ↔ VPP API v1.6**

---

## 公開版

| 日付 | EMS OpenAPI v2 | VPP API v1 | EMS OpenAPI v1 | 概要 |
|---|:---:|:---:|:---:|---|
| 2026-12-04 | **2.4** | **1.6** | — | **リクエストの形式に非互換変更なし**（レスポンスの値・型と、従来規定していなかった動作が変わる。詳細は各説明書の §12 を参照）。**共通**: API の位置づけを明記（アグリゲーター向けの API。用途は、アグリゲーターからの指令の受け渡し、需給調整市場の約定量の受け渡し、アセスメント・精算に必要な実績の提供。TSO からアグリゲーターや設備への指令の伝達方法は範囲外）。`delta_kw` は約定量ではなく指令値（原則として約定量が上限。`compound` では FCR 以外の商品に対する指令値）であることを明記し、暫定スケジュールは `delta_kw: 0.0` で登録して、指令のつど上書きするよう改めた。複合商品（`compound`）の複合 ΔkW 約定量を、需給調整市場の定義（一次を含む全商品の ΔkW 約定量の最大値）に合わせ、`fcr_response_kw` が `\|delta_kw\|` を超える指定（一次が最大の複合約定）を受け付ける（v2.3 / v1.5 までは 400）。`compound_breakdown` は ΔkW 約定量の内訳（任意、2 キー以上。一次と FCR 以外の 1 商品だけの複合では `fcr_response_kw` キーも含める）とし、`s-frr` / `frr` / `rr` の最大値を `\|delta_kw\|` と一致させる検証を廃止した（`compound_breakdown_value_exceeds_total` も廃止）。内訳の `s-frr` / `frr` / `rr` の値 0 は 400（従来は未規定）。内訳と `contracted_kw` の符号は `delta_kw` と一致しなくてよい（v2.3 / v1.5 までは内訳を `delta_kw` と同符号に制限）。単独の SKU（`s-frr` / `frr` / `rr` / `rr-fit`）の約定量を渡す `contracted_kw`（任意）を追加（省略時は `\|delta_kw\|` を約定量とみなす。上書きの POST は既存スケジュールの `contracted_kw` / `compound_breakdown` を引き継がない）。同方向の重畳時のクリップの上限は、複合 ΔkW 約定量と `\|delta_kw\|` の大きいほう（`delta_kw` が内訳と逆符号の指令では `\|delta_kw\|` と `fcr_response_kw` の大きいほう）。FCR を含む `compound` でも `delta_kw: 0.0` を指定できる。FCR の応動レンジのうち定格を超える側は、EMS が実行時にクリップする。二次調整力①（`s-frr`）の LFC 信号への追従は API の範囲外。LFC 信号を設備が専用線で直接受ける構成では、その分を `delta_kw` に含めず、アグリゲーターが二次調整力①の分を含む指令値を渡す場合は含める（一般送配電事業者との協議で決まる指令方法による）。約定量には、どの場合も含める。`Idempotency-Key` は、成功（200）のレスポンスだけを保存し、形式を照合の前に検証する（空白だけの値は不可）。本文は JSON の値で比較し（数値は値で比較。`null` と省略は同じ扱い）、処理中の同じキーは 409。`precondition_missing` は予約（現行版では返さない）とし、`not_supported` の HTTP コードを 400 に訂正。計測欠損の時刻は瞬時電力履歴のレコードに含めない（`actual_frequency` と、component の `current_kw` は `null` になり得る）。両 API の全オペレーションに 503（システム異常）を定義。時間帯指定 DELETE の `end_time` の上限を、現在時刻 + 90 日 + 24 時間 とした。スケジュール一覧の `start_time_from` > `start_time_to` は 400。需給調整市場の運営機関の表記を EPRX に訂正。OpenAPI YAML に共通ヘッダ（`X-Request-Id` / `X-RateLimit-*` / `Retry-After`）と応答コードを補い、必須項目・値の範囲を本文に合わせた（常に返す項目を required とし、廃止済み・指定不可の項目と、内訳の符号の混在をリクエストのスキーマで拒否する）。サンプル集に v2.4 / v1.6 の例を追加し、FCR の例を 3 時間の商品ブロックにそろえた。**EMS**: `/control/active_power`・DELETE・`POST /baseline` のバリデーションの判定順を定めた。`POST /baseline` は全件を検証してから登録し（重複・保管期間外・`ems_id` の不一致は 400）、`Idempotency-Key` を適用する。`GET /serviceplan` の `start_time` の範囲を定めた。DR 履行量（`dr_delivered_kwh`）は、30 分コマごとに（そのコマで DR 指示を実行した時間をまとめて）`max(0, ベースライン − 受電量)` を計算した合計と定め、計測欠損・停止中の時間帯を集計から除く（v2.3 と結果が変わる）。DR の回数は、切れ目なく続く DR を 1 回と数える（切れ目は、サイトの `status: 9`、FCR だけの指令、consumer への配分の中断など。v2.3 の実装より小さくも大きくもなり得る）。DR の時間は、秒で合計して 60 で割り、切り捨てる。consumer 単機サイトへの FCR だけの指令では `dr_active` を変えず、DR 履行量・回数・時間に含めない。DR 指示のクールダウンは、スケジュールの時刻だけで判定し、切れ目なく続く DR 指示（FCR だけの指令を含む）とは比較しない。`dr_actual_reduction_kw` は式どおりの値（負値になり得る）。ベースラインのロックの対象を、実行した DR だけと定めた（consumer 単機サイトへの DR 指示（FCR だけの指令を含む）、複数 component のサイトの `negawatt-spot` の指令、consumer component に削減を配分したほかの SKU の指令。v2.3 で 200 だった `POST /baseline` が 422 になることがある）。サイト全体の可用電力は、component の合計（`status: 9` の component を除く）を連系点の上限で頭打ちにした値（単機サイトも同じ）。可用エネルギーは battery component の合計（`status: 9` を除く）。**VPP**: `delta_kw` と `fcr_response_kw` を、それぞれの能力上限で別々にクリップする。`contracted_kw` と `compound_breakdown` は各メンバーへ按分する（v1.5 で受け付けていたリクエストでも、`fcr_response_kw` の配分、メンバーへ渡す `compound_breakdown`、`dispatch_status`、`uncovered_kw` が変わる場合がある）。実行時の再評価は、`start_time` の時点と、メンバーの `status` の変化・削除があったときだけ計算し直す。拒否・失敗したメンバーと、再配信が通らなかったメンバーの配分を固定して、残りを按分する（固定したメンバーが停止中の間は固定を外す。残りがリクエストと逆符号になる場合は 0。復帰直後などに、VPP 全体の応動量が指令値を一時的に上回ることを許容）。再配信と、再評価に伴う取り消しの開始は、配信する時点を分単位に切り上げた時刻。`dispatch_status` の `pending` から `dispatched` への遷移は、再配信の有無・成否にかかわらず `start_time` の到達で行う。POST 時の配信が通信断などで `failed` になったメンバーには、登録が残っている可能性があるため、取り消し（DELETE）を配信して再試行する（クライアントの DELETE の連動の対象にも入れる）。瞬時電力履歴は、`in_service` の全メンバーが計測欠損のタイムスタンプを含めず、VPP 集計の `current_kw` / `baseline_kw` / `delta_kw` は計測値のある `in_service` のメンバーだけを合算する（集計の `delta_kw` は `null` にならない）。VPP 集計の `dr_active` は、稼働中のメンバーに consumer がない場合に `null`。VPP 集計の `active_sku` は、`null` のメンバーを除いて判定する。VPP 集計の可用エネルギーは、battery メンバーと、battery component を含む `multi_component` メンバーの合計。メンバー削除時に物理 EMS が EMS ID 不存在の 404 を返した場合は、削除を完了する |
| 2026-11-23 | 2.3 | 1.5 | — | `/control/active_power` の `type: "immediate"`（即座指示）と `duration_minutes` を**廃止**（非互換、有効電力指令は schedule に一本化）。`component_id` 指定の指令（コンポーネント指定制御）を**廃止**（非互換、複数 component のサイトの指令はサイトレベル制御に一本化）。複数 component のサイトの `negawatt-spot` で battery による負荷補填を可能とし、DR 履行量を連系点で評価するよう変更（非互換、`/baseline` は連系点の受電の基準値を登録）。VPP に登録中の EMS への物理 EMS API の直接の指令・取り消しを 409 `managed_by_vpp` で拒否（非互換、VPP で登録するスケジュールと直接登録するスケジュールは併存できない。VPP はメンバー登録時に残っているスケジュールを取り消す）。スケジュール重複の後勝ちルールを SKU を問わず適用（非互換、異なる市場応札 SKU の指令の併存を廃止し、同じ時刻に実行される指令は 1 つ）。指令の取り消しを DELETE に一本化（実行中のスケジュールは 409 ではなく打ち切り。取り消しの時刻は、物理 EMS API・VPP API とも受付の 1 分先（受付時刻+1分を分単位に切り上げ。指令の登録と同じ）。時間帯指定の DELETE と `cancelled_at` を追加。取り消してから 24 時間以内の DELETE の再送は 200。実行済みの部分（完了済み・打ち切り済みのスケジュール）は削除できず、履歴として残る。待機指令は `baseline_kw` で待機させる指令で、取り消しとは区別）。`fcr_response_kw` は 0 より大きい値のみに変更（非互換、0 以下は 400。`delta_kw: 0.0` は応動量 0 の指令として受け付け、DR 指示とはみなさない）。スケジュールの実行が終わると、その時刻から実行されるスケジュールがなければ指令のない状態（自律運転）に移行することを明記。VPP はメンバーの削除時に、当該メンバーに配信済みのスケジュールを取り消す（実行中の指令は打ち切り）。メンバーの登録・削除時の取り消しに失敗した場合は、登録・削除せず 503 `member_cancel_failed`。VPP は待機指令（`sku: null`・`delta_kw: 0`）を `in_service` 状態・`allocation_weight`・メンバー種別にかかわらず全登録メンバーへ配信し、503 にしない（`member_baselines` は省略可、物理 EMS が拒否したメンバーは `failed`）。`dispatched_delta_kw` を実行中のスケジュールの指令Δ電力に再定義。物理 EMS API の直接呼び出しの範囲（`/baseline` 登録・取得・`/specifications` 参照・スケジュール参照・保守診断）を両仕様で揃えた。DR 指示の定義とクールダウンの判定方法を明記。上げ・下げの向きを需給調整市場の定義（上げ = 発電増・需要減で `delta_kw` 負）に統一し、VPP の上げ指令・下げ指令の呼び方を変更（`delta_kw` の符号の意味は不変）。ほかの記載の誤り・不整合・不明確な点を修正（明確化の一部は、従来の記載と比べてエラー条件・スキーマ・指令終了後の動作・VPP の配分結果が変わる場合がある。各仕様の変更履歴の冒頭を参照） |
| 2026-09-10 | — | 1.4 | — | **後方互換の追加のみ**。`/measurements/energy` の `members[]` に `grid_to_load_kwh` / `consumption_kwh` を追加し、需要家メンバーの消費実績も VPP API 単独で取得可能に（物理 EMS API は v2.2 のまま）|
| 2026-07-25 | 2.2 | 1.3 | — | `/measurements/energy` を常に `data[]` 配列に統一（非互換）、`interval_seconds` によるコマ別・日次取得、`interval_seconds` の 5 値離散化。VPP は `ems_ids` フィルタ・`include_components`・複合上限を追加 |
| 2026-07-15 | — | — | **1.13** | FCR 不感帯（`up_deadband` / `low_deadband`）の最小値を 0.01 → 0.00 に変更 |
| 2026-06-17 | — | — | 1.12 | 旧版の維持更新 |
| 2026-06-11 | 2.1 | 1.2 | — | `jepx-da` ⇄ `jepx-ttv` の後勝ち上書き、スケジュール取得範囲を未来 90 日に拡大、実行中スケジュールへの上書き POST。VPP はレートリミット 2 バケット化・`dispatch_status` 拡張 |
| 2026-05-14 | — | 1.1 | — | VPP API 正式版の維持更新 |
| 2026-05-12 | 2.0 | — | — | 統一リソースモデル（`components[]`）の導入、`/specifications` 新設、`power_kw` → `delta_kw` への改称（非互換） |
| 2026-04-04 | — | — | 1.11 | 旧版の維持更新 |

> **v1 の位置づけ**: EMS OpenAPI v1（`/v1/ems/{id}/`）は既存インテグレーションとの互換性のために維持されている版です。新規開発では EMS OpenAPI v2 + VPP API v1 を使用してください。

---

## 仕様文書としての更新

仕様の意味を変えない訂正（誤記・記載漏れ・OpenAPI 定義と説明書の不整合の解消など）は、
版番号を上げずに反映し、[コミット履歴](https://github.com/enapir/enecloud-api-spec/commits/main) で追跡できるようにしています。
実装に影響する変更は必ず版番号を上げ、上表と各仕様書の変更履歴章に記載します。
