# VPP API v1 サンプル集

**対象バージョン**: 1.6
**本編**: [ENECloud EMS VPP API 説明書](vpp-api-v1.md)

> 本書は [VPP API 説明書](vpp-api-v1.md) のリクエスト／レスポンスのサンプル集です。
> フィールドの定義・制約・バリデーションは本編の該当節を参照してください。
> 本書の「説明書 §x」は、[VPP API 説明書](vpp-api-v1.md)（`vpp-api-v1.md`）の節を指します。
> サンプルの時刻はすべて UTC です（JST = UTC+9）。
> レスポンス例では、その例に関係しない `null` のフィールドは省略しています。
> 本サンプル集の `ems_id` は例示用です。[EMS OpenAPI v2 サンプル集](ems-openapi-v2-samples.md) にも同じ ID が出てきますが、本サンプル集のメンバーとは別のサイトを表します。

---

## B.1 メンバー管理 `/members`

### B.1.1 GET `/members`（一覧取得）

**メンバーが登録済みの場合**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "label": "蓄電所A",
      "resource_type": "battery",
      "allocation_weight": 100,
      "registered_at": "2026-03-01T09:00:00Z"
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "label": "需要家B",
      "resource_type": "consumer",
      "allocation_weight": 100,
      "registered_at": "2026-03-05T12:00:00Z"
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "label": "蓄電所C",
      "resource_type": "battery",
      "allocation_weight": 100,
      "registered_at": "2026-03-10T09:00:00Z"
    }
  ],
  "total_count": 3,
  "timestamp": "2026-04-04T10:00:00Z"
}
```

**メンバーが0台の場合（VPP作成直後など）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "members": [],
  "total_count": 0,
  "timestamp": "2026-04-04T10:00:00Z"
}
```

> メンバーが0台でも200 OKを返す。VPP IDが存在しない場合は404エラー。

### B.1.2 POST `/members`（登録）

> B.1.2〜B.1.4 は、B.2 以降の時系列（2026 年 4 月。蓄電所A・需要家B・蓄電所C）とは別に、5 月に蓄電所D を登録・更新・削除する例（4 月分の電力量履歴 B.6 には含まれない）。

**成功時（200 OK）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "EMS registered successfully",
  "ems_id": "e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2",
  "label": "蓄電所D",
  "resource_type": "battery",
  "allocation_weight": 100,
  "registered_at": "2026-05-08T16:30:00Z",
  "timestamp": "2026-05-08T16:30:00Z"
}
```

### B.1.3 POST `/members/{ems_id}`（パラメータ更新）

**成功時（200 OK）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Member updated successfully",
  "ems_id": "e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2",
  "label": "蓄電所D（更新）",
  "resource_type": "battery",
  "allocation_weight": 150,
  "timestamp": "2026-05-08T16:40:00Z"
}
```

### B.1.4 DELETE `/members/{ems_id}`（削除）

**成功時（200 OK）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "EMS removed successfully",
  "ems_id": "e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2",
  "timestamp": "2026-05-08T16:50:00Z"
}
```

## B.2 リアルタイム状態取得 `/status` `/status/details`

> 本節のサンプルは、別途登録した運用指令（`sku: null`、VPP 全体 `delta_kw: -49.0`）が実行中の時点の例（需要家B は停止中のためスキップ。蓄電所A・蓄電所C は、各 −24.5 kW の配分に対して −24.0 kW / −24.3 kW で応動中）。B.2.1 と B.2.2 は同じ時点の概要と詳細。JSON 中の `//` は説明用の注記で、実際のレスポンスには含まれない。

### B.2.1 `/status`（概要）

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "status": 0,                          // 0: in service, 9: out of service
  "fcr_active": 0,                      // 配下に FCR 自立運転中の EMS が 1 台以上存在すれば 1
  "dr_active": null,                    // in_service のメンバーに consumer を含むメンバーがないため null（需要家B は停止中）
  "import_energy_available": 2990.0,    // [kWh] 稼働中の battery メンバーと、battery component を含む multi_component メンバーのみ合算
  "export_energy_available": 10898.0,   // [kWh] 稼働中の battery メンバーと、battery component を含む multi_component メンバーのみ合算
  "import_power_available": 75.0,       // [kW] 稼働中のメンバーのみ合算
  "export_power_available": 90.0,       // [kW] 稼働中のメンバーのみ合算
  "current_kw": -48.3,                  // [kW] VPP 全体の現在電力（稼働中のメンバーのみ合算）
  "baseline_kw": 0.0,                   // [kW] VPP 全体のベースライン（稼働中のメンバーのみ合算）
  "delta_kw": -48.3,                    // [kW] VPP 全体の実測差分 = current_kw - baseline_kw
  "dispatched_delta_kw": -49.0,         // [kW] VPP 全体の実行中の指令Δ電力の合計
  "has_warning": 1,                     // 配下に警告のあるメンバーが 1 台以上存在すれば 1
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "status": 0,
      "fcr_active": 0,
      "current_kw": -24.0,
      "baseline_kw": 0.0,
      "delta_kw": -24.0,
      "dispatched_delta_kw": -24.5,
      "import_energy_available": 2090.0,
      "export_energy_available": 4598.0,
      "import_power_available": 30.0,
      "export_power_available": 45.0,
      "output_control_limit": 100,
      "has_warning": 0,
      "measure_timestamp": "2026-04-04T10:29:55Z"
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "status": 9,
      "fcr_active": 0,
      "dr_active": 0,
      "current_kw": 0.0,
      "baseline_kw": 30.0,
      "delta_kw": -30.0,
      "dispatched_delta_kw": null,
      "import_power_available": 0.0,
      "export_power_available": 0.0,
      "has_warning": 1,
      "measure_timestamp": "2026-04-04T10:29:58Z"
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "status": 0,
      "fcr_active": 0,
      "current_kw": -24.3,
      "baseline_kw": 0.0,
      "delta_kw": -24.3,
      "dispatched_delta_kw": -24.5,
      "import_energy_available": 900.0,
      "export_energy_available": 6300.0,
      "import_power_available": 45.0,
      "export_power_available": 45.0,
      "output_control_limit": 100,
      "has_warning": 0,
      "measure_timestamp": "2026-04-04T10:29:56Z"
    }
  ],
  "timestamp": "2026-04-04T10:30:00Z"   // API 応答時刻
}
```

> 概要は `resource_type` を返却しないため、種別固有項目（`import_energy_available` / `export_energy_available` / `dr_active` 等）の有無はメンバーごとに変動する（クライアントは事前取得した `resource_type` で解釈）。
>
> VPP 集計の `dr_active` は、`in_service` のメンバーの OR 集約（DR 削減モード実行中のメンバーが 1 台以上あれば 1）。この例では、consumer の需要家B が停止中で、`in_service` のメンバー（蓄電所A・蓄電所C）に consumer / consumer component を含む `multi_component` がないため `null` になる（[説明書 §5](vpp-api-v1.md#5-リアルタイム状態取得-status-statusdetails)。需要家B が稼働中で DR を実行していなければ 0）。メンバーの `dr_active` は、停止中でも当該メンバーの値を返す。

### B.2.2 `/status/details`（詳細）

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "status": 0,                          // 0: in service, 9: out of service
  "active_sku": null,
  "has_warning": 1,                     // 配下に警告のあるメンバーが 1 台以上存在すれば 1
  "active_power": {
    "current_kw": -48.3,                // [kW] VPP 全体の現在電力（稼働中のメンバーのみ合算）
    "baseline_kw": 0.0,                 // [kW] VPP 全体のベースライン（稼働中のメンバーのみ合算）
    "delta_kw": -48.3,                  // [kW] VPP 全体の実測差分 = current_kw - baseline_kw
    "dispatched_delta_kw": -49.0,       // [kW] VPP 全体の実行中の指令Δ電力の合計
    "fcr_active": 0,                    // 配下に FCR 自立運転中の EMS が 1 台以上存在すれば 1
    "fcr_response_kw": null             // [kW] VPP 全体の FCR 応動可能量（いずれかのメンバーで FCR を含む指令の実行中に非 null）
  },
  "capacity": {
    "import_energy_available": 2990.0,  // [kWh] 稼働中の battery メンバーと、battery component を含む multi_component メンバーのみ合算
    "export_energy_available": 10898.0, // [kWh] 稼働中の battery メンバーと、battery component を含む multi_component メンバーのみ合算
    "import_power_available": 75.0,     // [kW] 稼働中のメンバーのみ合算
    "export_power_available": 90.0      // [kW] 稼働中のメンバーのみ合算
  },
  "resource_state": {
    "dr_active": null                   // in_service のメンバーに consumer を含むメンバーがないため null（需要家B は停止中）
  },
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "label": "蓄電所A",
      "allocation_weight": 100,
      "status": 0,
      "has_warning": 0,
      "active_sku": null,
      "last_dispatch_status": "dispatched",
      "measure_timestamp": "2026-04-04T10:29:55Z",
      "active_power": {
        "current_kw": -24.0,
        "baseline_kw": 0.0,
        "delta_kw": -24.0,
        "dispatched_delta_kw": -24.5,
        "fcr_active": 0,
        "fcr_response_kw": null,
        "output_control_limit": 100,
        "output_control_reason": null
      },
      "capacity": {
        "import_energy_available": 2090.0,
        "export_energy_available": 4598.0,
        "import_power_available": 30.0,
        "export_power_available": 45.0
      },
      "resource_state": {
        "soc": 65
      }
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "label": "需要家B",
      "allocation_weight": 100,
      "status": 9,
      "has_warning": 1,
      "active_sku": null,
      "last_dispatch_status": "skipped_out_of_service",
      "measure_timestamp": "2026-04-04T10:29:58Z",
      "active_power": {
        "current_kw": 0.0,
        "baseline_kw": 30.0,
        "delta_kw": -30.0,
        "dispatched_delta_kw": null,
        "fcr_active": 0,
        "fcr_response_kw": null,
        "output_control_limit": null,
        "output_control_reason": null
      },
      "capacity": {
        "import_power_available": 0.0,
        "export_power_available": 0.0
      },
      "resource_state": {
        "dr_active": 0,
        "dr_target_reduction_kw": null,
        "dr_actual_reduction_kw": null
      }
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "label": "蓄電所C",
      "allocation_weight": 100,
      "status": 0,
      "has_warning": 0,
      "active_sku": null,
      "last_dispatch_status": "dispatched",
      "measure_timestamp": "2026-04-04T10:29:56Z",
      "active_power": {
        "current_kw": -24.3,
        "baseline_kw": 0.0,
        "delta_kw": -24.3,
        "dispatched_delta_kw": -24.5,
        "fcr_active": 0,
        "fcr_response_kw": null,
        "output_control_limit": 100,
        "output_control_reason": null
      },
      "capacity": {
        "import_energy_available": 900.0,
        "export_energy_available": 6300.0,
        "import_power_available": 45.0,
        "export_power_available": 45.0
      },
      "resource_state": {
        "soc": 80
      }
    }
  ],
  "timestamp": "2026-04-04T10:30:00Z"   // API 応答時刻
}
```

## B.3 `/control/active_power`

> 有効電力指令はすべて `type: "schedule"` 形式です（`type: "immediate"` は v1.5 で廃止、[説明書 §6](vpp-api-v1.md#6-有効電力制御-controlactive_power) 参照）。レスポンス例と B.4 の一覧の例では、その例に関係しない `null` のフィールド（`contracted_kw` / `compound_breakdown` / `fcr_response_kw` / `skip_reason` / `cancel_status` など）は省略しています。

**成功時（スケジュール登録）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully.",
  "control_type": "schedule",
  "delta_kw": -49.0,
  "sku": null,
  "schedule_id": "vsch_001",
  "start_time": "2026-04-04T14:00:00Z",
  "end_time": "2026-04-04T16:00:00Z",
  "uncovered_kw": 0.0,
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "label": "蓄電所A",
      "allocation_weight": 100,
      "baseline_kw": 0.0,
      "delta_kw": -24.5,
      "dispatch_status": "pending"
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "label": "需要家B",
      "allocation_weight": 100,
      "baseline_kw": 25.0,
      "delta_kw": null,
      "dispatch_status": "skipped_out_of_service"
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "label": "蓄電所C",
      "allocation_weight": 100,
      "baseline_kw": 0.0,
      "delta_kw": -24.5,
      "dispatch_status": "pending"
    }
  ],
  "timestamp": "2026-04-04T10:30:00Z"
}
```

> `dispatch_status: pending` のメンバーへの `delta_kw` および `uncovered_kw` は登録時点の計算値（予定値）。`start_time` の時点で必ず配分を計算し直し、実行中はメンバーの `status` の変化または削除があったときだけ計算し直す（`allocation_weight` は指令時点の値を使用。削除したメンバーへの配分も、実行時に残りのメンバーへ再按分する。[説明書 §6.12](vpp-api-v1.md#612-実行時の再評価)）。[説明書 §7.1](vpp-api-v1.md#71-get-controlactive_powerschedules一覧取得) の一覧では、`uncovered_kw` と `dispatch_status` は実行時の結果に更新され、`members[].delta_kw` は POST 時点の値のまま。連系点目標電力（概念値）は `baseline_kw + delta_kw` でクライアント側が派生算出する。

**成功時（FCR スケジュール登録）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "FCR schedule registered successfully.",
  "control_type": "schedule",
  "delta_kw": null,
  "fcr_response_kw": 60.0,
  "sku": "fcr",
  "schedule_id": "vsch_fcr_001",
  "start_time": "2026-04-04T18:00:00Z",
  "end_time": "2026-04-04T21:00:00Z",
  "uncovered_kw": 0.0,
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "label": "蓄電所A",
      "allocation_weight": 100,
      "fcr_response_kw": 30.0,
      "baseline_kw": 0.0,
      "delta_kw": null,
      "dispatch_status": "pending"
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "label": "需要家B",
      "allocation_weight": 100,
      "fcr_response_kw": null,
      "baseline_kw": 25.0,
      "delta_kw": null,
      "dispatch_status": "skipped_out_of_service"
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "label": "蓄電所C",
      "allocation_weight": 100,
      "fcr_response_kw": 30.0,
      "baseline_kw": 0.0,
      "delta_kw": null,
      "dispatch_status": "pending"
    }
  ],
  "timestamp": "2026-04-04T10:30:00Z"
}
```

> **FCR の按分**: 時間帯は需給調整市場の商品ブロック（3 時間）の 18:00〜21:00（`vsch_001` の 14:00〜16:00 とは重ならない）。`fcr_response_kw: 60.0` が `fcr_capable: true` の蓄電所A・蓄電所C（weight 100/100）に均等按分され、各 `fcr_response_kw: 30.0`（B.2.1 の可用電力の範囲内のため `uncovered_kw: 0.0`）。需要家B は停止中のため `skipped_out_of_service`（`fcr_capable: false` でもあるが、停止中が優先される。[説明書 §6.4.2](vpp-api-v1.md#642-メンバー単位の整合性チェック) の skip 理由の優先順位）。`in_service` であれば `skipped_incompatible`（FCR 応動不可）となる。

### B.3.1 待機指令（実行中の指令を待機に切り替える）

14:00〜16:00 に実行中の `vsch_001`（上記「成功時（スケジュール登録）」）を、14:40:30 に POST して 14:42 以降を待機に切り替える場合（[説明書 §6.5 待機指令の配信](vpp-api-v1.md#65-待機指令の配信)）。指令をなくして自律運転に戻す場合は、待機指令ではなく DELETE で取り消す（[B.4.2](#b42-controlactive_powerschedules削除)）。

リクエスト:

```json
{
  "type": "schedule",
  "sku": null,
  "delta_kw": 0.0,
  "start_time": "2026-04-04T14:42:00Z",
  "end_time": "2026-04-04T16:00:00Z",
  "member_baselines": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "baseline_kw": 0.0 },
    { "ems_id": "b2c3d4e5f6789012345678901234abcd", "baseline_kw": 25.0 },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "baseline_kw": 0.0 }
  ]
}
```

レスポンス:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully.",
  "control_type": "schedule",
  "delta_kw": 0.0,
  "sku": null,
  "schedule_id": "vsch_002",
  "start_time": "2026-04-04T14:42:00Z",
  "end_time": "2026-04-04T16:00:00Z",
  "uncovered_kw": 0.0,
  "affected_schedules": [
    { "schedule_id": "vsch_001", "action": "split",   "start_time": "2026-04-04T14:00:00Z", "end_time": "2026-04-04T14:42:00Z" },
    { "schedule_id": "vsch_002", "action": "created", "start_time": "2026-04-04T14:42:00Z", "end_time": "2026-04-04T16:00:00Z" }
  ],
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "label": "蓄電所A",
      "allocation_weight": 100,
      "baseline_kw": 0.0,
      "delta_kw": 0.0,
      "dispatch_status": "pending"
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "label": "需要家B",
      "allocation_weight": 100,
      "baseline_kw": 25.0,
      "delta_kw": 0.0,
      "dispatch_status": "pending"
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "label": "蓄電所C",
      "allocation_weight": 100,
      "baseline_kw": 0.0,
      "delta_kw": 0.0,
      "dispatch_status": "pending"
    }
  ],
  "timestamp": "2026-04-04T14:40:30Z"
}
```

> 実行中の `vsch_001` は 14:42 までの部分（14:00〜14:42、既存 ID）を残して分割され、14:42〜16:00 は待機指令 `vsch_002` に置き換わる。待機指令は停止中の需要家Bを含む全メンバーへ配信され（[説明書 §6.5 待機指令の配信](vpp-api-v1.md#65-待機指令の配信)）、各メンバーの物理 EMS 上の個別スケジュールも、同じ時間帯が待機指令で上書きされる。

> この例では、待機中も各メンバーのベースラインを維持するため、元の指令と同じ `member_baselines` を指定している（需要家B は consumer 単機メンバーのため、物理 EMS では `/baseline` の登録値が使われる。待機指令の開始時刻 14:42 を含む 14:30 スロットの登録値も 25.0 の想定）。待機指令では `member_baselines` を省略できるが、省略したメンバーへは `baseline_kw` なしで配信され（物理 EMS 上は 0。consumer 単機メンバーは `/baseline` の登録値）、レスポンスの `members[].baseline_kw` は `null` になる（[説明書 §6.5 待機指令の配信](vpp-api-v1.md#65-待機指令の配信)）。上書き後の一覧は [B.4.3](#b43-待機指令による上書き後の一覧) を参照。

### B.3.2 三次調整力①の指令（`contracted_kw` の按分）

VPP が三次調整力①を 49 kW 落札した例（提供期間は 2026-04-05 の 12:00〜15:00。[説明書 §11 B-2](vpp-api-v1.md#b-2-二次三次調整力s-frr--frr--rr--rr-fit)）。落札後に暫定スケジュール `vsch_010`（`delta_kw: 0.0`、`contracted_kw: -49.0`）を登録済みで、TSO から到達時刻 12:15・指令値 30 kW の指令を受けて上書きする（需要家B は引き続き停止中の想定）。

リクエスト（11:56 に送信）:

```json
{
  "type": "schedule",
  "sku": "rr",
  "delta_kw": -30.0,
  "contracted_kw": -49.0,
  "start_time": "2026-04-05T12:15:00Z",
  "end_time": "2026-04-05T15:00:00Z",
  "member_baselines": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "baseline_kw": 0.0 },
    { "ems_id": "b2c3d4e5f6789012345678901234abcd", "baseline_kw": 25.0 },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "baseline_kw": 0.0 }
  ]
}
```

レスポンス:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully.",
  "control_type": "schedule",
  "delta_kw": -30.0,
  "contracted_kw": -49.0,
  "sku": "rr",
  "schedule_id": "vsch_011",
  "start_time": "2026-04-05T12:15:00Z",
  "end_time": "2026-04-05T15:00:00Z",
  "uncovered_kw": 0.0,
  "affected_schedules": [
    { "schedule_id": "vsch_010", "action": "split",   "start_time": "2026-04-05T12:00:00Z", "end_time": "2026-04-05T12:15:00Z" },
    { "schedule_id": "vsch_011", "action": "created", "start_time": "2026-04-05T12:15:00Z", "end_time": "2026-04-05T15:00:00Z" }
  ],
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "label": "蓄電所A",
      "allocation_weight": 100,
      "baseline_kw": 0.0,
      "delta_kw": -15.0,
      "contracted_kw": -24.5,
      "dispatch_status": "pending"
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "label": "需要家B",
      "allocation_weight": 100,
      "baseline_kw": 25.0,
      "delta_kw": null,
      "contracted_kw": null,
      "dispatch_status": "skipped_out_of_service"
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "label": "蓄電所C",
      "allocation_weight": 100,
      "baseline_kw": 0.0,
      "delta_kw": -15.0,
      "contracted_kw": -24.5,
      "dispatch_status": "pending"
    }
  ],
  "timestamp": "2026-04-05T11:56:00Z"
}
```

> `contracted_kw: -49.0` は、`delta_kw` の分配対象の蓄電所A・蓄電所C（weight 100/100）へ按分され、各 −24.5（[説明書 §6.10.1 `contracted_kw` の按分](vpp-api-v1.md#6101-contracted_kw-の按分)）。停止中の需要家B は `null`。各物理 EMS は、指令値（−15.0）どおりに運転し、約定量 24.5 kW 分の容量を維持する。上書きの POST は `contracted_kw` を引き継がないので、上書きのたびに指定する。

### B.3.3 複合商品の指令（`compound_breakdown` の按分）

VPP が複合商品（一次調整力 20 kW、三次調整力① 40 kW）を落札した例（提供期間は 2026-04-06 の 12:00〜15:00）。暫定スケジュール `vsch_020`（`delta_kw: 0.0`、`fcr_response_kw: 20.0`、同じ `compound_breakdown`）を登録済みで、三次調整力①の指令（到達時刻 12:15・指令値 30 kW）を受けて上書きする（需要家B は引き続き停止中の想定）。

リクエスト（11:56 に送信）:

```json
{
  "type": "schedule",
  "sku": "compound",
  "delta_kw": -30.0,
  "fcr_response_kw": 20.0,
  "compound_breakdown": { "fcr_response_kw": 20.0, "rr": -40.0 },
  "start_time": "2026-04-06T12:15:00Z",
  "end_time": "2026-04-06T15:00:00Z",
  "member_baselines": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "baseline_kw": 0.0 },
    { "ems_id": "b2c3d4e5f6789012345678901234abcd", "baseline_kw": 25.0 },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "baseline_kw": 0.0 }
  ]
}
```

レスポンス:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully.",
  "control_type": "schedule",
  "delta_kw": -30.0,
  "fcr_response_kw": 20.0,
  "compound_breakdown": { "fcr_response_kw": 20.0, "rr": -40.0 },
  "sku": "compound",
  "schedule_id": "vsch_021",
  "start_time": "2026-04-06T12:15:00Z",
  "end_time": "2026-04-06T15:00:00Z",
  "uncovered_kw": 0.0,
  "affected_schedules": [
    { "schedule_id": "vsch_020", "action": "split",   "start_time": "2026-04-06T12:00:00Z", "end_time": "2026-04-06T12:15:00Z" },
    { "schedule_id": "vsch_021", "action": "created", "start_time": "2026-04-06T12:15:00Z", "end_time": "2026-04-06T15:00:00Z" }
  ],
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "label": "蓄電所A",
      "allocation_weight": 100,
      "fcr_response_kw": 10.0,
      "baseline_kw": 0.0,
      "delta_kw": -15.0,
      "compound_breakdown": { "fcr_response_kw": 10.0, "rr": -20.0 },
      "dispatch_status": "pending"
    },
    {
      "ems_id": "b2c3d4e5f6789012345678901234abcd",
      "label": "需要家B",
      "allocation_weight": 100,
      "fcr_response_kw": null,
      "baseline_kw": 25.0,
      "delta_kw": null,
      "compound_breakdown": null,
      "dispatch_status": "skipped_out_of_service"
    },
    {
      "ems_id": "c3d4e5f6789012345678901234abcdef",
      "label": "蓄電所C",
      "allocation_weight": 100,
      "fcr_response_kw": 10.0,
      "baseline_kw": 0.0,
      "delta_kw": -15.0,
      "compound_breakdown": { "fcr_response_kw": 10.0, "rr": -20.0 },
      "dispatch_status": "pending"
    }
  ],
  "timestamp": "2026-04-06T11:56:00Z"
}
```

> `delta_kw` と `fcr_response_kw` は、`fcr_capable: true` の蓄電所A・蓄電所C へ按分される（各 −15.0 と 10.0）。内訳の `rr`（−40.0）は weight で按分して各 −20.0、`fcr_response_kw` キーは按分せず、各メンバーの `fcr_response_kw` の配分値（10.0）と同じ値になる（[説明書 §6.10.2 `compound_breakdown` の按分](vpp-api-v1.md#6102-compound_breakdown-の按分)）。トップレベルの `compound_breakdown` はリクエストの指定値のまま。

## B.4 有効電力スケジュール管理

### B.4.1 `/control/active_power/schedules`（一覧取得）

14:00 以降のスケジュールを取得する例（B.3 の `vsch_fcr_001`（18:00〜21:00）は B.4.2 で削除済み）。

```
GET /v1/vpp/{vpp_id}/control/active_power/schedules?start_time_from=2026-04-04T14:00:00Z&start_time_to=2026-04-05T00:00:00Z
Authorization: Bearer {access_token}
```

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "schedules": [
    {
      "schedule_id": "vsch_001",
      "control_type": "schedule",
      "delta_kw": -49.0,
      "sku": null,
      "start_time": "2026-04-04T14:00:00Z",
      "end_time": "2026-04-04T16:00:00Z",
      "created_at": "2026-04-04T10:30:00Z",
      "cancelled_at": null,
      "uncovered_kw": 0.0,
      "members": [
        {
          "ems_id": "a1b2c3d4e5f6789012345678901234ab",
          "label": "蓄電所A",
          "allocation_weight": 100,
          "baseline_kw": 0.0,
          "delta_kw": -24.5,
          "dispatch_status": "pending"
        },
        {
          "ems_id": "b2c3d4e5f6789012345678901234abcd",
          "label": "需要家B",
          "allocation_weight": 100,
          "baseline_kw": 25.0,
          "delta_kw": null,
          "dispatch_status": "skipped_out_of_service"
        },
        {
          "ems_id": "c3d4e5f6789012345678901234abcdef",
          "label": "蓄電所C",
          "allocation_weight": 100,
          "baseline_kw": 0.0,
          "delta_kw": -24.5,
          "dispatch_status": "pending"
        }
      ]
    }
  ],
  "timestamp": "2026-04-04T10:40:00Z"
}
```

### B.4.2 `/control/active_power/schedules`（削除）

**開始前のスケジュールの取り消し（200 OK）**:

```
DELETE /v1/vpp/{vpp_id}/control/active_power/schedules?schedule_id=vsch_fcr_001
Authorization: Bearer {access_token}
```

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule cancelled successfully",
  "schedule_id": "vsch_fcr_001",
  "affected_schedules": [
    { "schedule_id": "vsch_fcr_001", "action": "deleted", "start_time": "2026-04-04T18:00:00Z", "end_time": "2026-04-04T21:00:00Z" }
  ],
  "members": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "label": "蓄電所A", "cancel_status": "cancelled" },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "label": "蓄電所C", "cancel_status": "cancelled" }
  ],
  "timestamp": "2026-04-04T10:35:00Z"
}
```

> [B.3](#b3-controlactive_power) で登録した FCR スケジュール `vsch_fcr_001`（開始前）を取り消す例。スケジュールごと削除される。需要家B は POST 時点でスキップされ、物理 EMS にスケジュールを登録していないため、`members[]` に含まれない。

**実行中のスケジュールの取り消し（200 OK、打ち切り）**:

14:00〜16:00 に実行中の `vsch_001` を、14:40:30 に取り消す例（取り消しの時刻は 14:42。[B.3.1](#b31-待機指令実行中の指令を待機に切り替える) の待機指令を POST せず、指令をなくす場合。[説明書 §7.2](vpp-api-v1.md#72-delete-controlactive_powerschedules削除)）。

```
DELETE /v1/vpp/{vpp_id}/control/active_power/schedules?schedule_id=vsch_001
Authorization: Bearer {access_token}
```

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule cancelled successfully",
  "schedule_id": "vsch_001",
  "affected_schedules": [
    { "schedule_id": "vsch_001", "action": "split", "start_time": "2026-04-04T14:00:00Z", "end_time": "2026-04-04T14:42:00Z" }
  ],
  "members": [
    { "ems_id": "a1b2c3d4e5f6789012345678901234ab", "label": "蓄電所A", "cancel_status": "cancelled" },
    { "ems_id": "c3d4e5f6789012345678901234abcdef", "label": "蓄電所C", "cancel_status": "cancelled" }
  ],
  "timestamp": "2026-04-04T14:40:30Z"
}
```

> 取り消しの時刻は、受付時刻（14:40:30）+1分を分単位に切り上げた 14:42。`vsch_001` は 14:42 までの部分（既存 ID）が残り、14:42 以降は取り消される。蓄電所A・蓄電所C の物理 EMS 上の個別スケジュールも 14:42 で打ち切られ、14:42 以降は指令のない状態（自律運転）に移行する。取り消し後の一覧（[説明書 §7.1](vpp-api-v1.md#71-get-controlactive_powerschedules一覧取得)）では、`vsch_001` は `"end_time": "2026-04-04T14:42:00Z"`、`"cancelled_at": "2026-04-04T14:40:30Z"` となる。

**時間帯指定の取り消し**:

```
DELETE /v1/vpp/{vpp_id}/control/active_power/schedules?start_time=2026-04-04T15:00:00Z&end_time=2026-04-04T16:00:00Z
Authorization: Bearer {access_token}
```

> 15:00〜16:00 にかかる VPP スケジュールをまとめて取り消す例。後勝ちルールで分割され複数の `schedule_id` にまたがった指令の取り消しに使う。レスポンスは上と同じ形式で、`schedule_id` を含まない。

### B.4.3 待機指令による上書き後の一覧

[B.3.1](#b31-待機指令実行中の指令を待機に切り替える) の待機指令の POST 後、14:45 に一覧を取得した例（リクエストは B.4.1 と同じ。`start_time_from=2026-04-04T14:00:00Z`）。

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "schedules": [
    {
      "schedule_id": "vsch_001",
      "control_type": "schedule",
      "delta_kw": -49.0,
      "sku": null,
      "start_time": "2026-04-04T14:00:00Z",
      "end_time": "2026-04-04T14:42:00Z",
      "created_at": "2026-04-04T10:30:00Z",
      "cancelled_at": null,
      "uncovered_kw": 0.0,
      "members": [
        {
          "ems_id": "a1b2c3d4e5f6789012345678901234ab",
          "label": "蓄電所A",
          "allocation_weight": 100,
          "baseline_kw": 0.0,
          "delta_kw": -24.5,
          "dispatch_status": "dispatched"
        },
        {
          "ems_id": "b2c3d4e5f6789012345678901234abcd",
          "label": "需要家B",
          "allocation_weight": 100,
          "baseline_kw": 25.0,
          "delta_kw": null,
          "dispatch_status": "skipped_out_of_service"
        },
        {
          "ems_id": "c3d4e5f6789012345678901234abcdef",
          "label": "蓄電所C",
          "allocation_weight": 100,
          "baseline_kw": 0.0,
          "delta_kw": -24.5,
          "dispatch_status": "dispatched"
        }
      ]
    },
    {
      "schedule_id": "vsch_002",
      "control_type": "schedule",
      "delta_kw": 0.0,
      "sku": null,
      "start_time": "2026-04-04T14:42:00Z",
      "end_time": "2026-04-04T16:00:00Z",
      "created_at": "2026-04-04T14:40:30Z",
      "cancelled_at": null,
      "uncovered_kw": 0.0,
      "members": [
        {
          "ems_id": "a1b2c3d4e5f6789012345678901234ab",
          "label": "蓄電所A",
          "allocation_weight": 100,
          "baseline_kw": 0.0,
          "delta_kw": 0.0,
          "dispatch_status": "dispatched"
        },
        {
          "ems_id": "b2c3d4e5f6789012345678901234abcd",
          "label": "需要家B",
          "allocation_weight": 100,
          "baseline_kw": 25.0,
          "delta_kw": 0.0,
          "dispatch_status": "dispatched"
        },
        {
          "ems_id": "c3d4e5f6789012345678901234abcdef",
          "label": "蓄電所C",
          "allocation_weight": 100,
          "baseline_kw": 0.0,
          "delta_kw": 0.0,
          "dispatch_status": "dispatched"
        }
      ]
    }
  ],
  "timestamp": "2026-04-04T14:45:00Z"
}
```

> `vsch_001` は 14:42 までの部分だけが残り、14:42〜16:00 は待機指令 `vsch_002` になる。待機指令は停止中の需要家Bにも配信され、実行時刻に停止中のままでも `dispatch_status` は `dispatched` となる（[説明書 §6.5 待機指令の配信](vpp-api-v1.md#65-待機指令の配信)）。

## B.5 `/measurements/active_power`

2026-04-04 の 00:00〜03:00 の商品ブロックで、二次調整力②（`frr`）の TSO の指令（到達時刻 00:30、VPP 全体 `delta_kw: -73.5`、各メンバー −24.5）に応動中の、01:00 の時点のレコードを示す例（この時点では需要家B も稼働中。B.2 の停止は同じ日の 10:30 の時点）。提供期間の開始（00:00）から最初の指令の到達時刻までは、暫定スケジュール（`delta_kw: 0.0`）の実行中のため、`dispatched_delta_kw` は 0 になる。

> `data[]` は紙面の都合で 01:00 の 1 件のみ表示しています（実際は、計測欠損がなければ 180 要素）。その例に関係しない `null` の `compound_breakdown`（top-level と `members[]`）は省略しています。

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "request_id": "vpp_report_req_001",
  "start_time": "2026-04-04T00:00:00Z",
  "end_time": "2026-04-04T03:00:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "timestamp": "2026-04-04T01:00:00Z",
      "current_kw": -49.0,
      "baseline_kw": 30.0,
      "delta_kw": -79.0,
      "dispatched_delta_kw": -73.5,
      "fcr_response_kw": null,
      "active_sku": "frr",
      "members": [
        {
          "ems_id": "a1b2c3d4e5f6789012345678901234ab",
          "current_kw": -24.5,
          "baseline_kw": 0.0,
          "delta_kw": -24.5,
          "dispatched_delta_kw": -24.5,
          "fcr_response_kw": null,
          "output_control_limit": 100,
          "soc": 65,
          "active_sku": "frr",
          "dr_active": null,
          "dr_target_reduction_kw": null,
          "dr_actual_reduction_kw": null,
          "irradiance_w_m2": null,
          "actual_frequency": 50.0
        },
        {
          "ems_id": "b2c3d4e5f6789012345678901234abcd",
          "current_kw": 5.5,
          "baseline_kw": 30.0,
          "delta_kw": -24.5,
          "dispatched_delta_kw": -24.5,
          "fcr_response_kw": null,
          "output_control_limit": null,
          "soc": null,
          "active_sku": "frr",
          "dr_active": 1,
          "dr_target_reduction_kw": 24.5,
          "dr_actual_reduction_kw": 24.5,
          "irradiance_w_m2": null,
          "actual_frequency": 50.0
        },
        {
          "ems_id": "c3d4e5f6789012345678901234abcdef",
          "current_kw": -30.0,
          "baseline_kw": 0.0,
          "delta_kw": -30.0,
          "dispatched_delta_kw": -24.5,
          "fcr_response_kw": null,
          "output_control_limit": 100,
          "soc": 72,
          "active_sku": "frr",
          "dr_active": null,
          "dr_target_reduction_kw": null,
          "dr_actual_reduction_kw": null,
          "irradiance_w_m2": null,
          "actual_frequency": 50.0
        }
      ]
    }
  ],
  "timestamp": "2026-04-05T10:30:00Z"
}
```

> **`data[]` 要素の top-level 集計値**: 各時刻における配下 `in_service` メンバーの `members[].current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `fcr_response_kw` の合算（`null` は除外）。`active_sku` は VPP レベルで応動中の SKU（`in_service` メンバーのうち `active_sku` が `null` のメンバーを除いて判定し、値がすべて同じならその値、異なれば `"mixed"`、全メンバー `null` なら `null`）。
>
> **`actual_frequency` は VPP top-level に含まれない**: 系統周波数は合算が意味を成さないため、メンバー側（`members[].actual_frequency`）のみで返却する。同一系統上のメンバーは同じ値を観測するため、クライアントは `null` でない任意のメンバーの値を参照すればよい（周波数を計測していないメンバー・取得できなかった時刻では `null`）。VPP の top-level は kW 系の集計値と `active_sku` だけで、種別固有の項目（`soc`、`dr_active` など）と `actual_frequency` はメンバー側のみ。

> **`current_kw` / `delta_kw` / `baseline_kw` の関係**: `current_kw` は連系点での実測絶対電力（受電+/送電-）、`baseline_kw` は基準電力、`delta_kw` は両者の差分（実測の連系点Δ電力 = `current_kw - baseline_kw`、FCR 応動中も値を返す）。物理 EMS API [§4.2](ems-openapi-v2.md#42-電力フィールドの関係式) と同義。

## B.6 `/measurements/energy`

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "request_id": "vpp_energy_req_001",
  "start_time": "2026-04-01T00:00:00Z",
  "end_time": "2026-05-01T00:00:00Z",
  "dr_dispatched_count": 12,
  "dr_total_dispatched_minutes": 720,
  "data": [
    {
      "start_time": "2026-04-01T00:00:00Z",
      "end_time": "2026-05-01T00:00:00Z",
      "import_kwh": 33280.0,
      "export_kwh": 14647.3,
      "self_consumed_kwh": 2458.1,
      "dr_delivered_kwh": 294.0,
      "curtailed_kwh": 48.0,
      "imbalance_kwh": -23.7,
      "members": [
        {
          "ems_id": "a1b2c3d4e5f6789012345678901234ab",
          "import_kwh": 5400.0,
          "export_kwh": 4860.0
        },
        {
          "ems_id": "b2c3d4e5f6789012345678901234abcd",
          "import_kwh": 20880.0,
          "export_kwh": 0.0,
          "baseline_kwh": 21600.0,
          "grid_to_load_kwh": 20880.0,
          "consumption_kwh": 20880.0,
          "dr_delivered_kwh": 294.0
        },
        {
          "ems_id": "c3d4e5f6789012345678901234abcdef",
          "import_kwh": 4500.0,
          "export_kwh": 4050.0
        },
        {
          "ems_id": "e5f6789012345678901234abcdef0123",
          "import_kwh": 0.0,
          "export_kwh": 5737.3,
          "baseline_kwh": 5761.0,
          "fip_export_kwh": 5737.3,
          "curtailed_kwh": 48.0,
          "manual_curtailed_kwh": 0.0,
          "imbalance_kwh": -23.7
        },
        {
          "ems_id": "d4e5f6789012345678901234abcdef01",
          "import_kwh": 2500.0,
          "export_kwh": 0.0,
          "baseline_kwh": 0.0,
          "self_consumed_kwh": 2458.1,
          "non_subsidized_export_kwh": 0.0,
          "grid_to_load_kwh": 2500.0,
          "consumption_kwh": 4958.1,
          "curtailed_kwh": 0.0,
          "manual_curtailed_kwh": 0.0,
          "dr_delivered_kwh": 0.0
        }
      ]
    }
  ],
  "timestamp": "2026-05-01T10:30:00Z"
}
```

> 上記は `interval_seconds` 省略時の例（**期間全体を 1 レコード**として `data[]` に格納）。
>
> `members[]` の `e5f6…`（FIP 発電所）と `d4e5…`（複合サイト）は、4 月 4 日 0:00 より前に削除したメンバーの想定（[B.1.1](#b11-get-members一覧取得) の時点（4 月 4 日 10:00）の一覧には含まれない。2 台の値は登録されていた約 3 日間の累積）。`d4e5…` は完全自家消費型（battery + generator(PV、non_subsidized) + consumer、系統送電なし。`site_capability.balancing_responsible: false` のため `imbalance_kwh` は返さない。battery は PV の余剰のみで充電し、`grid_to_load_kwh` は `import_kwh` と同じ）の構成。`dr_delivered_kwh` は DR 発動時間帯（計 720 分）だけの集計で、期間全体の `baseline_kwh - import_kwh` とは一致しない（計測欠損と `status: 9` の時間帯は集計から除く）。`e5f6…` の `curtailed_kwh: 48.0` は、理由が `other` の出力制御による抑制量の想定で、理由別の内訳（`manual_curtailed_kwh` など）には含まれない（`curtailed_kwh` ≥ 内訳の合計。差は `output_control_reason: "other"` の抑制量。物理 EMS API [§9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy)）。`fit_curtailed_kwh` は FIT 区分ではないため、`non_firm_curtailed_kwh` はノンファーム型接続のサイトではないため、返さない。この例は consumer と `multi_component` のメンバーを含むので、`data[]` の集計値に `self_consumed_kwh` / `dr_delivered_kwh` も返る（該当するメンバーがない kWh 系のフィールドは返さず、カウンタは 0 を返す。説明書 §8.2 の `interval_seconds` 指定時の例）。期間内に一部だけ登録されていたメンバーも、登録されていた間の累積値を返す（[説明書 §8.2](vpp-api-v1.md#82-post-measurementsenergy電力量履歴)）。

## B.7 エラーレスポンス

### B.7.1 バリデーションエラー（パラメータ範囲外）

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 400,
    "message": "Invalid parameter",
    "details": "end_time must be within 24 hours after start_time",
    "error_type": "invalid_parameter",
    "parameter": "end_time",
    "received_value": "2026-04-05T16:00:00Z",
    "valid_range": "2026-04-04T14:01:00Z to 2026-04-05T14:00:00Z"
  },
  "timestamp": "2026-04-04T10:30:00Z"
}
```

### B.7.2 レートリミット超過（429）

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
