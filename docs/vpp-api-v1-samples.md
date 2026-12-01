# VPP API v1 サンプル集

**対象バージョン**: 1.5
**本編**: [ENECloud EMS VPP API 説明書](vpp-api-v1.md)

> 本書は [VPP API 説明書](vpp-api-v1.md) のリクエスト／レスポンスのサンプル集です。
> フィールドの定義・制約・バリデーションは本編の該当節を参照してください。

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

> 本節のサンプルは、別途登録した運用指令（`sku: null`、VPP 全体 `delta_kw: -49.0`）が実行中の時点の例（需要家B は停止中のためスキップ）。

### B.2.1 `/status`（概要）

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "status": 0,                           // 0: in service, 9: out of service
  "fcr_active": 0,                       // 配下に FCR 自立運転中の EMS が1台以上存在
  "dr_active": 0,                        // 配下に DR 削減モード実行中の EMS が1台以上存在
  "import_energy_available": 2990.0,   // [kWh] battery かつ稼働中のみ合算
  "export_energy_available": 10898.0,   // [kWh] battery かつ稼働中のみ合算
  "import_power_available": 75.0,    // [kW] 稼働中のみ合算
  "export_power_available": 90.0,    // [kW] 稼働中のみ合算
  "current_kw": -29.4,             // [kW] 全体現在電力
  "baseline_kw": 0.0,              // [kW] 全体ベースライン（稼働中合算）
  "delta_kw": -29.4,               // [kW] 全体実測差分 = current_kw - baseline_kw
  "dispatched_delta_kw": -49.0,    // [kW] VPP全体の実行中指令Δ電力合計
  "has_warning": 1,                      // 配下に1台でも警告メンバーが存在
  "members": [
    {
      "ems_id": "a1b2c3d4e5f6789012345678901234ab",
      "status": 0,
      "fcr_active": 0,
      "current_kw": -29.4,
      "baseline_kw": 0.0,
      "delta_kw": -29.4,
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
      "current_kw": 0.0,
      "baseline_kw": 0.0,
      "delta_kw": 0.0,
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
  "timestamp": "2026-04-04T10:30:00Z"
}
```

> 概要は `resource_type` を返却しないため、種別固有項目（`import_energy_available` / `export_energy_available` / `dr_active` 等）の有無はメンバーごとに変動する（クライアントは事前取得した `resource_type` で解釈）。

### B.2.2 `/status/details`（詳細）

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "status": 0,                           // 0: in service, 9: out of service
  "active_sku": null,
  "has_warning": 1,
  "active_power": {
    "current_kw": -29.4,           // [kW] 全体現在電力（全resource_type・稼働中のみ合算）
    "baseline_kw": 0.0,            // [kW] 全体ベースライン（稼働中のみ）
    "delta_kw": -29.4,             // [kW] 全体実測差分 = current_kw - baseline_kw
    "dispatched_delta_kw": -49.0,  // [kW] VPP全体の実行中指令Δ電力合計
    "fcr_active": 0,                     // 配下に FCR 自立運転中の EMS が1台以上存在
    "fcr_response_kw": null              // [kW] VPP 全体の FCR 応動可能量、いずれかのメンバーで FCR を含む指令の実行中に非null
  },
  "capacity": {
    "import_energy_available": 2990.0,   // [kWh] battery かつ稼働中のみ合算
    "export_energy_available": 10898.0,   // [kWh] battery かつ稼働中のみ合算
    "import_power_available": 75.0,    // [kW] 稼働中のみ合算
    "export_power_available": 90.0     // [kW] 稼働中のみ合算
  },
  "resource_state": {
    "dr_active": 0                       // 配下に DR 削減モード実行中の EMS が1台以上存在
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
        "current_kw": -29.4,
        "baseline_kw": 0.0,
        "delta_kw": -29.4,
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
        "current_kw": 0.0,
        "baseline_kw": 0.0,
        "delta_kw": 0.0,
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
  "timestamp": "2026-04-04T10:30:00Z"   // API応答時刻（ISO 8601形式）
}
```

## B.3 `/control/active_power`

> 有効電力指令はすべて `type: "schedule"` 形式です（`type: "immediate"` は v1.5 で廃止、[説明書 §6](vpp-api-v1.md#6-有効電力制御-controlactive_power) 参照）。

**成功時（スケジュール登録）**:

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully.",
  "control_type": "schedule",
  "delta_kw": -49.0,
  "sku": "rr",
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

> `dispatch_status: pending` のメンバーへの `delta_kw` および `uncovered_kw` は登録時点の計算値（予定値）。実行時に `in_service` 状態を再評価して配分し直す（`allocation_weight` は指令時点の値を使用。削除したメンバーへの配分も、実行時に残りのメンバーへ再按分する）。§7.1 の一覧では、`uncovered_kw` と `dispatch_status` は実行時の結果に更新され、`members[].delta_kw` は POST 時点の値のまま。連系点目標電力（概念値）は `baseline_kw + delta_kw` でクライアント側が派生算出する。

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
  "start_time": "2026-04-04T16:00:00Z",
  "end_time": "2026-04-04T20:00:00Z",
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

> **FCR の按分**: `fcr_response_kw: 60` が `fcr_capable: true` の蓄電所A・蓄電所C（weight 100/100）に均等按分され、各 `fcr_response_kw: 30`（B.2.1 の可用電力の範囲内のため `uncovered_kw: 0.0`）。需要家B は停止中のため `skipped_out_of_service`（`fcr_capable: false` でもあるが、停止中が優先される。[説明書 §6](vpp-api-v1.md#バリデーション一覧) の skip 理由の優先順位）。`in_service` であれば `skipped_incompatible`（FCR 応動不可）となる。

### B.3.1 待機指令（実行中の指令を待機に切り替える）

14:00〜16:00 に実行中の `vsch_001`（上記「成功時（スケジュール登録）」）を、14:40:30 に POST して 14:42 以降を待機に切り替える場合（[説明書 §6 待機指令の配信](vpp-api-v1.md#待機指令の配信)）。指令をなくして自律運転に戻す場合は、待機指令ではなく DELETE で取り消す（[B.4.2](#b42-controlactive_powerschedules削除)）。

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

> 実行中の `vsch_001` は 14:42 までの部分（14:00〜14:42、既存 ID）を残して分割され、14:42〜16:00 は待機指令 `vsch_002` に置き換わる。待機指令は停止中の需要家Bを含む全メンバーへ配信され（[説明書 §6 待機指令の配信](vpp-api-v1.md#待機指令の配信)）、各メンバーの物理 EMS 上の個別スケジュールも、同じ時間帯が待機指令で上書きされる。

> この例では、待機中も各メンバーのベースラインを維持するため、元の指令と同じ `member_baselines` を指定している（需要家B は consumer 単機メンバーのため、物理 EMS では `/baseline` の登録値が使われる。待機指令の開始時刻 14:42 を含む 14:30 スロットの登録値も 25.0 の想定）。待機指令では `member_baselines` を省略できるが、省略したメンバーへは `baseline_kw` なしで配信され（物理 EMS 上は 0。consumer 単機メンバーは `/baseline` の登録値）、レスポンスの `members[].baseline_kw` は `null` になる（[説明書 §6 待機指令の配信](vpp-api-v1.md#待機指令の配信)）。上書き後の一覧は [B.4.3](#b43-待機指令による上書き後の一覧) を参照。

## B.4 有効電力スケジュール管理

### B.4.1 `/control/active_power/schedules`（一覧取得）

14:00 以降のスケジュールを取得する例（B.3 の `vsch_fcr_001`（16:00〜20:00）は B.4.2 で削除済み）。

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
      "sku": "rr",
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
    { "schedule_id": "vsch_fcr_001", "action": "deleted", "start_time": "2026-04-04T16:00:00Z", "end_time": "2026-04-04T20:00:00Z" }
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

> 取り消しの時刻は、受付時刻（14:40:30）+1分を分単位に切り上げた 14:42。`vsch_001` は 14:42 までの部分（既存 ID）が残り、14:42 以降は取り消される。蓄電所A・蓄電所C の物理 EMS 上の個別スケジュールも 14:42 で打ち切られ、14:42 以降は指令のない状態（自律運転）に移行する。取り消し後の一覧（§7.1）では、`vsch_001` は `"end_time": "2026-04-04T14:42:00Z"`、`"cancelled_at": "2026-04-04T14:40:30Z"` となる。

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
      "sku": "rr",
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

> `vsch_001` は 14:42 までの部分だけが残り、14:42〜16:00 は待機指令 `vsch_002` になる。待機指令は停止中の需要家Bにも配信され、実行時刻に停止中のままでも `dispatch_status` は `dispatched` となる（[説明書 §6 待機指令の配信](vpp-api-v1.md#待機指令の配信)）。

## B.5 `/measurements/active_power`

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "request_id": "vpp_report_req_001",
  "start_time": "2026-04-04T00:00:00Z",
  "end_time": "2026-04-05T00:00:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "timestamp": "2026-04-04T00:00:00Z",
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

> **`data[]` 要素の top-level 集計値**: 各時刻における配下 `in_service` メンバーの `members[].current_kw` / `baseline_kw` / `delta_kw` / `dispatched_delta_kw` / `fcr_response_kw` の合算（`null` は除外）。`active_sku` は VPP レベルで応動中の SKU（全 `in_service` メンバーで一致する場合のみ当該値、不一致時は `"mixed"`、全メンバー `null` なら `null`）。
>
> **`actual_frequency` は VPP top-level に含まれない**: 系統周波数は合算が意味を成さないため、メンバー側（`members[].actual_frequency`）のみで返却する。同一系統上のメンバーは同じ値を観測するため、クライアントは任意メンバーの値を参照すればよい。物理 EMS API `/measurements/active_power` の `data[]` 要素と**同じフィールド構成** + `members[]` の追加（および `actual_frequency` のメンバー側のみ）が差分。

> **`current_kw` / `delta_kw` / `baseline_kw` の関係**: `current_kw` は連系点での実測絶対電力（受電+/送電-）、`baseline_kw` は基準電力、`delta_kw` は両者の差分（実測の連系点Δ電力 = `current_kw - baseline_kw`、FCR 応動中も値を返す）。物理 EMS API [§4.2](ems-openapi-v2.md#42-電力フィールドの関係式) と同義。

## B.6 `/measurements/energy`

```json
{
  "vpp_id": "f1b2c3d4e5f6789012345678901234ab",
  "request_id": "vpp_energy_req_001",
  "start_time": "2026-04-01T00:00:00Z",
  "end_time": "2026-04-30T23:59:59Z",
  "dr_dispatched_count": 12,
  "dr_total_dispatched_minutes": 720,
  "data": [
    {
      "start_time": "2026-04-01T00:00:00Z",
      "end_time": "2026-04-30T23:59:59Z",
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
> `members[]` の `e5f6…`（FIP 発電所）と `d4e5…`（複合サイト）は、4 月 4 日 0:00 より前に削除したメンバーの想定（[B.1.1](#b11-get-members一覧取得) の時点（4 月 4 日 10:00）の一覧には含まれない。2 台の値は登録されていた約 3 日間の累積）。`d4e5…` は完全自家消費型（battery + generator(PV、non_subsidized) + consumer、系統送電なし。`site_capability.balancing_responsible: false` のため `imbalance_kwh` は返さない。battery は PV の余剰のみで充電し、`grid_to_load_kwh` は `import_kwh` と同じ）の構成。`dr_delivered_kwh` は DR 発動時間帯（計 720 分）だけの集計で、期間全体の `baseline_kwh - import_kwh` とは一致しない。期間内に一部だけ登録されていたメンバーも、登録されていた間の累積値を返す（[説明書 §8.2](vpp-api-v1.md#82-post-measurementsenergy電力量履歴)）。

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
