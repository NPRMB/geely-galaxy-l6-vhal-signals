# Geely Galaxy L6 (G733 / SA8155P / Flyme Auto) VHAL & AdaptAPI Signal Reference

[简体中文](README.md) | **English** | [Full 2,108-Signal Catalog](CATALOG.md)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> **Read-Only Vehicle Signal Documentation** for **2024 Geely Galaxy L6 (125km 1.5T 3DHT, SA8155P G733, Flyme Auto 2026.24.1, Android 11 / SDK 30)**.
>
> **Companion Reference App**: A 100% read-only custom digital instrument cluster & hybrid energy center built on this signal library — [**`NPRMB/geely-galaxy-l6-dash`**](https://github.com/NPRMB/geely-galaxy-l6-dash).
>
> **Geely Galaxy L7 Compatibility & Passenger Screen Note**: **Geely Galaxy L7** (sharing the same SA8155P / Flyme Auto platform) is theoretically compatible with the same VHAL & AdaptAPI definitions. In Android `DisplayManager`, the **Galaxy L7 passenger screen corresponds to `displayId = 1` (`2880×1080`)**, while the main center screen is `displayId = 0` (`1440×1920`).
>
> **Safety Disclaimer**: All properties, sensor IDs, and formulas in this repository are strictly for **read-only telemetry & visualization**. Never issue VHAL `set()` or `ICarFunction.setFunctionValue()` writes to powertrain, ADAS, or safety ECUs while driving.

---

## Highlights

- **Verified on real hardware** (stationary + live road driving telemetry).
- Covers **two read-only data channels**:
  1. **Android HIDL VHAL** (`android.hardware.automotive.vehicle@2.0::IVehicle` — 2,119 property definitions in [`g733_vhal_dict.json`](g733_vhal_dict.json)).
  2. **ECarX AdaptAPI** (`/system/framework/ecarx.adaptapi.jar` — read-only reflection for OEM-calibrated Fuel %, EV/Fuel/Total Range, IPK Speed, 4-Way Drive Mode, and 50km/100km Consumption).
- Machine-readable calibrated definitions in [`signals_verified.json`](signals_verified.json).

---

## 1. Powertrain, 3DHT Physical Gear & HV Battery (HIDL VHAL)

| Property ID (Hex) | OEM Signal Name | Description | Verified Formula / Enum | Status |
| :--- | :--- | :--- | :--- | :--- |
| `0x21401DA3` | `CLUSTER_POWERFLOW_ENGSPDDISPD` | **1.5T Engine RPM** | `raw * 0.5` (RPM; idle-gen ~1298, direct-drive ~2123) | Road-verified |
| `0x21401DCA` | `CLUSTER_POWERFLOW_ENGSTSDISPD` | Engine State | Enum (`5/6/7/9` running states) | Road-verified |
| `0x21401A01` | `CLUSTER_GEAR_GEARLVRINDCN` | Gear Lever | `0=P, 1=R, 2=N, 3=D, 4=M` | Road-verified |
| `0x21403204` | `HU_PTGEARACT` | **3DHT Physical Gear** | `1=D1, 2=D2, 3=D3` (real physical gear shifts) | Road-verified |
| `0x21401DA4` | `CLUSTER_POWERFLOW_PTFLOWSTS` | **Hybrid Power Flow Mode** | `0=NotReady, 2/5=EngineDirect, 6=EVDrive, 7=Idle, 9=ParkGen, 10=EVRegen, 11/12=HybridRegen, 14=SeriesRange, 15=ParallelHEV` | Road-verified |
| `0x21401DDB` | `CLUSTER_POWERFLOW_TOTDRVPWR` | Total Drive Power | `raw - 1000` (kW; negative = regen) | Road-verified |
| `0x21401D9F` | `CLUSTER_POWERFLOW_PWRPCT` | Power Percentage | `raw * 0.1` (%) | Road-verified |
| `0x21401DA7` | `CLUSTER_POWERFLOW_REGENLVL` | Regen Level | `0..3` | Road-verified |
| `0x21401A79` | `CLUSTER_FIXDISPLAY_SOC` | HV Battery SOC | `raw * 0.1` (%) | Road-verified |
| `0x21401DB9` | `HV_VOLTAGE` | HV Bus Voltage | `raw * 0.25` (V) | Road-verified |
| `0x21601DBA` | `HV_CURRENT` | HV Bus Current | `(raw - 16384) * 0.05` (A; negative = charge) | Road-verified |
| `0x21403238` | `HV_CONV_PWR` | DC/DC Converter Power | `raw * 0.1` (kW) | Road-verified |

---

## 2. Speed, Pedals, Turn Signals, TPMS & Maintenance (HIDL VHAL)

| Property ID (Hex) | OEM Signal Name | Description | Verified Formula / Enum | Status |
| :--- | :--- | :--- | :--- | :--- |
| `0x21401B54` | `CLUSTER_FIXDISPLAY_VEHSPDLGTA` | Cluster Vehicle Speed | `raw * 0.015` (km/h, matches IPK `< 0.1 km/h`) | Road-verified |
| `0x21601DC8` | `ACCEL_PEDAL` | Accelerator Pedal | `raw * 0.01` (0–100%) | Road-verified |
| `0x21403196` | `BRAKE_PEDAL` | Brake Pedal | `raw / 64.0` (steps of 256; `> 0` = brake pressed) | Road-verified |
| `0x21401CEF` | `STEER_ANGLE` | Steering Wheel Angle | `raw * 0.1` (deg) | Road-verified |
| `0x21401664` | `APA_EXTRLTGSTSTURNINDRLE` | **Left Turn Signal** | `0=Off, 1=On` *(AOSP `0x11400408` stays 0)* | Road-verified |
| `0x21401665` | `APA_EXTRLTGSTSTURNINDRRI` | **Right Turn Signal** | `0=Off, 1=On` | Road-verified |
| `0x21402009` | `LCM_INDCRDISP` | Turn Indicator Display | `0=Off, 1=Left, 2=Right` | Road-verified |
| `0x214031CD / CE / CF` | `ODO_TOTAL / EV / ENG` | Total / EV / Engine Odometer | `raw * 0.1` (km) | Road-verified |
| `0x214031D1 / D0` | `OIL_HEALTH / OIL_DAYS` | Engine Oil Life / Days | Integer (% / days) | Road-verified |
| `0x21401B52 / 3157` | `AMBIENT_TEMP / CABIN_TEMP` | Ambient / Cabin Temp | `raw * 0.1 - 75` / `raw * 0.1 - 50` (°C) | Road-verified |
| `0x21403243` | `HU_EGYAVGCNSDSTSG` | Avg Consumption Window | `0=Last 50km, 1=Last 100km` | Verified |
| TPMS (4 Wheels) | `TPMS_FL/FR/RL/RR_P & T` | Tire Pressure & Temp | Pressure `raw * 1.3725` (kPa), Temp `raw - 50` (°C) | Road-verified |

---

## 3. OEM Calibrated Fuel, Range, Consumption & 4-Way Drive Mode (`ecarx.adaptapi.jar`)

> **Important Note**: Standard AOSP VHAL `FUEL_LEVEL (0x11600307)` and `RANGE_REMAINING (0x11600308)` return static placeholder stubs on G733 (`15000` / `50000`). Use read-only `ecarx.adaptapi.jar` reflection instead.

| Interface & ID | Constant Name | Description | Verified Formula / Enum | Status |
| :--- | :--- | :--- | :--- | :--- |
| `ISensor` `1055232` | `SENSOR_TYPE_CAR_SPEED_FROM_IPK` | **IPK Exact Speed** | `raw * 3.6` *(raw unit is `m/s`)* | Road-verified |
| `ISensor` `1054976` | `SENSOR_TYPE_ENDURANCE_MILEAGE_EV` | **EV Remaining Range** | Integer (km) | Road-verified |
| `ISensor` `1054720` | `SENSOR_TYPE_ENDURANCE_MILEAGE_FUEL` | **Fuel Remaining Range** | Integer (km) | Road-verified |
| `ISensor` `1050624` | `SENSOR_TYPE_ENDURANCE_MILEAGE` | **Total Combined Range** | Integer (km) | Road-verified |
| `IVirtualSensor` `4211968` | `TYPE_FUEL_PERCENTAGE` | **Real Fuel Level %** | 0–100 (%) | Road-verified |
| `IVirtualSensor` `4194560` | `TYPE_AVG_FUEL_CONSUMPTION` | Cumulative Avg Fuel | `raw * 0.1` (L/100km) | Road-verified |
| `IVirtualSensor` `4195328` | `TYPE_AVG_ENERGY_CONSUMPTION` | Avg Electricity Consumption | kWh/100km | SDK-verified |
| `ITripData` `20480` | `IAverageConsumption` | **50km / 100km Elec & Fuel** | `getAverageConsumptionEn50km/100km()`, `Oil50km/100km()` | SDK-verified |
| `ICarFunction` `570491136` | `DM_FUNC_DRIVE_MODE_SELECT` | **4-Way Drive Mode** | **`570491158`=Smart, `570491138`=EV, `570491137`=Range, `570491139`=Sport** | Road-verified |

---

## 4. ADAS, ACC/ICC, TSR & 11-Object SR (HIDL VHAL — 245 `CLUSTER_ADAS_*` Properties)

| Property ID (Hex) | OEM Signal Name | Description | Verified Formula / Enum | Status |
| :--- | :--- | :--- | :--- | :--- |
| `0x21401AC3` | `CLUSTER_ADAS_ASYALGTINDCR` | Longitudinal Cruise Indicator | `1=Off, 2=Active, 3=Standby, 4=Override` | Road-verified |
| `0x21401AC2` | `CLUSTER_ADAS_ASYALATINDCR` | Lateral Centering Indicator | `1=Off, 2=Standby, 6=ICC/G-Pilot Active` | Road-verified |
| `0x21401AC5` | `CLUSTER_ADAS_ASYAUTDRVCTRLTYP` | Assist Control Type | `1=ACC, 2=ICC/G-Pilot` | Road-verified |
| `0x21401B9E` | `CLUSTER_ADAS_DISPSPDSETFORLGTCTRL` | **ACC/ICC Set Speed** | **`Math.round(raw * 0.1125)`** (km/h; e.g. `266→30`, `355→40`) | Road-verified |
| `0x21401B9F` | `CLUSTER_ADAS_DISPTSLLNFOFORLGTCTRL` | Following Time Gap | `1..3` bars | Road-verified |
| `0x21401A27 / 1AD4` | `SPDLIMFIRST / SPDLIMCAMFIRST` | **TSR Speed Limit Sign** | Integer (km/h) | Road-verified |
| `0x21401B18` | `CLUSTER_ADAS_ASYROADCRVT` | **Road Curvature** | `raw - 128` (`128` = straight) | Road-verified |
| `0x21401ADE / 1AFB` | `ASYLINELEPAHPRMA / ASYLINERIPAHPRMA` | Left / Right Lane Offset | `(raw - 3000) * 0.01` (m; e.g. `+1.9m / -1.9m`) | Road-verified |
| `0x21401AEA/B, 1B03/4` | `ASYLINELE/RI TYP & COLOR` | Lane Line Type & Color | Dashed/Solid, Normal/Blue/Amber/Red | Road-verified |
| `0x21401A19 / 1A1A` | `CLUSTER_CHIME_LCMAINDCNLE / RI` | Left / Right Blind-Spot Radar | `0=Clear, >0=Warning` | SDK-verified |
| `0x21401B6F..1BC9` | `CLUSTER_ADAS_HMIMOVGOBJ 1..11` | **11 Surrounding SR Objects** | `TYP`(1=Car, 2=Truck, 3=Moto, 4=Ped), `x=(raw-250)*0.1m`, `y=raw-30m`, `hd=raw*0.1°`, `col`(1=ACC Lock) | Road-verified |

---

## Repository Files

- [`README.md`](README.md) — Human-readable verified signal tables and calibration notes.
- [`signals_verified.json`](signals_verified.json) — Machine-readable JSON schema of all verified VHAL & AdaptAPI signals.
- [`CATALOG.md`](CATALOG.md) — Categorized full 2,108-property VHAL catalog (1,228 live-readable marked `✅`).
- [`g733_vhal_dict.json`](g733_vhal_dict.json) — Complete 2,119-property G733 VHAL ID-to-name dictionary.
- [`LICENSE`](LICENSE) — **MIT + NO CLAUDE License (`MITNC-1.0`)** ([`the-shop/mitnc`](https://github.com/the-shop/mitnc), `SPDX: LicenseRef-MITNC-1.0`; MIT-style terms for everyone except Anthropic, PBC and its affiliates, crawlers, and training/evaluation systems).
