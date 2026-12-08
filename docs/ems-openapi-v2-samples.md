# EMS OpenAPI v2 サンプル集

**対象バージョン**: 2.4
**本編**: [ENECloud EMS OpenAPI 説明書 v2](ems-openapi-v2.md)

> 本書は [EMS OpenAPI 説明書 v2](ems-openapi-v2.md) のリクエスト／レスポンスのサンプル集です。
>
> フィールドの定義・制約・バリデーションは説明書の該当節を参照してください。本書の「説明書 §x」は、説明書の節を指します。
>
> サンプルの時刻はすべて UTC です（JST = UTC+9）。日射量などの値は説明用で、原則として時刻の昼夜とは対応していません（時間帯を明記した例（B.2.9 / B.7.4 の揚水のポンプ運転、B.6.2 の当日調整）を除く）。
>
> レスポンスの例では、その例に関係しない `null` のフィールドは省略しています（[説明書 §5.1](ems-openapi-v2.md#51-データ形式)。B.4・B.5 のほか、B.2・B.7・B.9 など、すべての節の例に当てはまります）。
>
> 本サンプル集の `ems_id` は例示用です。[VPP API サンプル集](vpp-api-v1-samples.md) にも同じ ID が出てきますが、本サンプル集のサイトとは別のサイトを表します。

---


本書は、全 API のリクエスト／レスポンスの JSON サンプルを API ごと（B.1〜B.9）にまとめ、エラーレスポンスの例を B.10 にまとめたものです（API ごとの節にも、その API に固有のエラーの例があります）。説明書の各 API の節には項目定義だけを記載し、サンプルは本書の該当節を参照する構成です。

### B.1 認証

#### B.1.1 `/auth/refresh`

リクエスト:

```
POST /auth/refresh
Authorization: Bearer {refresh_token}
```

レスポンス（200 OK）:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 2592000,
  "expires_at": "2025-07-13T10:30:00Z"
}
```

> `expires_at` は発行時刻（この例では 2025-06-13T10:30:00Z）の 30 日後（`expires_in` = 2,592,000 秒）。

### B.2 `/status` `/status/details`

> リクエストは `GET /v2/ems/{id}/status`（概要）/ `GET /v2/ems/{id}/status/details`（詳細）。レスポンスのフィールド粒度・種別固有項目は [説明書 §9.2](ems-openapi-v2.md#92-リアルタイム状態取得-status-statusdetails) 参照。
>
> 代表 3 件（B.2.1 battery / B.2.3 consumer / B.2.4 PV+battery+負荷）は概要・詳細の両サンプルを掲載、その他は **詳細レスポンス例** として掲載する（概要は [説明書 §9.2.1](ems-openapi-v2.md#921-status-概要) の項目表に従い該当フィールドを抽出すれば再現可能）。

#### B.2.1 蓄電所（battery）

**リクエスト**:

```
GET /v2/ems/{id}/status            # 概要
GET /v2/ems/{id}/status/details    # 詳細
Authorization: Bearer {access_token}
```

**概要レスポンス（`/status`）**:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "status": 0,
  "fcr_active": 0,
  "import_energy_available": 2090.0,
  "export_energy_available": 4598.0,
  "import_power_available": 1999.0,
  "export_power_available": 1999.0,
  "current_kw": 1185.3,
  "baseline_kw": 0.0,
  "delta_kw": 1185.3,
  "dispatched_delta_kw": 1200.0,
  "output_control_limit": 100,
  "has_warning": 0,
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z"
}
```

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "status": 0,
  "has_warning": 0,
  "active_sku": null,
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": 1185.3,
    "baseline_kw": 0.0,
    "delta_kw": 1185.3,
    "dispatched_delta_kw": 1200.0,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": 100,
    "output_control_reason": null
  },
  "capacity": {
    "import_energy_available": 2090.0,
    "export_energy_available": 4598.0,
    "import_power_available": 1999.0,
    "export_power_available": 1999.0
  },
  "resource_state": {
    "soc": 65
  }
}
```

> 1200kW 充電指令に対し実測 1185.3kW（達成度 98.8%）。`active_power.delta_kw - dispatched_delta_kw = -14.7` の乖離は PCS 応答誤差。`has_warning: 0` のため警告なし。詳細では SOC を `resource_state` ブロックに、実行期間中のスケジュールの指令結果をトップレベルの `last_dispatch_status` に返す。`site_capability` ブロック（`fcr_capable` / `dr_capable` / `marketable` 等）の静的属性は `/specifications` で別取得。`reactive_power` / `tso_dispatch_detail` ブロックは現行版では未返却。

#### B.2.2 発電所（generator、FIP・ノンファーム連系）

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "b2c3d4e5f6789012345678901234abcd",
  "status": 0,
  "has_warning": 0,
  "active_sku": null,
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": -1230.5,
    "baseline_kw": -1500.0,
    "delta_kw": 269.5,
    "dispatched_delta_kw": 270.0,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": 90,
    "output_control_reason": "non_firm_congestion"
  },
  "capacity": {
    "export_power_available": 1350.0
  },
  "resource_state": {
    "irradiance_w_m2": 720
  }
}
```

> 計画発電量 1,500 kW（`baseline_kw: -1500.0`）に対し、運用指令で 270 kW 抑制（`dispatched_delta_kw: 270.0`）。出力制御上限 90%（定格 1,500 kW の 1,350 kW、B.3.2）の範囲内で 1,230.5 kW を送電。`fcr_capable` / `dr_capable` 等の component 静的属性、および `site_capability` / `site_constraints` ブロックは `/specifications` で取得。`reactive_power` / `tso_dispatch_detail` ブロックは現行版では未返却。

#### B.2.3 需要家（consumer、DR応動中）

**概要レスポンス（`/status`）**:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "status": 0,
  "fcr_active": 0,
  "dr_active": 1,
  "import_power_available": 2000.0,
  "current_kw": 850.2,
  "baseline_kw": 1000.0,
  "delta_kw": -149.8,
  "dispatched_delta_kw": -200.0,
  "output_control_limit": null,
  "has_warning": 0,
  "measure_timestamp": "2025-06-13T14:30:00Z",
  "timestamp": "2025-06-13T14:30:05Z"
}
```

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "status": 0,
  "has_warning": 0,
  "active_sku": "negawatt-spot",
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T14:30:00Z",
  "timestamp": "2025-06-13T14:30:05Z",
  "active_power": {
    "current_kw": 850.2,
    "baseline_kw": 1000.0,
    "delta_kw": -149.8,
    "dispatched_delta_kw": -200.0,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": null,
    "output_control_reason": null
  },
  "capacity": {
    "import_power_available": 2000.0
  },
  "resource_state": {
    "dr_active": 1,
    "dr_target_reduction_kw": 200.0,
    "dr_actual_reduction_kw": 149.8
  }
}
```

> `dr_capable` / `contract_kw` 等の consumer component 静的属性および `site_capability` ブロックは `/specifications` で取得。`reactive_power` / `tso_dispatch_detail` ブロックは現行版では未返却。

#### B.2.4 PV+battery+負荷

**概要レスポンス（`/status`）**:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "status": 0,
  "fcr_active": 0,
  "dr_active": 0,
  "import_power_available": 2000.0,
  "export_power_available": 2000.0,
  "import_energy_available": 1500.0,
  "export_energy_available": 2500.0,
  "current_kw": 350.5,
  "baseline_kw": 0.0,
  "delta_kw": 350.5,
  "dispatched_delta_kw": null,
  "output_control_limit": 100,
  "has_warning": 0,
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z"
}
```

> 概要では `components[]` 配列は返却されない。component 個別の状態は `/status/details` で取得する。

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "status": 0,
  "has_warning": 0,
  "active_sku": null,
  "last_dispatch_status": null,
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": 350.5,
    "baseline_kw": 0.0,
    "delta_kw": 350.5,
    "dispatched_delta_kw": null,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": 100,
    "output_control_reason": null
  },
  "capacity": {
    "import_energy_available": 1500.0,
    "export_energy_available": 2500.0,
    "import_power_available": 2000.0,
    "export_power_available": 2000.0
  },
  "resource_state": {
    "dr_active": 0,
    "components": [
      {
        "component_id": "bat-1",
        "component_type": "battery",
        "status": 0,
        "active_power": {
          "current_kw": -200.0,
          "fcr_active": 0,
          "output_control_limit": 100
        },
        "capacity": {
          "import_energy_available": 1500.0,
          "export_energy_available": 2500.0,
          "import_power_available": 1999.0,
          "export_power_available": 1999.0
        },
        "resource_state": {
          "soc": 60
        }
      },
      {
        "component_id": "pv-1",
        "component_type": "generator",
        "status": 0,
        "active_power": {
          "current_kw": -800.0,
          "fcr_active": 0,
          "output_control_limit": 100,
          "output_control_reason": null
        },
        "capacity": {
          "export_power_available": 1000.0
        },
        "resource_state": {
          "irradiance_w_m2": 720
        }
      },
      {
        "component_id": "load-1",
        "component_type": "consumer",
        "status": 0,
        "active_power": {
          "current_kw": 1350.5,
          "fcr_active": 0
        },
        "capacity": {
          "import_power_available": 2000.0
        },
        "resource_state": {
          "dr_active": 0,
          "dr_target_reduction_kw": null,
          "dr_actual_reduction_kw": null
        }
      }
    ]
  }
}
```

> `site_capability` / `site_constraints`（`voltage_class` / `measurement_point` / `site_import_max_kw` / `site_export_max_kw`）および各 component の静的属性（`fcr_capable` / `dr_capable` 等）はすべて `/specifications` で取得。各 component も同じ階層構造（`active_power` / `capacity` / `resource_state`）でフィールドサブセットを返す。`reactive_power` / `tso_dispatch_detail` ブロックは現行版では未返却。

> **可用量の値**: `bat-1` の `import_power_available` / `export_power_available` は定格（B.3.6 の `import_pwr_max` / `export_pwr_max` = 1999.0）で、現在の充放電（200 kW 放電中）の分は差し引かない（B.2.1 と同じ）。可用電力量は、定格容量 5,000 kWh・SOC 運用範囲 10〜90%（B.3.6）・SOC 60% から、`import_energy_available` = 5,000 × (90 − 60)% = 1,500 kWh、`export_energy_available` = 5,000 × (60 − 10)% = 2,500 kWh。サイトの `import_power_available` / `export_power_available` は連系点の値で、component の可用電力の合計と、連系点の上限（`site_import_max_kw` / `site_export_max_kw`）の小さいほうとしている（[説明書 §9.2.1](ems-openapi-v2.md#921-status-概要)）。この例では、受電側は `bat-1`（1999.0）と `load-1`（2000.0）の合計 3999.0 が `site_import_max_kw`（2000.0）を超えるため 2000.0、送電側は `bat-1`（1999.0）と `pv-1`（1000.0）の合計 2999.0 が `site_export_max_kw`（2000.0）を超えるため 2000.0。`pv-1` の `export_power_available: 1000.0` は、天候・出力制御を反映した値で、定格（B.3.6 の `rated_output_kw` = 1300.0）より小さい。


#### B.2.5 工場+battery（需給調整双方向応動、逆潮流不可）

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "f1a2c3d4e5f6789012345678901234ab",
  "status": 0,
  "has_warning": 0,
  "active_sku": "fcr",
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": 1200.0,
    "baseline_kw": 1500.0,
    "delta_kw": -300.0,
    "dispatched_delta_kw": null,
    "fcr_active": 1,
    "fcr_response_kw": 800.0,
    "output_control_limit": 100
  },
  "capacity": {
    "import_energy_available": 1750.0,
    "export_energy_available": 2250.0,
    "import_power_available": 2000.0,
    "export_power_available": 0.0
  },
  "resource_state": {
    "dr_active": 0,
    "components": [
      {
        "component_id": "load-1",
        "component_type": "consumer",
        "status": 0,
        "active_power": { "current_kw": 1500.0, "fcr_active": 0 },
        "capacity": { "import_power_available": 2000.0 },
        "resource_state": { "dr_active": 0, "dr_target_reduction_kw": null, "dr_actual_reduction_kw": null }
      },
      {
        "component_id": "bat-1",
        "component_type": "battery",
        "status": 0,
        "active_power": { "current_kw": -300.0, "fcr_active": 1, "fcr_response_kw": 800.0, "output_control_limit": 100 },
        "capacity": { "import_energy_available": 1750.0, "export_energy_available": 2250.0, "import_power_available": 800.0, "export_power_available": 800.0 },
        "resource_state": { "soc": 55 }
      }
    ]
  }
}
```

> **構成のポイント**:
>
> - サイト `active_power.current_kw: 1200.0`（受電）= 工場消費 1500 − battery 放電 300（自家消費）
> - `site_export_max_kw: 0.0`（逆潮流不可）は `/specifications` で取得（静的属性）
> - `active_power.fcr_active: 1` = battery が FCR 周波数応動を実行中
> - 工場負荷は通常運転を維持（FCR は battery が担当）。FCR の応動では `dr_active` を変えないため、`dr_active` は 0
> - FCR の応動レンジ（`baseline_kw ± fcr_response_kw` = 700.0〜2300.0）の上側が連系点の上限（`site_import_max_kw: 2000.0`）を超える分は、実行時にクリップされる（[説明書 §10.4](ems-openapi-v2.md#104-一次調整力fcr)）
> - battery（`bat-1`）は定格容量 5,000 kWh・SOC 運用範囲 10〜90% の想定（このサイトの `/specifications` の例は掲載していない）。SOC 55% から、`import_energy_available` = 5,000 × (90 − 55)% = 1,750 kWh、`export_energy_available` = 5,000 × (55 − 10)% = 2,250 kWh
> - サイトの `import_power_available` / `export_power_available` は連系点の値で、component の可用電力の合計と、連系点の上限の小さいほう（[説明書 §9.2.1](ems-openapi-v2.md#921-status-概要)）。`site_import_max_kw: 2000.0`・`site_export_max_kw: 0.0` の想定で、受電側は `load-1`（2000.0。契約電力ベース）と `bat-1`（800.0）の合計 2800.0 が `site_import_max_kw` を超えるため 2000.0、送電側は `bat-1`（800.0）が `site_export_max_kw`（0.0）を超えるため 0.0
> - サイトの `output_control_limit` は、battery を含むサイトなので返す（generator を含まないため `output_control_reason` は `null`（この例では省略））。`load-1` は consumer なので `capacity` は `import_power_available` だけを返す
> - `site_capability` / `site_constraints`（`dr_capable` / `fcr_capable` / `site_*_max_kw` 等）および各 component の静的属性は `/specifications` で取得

#### B.2.6 PV+battery（発電事業者連系、FIP・送電中）

consumer なしの FIP-PV+蓄電サイト（発電事業者連系、[説明書 §3.3](ems-openapi-v2.md#33-サイトの典型構成)）。逆潮流可能で送電中の状態。

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "e5f6789012345678901234abcdef0123",
  "status": 0,
  "has_warning": 0,
  "active_sku": "jepx-da",
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": -1700.0,
    "baseline_kw": -1500.0,
    "delta_kw": -200.0,
    "dispatched_delta_kw": -200.0,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": 100,
    "output_control_reason": null
  },
  "capacity": {
    "import_energy_available": 1250.0,
    "export_energy_available": 2750.0,
    "import_power_available": 100.0,
    "export_power_available": 2000.0
  },
  "resource_state": {
    "components": [
      {
        "component_id": "pv-1",
        "component_type": "generator",
        "status": 0,
        "active_power": { "current_kw": -1500.0, "fcr_active": 0, "output_control_limit": 100, "output_control_reason": null },
        "capacity": { "export_power_available": 1500.0 },
        "resource_state": { "irradiance_w_m2": 850 }
      },
      {
        "component_id": "bat-1",
        "component_type": "battery",
        "status": 0,
        "active_power": { "current_kw": -200.0, "fcr_active": 0, "output_control_limit": 100 },
        "capacity": { "import_energy_available": 1250.0, "export_energy_available": 2750.0, "import_power_available": 800.0, "export_power_available": 800.0 },
        "resource_state": { "soc": 65 }
      }
    ]
  }
}
```

> `site_capability` / `site_constraints` および各 component の静的属性（`fcr_capable` 等）は `/specifications` で取得。battery（`bat-1`）は定格容量 5,000 kWh・SOC 運用範囲 10〜90% の想定（このサイトの `/specifications` の例は掲載していない）。SOC 65% から、`import_energy_available` = 5,000 × (90 − 65)% = 1,250 kWh、`export_energy_available` = 5,000 × (65 − 10)% = 2,750 kWh。

> **可用電力の値**: サイトの `import_power_available` / `export_power_available` は連系点の値で、component の可用電力の合計と、連系点の上限の小さいほう（[説明書 §9.2.1](ems-openapi-v2.md#921-status-概要)）。`site_import_max_kw: 100.0`・`site_export_max_kw: 2000.0` の想定で、受電側は `bat-1`（800.0）が `site_import_max_kw` を超えるため 100.0、送電側は `pv-1`（1500.0）と `bat-1`（800.0）の合計 2300.0 が `site_export_max_kw` を超えるため 2000.0。


#### B.2.7 単独 FIT-PV（generator 単機、発電中）

蓄電池併設できない FIT-PV の単機例。FIT サイトは指令の対象外で、この例では待機指令を含めスケジュールがないため、`baseline_kw` は 0、`delta_kw` は `current_kw` と同じ値になる。

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "f6789012345678901234abcdef012345",
  "status": 0,
  "has_warning": 0,
  "active_sku": null,
  "last_dispatch_status": null,
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": -1450.0,
    "baseline_kw": 0.0,
    "delta_kw": -1450.0,
    "dispatched_delta_kw": null,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": 100,
    "output_control_reason": null
  },
  "capacity": {
    "export_power_available": 1500.0
  },
  "resource_state": {
    "irradiance_w_m2": 850
  }
}
```

> `generator_kind` / `fcr_capable` 等の component 静的属性および `site_capability` ブロックは `/specifications` で取得。

#### B.2.8 火力発電所（generator、thermal、FCR 応動中）

LNG 火力（`generator_kind: "thermal"`）が FCR で双方向応動中の例。

**詳細レスポンス（`/status/details`）**:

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
  "capacity": {
    "export_power_available": 130000.0
  },
  "resource_state": {}
}
```

> **解釈**: 計画発電量 100,000 kW（`active_power.baseline_kw: -100000.0`）に対し、現時点で 100,200 kW 送電中（周波数偏差に追従して微増）。応動レンジは ±30,000 kW（70,000 〜 130,000 kW 送電）。`generator_kind` / `fcr_capable` 等の component 静的属性および `site_capability` は `/specifications` で取得。本サンプルは `reactive_power` / `tso_dispatch_detail` ブロック未返却の現行版形式。`tso_dispatch_detail` を含む将来拡張イメージは [説明書 §9.2.2 サンプル（火力発電所）](ems-openapi-v2.md#922-statusdetails-詳細) 参照。

#### B.2.9 揚水発電所（generator、pumped_storage、ポンプ運転中）

揚水発電（`generator_kind: "pumped_storage"`）が昼間（03:00 UTC = JST 12:00、太陽光の余剰時間帯）にポンプ運転（受電方向）している例。

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "b3c4d5e6f7890123456789abcdef0123",
  "status": 0,
  "has_warning": 0,
  "active_sku": null,
  "last_dispatch_status": "dispatched",
  "measure_timestamp": "2025-06-13T03:00:00Z",
  "timestamp": "2025-06-13T03:00:05Z",
  "active_power": {
    "current_kw": 250000.0,
    "baseline_kw": 250000.0,
    "delta_kw": 0.0,
    "dispatched_delta_kw": 0.0,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": 100,
    "output_control_reason": null
  },
  "capacity": {
    "export_power_available": 0.0
  },
  "resource_state": {}
}
```

> **解釈**: 上池への揚水（ポンプ運転）中、`current_kw: 250000.0`（受電方向 = 系統からの受電 250,000 kW）。ポンプ運転計画を `baseline_kw: 250000.0` とする待機指令（`sku: null`、`delta_kw: 0.0`）が実行中で、`baseline_kw: 250000.0` はその値。揚水発電所は発電/ポンプ運転で双方向の `current_kw` を取りうる稀有な generator。

#### B.2.10 蓄電池 FCR 応動中（battery、fcr_active=1）

**詳細レスポンス（`/status/details`）**:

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
    "output_control_limit": 100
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

> **応動状態の解釈**:
>
> - `active_sku: "fcr"` = FCR 約定時間帯にあること（約定中）
> - `fcr_active: 1` = EMS制御装置の自立運転モードが有効（周波数偏差応動可能）
> - `fcr_response_kw: 1999.0` = 約定中の応動可能量（±1999 kW）
> - `current_kw: -45.2` = 現時点で周波数偏差に応じて微小放電中（実応動、応動レンジ内）

#### B.2.11 需要家 DR 非応動中（consumer、dr_active=0）

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "status": 0,
  "has_warning": 0,
  "active_sku": null,
  "last_dispatch_status": null,
  "measure_timestamp": "2025-06-13T10:30:00Z",
  "timestamp": "2025-06-13T10:30:05Z",
  "active_power": {
    "current_kw": 1050.0,
    "baseline_kw": 0.0,
    "delta_kw": 1050.0,
    "dispatched_delta_kw": null,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": null
  },
  "capacity": {
    "import_power_available": 2000.0
  },
  "resource_state": {
    "dr_active": 0,
    "dr_target_reduction_kw": null,
    "dr_actual_reduction_kw": null
  }
}
```

> **DR 非応動時の振る舞い**: `dr_active: 0`、`dr_target_reduction_kw / dr_actual_reduction_kw / active_sku` はすべて `null`。`baseline_kw: 0.0` は当該 30 分スロットのベースライン値が `/baseline` に未登録の場合（[説明書 §9.6](ems-openapi-v2.md#96-ベースライン管理-baseline) 参照）。

#### B.2.12 status=9（out of service、battery）

PCS 停止または通信断で計測無効状態。

**詳細レスポンス（`/status/details`）**:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "status": 9,
  "has_warning": 1,
  "active_sku": null,
  "last_dispatch_status": null,
  "measure_timestamp": "2025-06-13T11:00:00Z",
  "timestamp": "2025-06-13T11:30:05Z",
  "active_power": {
    "current_kw": null,
    "baseline_kw": 0.0,
    "delta_kw": null,
    "dispatched_delta_kw": null,
    "fcr_active": 0,
    "fcr_response_kw": null,
    "output_control_limit": 100
  },
  "capacity": {
    "import_energy_available": 0.0,
    "export_energy_available": 0.0,
    "import_power_available": 0.0,
    "export_power_available": 0.0
  },
  "resource_state": {
    "soc": 72
  }
}
```

> **out_of_service の挙動**: `status: 9`、`active_power.current_kw: null`、`active_power.delta_kw: null`（`current_kw - baseline_kw` が計算不能）、`capacity` の 4 項目が 0（`status: 9` の component を合計に含めないため。[説明書 §9.2.1](ems-openapi-v2.md#921-status-概要)）。`dispatched_delta_kw` も `null`（この時刻には実行期間中のスケジュールがないため。実行期間中であっても `status: 9` の間はスケジュールを実行せず `null`。スケジュール登録自体は警告付きで受理される、B.4.6）。この例では、停止に伴う警告があるため `has_warning: 1`。`measure_timestamp` は最後の有効計測時刻。`resource_state.soc` は最後の計測値が残っている可能性あり（参考値）。

### B.3 `/specifications`

> リクエストは `GET /v2/ems/{id}/specifications`（共通）。レスポンスは `components[]` 構成に応じて返却フィールドが変動します。

#### B.3.1 蓄電所（battery）

リクエスト:

```
GET /v2/ems/{id}/specifications
Authorization: Bearer {access_token}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "site_capability": {
    "fcr_capable": true,
    "dr_capable": false,
    "reverse_flow_allowed": true,
    "marketable": ["fcr", "s-frr", "frr", "rr", "rr-fit", "compound", "jepx-da", "jepx-ttv"],
    "balancing_responsible": false,
    "non_firm_connection": false
  },
  "site_constraints": {
    "voltage_class": "high",
    "measurement_point": "grid",
    "site_import_max_kw": 1999.0,
    "site_export_max_kw": 1999.0
  },
  "components": [
    {
      "component_id": "bat-1",
      "component_type": "battery",
      "rated_cap": 8360.0,
      "import_pwr_max": 1999.0,
      "export_pwr_max": 1999.0,
      "soc_op_max": 90,
      "soc_op_min": 10,
      "fcr_capable": true
    }
  ],
  "effective_from": "2025-06-13T00:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> **計測点**: 本サンプルは受電点（`"grid"`）。機器点（`"device"`）の選択可否は制度・運用ルールに基づき EMS運用担当が審査（[説明書 §3.6](ems-openapi-v2.md#36-計測点受電点--機器点) 参照）。

#### B.3.2 発電所（generator、PV、FIP・ノンファーム）

```json
{
  "ems_id": "b2c3d4e5f6789012345678901234abcd",
  "site_capability": {
    "fcr_capable": false,
    "dr_capable": false,
    "reverse_flow_allowed": true,
    "marketable": ["jepx-da", "jepx-ttv"],
    "balancing_responsible": true,
    "non_firm_connection": true
  },
  "site_constraints": {
    "voltage_class": "high",
    "measurement_point": "grid",
    "site_import_max_kw": 50.0,
    "site_export_max_kw": 1500.0
  },
  "components": [
    {
      "component_id": "pv-1",
      "component_type": "generator",
      "generator_kind": "pv",
      "pv_capacity_kw": 1800.0,
      "rated_output_kw": 1500.0,
      "fcr_capable": false
    }
  ],
  "effective_from": "2025-06-13T00:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> **FIP 区分の表現**: 本サイトは FIP 認定。`balancing_responsible: true` と `non_firm_connection: true` から FIP / ノンファーム連系であることが推察可能。精算は `/measurements/energy` の `fip_export_kwh` で実施。

#### B.3.3 火力発電所（generator、thermal）

LNG 火力発電所、需給調整市場 FCR/S-FRR/FRR/RR 全対応。

```json
{
  "ems_id": "a2b3c4d5e6f7890123456789abcdef01",
  "site_capability": {
    "fcr_capable": true,
    "dr_capable": false,
    "reverse_flow_allowed": true,
    "marketable": ["fcr", "s-frr", "frr", "rr", "rr-fit", "compound", "jepx-da", "jepx-ttv"],
    "balancing_responsible": true,
    "non_firm_connection": false
  },
  "site_constraints": {
    "voltage_class": "extra_high",
    "measurement_point": "grid",
    "site_import_max_kw": 5000.0,
    "site_export_max_kw": 130000.0
  },
  "components": [
    {
      "component_id": "gen-1",
      "component_type": "generator",
      "generator_kind": "thermal",
      "fuel_type": "lng",
      "rated_output_kw": 130000.0,
      "min_output_kw": 60000.0,
      "ramp_rate_kw_per_min": 5000,
      "fcr_capable": true
    }
  ],
  "effective_from": "2025-06-13T00:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.3.4 揚水発電所（generator、pumped_storage）

上池容量 2GWh、ポンプ運転時最大受電 250MW、発電時最大出力 200MW。

```json
{
  "ems_id": "b3c4d5e6f7890123456789abcdef0123",
  "site_capability": {
    "fcr_capable": true,
    "dr_capable": false,
    "reverse_flow_allowed": true,
    "marketable": ["fcr", "s-frr", "frr", "rr", "rr-fit", "compound", "jepx-da", "jepx-ttv"],
    "balancing_responsible": true,
    "non_firm_connection": false
  },
  "site_constraints": {
    "voltage_class": "extra_high",
    "measurement_point": "grid",
    "site_import_max_kw": 250000.0,
    "site_export_max_kw": 200000.0
  },
  "components": [
    {
      "component_id": "gen-1",
      "component_type": "generator",
      "generator_kind": "pumped_storage",
      "rated_output_kw": 200000.0,
      "min_output_kw": 50000.0,
      "ramp_rate_kw_per_min": 20000,
      "upper_reservoir_capacity_kwh": 2000000.0,
      "pump_input_max_kw": 250000.0,
      "fcr_capable": true
    }
  ],
  "effective_from": "2025-06-13T00:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.3.5 需要家（consumer）

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "site_capability": {
    "fcr_capable": false,
    "dr_capable": true,
    "reverse_flow_allowed": false,
    "marketable": ["negawatt-spot"],
    "balancing_responsible": false,
    "non_firm_connection": false
  },
  "site_constraints": {
    "voltage_class": "high",
    "measurement_point": "grid",
    "site_import_max_kw": 2000.0,
    "site_export_max_kw": 0.0
  },
  "components": [
    {
      "component_id": "load-1",
      "component_type": "consumer",
      "consumer_kind": "factory",
      "contract_kw": 2000.0,
      "max_demand_kw": 1850.0,
      "fcr_capable": false,
      "dr_capable": true,
      "min_dr_reduction_kw": 100.0,
      "max_dr_reduction_kw": 800.0,
      "min_dr_duration_minutes": 30,
      "min_dr_cooldown_minutes": 60
    }
  ],
  "effective_from": "2025-06-13T00:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.3.6 `components.length ≥ 2` のサイト（PV+battery+負荷、自家消費＋余剰送電型 FIP）

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "site_capability": {
    "fcr_capable": true,
    "dr_capable": true,
    "reverse_flow_allowed": true,
    "marketable": ["fcr", "s-frr", "frr", "rr", "rr-fit", "compound", "jepx-da", "jepx-ttv", "negawatt-spot"],
    "balancing_responsible": true,
    "non_firm_connection": true
  },
  "site_constraints": {
    "voltage_class": "extra_high",
    "measurement_point": "grid",
    "site_import_max_kw": 2000.0,
    "site_export_max_kw": 2000.0
  },
  "components": [
    {
      "component_id": "bat-1",
      "component_type": "battery",
      "rated_cap": 5000.0,
      "import_pwr_max": 1999.0,
      "export_pwr_max": 1999.0,
      "soc_op_max": 90,
      "soc_op_min": 10,
      "fcr_capable": true
    },
    {
      "component_id": "pv-1",
      "component_type": "generator",
      "generator_kind": "pv",
      "pv_capacity_kw": 1500.0,
      "rated_output_kw": 1300.0,
      "fcr_capable": false
    },
    {
      "component_id": "load-1",
      "component_type": "consumer",
      "consumer_kind": "factory",
      "contract_kw": 2000.0,
      "max_demand_kw": 1850.0,
      "fcr_capable": false,
      "dr_capable": true,
      "min_dr_reduction_kw": 100.0,
      "max_dr_reduction_kw": 800.0,
      "min_dr_duration_minutes": 30,
      "min_dr_cooldown_minutes": 60
    }
  ],
  "effective_from": "2025-06-13T00:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> **`components.length ≥ 2` のサイトの解釈**: PV (FIP)・battery・load の 3 component を含む。`reverse_flow_allowed: true` （余剰送電可）+ `balancing_responsible: true`（FIP 計画値同時同量）+ `non_firm_connection: true`（ノンファーム連系）で、全市場 SKU + negawatt-spot に応札可能。精算は `/measurements/energy` で `fip_export_kwh` / `dr_delivered_kwh` 等の集計フィールドを通して実施。

### B.4 `/control/active_power`

> 本節のサンプルはすべて `type: "schedule"` 形式です（`type: "immediate"` は v2.3 で廃止）。`components.length ≥ 2` のサイトへの指令はすべてサイトレベル制御です（`component_id` 指定の指令は v2.3 で廃止）。レスポンス例では、その例に関係しない `null` のフィールド（`contracted_kw` / `compound_breakdown` / `site_kw` / `fcr_response_kw` など）を省略しています（`sku` の `null` は表示しています。`dispatched_components` の中も、その例に関係しない `null` の `fcr_response_kw` は省略しています）。

#### B.4.1 蓄電所 FCR スケジュール登録（リクエスト/レスポンス）

リクエスト:

```json
{
  "type": "schedule",
  "fcr_response_kw": 1999.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-13T12:00:00Z",
  "end_time": "2025-06-13T15:00:00Z",
  "sku": "fcr"
}
```

> FCR の `fcr_response_kw` は **応動可能量（双方向幅、絶対値。0 より大きい値）**。応動レンジは `baseline_kw ± fcr_response_kw` = −1999.0 〜 +1999.0 kW。時間帯は需給調整市場の商品ブロック（3 時間）に合わせ、12:00〜15:00 としている。

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully",
  "control_type": "schedule",
  "schedule_id": "sch_001",
  "fcr_response_kw": 1999.0,
  "baseline_kw": 0.0,
  "sku": "fcr",
  "start_time": "2025-06-13T12:00:00Z",
  "end_time": "2025-06-13T15:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.4.2 発電所 jepx-ttv 修正指令スケジュール（約定量の修正を `delta_kw` で指令、発電抑制方向）

リクエスト:

```json
{
  "type": "schedule",
  "delta_kw": 700.0,
  "baseline_kw": -1500.0,
  "start_time": "2025-06-13T13:00:00Z",
  "end_time": "2025-06-13T14:00:00Z",
  "sku": "jepx-ttv"
}
```

> `baseline_kw: -1500.0`（計画発電 1500 kW 送電）に対し、時間前市場で売電量を 700 kW 減らした結果を `delta_kw: 700.0` で指令 → 連系点目標 = −800 kW（800 kW 送電に縮退）。このサイトの `marketable` は `jepx-da` / `jepx-ttv`（B.3.2）。`jepx-da` の約定分は計画発電量（`baseline_kw: -1500.0`）として扱っている（[説明書 §10.2](ems-openapi-v2.md#102-jepx-スポット市場jepx-da前日約定)）。この例では 13:00〜14:00 に `jepx-da` のスケジュールを登録していない（登録済みの場合は後勝ちで上書きし、時間帯が完全一致すれば `schedule_id` を継承する。[説明書 §9.5.1](ems-openapi-v2.md#951-スケジュール重複時の動作後勝ちルール)）。

レスポンス:

```json
{
  "ems_id": "b2c3d4e5f6789012345678901234abcd",
  "message": "Schedule registered successfully",
  "control_type": "schedule",
  "schedule_id": "sch_020",
  "delta_kw": 700.0,
  "baseline_kw": -1500.0,
  "sku": "jepx-ttv",
  "start_time": "2025-06-13T13:00:00Z",
  "end_time": "2025-06-13T14:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.4.3 需要家 DR スケジュール（削減量を `delta_kw` で指令）

リクエスト:

```json
{
  "type": "schedule",
  "delta_kw": -200.0,
  "start_time": "2025-06-13T14:00:00Z",
  "end_time": "2025-06-13T15:00:00Z",
  "sku": "negawatt-spot"
}
```

レスポンス:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "message": "DR schedule registered successfully",
  "control_type": "schedule",
  "schedule_id": "sch_010",
  "delta_kw": -200.0,
  "baseline_kw": 1000.0,
  "sku": "negawatt-spot",
  "start_time": "2025-06-13T14:00:00Z",
  "end_time": "2025-06-13T15:00:00Z",
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> `delta_kw: -200.0` で「200 kW 削減」を表現（`baseline_kw` 1000.0 + `delta_kw` −200.0 = 連系点目標 800 kW）。consumer 単機サイトでは `baseline_kw` を指定しても無視され、開始時刻を含む 30 分スロットの `/baseline` 登録値（この例では 1000 kW）がレスポンスの `baseline_kw` になる。

#### B.4.4 複数 component サイトの `delta_kw` 指令（サイトレベル）

`components.length ≥ 2` のサイト（仕様は B.3.6）でも、指令はサイト全体（連系点）の目標として指定する。各 component への配分は EMS が行い、`dispatched_components` で返却される。この例は、三次調整力①の TSO の指令（到達時刻 14:30、提供期間の終了 15:00）を 14:10 に受けて、指令値を登録するもの（暫定スケジュールを登録していないサイトの例。暫定スケジュールからの流れは [B.4.10](#b410-暫定スケジュールの登録と指令による上書きrrcontracted_kw)）。

リクエスト:

```json
{
  "type": "schedule",
  "delta_kw": -300.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-13T14:30:00Z",
  "end_time": "2025-06-13T15:00:00Z",
  "sku": "rr"
}
```

レスポンス（配分結果含む）:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "message": "Site-level schedule registered",
  "control_type": "schedule",
  "schedule_id": "sch_033",
  "delta_kw": -300.0,
  "baseline_kw": 0.0,
  "sku": "rr",
  "start_time": "2025-06-13T14:30:00Z",
  "end_time": "2025-06-13T15:00:00Z",
  "dispatched_components": [
    { "component_id": "bat-1", "component_type": "battery", "delta_kw": -200.0, "dispatch_status": "pending" },
    { "component_id": "pv-1", "component_type": "generator", "delta_kw": 0.0, "dispatch_status": "skipped_incompatible" },
    { "component_id": "load-1", "component_type": "consumer", "delta_kw": -100.0, "dispatch_status": "pending" }
  ],
  "timestamp": "2025-06-13T14:10:00Z"
}
```

> PV（`pv-1`）は `rr` 非対応のため配分対象外（[説明書 §7.3](ems-openapi-v2.md#73-sku--generator_kind-対応表)）。負荷（`load-1`）は DR 仕様（最小削減量 100 kW、最小継続時間 30 分）を満たす範囲で配分される（`/baseline` の登録・クールダウンを含め、配分の可否は実行時に確定する）。`dispatched_components` は登録時点の予定値。`baseline_kw` は連系点の基準値（consumer の需要分を含むサイト全体の値）で、この例では負荷と PV 発電が相殺して 0 kW の想定（[説明書 §9.4](ems-openapi-v2.md#94-有効電力制御-controlactive_power)）。

#### B.4.5 サイトレベルスケジュール（`site_kw` 指令）

連系点の目標を絶対値（`site_kw`）で指定する運用指令（`sku: null`）の例（[B.4.4](#b44-複数-component-サイトの-delta_kw-指令サイトレベル) とは別の日（2025-06-14）の例）。

リクエスト:

```json
{
  "type": "schedule",
  "site_kw": -500.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-14T14:00:00Z",
  "end_time": "2025-06-14T14:30:00Z",
  "sku": null
}
```

レスポンス（配分結果含む）:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "message": "Site-level schedule registered",
  "control_type": "schedule",
  "schedule_id": "sch_030",
  "site_kw": -500.0,
  "baseline_kw": 0.0,
  "sku": null,
  "start_time": "2025-06-14T14:00:00Z",
  "end_time": "2025-06-14T14:30:00Z",
  "dispatched_components": [
    { "component_id": "bat-1", "component_type": "battery", "delta_kw": -500.0, "dispatch_status": "pending" },
    { "component_id": "pv-1", "component_type": "generator", "delta_kw": 0.0, "dispatch_status": "skipped_incompatible" },
    { "component_id": "load-1", "component_type": "consumer", "delta_kw": 0.0, "dispatch_status": "pending" }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> `site_kw: -500.0` は、`baseline_kw: 0.0` からの差（−500 kW。送電を増やす方向）として各 component に配分される。PV（`pv-1`）は変動電源で、増出力の指令に対応できないため配分対象外（`skipped_incompatible`。[説明書 §9.4](ems-openapi-v2.md#サイトレベル制御の配分結果)）。この例では全量を蓄電池（`bat-1`）の放電に配分し、負荷（`load-1`）は配分対象だが配分量が 0 kW のため `pending`（`delta_kw: 0.0`）となる。`dispatched_components` は登録時点の予定値。

#### B.4.6 status=9 のリソースに schedule 登録（警告付き 200）

リクエスト（通常の schedule 登録と同じ。サイト側が `status: 9` の場合に警告メッセージ付きで受理される）:

```json
{
  "type": "schedule",
  "fcr_response_kw": 1999.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-14T12:00:00Z",
  "end_time": "2025-06-14T15:00:00Z",
  "sku": "fcr"
}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered. System failure or under maintenance",
  "control_type": "schedule",
  "fcr_response_kw": 1999.0,
  "baseline_kw": 0.0,
  "sku": "fcr",
  "schedule_id": "sch_002",
  "start_time": "2025-06-14T12:00:00Z",
  "end_time": "2025-06-14T15:00:00Z",
  "warning": "system_out_of_service",
  "timestamp": "2025-06-13T11:30:00Z"
}
```

#### B.4.7 実行中の指令を待機に切り替える（待機指令による上書き）

前提（15:20:30 時点の蓄電所のスケジュール。いずれも `sku: null` の運用指令）: 14:00〜18:00 の `sch_101`（`delta_kw: -1000.0`）に 15:00〜17:00 の `sch_110`（`delta_kw: -1500.0`）を後勝ちで登録し、`sch_101` が 14:00〜15:00（`sch_101`）と 17:00〜18:00（`sch_111`）に分割されている状態（2025-06-20 の例。この時間帯にはほかのスケジュールはない前提）。

| schedule_id | 時間帯 | `delta_kw` | 状態 |
|---|---|---|---|
| `sch_101` | 14:00〜15:00 | -1000.0 | 完了済み |
| `sch_110` | 15:00〜17:00 | -1500.0 | 実行中 |
| `sch_111` | 17:00〜18:00 | -1000.0 | 予定（分割で発番）|

15:22〜18:00 を待機（`baseline_kw` を目標に運転）に切り替えるため、待機指令を 18:00 まで登録する（[説明書 §10.7](ems-openapi-v2.md#107-非市場応札の運用指令sku-null)）。指令をなくして自律運転に戻す場合は、待機指令ではなく DELETE で取り消す（[B.5.7](#b57-delete-実行中の指令の取り消し時間帯指定)）。

リクエスト（15:20:30 に送信）:

```json
{
  "type": "schedule",
  "sku": null,
  "delta_kw": 0.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-20T15:22:00Z",
  "end_time": "2025-06-20T18:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully",
  "control_type": "schedule",
  "schedule_id": "sch_112",
  "delta_kw": 0.0,
  "baseline_kw": 0.0,
  "sku": null,
  "start_time": "2025-06-20T15:22:00Z",
  "end_time": "2025-06-20T18:00:00Z",
  "affected_schedules": [
    { "schedule_id": "sch_110", "action": "split",   "start_time": "2025-06-20T15:00:00Z", "end_time": "2025-06-20T15:22:00Z" },
    { "schedule_id": "sch_112", "action": "created", "start_time": "2025-06-20T15:22:00Z", "end_time": "2025-06-20T18:00:00Z" },
    { "schedule_id": "sch_111", "action": "deleted", "start_time": "2025-06-20T17:00:00Z", "end_time": "2025-06-20T18:00:00Z" }
  ],
  "timestamp": "2025-06-20T15:20:30Z"
}
```

> 実行中の `sch_110` は 15:22 までの部分（15:00〜15:22、既存 ID）を残して分割され、分割で発番された `sch_111` は全体が待機指令の範囲に入るため削除される。15:22〜18:00 は待機指令の期間（`baseline_kw` を目標に運転）となる。待機中も元の指令と同じ基準値を保つ場合は、`baseline_kw` に元の指令と同じ値（この例では 0.0）を指定する。

#### B.4.8 複数 component サイトの FCR 指令（サイトレベル）

`components.length ≥ 2` のサイト（仕様は B.3.6）への FCR 指令。FCR 応動可能量はサイト全体の `fcr_response_kw` で指定し、各 component への配分は `dispatched_components[].fcr_response_kw` で返却される。時間帯は商品ブロック（3 時間）の 15:00〜18:00（[B.4.4](#b44-複数-component-サイトの-delta_kw-指令サイトレベル) の指令の時間帯 14:30〜15:00 とは重ならない。B.4.4 の指令は、この POST（10:30）より後の 14:10 に登録される）。

リクエスト:

```json
{
  "type": "schedule",
  "fcr_response_kw": 1000.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-13T15:00:00Z",
  "end_time": "2025-06-13T18:00:00Z",
  "sku": "fcr"
}
```

レスポンス（配分結果含む）:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "message": "Site-level schedule registered",
  "control_type": "schedule",
  "schedule_id": "sch_031",
  "fcr_response_kw": 1000.0,
  "baseline_kw": 0.0,
  "sku": "fcr",
  "start_time": "2025-06-13T15:00:00Z",
  "end_time": "2025-06-13T18:00:00Z",
  "dispatched_components": [
    { "component_id": "bat-1", "component_type": "battery", "delta_kw": null, "fcr_response_kw": 1000.0, "dispatch_status": "pending" },
    { "component_id": "pv-1", "component_type": "generator", "delta_kw": null, "fcr_response_kw": 0.0, "dispatch_status": "skipped_incompatible" },
    { "component_id": "load-1", "component_type": "consumer", "delta_kw": null, "fcr_response_kw": 0.0, "dispatch_status": "skipped_incompatible" }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> PV（`pv-1`）と負荷（`load-1`）は `fcr_capable: false` のため配分対象外となり、FCR 応動可能量はすべて蓄電池（`bat-1`）に配分される。FCR 指令のため各要素の `delta_kw` は `null`。

#### B.4.9 複数 component サイトの `negawatt-spot` 指令（battery による負荷補填）

`components.length ≥ 2` のサイト（仕様は B.3.6）への `negawatt-spot` の指令。削減量は consumer component と battery component（放電による負荷補填）に配分される。

リクエスト:

```json
{
  "type": "schedule",
  "delta_kw": -300.0,
  "start_time": "2025-06-16T05:00:00Z",
  "end_time": "2025-06-16T05:30:00Z",
  "sku": "negawatt-spot"
}
```

レスポンス（配分結果含む）:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "message": "Site-level schedule registered",
  "control_type": "schedule",
  "schedule_id": "sch_032",
  "delta_kw": -300.0,
  "baseline_kw": 600.0,
  "sku": "negawatt-spot",
  "start_time": "2025-06-16T05:00:00Z",
  "end_time": "2025-06-16T05:30:00Z",
  "dispatched_components": [
    { "component_id": "bat-1", "component_type": "battery", "delta_kw": -200.0, "dispatch_status": "pending" },
    { "component_id": "pv-1", "component_type": "generator", "delta_kw": 0.0, "dispatch_status": "skipped_incompatible" },
    { "component_id": "load-1", "component_type": "consumer", "delta_kw": -100.0, "dispatch_status": "pending" }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> `/baseline` に 2025-06-16T05:00 のスロットの連系点の受電の基準値 600 kW が登録済みの想定。リクエストの `baseline_kw` は指定しても無視され、レスポンスの `baseline_kw` は POST 時点の登録値（600.0）になる。連系点目標は 600 + (−300) = 300 kW（受電）。battery（`bat-1`）は放電による負荷補填として 200 kW（連系点の受電が 0 を下回らない範囲）、負荷（`load-1`）は DR 仕様（最小削減量 100 kW、最小継続時間 30 分）を満たす 100 kW を分担する。PV（`pv-1`）は `negawatt-spot` の対象外。DR 履行量は連系点で評価される（[説明書 §9.6.5](ems-openapi-v2.md#965-dr-履行評価への接続)）。

#### B.4.10 暫定スケジュールの登録と指令による上書き（`rr`、`contracted_kw`）

蓄電所が三次調整力①を 1,000 kW 落札した例（提供期間は 2025-06-21 の 12:00〜15:00。[説明書 §10.5](ems-openapi-v2.md#105-二次三次調整力s-frr--frr--rr--rr-fit)）。

(1) 落札後: 暫定スケジュールを `delta_kw: 0.0` で登録し、約定量を `contracted_kw` で渡す。

リクエスト:

```json
{
  "type": "schedule",
  "sku": "rr",
  "delta_kw": 0.0,
  "contracted_kw": -1000.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-21T12:00:00Z",
  "end_time": "2025-06-21T15:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully",
  "control_type": "schedule",
  "schedule_id": "sch_120",
  "delta_kw": 0.0,
  "contracted_kw": -1000.0,
  "baseline_kw": 0.0,
  "sku": "rr",
  "start_time": "2025-06-21T12:00:00Z",
  "end_time": "2025-06-21T15:00:00Z",
  "timestamp": "2025-06-20T08:00:00Z"
}
```

> 指令を受けるまでは `baseline_kw` を目標に運転する（指令量 0）。EMS は、約定量 1,000 kW 分の放電の容量を維持する。暫定スケジュールを落札量（`delta_kw: -1000.0`）で登録すると、指令を受ける前から 1,000 kW を放電する。

(2) 当日: 提供期間の最初の指令（到達時刻 12:15）はなく（指令量 0）、TSO から 12:55 に、到達時刻 13:15・指令値 600 kW の指令を受けた。指令値で上書きする。

リクエスト（12:56 に送信）:

```json
{
  "type": "schedule",
  "sku": "rr",
  "delta_kw": -600.0,
  "contracted_kw": -1000.0,
  "baseline_kw": 0.0,
  "start_time": "2025-06-21T13:15:00Z",
  "end_time": "2025-06-21T15:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully",
  "control_type": "schedule",
  "schedule_id": "sch_121",
  "delta_kw": -600.0,
  "contracted_kw": -1000.0,
  "baseline_kw": 0.0,
  "sku": "rr",
  "start_time": "2025-06-21T13:15:00Z",
  "end_time": "2025-06-21T15:00:00Z",
  "affected_schedules": [
    { "schedule_id": "sch_120", "action": "split",   "start_time": "2025-06-21T12:00:00Z", "end_time": "2025-06-21T13:15:00Z" },
    { "schedule_id": "sch_121", "action": "created", "start_time": "2025-06-21T13:15:00Z", "end_time": "2025-06-21T15:00:00Z" }
  ],
  "timestamp": "2025-06-21T12:56:00Z"
}
```

> `start_time` は指令の到達時刻、`end_time` は提供期間の終了時刻（15:00）とする。次の指令を受けたら、同じ形で上書きする（次の指令を受けるまで `delta_kw: 0.0` に戻さない）。上書きの POST は `contracted_kw` を引き継がないので、上書きのたびに指定する。暫定スケジュール `sch_120` は 13:15 までの部分（既存 ID）が残る。

#### B.4.11 一次が最大の複合商品（`compound`、`compound_breakdown`）

蓄電所が複合商品（一次調整力 1,500 kW、三次調整力① 1,000 kW）を落札した例（提供期間は 2025-06-22 の 12:00〜15:00）。複合 ΔkW 約定量は max(1,500, 1,000) = 1,500 kW（[説明書 §7.4](ems-openapi-v2.md#74-複合商品-compound)）。落札後に、暫定スケジュールを `delta_kw: 0.0` で登録する。

リクエスト:

```json
{
  "type": "schedule",
  "sku": "compound",
  "delta_kw": 0.0,
  "fcr_response_kw": 1500.0,
  "compound_breakdown": {
    "fcr_response_kw": 1500.0,
    "rr": -1000.0
  },
  "baseline_kw": 0.0,
  "start_time": "2025-06-22T12:00:00Z",
  "end_time": "2025-06-22T15:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule registered successfully",
  "control_type": "schedule",
  "schedule_id": "sch_130",
  "delta_kw": 0.0,
  "fcr_response_kw": 1500.0,
  "compound_breakdown": {
    "fcr_response_kw": 1500.0,
    "rr": -1000.0
  },
  "baseline_kw": 0.0,
  "sku": "compound",
  "start_time": "2025-06-22T12:00:00Z",
  "end_time": "2025-06-22T15:00:00Z",
  "timestamp": "2025-06-21T08:00:00Z"
}
```

> `delta_kw: 0.0` の間は、一次調整力だけが `baseline_kw ± 1500.0` kW の範囲で応動する。三次調整力①の指令を受けたら、`delta_kw` に指令値（約定量と同じ量の指令なら `-1000.0`）を指定して上書きする（`fcr_response_kw` と `compound_breakdown` も指定し直す）。このとき `fcr_response_kw`（1500.0）は `|delta_kw|`（1000.0）を超えるが、v2.4 では受け付ける（v2.3 までは 400）。`compound_breakdown` は任意で、省略した場合は `|delta_kw|` と `fcr_response_kw` の大きいほうを複合 ΔkW 約定量とみなす。

### B.5 `/control/active_power/schedules`

> GET / DELETE エンドポイントのため、リクエストは URL + クエリパラメータのみ（リクエストボディなし）。B.5.2〜B.5.5 の GET のリクエストは B.5.1 と同じ（`start_time_from=2025-06-13T00:00:00Z&start_time_to=2025-07-13T00:00:00Z`）。一覧の例では、その例に関係しない `null` のフィールド（`contracted_kw` / `compound_breakdown` / `cancelled_at` など）を省略しています。

#### B.5.1 GET 蓄電所

リクエスト:

```
GET /v2/ems/{id}/control/active_power/schedules?start_time_from=2025-06-13T00:00:00Z&start_time_to=2025-07-13T00:00:00Z
Authorization: Bearer {access_token}
```

レスポンス（`sch_000` は [B.2.1](#b21-蓄電所battery) の時点で実行中の運用指令、`sch_001` は [B.4.1](#b41-蓄電所-fcr-スケジュール登録リクエストレスポンス)、`sch_002` は [B.4.6](#b46-status9-のリソースに-schedule-登録警告付き-200) で登録したもの。`sch_003` は二次調整力②の暫定スケジュールで、落札後に `delta_kw: 0.0` で登録し、約定量を `contracted_kw` で渡したもの（[説明書 §10.5](ems-openapi-v2.md#105-二次三次調整力s-frr--frr--rr--rr-fit)））:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "schedules": [
    {
      "schedule_id": "sch_000",
      "start_time": "2025-06-13T10:00:00Z",
      "end_time": "2025-06-13T11:00:00Z",
      "delta_kw": 1200.0,
      "baseline_kw": 0.0,
      "sku": null,
      "created_at": "2025-06-12T15:00:00Z"
    },
    {
      "schedule_id": "sch_001",
      "start_time": "2025-06-13T12:00:00Z",
      "end_time": "2025-06-13T15:00:00Z",
      "fcr_response_kw": 1999.0,
      "baseline_kw": 0.0,
      "sku": "fcr",
      "created_at": "2025-06-13T10:30:00Z"
    },
    {
      "schedule_id": "sch_003",
      "start_time": "2025-06-13T18:00:00Z",
      "end_time": "2025-06-13T21:00:00Z",
      "delta_kw": 0.0,
      "contracted_kw": -1500.0,
      "baseline_kw": 0.0,
      "sku": "frr",
      "created_at": "2025-06-13T11:45:00Z"
    },
    {
      "schedule_id": "sch_002",
      "start_time": "2025-06-14T12:00:00Z",
      "end_time": "2025-06-14T15:00:00Z",
      "fcr_response_kw": 1999.0,
      "baseline_kw": 0.0,
      "sku": "fcr",
      "created_at": "2025-06-13T11:30:00Z"
    }
  ],
  "timestamp": "2025-06-13T12:00:00Z"
}
```

#### B.5.2 GET 需要家 DR

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "schedules": [
    {
      "schedule_id": "sch_010",
      "start_time": "2025-06-13T14:00:00Z",
      "end_time": "2025-06-13T15:00:00Z",
      "delta_kw": -200.0,
      "baseline_kw": 1000.0,
      "sku": "negawatt-spot",
      "created_at": "2025-06-13T10:30:00Z"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.5.3 GET 発電所 jepx-ttv 修正指令（発電抑制方向）

`sch_019` は [B.2.2](#b22-発電所generatorfipノンファーム連系) の時点で実行中の運用指令（発電抑制）。

```json
{
  "ems_id": "b2c3d4e5f6789012345678901234abcd",
  "schedules": [
    {
      "schedule_id": "sch_019",
      "start_time": "2025-06-13T10:00:00Z",
      "end_time": "2025-06-13T12:00:00Z",
      "delta_kw": 270.0,
      "baseline_kw": -1500.0,
      "sku": null,
      "created_at": "2025-06-12T15:00:00Z"
    },
    {
      "schedule_id": "sch_020",
      "start_time": "2025-06-13T13:00:00Z",
      "end_time": "2025-06-13T14:00:00Z",
      "delta_kw": 700.0,
      "baseline_kw": -1500.0,
      "sku": "jepx-ttv",
      "created_at": "2025-06-13T10:30:00Z"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.5.4 GET 複数 component サイト

`components.length ≥ 2` のサイトでは `scope` は `site` 固定（`component_id` 指定の指令は v2.3 で廃止）。`sch_030` は [B.4.5](#b45-サイトレベルスケジュールsite_kw-指令)、`sch_031` は [B.4.8](#b48-複数-component-サイトの-fcr-指令サイトレベル)、`sch_032` は [B.4.9](#b49-複数-component-サイトの-negawatt-spot-指令battery-による負荷補填)（以上は 10:30 に登録）、`sch_033` は [B.4.4](#b44-複数-component-サイトの-delta_kw-指令サイトレベル)（14:10 に登録）で登録したもの。

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "schedules": [
    {
      "schedule_id": "sch_033",
      "scope": "site",
      "start_time": "2025-06-13T14:30:00Z",
      "end_time": "2025-06-13T15:00:00Z",
      "delta_kw": -300.0,
      "baseline_kw": 0.0,
      "sku": "rr",
      "created_at": "2025-06-13T14:10:00Z"
    },
    {
      "schedule_id": "sch_031",
      "scope": "site",
      "start_time": "2025-06-13T15:00:00Z",
      "end_time": "2025-06-13T18:00:00Z",
      "fcr_response_kw": 1000.0,
      "baseline_kw": 0.0,
      "sku": "fcr",
      "created_at": "2025-06-13T10:30:00Z"
    },
    {
      "schedule_id": "sch_030",
      "scope": "site",
      "start_time": "2025-06-14T14:00:00Z",
      "end_time": "2025-06-14T14:30:00Z",
      "site_kw": -500.0,
      "baseline_kw": 0.0,
      "sku": null,
      "created_at": "2025-06-13T10:30:00Z"
    },
    {
      "schedule_id": "sch_032",
      "scope": "site",
      "start_time": "2025-06-16T05:00:00Z",
      "end_time": "2025-06-16T05:30:00Z",
      "delta_kw": -300.0,
      "baseline_kw": 600.0,
      "sku": "negawatt-spot",
      "created_at": "2025-06-13T10:30:00Z"
    }
  ],
  "timestamp": "2025-06-13T14:15:00Z"
}
```

#### B.5.5 GET 蓄電池 FCR スケジュール

FCR スケジュールは `delta_kw` ではなく `fcr_response_kw` で返却される。[B.5.1](#b51-get-蓄電所) の一覧のうち `sch_001` だけを抜粋して示す（同じ条件の GET の実際のレスポンスには、`sch_000` などほかのスケジュールも含まれる）。

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "schedules": [
    {
      "schedule_id": "sch_001",
      "start_time": "2025-06-13T12:00:00Z",
      "end_time": "2025-06-13T15:00:00Z",
      "fcr_response_kw": 1999.0,
      "baseline_kw": 0.0,
      "sku": "fcr",
      "created_at": "2025-06-13T10:30:00Z"
    }
  ],
  "timestamp": "2025-06-13T12:00:00Z"
}
```

#### B.5.6 DELETE 正常応答（未実行のスケジュールの削除）

リクエスト:

```
DELETE /v2/ems/{id}/control/active_power/schedules?schedule_id=sch_002
Authorization: Bearer {access_token}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule cancelled successfully",
  "schedule_id": "sch_002",
  "affected_schedules": [
    { "schedule_id": "sch_002", "action": "deleted", "start_time": "2025-06-14T12:00:00Z", "end_time": "2025-06-14T15:00:00Z" }
  ],
  "timestamp": "2025-06-13T12:30:00Z"
}
```

#### B.5.7 DELETE 実行中の指令の取り消し（時間帯指定）

[B.4.7](#b47-実行中の指令を待機に切り替える待機指令による上書き) と同じ前提（15:20:30 時点で `sch_101` 14:00〜15:00 が完了済み、`sch_110` 15:00〜17:00 が実行中、`sch_111` 17:00〜18:00 が予定）で、待機に切り替えるのではなく、18:00 までの指令を取り消す場合（[説明書 §9.5.3](ems-openapi-v2.md#実行中の指令分割された指令の取り消し)）。

リクエスト（15:20:30 に送信。`start_time` を省略しているため、取り消しの時刻 15:22 から）:

```
DELETE /v2/ems/{id}/control/active_power/schedules?end_time=2025-06-20T18:00:00Z
Authorization: Bearer {access_token}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "message": "Schedule cancelled successfully",
  "affected_schedules": [
    { "schedule_id": "sch_110", "action": "split",   "start_time": "2025-06-20T15:00:00Z", "end_time": "2025-06-20T15:22:00Z" },
    { "schedule_id": "sch_111", "action": "deleted", "start_time": "2025-06-20T17:00:00Z", "end_time": "2025-06-20T18:00:00Z" }
  ],
  "timestamp": "2025-06-20T15:20:30Z"
}
```

> 実行中の `sch_110` は 15:22 で打ち切られ（15:00〜15:22、既存 ID）、分割で発番されていた `sch_111` は全体が時間帯に入るため削除される。15:22 以降は指令のない状態（自律運転）となる。`sch_110` だけを打ち切る場合は `?schedule_id=sch_110` を指定する（`sch_111` は残る）。取り消し後の一覧は [B.5.9](#b59-get-取り消し後の一覧) を参照。

#### B.5.8 DELETE エラー（完了済み・409、存在しない・404）

完了済みのスケジュール（`end_time` が取り消しの時刻以前）の `schedule_id` 指定:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 409,
    "message": "Schedule cannot be cancelled",
    "error_type": "schedule_not_deletable",
    "details": "Schedule has already ended and cannot be cancelled",
    "schedule_id": "sch_001",
    "end_time": "2025-06-13T15:00:00Z",
    "current_time": "2025-06-13T16:30:00Z"
  },
  "timestamp": "2025-06-13T16:30:00Z"
}
```

存在しない `schedule_id`:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 404,
    "message": "Schedule not found",
    "error_type": "schedule_not_found",
    "details": "Schedule with id sch_999 does not exist",
    "schedule_id": "sch_999"
  },
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.5.9 GET 取り消し後の一覧

[B.5.7](#b57-delete-実行中の指令の取り消し時間帯指定) の取り消し後の一覧。打ち切られた `sch_110` は、短縮後の `end_time` と `cancelled_at` を持つスケジュールとして残る（15:22 以降はスケジュールがない）。

```
GET /v2/ems/{id}/control/active_power/schedules?start_time_from=2025-06-20T00:00:00Z&start_time_to=2025-06-21T00:00:00Z
Authorization: Bearer {access_token}
```

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "schedules": [
    {
      "schedule_id": "sch_101",
      "start_time": "2025-06-20T14:00:00Z",
      "end_time": "2025-06-20T15:00:00Z",
      "delta_kw": -1000.0,
      "baseline_kw": 0.0,
      "sku": null,
      "created_at": "2025-06-19T10:30:00Z",
      "cancelled_at": null
    },
    {
      "schedule_id": "sch_110",
      "start_time": "2025-06-20T15:00:00Z",
      "end_time": "2025-06-20T15:22:00Z",
      "delta_kw": -1500.0,
      "baseline_kw": 0.0,
      "sku": null,
      "created_at": "2025-06-20T09:00:00Z",
      "cancelled_at": "2025-06-20T15:20:30Z"
    }
  ],
  "timestamp": "2025-06-20T15:25:00Z"
}
```

### B.6 `/baseline`

#### B.6.1 POST `/baseline` — 一括登録

リクエスト:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "baselines": [
    { "start_time": "2026-05-15T00:00:00Z", "end_time": "2026-05-15T00:30:00Z", "baseline_kw": 1480.0, "method_note": "High 4 of 5" },
    { "start_time": "2026-05-15T00:30:00Z", "end_time": "2026-05-15T01:00:00Z", "baseline_kw": 1460.0, "method_note": "High 4 of 5" },
    { "start_time": "2026-05-15T01:00:00Z", "end_time": "2026-05-15T01:30:00Z", "baseline_kw": 1440.0, "method_note": "High 4 of 5" }
  ]
}
```

> この例は 3 スロットだけを登録している（B.6.3 の取得結果、B.10.4 の未登録のスロットと対応）。実運用では 48 スロット（1 日分）の一括登録が典型。

レスポンス:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "registered": [
    { "start_time": "2026-05-15T00:00:00Z", "end_time": "2026-05-15T00:30:00Z", "baseline_kw": 1480.0, "method_note": "High 4 of 5", "action": "created" },
    { "start_time": "2026-05-15T00:30:00Z", "end_time": "2026-05-15T01:00:00Z", "baseline_kw": 1460.0, "method_note": "High 4 of 5", "action": "created" },
    { "start_time": "2026-05-15T01:00:00Z", "end_time": "2026-05-15T01:30:00Z", "baseline_kw": 1440.0, "method_note": "High 4 of 5", "action": "created" }
  ],
  "timestamp": "2026-05-14T12:00:00Z"
}
```

#### B.6.2 POST `/baseline` — 当日調整による後勝ち再登録

DR 実施時間 2026-05-15 00:00〜01:00 UTC（JST 09:00〜10:00）について、DR 開始の 5 時間前〜2 時間前（JST 04:00〜07:00）の 6 コマの実績で補正した値を、DR 時間帯のスロットに再 POST して上書き（6 コマ自体は再 POST しない）。

リクエスト:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "baselines": [
    { "start_time": "2026-05-15T00:00:00Z", "end_time": "2026-05-15T00:30:00Z", "baseline_kw": 1510.0, "method_note": "High 4 of 5 (adj)" },
    { "start_time": "2026-05-15T00:30:00Z", "end_time": "2026-05-15T01:00:00Z", "baseline_kw": 1495.0, "method_note": "High 4 of 5 (adj)" }
  ]
}
```

レスポンス:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "registered": [
    { "start_time": "2026-05-15T00:00:00Z", "end_time": "2026-05-15T00:30:00Z", "baseline_kw": 1510.0, "method_note": "High 4 of 5 (adj)", "action": "overwritten" },
    { "start_time": "2026-05-15T00:30:00Z", "end_time": "2026-05-15T01:00:00Z", "baseline_kw": 1495.0, "method_note": "High 4 of 5 (adj)", "action": "overwritten" }
  ],
  "timestamp": "2026-05-14T22:30:00Z"
}
```

#### B.6.3 GET `/baseline`

リクエスト:

```
GET /v2/ems/{id}/baseline?start_time=2026-05-15T00:00:00Z&end_time=2026-05-15T02:00:00Z
Authorization: Bearer {access_token}
```

レスポンス:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "baselines": [
    { "start_time": "2026-05-15T00:00:00Z", "end_time": "2026-05-15T00:30:00Z", "baseline_kw": 1510.0, "method_note": "High 4 of 5 (adj)", "registered_at": "2026-05-14T22:30:00Z" },
    { "start_time": "2026-05-15T00:30:00Z", "end_time": "2026-05-15T01:00:00Z", "baseline_kw": 1495.0, "method_note": "High 4 of 5 (adj)", "registered_at": "2026-05-14T22:30:00Z" },
    { "start_time": "2026-05-15T01:00:00Z", "end_time": "2026-05-15T01:30:00Z", "baseline_kw": 1440.0, "method_note": "High 4 of 5",       "registered_at": "2026-05-14T12:00:00Z" }
  ],
  "timestamp": "2026-05-15T08:30:00Z"
}
```

> `2026-05-15T01:30:00Z` 以降のスロットは未登録のためレスポンスに含まれない。クライアントは欠損として扱う。

#### B.6.4 400 `baseline_unaligned`

リクエスト（`start_time` が 15 分境界）:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "baselines": [
    { "start_time": "2026-05-15T00:15:00Z", "end_time": "2026-05-15T00:45:00Z", "baseline_kw": 1500.0 }
  ]
}
```

レスポンス:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "error": {
    "code": 400,
    "message": "Baseline timestamps must be aligned to 30-minute boundaries",
    "details": "start_time and end_time must fall on 00 or 30 minute boundaries (UTC), and end_time - start_time must equal 30 minutes",
    "error_type": "baseline_unaligned",
    "parameter": "baselines[0].start_time",
    "received_value": "2026-05-15T00:15:00Z"
  },
  "timestamp": "2026-05-14T12:00:00Z"
}
```

#### B.6.5 422 `baseline_locked_after_dr`

前日（2026-05-14）に完了済の DR スロットに対し、後日ベースライン値を遡及修正しようとした場合:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "error": {
    "code": 422,
    "message": "Baseline locked after DR execution",
    "details": "Baseline values for slots where DR execution has started cannot be modified to protect settlement integrity",
    "error_type": "baseline_locked_after_dr",
    "parameter": "baselines[0].start_time",
    "received_value": "2026-05-14T05:00:00Z"
  },
  "timestamp": "2026-05-15T08:30:00Z"
}
```

### B.7 `/measurements/active_power`

> リクエスト形式は全リソース種別で共通です。レスポンスは `components[]` 構成に応じて返却フィールドが変動します。

> **サンプル中の `data[]` 要素数について**: 以下の各サンプルは紙面の都合で 1〜数要素のみ示しています。実運用では `(end_time - start_time) / interval_seconds` 個の要素が返却されます（例: 24 時間 × 60 秒間隔 = 1,440 要素、上限 44,640 要素）。タイムスタンプは `interval_seconds` 間隔で連続するのが原則ですが、計測欠損の時刻のレコードは含まれません（[説明書 §9.7 瞬時電力履歴 `/measurements/active_power`](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power) 参照）。

#### B.7.1 蓄電所（battery）

リクエスト:

```json
{
  "request_id": "report_req_001",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60
}
```

レスポンス（`data[]` は紙面の都合で先頭3件のみ表示。実際は 1,440 要素返却）:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "request_id": "report_req_001",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "current_kw": -1485.2,
      "baseline_kw": 0.0,
      "delta_kw": -1485.2,
      "dispatched_delta_kw": -1500.0,
      "soc": 62.0,
      "actual_frequency": 50.0,
      "output_control_limit": 100,
      "timestamp": "2025-06-12T00:00:00Z"
    },
    {
      "current_kw": -1490.5,
      "baseline_kw": 0.0,
      "delta_kw": -1490.5,
      "dispatched_delta_kw": -1500.0,
      "soc": 61.7,
      "actual_frequency": 49.98,
      "output_control_limit": 100,
      "timestamp": "2025-06-12T00:01:00Z"
    },
    {
      "current_kw": -1480.0,
      "baseline_kw": 0.0,
      "delta_kw": -1480.0,
      "dispatched_delta_kw": -1500.0,
      "soc": 61.4,
      "actual_frequency": 50.02,
      "output_control_limit": 100,
      "timestamp": "2025-06-12T00:02:00Z"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.7.2 発電所（generator、PV）

リクエスト:

```json
{
  "request_id": "report_req_002",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60
}
```

レスポンス（`data[]` は紙面の都合で 12:00 からの 3 件を抜粋して表示）:

```json
{
  "ems_id": "b2c3d4e5f6789012345678901234abcd",
  "request_id": "report_req_002",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "current_kw": -1230.5,
      "baseline_kw": -1500.0,
      "delta_kw": 269.5,
      "dispatched_delta_kw": 270.0,
      "output_control_limit": 100,
      "irradiance_w_m2": 720,
      "actual_frequency": 50.0,
      "timestamp": "2025-06-12T12:00:00Z"
    },
    {
      "current_kw": -1245.0,
      "baseline_kw": -1500.0,
      "delta_kw": 255.0,
      "dispatched_delta_kw": 270.0,
      "output_control_limit": 100,
      "irradiance_w_m2": 730,
      "actual_frequency": 50.01,
      "timestamp": "2025-06-12T12:01:00Z"
    },
    {
      "current_kw": -1210.0,
      "baseline_kw": -1500.0,
      "delta_kw": 290.0,
      "dispatched_delta_kw": 270.0,
      "output_control_limit": 100,
      "irradiance_w_m2": 715,
      "actual_frequency": 49.99,
      "timestamp": "2025-06-12T12:02:00Z"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> **generator の `delta_kw` 解釈**: `baseline_kw: -1500.0`（計画発電 1500 kW 送電）に対し `current_kw: -1230.5`（実発電 1230.5kW 送電）。`delta_kw = current_kw - baseline_kw = +269.5`（発電抑制方向）。指令量（`dispatched_delta_kw: 270.0`）と整合する。

#### B.7.3 火力発電所（generator、thermal、FCR応動中）

LNG 火力発電所が `sku: "fcr"` で約定中、周波数偏差に応じて自動応動している例。

リクエスト:

```json
{
  "request_id": "report_req_002a",
  "start_time": "2025-06-13T10:30:00Z",
  "end_time": "2025-06-13T10:33:00Z",
  "interval_seconds": 60
}
```

レスポンス:

```json
{
  "ems_id": "a2b3c4d5e6f7890123456789abcdef01",
  "request_id": "report_req_002a",
  "start_time": "2025-06-13T10:30:00Z",
  "end_time": "2025-06-13T10:33:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "current_kw": -100200.0,
      "baseline_kw": -100000.0,
      "delta_kw": -200.0,
      "fcr_response_kw": 30000.0,
      "active_sku": "fcr",
      "output_control_limit": 100,
      "actual_frequency": 49.98,
      "timestamp": "2025-06-13T10:30:00Z"
    },
    {
      "current_kw": -99600.0,
      "baseline_kw": -100000.0,
      "delta_kw": 400.0,
      "fcr_response_kw": 30000.0,
      "active_sku": "fcr",
      "output_control_limit": 100,
      "actual_frequency": 50.04,
      "timestamp": "2025-06-13T10:31:00Z"
    },
    {
      "current_kw": -100300.0,
      "baseline_kw": -100000.0,
      "delta_kw": -300.0,
      "fcr_response_kw": 30000.0,
      "active_sku": "fcr",
      "output_control_limit": 100,
      "actual_frequency": 49.97,
      "timestamp": "2025-06-13T10:32:00Z"
    }
  ],
  "timestamp": "2025-06-13T10:33:00Z"
}
```

> **解釈**: 計画発電量 100,000 kW（`baseline_kw: -100000.0`）に対し、周波数偏差に比例して ±400 kW 以内で増減（この例では偏差 0.01 Hz あたり 100 kW。49.98 Hz → −200 kW、50.04 Hz → +400 kW、49.97 Hz → −300 kW。応動レンジ ±30,000 kW のごく一部を使用）。FCR は単方向Δでなく `fcr_response_kw` で一次の ΔkW 約定量を表現。

#### B.7.4 揚水発電所（generator、pumped_storage、ポンプ運転）

ポンプ運転で系統から受電している例（JST 12:00 前後、太陽光の余剰時間帯）。

リクエスト:

```json
{
  "request_id": "report_req_002b",
  "start_time": "2025-06-13T03:00:00Z",
  "end_time": "2025-06-13T03:03:00Z",
  "interval_seconds": 60
}
```

レスポンス:

```json
{
  "ems_id": "b3c4d5e6f7890123456789abcdef0123",
  "request_id": "report_req_002b",
  "start_time": "2025-06-13T03:00:00Z",
  "end_time": "2025-06-13T03:03:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "current_kw": 250000.0,
      "baseline_kw": 250000.0,
      "delta_kw": 0.0,
      "dispatched_delta_kw": 0.0,
      "output_control_limit": 100,
      "actual_frequency": 50.0,
      "timestamp": "2025-06-13T03:00:00Z"
    },
    {
      "current_kw": 250000.0,
      "baseline_kw": 250000.0,
      "delta_kw": 0.0,
      "dispatched_delta_kw": 0.0,
      "output_control_limit": 100,
      "actual_frequency": 50.0,
      "timestamp": "2025-06-13T03:01:00Z"
    },
    {
      "current_kw": 250000.0,
      "baseline_kw": 250000.0,
      "delta_kw": 0.0,
      "dispatched_delta_kw": 0.0,
      "output_control_limit": 100,
      "actual_frequency": 50.0,
      "timestamp": "2025-06-13T03:02:00Z"
    }
  ],
  "timestamp": "2025-06-13T03:03:00Z"
}
```

> **解釈**: ポンプ運転計画通り `current_kw: 250000.0`（受電方向）。`delta_kw: 0.0`（ベースライン通り、非調整時間帯）。ポンプ運転計画を `baseline_kw` とする待機指令の実行中のため `dispatched_delta_kw: 0.0`（B.2.9 と同じ）。揚水発電所は `current_kw` が正負両方を取る稀有な generator。

#### B.7.5 需要家（consumer、DR応動中）

リクエスト:

```json
{
  "request_id": "report_req_003",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60
}
```

レスポンス（`data[]` は紙面の都合で 14:00 からの 3 件を抜粋して表示）:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "request_id": "report_req_003",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "current_kw": 850.2,
      "baseline_kw": 1000.0,
      "delta_kw": -149.8,
      "dispatched_delta_kw": -200.0,
      "dr_active": 1,
      "dr_target_reduction_kw": 200.0,
      "dr_actual_reduction_kw": 149.8,
      "active_sku": "negawatt-spot",
      "actual_frequency": 50.0,
      "timestamp": "2025-06-12T14:00:00Z"
    },
    {
      "current_kw": 825.5,
      "baseline_kw": 1000.0,
      "delta_kw": -174.5,
      "dispatched_delta_kw": -200.0,
      "dr_active": 1,
      "dr_target_reduction_kw": 200.0,
      "dr_actual_reduction_kw": 174.5,
      "active_sku": "negawatt-spot",
      "actual_frequency": 50.0,
      "timestamp": "2025-06-12T14:01:00Z"
    },
    {
      "current_kw": 808.0,
      "baseline_kw": 1000.0,
      "delta_kw": -192.0,
      "dispatched_delta_kw": -200.0,
      "dr_active": 1,
      "dr_target_reduction_kw": 200.0,
      "dr_actual_reduction_kw": 192.0,
      "active_sku": "negawatt-spot",
      "actual_frequency": 50.0,
      "timestamp": "2025-06-12T14:02:00Z"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```


#### B.7.6 複数 component サイト（PV+battery+負荷）

リクエスト:

```json
{
  "request_id": "report_req_004",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60
}
```

レスポンス（`data[]` は紙面の都合で 14:00 の 1 件のみ表示）:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "request_id": "report_req_004",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-13T00:00:00Z",
  "interval_seconds": 60,
  "data": [
    {
      "current_kw": 350.5,
      "baseline_kw": 0.0,
      "delta_kw": 350.5,
      "active_sku": null,
      "actual_frequency": 50.0,
      "components": [
        { "component_id": "bat-1", "component_type": "battery", "current_kw": -200.0, "baseline_kw": 0.0, "delta_kw": -200.0, "soc": 60, "output_control_limit": 100 },
        { "component_id": "pv-1", "component_type": "generator", "current_kw": -800.0, "baseline_kw": 0.0, "delta_kw": -800.0, "irradiance_w_m2": 720, "output_control_limit": 100 },
        { "component_id": "load-1", "component_type": "consumer", "current_kw": 1350.5, "baseline_kw": 0.0, "delta_kw": 1350.5, "dr_active": 0 }
      ],
      "timestamp": "2025-06-12T14:00:00Z"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> `components[]` の各要素には、`current_kw` / `baseline_kw` / `delta_kw` と、種別固有の項目（battery: `soc` / `output_control_limit`、generator: `irradiance_w_m2` / `output_control_limit`、consumer: `dr_active`）を格納する（[説明書 §9.7](ems-openapi-v2.md#97-瞬時電力履歴-measurementsactive_power)）。この時刻は実行中のスケジュールがないため、`baseline_kw` はサイト・各 component とも 0.0 で、`delta_kw` は `current_kw` と同じ値になる（各 component の値の合計はサイトの値に一致する）。`null` の項目（`dispatched_delta_kw` / `fcr_response_kw` / `dr_target_reduction_kw` / `dr_actual_reduction_kw` など）は省略している。

### B.8 `/measurements/energy`

> リクエスト形式は全リソース種別で共通です。レスポンスは `components[]` 構成に応じて返却フィールドが変動します。v2.2 以降、レスポンスは**常に `data[]` 形式**（`interval_seconds` 省略時は期間全体の 1 レコード、B.8.1〜B.8.9。指定時は粒度別の複数レコード、B.8.10）。

#### B.8.1 蓄電所（battery）

リクエスト:

```json
{
  "request_id": "report_req_001",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "request_id": "report_req_001",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z",
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-06-14T00:00:00Z",
      "import_kwh": 47850.0,
      "export_kwh": 42045.0
    }
  ],
  "timestamp": "2025-06-14T10:30:00Z"
}
```

#### B.8.2 発電所 単機（FIP・ノンファーム）

リクエスト:

```json
{
  "request_id": "report_req_002",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "b2c3d4e5f6789012345678901234abcd",
  "request_id": "report_req_002",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z",
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-06-14T00:00:00Z",
      "import_kwh": 0.0,
      "export_kwh": 38420.0,
      "baseline_kwh": 38970.0,
      "fip_export_kwh": 38420.0,
      "curtailed_kwh": 1850.0,
      "non_firm_curtailed_kwh": 1600.0,
      "manual_curtailed_kwh": 250.0,
      "imbalance_kwh": -550.0
    }
  ],
  "timestamp": "2025-06-14T10:30:00Z"
}
```

#### B.8.3 火力発電所（generator、thermal、需給調整市場応動）

LNG 火力 130MW 機。期間中に FCR 自立応動 + 三次調整力①の TSO の指令への応動を実施。

リクエスト:

```json
{
  "request_id": "report_req_002a",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-07-01T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "a2b3c4d5e6f7890123456789abcdef01",
  "request_id": "report_req_002a",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-07-01T00:00:00Z",
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-07-01T00:00:00Z",
      "import_kwh": 850.0,
      "export_kwh": 78540000.0,
      "baseline_kwh": 78600000.0,
      "non_subsidized_export_kwh": 78540000.0,
      "curtailed_kwh": 0.0,
      "manual_curtailed_kwh": 0.0,
      "imbalance_kwh": -60000.0
    }
  ],
  "timestamp": "2025-07-01T10:30:00Z"
}
```

> **解釈**: 計画発電量 78,600 MWh に対し実発電 78,540 MWh、`imbalance_kwh: -60000.0`（計画不足 60 MWh、ペナルティ対象）。`import_kwh: 850.0` は補機電力等の系統受電。火力電源は FIT/non_firm 制度の抑制対象外（curtailed 系全 0）。

#### B.8.4 揚水発電所（generator、pumped_storage）

200MW 揚水機。太陽光の余剰時間帯などにポンプ運転で受電し、需要の多い時間帯に発電する。

リクエスト:

```json
{
  "request_id": "report_req_002b",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-07-01T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "b3c4d5e6f7890123456789abcdef0123",
  "request_id": "report_req_002b",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-07-01T00:00:00Z",
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-07-01T00:00:00Z",
      "import_kwh": 75000000.0,
      "export_kwh": 56250000.0,
      "baseline_kwh": 56000000.0,
      "non_subsidized_export_kwh": 56250000.0,
      "curtailed_kwh": 0.0,
      "manual_curtailed_kwh": 0.0,
      "imbalance_kwh": 250000.0
    }
  ],
  "timestamp": "2025-07-01T10:30:00Z"
}
```

> **解釈**: ポンプ運転受電 75,000 MWh に対し発電送電 56,250 MWh（揚水効率 ≈ 75%）。揚水発電所のみ `import_kwh` が大きな値を取る。`imbalance_kwh: 250000.0`（計画超過 250 MWh）。

#### B.8.5 需要家（consumer）

リクエスト:

```json
{
  "request_id": "report_req_003",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "request_id": "report_req_003",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z",
  "dr_dispatched_count": 12,
  "dr_total_dispatched_minutes": 480,
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-06-14T00:00:00Z",
      "import_kwh": 296400.0,
      "export_kwh": 0.0,
      "grid_to_load_kwh": 296400.0,
      "consumption_kwh": 296400.0,
      "baseline_kwh": 311500.0,
      "dr_delivered_kwh": 1520.0
    }
  ],
  "timestamp": "2025-06-14T10:30:00Z"
}
```

> 平均消費 約 950 kW、ベースライン 約 1,000 kW の需要家（B.2.3）。`dr_delivered_kwh` は DR 発動時間帯（12 回・計 480 分）だけの集計で、30 分コマごとに計算した履行量の合計（この例ではどのコマも受電量が基準を下回り、平均 190 kW 削減 × 8 時間 = 1,520 kWh。12 回の DR は互いに離れた時間帯で、実行した時間の合計 28,800 秒 ÷ 60 = 480 分。指令 200 kW に対し、B.2.3 / B.7.5 のように実績は指令をやや下回る）。期間全体の `baseline_kwh - import_kwh` とは一致しない（[説明書 §9.6.5](ems-openapi-v2.md#965-dr-履行評価への接続) / [説明書 §9.8](ems-openapi-v2.md#98-電力量履歴-measurementsenergy)）。

#### B.8.6 PV+battery+負荷（FIP、余剰送電あり）

リクエスト:

```json
{
  "request_id": "report_req_005",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "request_id": "report_req_005",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z",
  "dr_dispatched_count": 0,
  "dr_total_dispatched_minutes": 0,
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-06-14T00:00:00Z",
      "import_kwh": 76500.0,
      "export_kwh": 48000.0,
      "baseline_kwh": 24750.0,
      "self_consumed_kwh": 22500.0,
      "grid_to_load_kwh": 72000.0,
      "imbalance_kwh": -2250.0,
      "dr_delivered_kwh": 0.0,
      "components": [
        {
          "component_id": "bat-1",
          "component_type": "battery",
          "import_kwh": 27000.0,
          "export_kwh": 25500.0,
          "from_generator_kwh": 22500.0,
          "from_grid_kwh": 4500.0,
          "to_grid_kwh": 18000.0,
          "to_load_kwh": 7500.0
        },
        {
          "component_id": "pv-1",
          "component_type": "generator",
          "import_kwh": 0.0,
          "export_kwh": 67500.0,
          "fip_export_kwh": 30000.0,
          "to_battery_kwh": 22500.0,
          "to_load_kwh": 15000.0,
          "curtailed_kwh": 3000.0,
          "non_firm_curtailed_kwh": 2600.0,
          "manual_curtailed_kwh": 400.0,
          "imbalance_kwh": -2250.0
        },
        {
          "component_id": "load-1",
          "component_type": "consumer",
          "import_kwh": 94500.0,
          "export_kwh": 0.0,
          "consumption_kwh": 94500.0
        }
      ]
    }
  ],
  "timestamp": "2025-06-14T10:30:00Z"
}
```

> サイトの `baseline_kwh` は連系点の計画（符号付き）の積分。`pv-1` の計画発電量（EMS による配分値）は 69,750 kWh で、`imbalance_kwh: -2250.0` = 実発電 67,500 − 計画 69,750。`pv-1` の `curtailed_kwh`（3,000 kWh）の理由別の内訳は、ノンファーム連系（B.3.6 の `non_firm_connection: true`）の系統混雑による抑制 2,600 kWh（`non_firm_curtailed_kwh`）と、手動制御による抑制 400 kWh（`manual_curtailed_kwh`）。この期間は consumer component への DR の配分がなかった例（[B.4.4](#b44-複数-component-サイトの-delta_kw-指令サイトレベル) の `load-1` への配分は、実行時に `/baseline` が未登録だったため行われなかった想定）。そのため `dr_dispatched_count` は 0。

#### B.8.7 PV+battery（FIP・発電事業者連系）

リクエスト:

```json
{
  "request_id": "report_req_006",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "e5f6789012345678901234abcdef0123",
  "request_id": "report_req_006",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z",
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-06-14T00:00:00Z",
      "import_kwh": 500.0,
      "export_kwh": 69500.0,
      "baseline_kwh": -70200.0,
      "self_consumed_kwh": 0.0,
      "grid_to_load_kwh": 0.0,
      "imbalance_kwh": -1200.0,
      "components": [
        {
          "component_id": "pv-1",
          "component_type": "generator",
          "import_kwh": 0.0,
          "export_kwh": 70000.0,
          "fip_export_kwh": 50000.0,
          "to_battery_kwh": 20000.0,
          "to_load_kwh": 0.0,
          "curtailed_kwh": 2500.0,
          "manual_curtailed_kwh": 0.0,
          "imbalance_kwh": -1200.0
        },
        {
          "component_id": "bat-1",
          "component_type": "battery",
          "import_kwh": 20500.0,
          "export_kwh": 19500.0,
          "from_generator_kwh": 20000.0,
          "from_grid_kwh": 500.0,
          "to_grid_kwh": 19500.0,
          "to_load_kwh": 0.0
        }
      ]
    }
  ],
  "timestamp": "2025-06-14T10:30:00Z"
}
```

> サイトの `baseline_kwh` は連系点の計画（符号付き、送電方向は負）の積分。`pv-1` の計画発電量（EMS による配分値）は 71,200 kWh で、`imbalance_kwh: -1200.0` = 実発電 70,000 − 計画 71,200。`pv-1` の `curtailed_kwh`（2,500 kWh）の理由別の内訳は、generator を含むサイトなので `manual_curtailed_kwh` を返す（この例では手動制御による抑制がなく 0.0）。ノンファーム連系ではないサイトの想定（`non_firm_connection: false`。このサイトの `/specifications` の例は掲載していない）のため、`non_firm_curtailed_kwh` は返さない。`curtailed_kwh` との差の 2,500 kWh は、理由が `other`（その他）の抑制で、内訳のフィールドには含まれない（[説明書 §9.8](ems-openapi-v2.md#出力制御抑制量curtailed_kwh理由別内訳)）。内訳に値がある例は [B.8.6](#b86-pvbattery負荷fip余剰送電あり)。

#### B.8.8 工場+battery（需給調整双方向、逆潮流不可）

リクエスト:

```json
{
  "request_id": "report_req_008",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "f1a2c3d4e5f6789012345678901234ab",
  "request_id": "report_req_008",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z",
  "dr_dispatched_count": 5,
  "dr_total_dispatched_minutes": 150,
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-06-14T00:00:00Z",
      "import_kwh": 466200.0,
      "export_kwh": 0.0,
      "baseline_kwh": 468000.0,
      "self_consumed_kwh": 24000.0,
      "grid_to_load_kwh": 439200.0,
      "dr_delivered_kwh": 400.0,
      "components": [
        {
          "component_id": "load-1",
          "component_type": "consumer",
          "import_kwh": 463200.0,
          "export_kwh": 0.0,
          "consumption_kwh": 463200.0
        },
        {
          "component_id": "bat-1",
          "component_type": "battery",
          "import_kwh": 27000.0,
          "export_kwh": 24000.0,
          "from_generator_kwh": 0.0,
          "from_grid_kwh": 27000.0,
          "to_grid_kwh": 0.0,
          "to_load_kwh": 24000.0
        }
      ]
    }
  ],
  "timestamp": "2025-06-14T10:30:00Z"
}
```

> サイトの `baseline_kwh` は、期間中 `baseline_kw: 1500.0` の指令（待機指令を含む）が続いていた想定（`/baseline` の登録値（連系点の受電の基準値）と同じ値になっている）。`dr_delivered_kwh` は連系点で評価したサイトレベルの値（battery の放電で受電が減った分を含む）で、DR 発動時間帯（5 回、計 150 分）だけの集計（30 分コマごとに計算した履行量の合計。[説明書 §9.6.5](ems-openapi-v2.md#965-dr-履行評価への接続)）のため、期間全体の `baseline_kwh - import_kwh` とは一致しない。

#### B.8.9 単独 FIT-PV（battery 併設不可、generator 単機）

蓄電池併設できない FIT-PV は **`components: [{ component_type: "generator", generator_kind: "pv", ... }]`** の単 component サイトで表現します（battery component を含まない）。

リクエスト:

```json
{
  "request_id": "report_req_007",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z"
}
```

レスポンス:

```json
{
  "ems_id": "f6789012345678901234abcdef012345",
  "request_id": "report_req_007",
  "start_time": "2025-06-01T00:00:00Z",
  "end_time": "2025-06-14T00:00:00Z",
  "data": [
    {
      "start_time": "2025-06-01T00:00:00Z",
      "end_time": "2025-06-14T00:00:00Z",
      "import_kwh": 0.0,
      "export_kwh": 70000.0,
      "baseline_kwh": 0.0,
      "fit_export_kwh": 70000.0,
      "curtailed_kwh": 2500.0,
      "fit_curtailed_kwh": 2500.0,
      "manual_curtailed_kwh": 0.0
    }
  ],
  "timestamp": "2025-06-14T10:30:00Z"
}
```

> FIT-PV では `export_kwh ≡ fit_export_kwh`（battery 経由がないため一致）。`balancing_responsible: false` のため `imbalance_kwh` は返却されません。

#### B.8.10 コマ別時系列取得（interval_seconds: 1800）

B.8.6 と同一サイト（PV+battery+負荷、FIP）を 30 分コマ粒度で取得する例。

リクエスト:

```json
{
  "request_id": "report_req_010",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-12T01:00:00Z",
  "interval_seconds": 1800
}
```

レスポンス:

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "request_id": "report_req_010",
  "start_time": "2025-06-12T00:00:00Z",
  "end_time": "2025-06-12T01:00:00Z",
  "interval_seconds": 1800,
  "dr_dispatched_count": 0,
  "dr_total_dispatched_minutes": 0,
  "data": [
    {
      "start_time": "2025-06-12T00:00:00Z",
      "end_time": "2025-06-12T00:30:00Z",
      "import_kwh": 8.5,
      "export_kwh": 120.0,
      "baseline_kwh": 0.0,
      "self_consumed_kwh": 45.0,
      "grid_to_load_kwh": 8.0,
      "imbalance_kwh": -2.5,
      "dr_delivered_kwh": 0.0,
      "components": [
        {
          "component_id": "bat-1",
          "component_type": "battery",
          "import_kwh": 40.5,
          "export_kwh": 55.0,
          "from_generator_kwh": 40.0,
          "from_grid_kwh": 0.5,
          "to_grid_kwh": 40.0,
          "to_load_kwh": 15.0
        },
        {
          "component_id": "pv-1",
          "component_type": "generator",
          "import_kwh": 0.0,
          "export_kwh": 150.0,
          "fip_export_kwh": 80.0,
          "to_battery_kwh": 40.0,
          "to_load_kwh": 30.0,
          "curtailed_kwh": 0.0,
          "non_firm_curtailed_kwh": 0.0,
          "manual_curtailed_kwh": 0.0,
          "imbalance_kwh": -2.5
        },
        {
          "component_id": "load-1",
          "component_type": "consumer",
          "import_kwh": 53.0,
          "export_kwh": 0.0,
          "consumption_kwh": 53.0
        }
      ]
    },
    {
      "start_time": "2025-06-12T00:30:00Z",
      "end_time": "2025-06-12T01:00:00Z",
      "import_kwh": 6.0,
      "export_kwh": 135.5,
      "baseline_kwh": 0.0,
      "self_consumed_kwh": 48.0,
      "grid_to_load_kwh": 5.5,
      "imbalance_kwh": 1.8,
      "dr_delivered_kwh": 0.0,
      "components": [
        {
          "component_id": "bat-1",
          "component_type": "battery",
          "import_kwh": 45.5,
          "export_kwh": 58.0,
          "from_generator_kwh": 45.0,
          "from_grid_kwh": 0.5,
          "to_grid_kwh": 42.0,
          "to_load_kwh": 16.0
        },
        {
          "component_id": "pv-1",
          "component_type": "generator",
          "import_kwh": 0.0,
          "export_kwh": 170.5,
          "fip_export_kwh": 93.5,
          "to_battery_kwh": 45.0,
          "to_load_kwh": 32.0,
          "curtailed_kwh": 0.0,
          "non_firm_curtailed_kwh": 0.0,
          "manual_curtailed_kwh": 0.0,
          "imbalance_kwh": 1.8
        },
        {
          "component_id": "load-1",
          "component_type": "consumer",
          "import_kwh": 53.5,
          "export_kwh": 0.0,
          "consumption_kwh": 53.5
        }
      ]
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> `dr_dispatched_count` / `dr_total_dispatched_minutes` は期間サマリとしてトップレベルのみに返却され、`data[]` 各レコードには含まれません。各 kWh フィールドは、同一期間を `interval_seconds` 省略（期間全体 1 レコード）で取得した値と `Σ data[]` が一致します。この時間帯はサイトに `baseline_kw: 0.0` の指令（連系点の計画 0 kW）が実行されており、EMS がこれを各 component に配分した例で、`pv-1` の計画発電量（EMS による配分値）は 00:00〜00:30 が 152.5 kWh、00:30〜01:00 が 168.7 kWh で、`imbalance_kwh` = 実発電 − 計画（150.0 − 152.5 = -2.5、170.5 − 168.7 = 1.8）。

### B.9 `/serviceplan`

> リクエストは `GET /v2/ems/{id}/serviceplan?start_time=...`（共通、`start_time` 省略時は現在時刻を含む 30 分コマを起点とする）。レスポンスは `components[]` 構成に応じて返却フィールドが変動します。`plans` は 48 件固定ですが、紙面の都合で一部のスロットのみ表示します。

#### B.9.1 蓄電所

リクエスト:

```
GET /v2/ems/{id}/serviceplan?start_time=2025-06-13T00:00:00Z
Authorization: Bearer {access_token}
```

レスポンス:

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "start_time": "2025-06-13T00:00:00Z",
  "plans": [
    {
      "start_time": "2025-06-13T00:00:00Z",
      "end_time": "2025-06-13T00:30:00Z",
      "status": 0,
      "baseline_kw": 0.0,
      "scheduled_delta_kw": null,
      "scheduled_sku": null
    },
    {
      "start_time": "2025-06-13T10:00:00Z",
      "end_time": "2025-06-13T10:30:00Z",
      "status": 0,
      "baseline_kw": 0.0,
      "scheduled_delta_kw": 1200.0,
      "scheduled_sku": null
    },
    {
      "start_time": "2025-06-13T10:30:00Z",
      "end_time": "2025-06-13T11:00:00Z",
      "status": 0,
      "baseline_kw": 0.0,
      "scheduled_delta_kw": 1200.0,
      "scheduled_sku": null
    },
    {
      "start_time": "2025-06-13T20:00:00Z",
      "end_time": "2025-06-13T20:30:00Z",
      "status": 0,
      "baseline_kw": 0.0,
      "scheduled_delta_kw": 0.0,
      "scheduled_sku": "frr"
    }
  ],
  "timestamp": "2025-06-13T12:00:00Z"
}
```

#### B.9.2 発電所（発電抑制の指令の予定込）

```json
{
  "ems_id": "b2c3d4e5f6789012345678901234abcd",
  "start_time": "2025-06-13T00:00:00Z",
  "plans": [
    {
      "start_time": "2025-06-13T10:00:00Z",
      "end_time": "2025-06-13T10:30:00Z",
      "status": 0,
      "baseline_kw": -1500.0,
      "scheduled_delta_kw": 270.0,
      "scheduled_sku": null
    },
    {
      "start_time": "2025-06-13T13:00:00Z",
      "end_time": "2025-06-13T13:30:00Z",
      "status": 0,
      "baseline_kw": -1500.0,
      "scheduled_delta_kw": 700.0,
      "scheduled_sku": "jepx-ttv"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.9.3 需要家（DR予定込）

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "start_time": "2025-06-13T00:00:00Z",
  "plans": [
    {
      "start_time": "2025-06-13T14:00:00Z",
      "end_time": "2025-06-13T14:30:00Z",
      "status": 0,
      "baseline_kw": 1000.0,
      "scheduled_delta_kw": -200.0,
      "scheduled_sku": "negawatt-spot"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.9.4 複数 component サイト

```json
{
  "ems_id": "d4e5f6789012345678901234abcdef01",
  "start_time": "2025-06-14T00:00:00Z",
  "plans": [
    {
      "start_time": "2025-06-14T14:00:00Z",
      "end_time": "2025-06-14T14:30:00Z",
      "status": 0,
      "baseline_kw": 0.0,
      "scheduled_site_kw": -500.0,
      "scheduled_sku": null
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

#### B.9.5 蓄電池 FCR スケジュール予定込

長時間 FCR 応動が登録されている場合、該当する 30 分スロットすべてで `scheduled_fcr_response_kw` が非 null となる。

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "start_time": "2025-06-13T12:00:00Z",
  "plans": [
    {
      "start_time": "2025-06-13T12:00:00Z",
      "end_time": "2025-06-13T12:30:00Z",
      "status": 0,
      "baseline_kw": 0.0,
      "scheduled_delta_kw": null,
      "scheduled_fcr_response_kw": 1999.0,
      "scheduled_sku": "fcr"
    },
    {
      "start_time": "2025-06-13T12:30:00Z",
      "end_time": "2025-06-13T13:00:00Z",
      "status": 0,
      "baseline_kw": 0.0,
      "scheduled_delta_kw": null,
      "scheduled_fcr_response_kw": 1999.0,
      "scheduled_sku": "fcr"
    }
  ],
  "timestamp": "2025-06-13T10:30:00Z"
}
```

> **解釈**: 12:00〜15:00 の FCR スケジュール（[B.4.1](#b41-蓄電所-fcr-スケジュール登録リクエストレスポンス) の `sch_001`）が登録されている場合、対応する 6 つの 30 分スロットすべてで `scheduled_fcr_response_kw: 1999.0`、`scheduled_sku: "fcr"` が出現（紙面の都合で先頭 2 スロットのみ表示）。`scheduled_delta_kw` は null。

### B.10 エラーレスポンス

#### B.10.1 401 認証失敗

`/auth/refresh` で Refresh Token が不正な場合の例（`/auth/refresh` は EMS ID をパスに持たない API のため、エラーレスポンスに `ems_id` は付かない）。

```json
{
  "error": {
    "code": 401,
    "message": "Authentication failed",
    "details": "Invalid refresh token",
    "error_type": "authentication_error"
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

#### B.10.2 498 Access Token 期限切れ

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 498,
    "message": "JWT token expired",
    "details": "Access token expired at 2026-05-01T09:30:00Z, current time is 2026-05-01T10:30:00Z",
    "error_type": "token_expired",
    "expires_at": "2026-05-01T09:30:00Z",
    "required_action": "POST /auth/refresh"
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

#### B.10.3 403 アクセス権限不足

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 403,
    "message": "Access denied",
    "details": "Token does not have permission for this EMS ID",
    "error_type": "permission_denied"
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

#### B.10.4 422 ベースライン未登録（DR 指示の POST 時）

```json
{
  "ems_id": "c3d4e5f6789012345678901234abcdef",
  "error": {
    "code": 422,
    "message": "Baseline not configured for DR slot",
    "details": "30-minute baseline value is not registered for the DR slot starting 2026-05-15T05:00:00Z. Register baseline values via POST /baseline before scheduling negawatt-spot",
    "error_type": "baseline_not_configured",
    "required_action": "POST /baseline",
    "start_time": "2026-05-15T05:00:00Z",
    "end_time": "2026-05-15T05:30:00Z"
  },
  "timestamp": "2026-05-15T04:55:00Z"
}
```

#### B.10.5 422 逆潮流規制違反

```json
{
  "ems_id": "f1a2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 422,
    "message": "Reverse power flow is forbidden",
    "details": "Reverse power flow is not allowed at this site (reverse_flow_allowed: false). Grid export is not permitted.",
    "error_type": "reverse_power_flow_forbidden",
    "parameter": "site_kw",
    "received_value": -300.0,
    "valid_range": ">= 0 (reverse power flow not allowed)"
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

#### B.10.6 409 冪等性キー競合

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 409,
    "message": "Idempotency key conflict",
    "details": "Request body differs from the original request with the same Idempotency-Key",
    "error_type": "idempotency_conflict",
    "idempotency_key": "req-2026-05-01-abc123",
    "required_action": "Use a new Idempotency-Key or send the original request body"
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

#### B.10.7 429 レートリミット超過

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 429,
    "message": "Rate limit exceeded",
    "details": "API call limit exceeded",
    "error_type": "rate_limit_exceeded",
    "limit": 1000,
    "remaining": 0,
    "reset_time": "2026-05-01T16:00:00Z",
    "retry_after": 1800
  },
  "timestamp": "2026-05-01T15:30:00Z"
}
```

#### B.10.8 410 履歴期間超過

`POST /measurements/active_power` で、取得期間（45 日）が上限（31 日）を超えた例（`/measurements/energy` も同じ `period_too_long` を返す）。

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 410,
    "message": "Data retrieval period exceeds limit",
    "details": "Requested period 45 days exceeds maximum 31 days",
    "error_type": "period_too_long",
    "parameter": "end_time - start_time",
    "valid_range": "1 second to 31 days"
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

#### B.10.9 400 `contracted_kw_must_be_nonzero`

`contracted_kw: 0.0` を指定した場合（約定量を渡さないときは、`contracted_kw` を省略する）。

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 400,
    "message": "contracted_kw must be nonzero",
    "details": "contracted_kw must be a nonzero value. Omit contracted_kw when no contracted amount is passed",
    "error_type": "contracted_kw_must_be_nonzero",
    "parameter": "contracted_kw",
    "received_value": 0.0
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

#### B.10.10 400 `compound_breakdown_sign_mismatch`（内訳の値 0）

`compound_breakdown` に `"frr": 0.0` を含めた場合（約定のない商品のキーは含めない）。

```json
{
  "ems_id": "a1b2c3d4e5f6789012345678901234ab",
  "error": {
    "code": 400,
    "message": "Invalid compound_breakdown value",
    "details": "compound_breakdown values for s-frr / frr / rr must be nonzero and have the same sign. Remove keys for products that are not contracted",
    "error_type": "compound_breakdown_sign_mismatch",
    "parameter": "compound_breakdown.frr",
    "received_value": 0.0
  },
  "timestamp": "2026-05-01T10:30:00Z"
}
```

---
