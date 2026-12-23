# 吉利银河 L6 (G733 / SA8155P / Flyme Auto) VHAL 与 AdaptAPI 只读信号手册

**简体中文** | [English](README.en.md) | [全量 2,108 项分类目录 (CATALOG.md)](CATALOG.md)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> **纯只读车辆信号文档**：适用于 **2024 款吉利银河 L6（125km 1.5T 3DHT，SA8155P G733 平台，Flyme Auto 2026.24.1，Android 11 / SDK 30）**。
>
> **配套实战应用**：基于本信号手册打造的 100% 只读自定义全液晶真仪表与能量中心 —— [**`NPRMB/geely-galaxy-l6-dash`**](https://github.com/NPRMB/geely-galaxy-l6-dash)。
>
> **银河 L7 通用性 & 副驾屏实测备注**：同平台 **吉利银河 L7（SA8155P / Flyme Auto）理论上同理适用**。实测车机 Android `DisplayManager` 中，**银河 L7 副驾娱乐屏对应 `displayId = 1`（逻辑分辨率 `2880×1080`）**，中控主屏为 `displayId = 0`（`1440×1920`）。
>
> **行车安全声明**：本仓库收录的所有属性 ID、传感器常量与换算公式仅用于 **只读数据采集与可视化展示**。严禁在任何情况下对动力总成、智驾或安全相关 ECU 调用 VHAL `set()` 或 `ICarFunction.setFunctionValue()` 写入接口。

---

## 核心亮点

- **全部经实车静态 + 真实道路行驶录屏核验**，非纸面猜测。
- 覆盖 **两套只读数据通道**：
  1. **Android HIDL VHAL**（`android.hardware.automotive.vehicle@2.0::IVehicle` — 完整 2,108 项属性字典见 [`g733_vhal_dict.json`](g733_vhal_dict.json)）。
  2. **ECarX AdaptAPI**（`/system/framework/ecarx.adaptapi.jar` — 只读反射读取原厂校准油量、纯电/燃油/总续航、仪表精确车速、4 驾驶模式及近 50km/100km 能耗）。
- 机器可读结构化校准表见 [`signals_verified.json`](signals_verified.json)。

---

## 1. 动力总成、3DHT 物理挡位与高压三电（HIDL VHAL 只读）

| 属性 ID (Hex) | 原厂信号名 | 含义 | 实车校准公式 / 枚举 | 验真状态 |
| :--- | :--- | :--- | :--- | :--- |
| `0x21401DA3` | `CLUSTER_POWERFLOW_ENGSPDDISPD` | **1.5T 发动机转速** | `raw × 0.5`（RPM；驻车发电 ~1298，直驱 ~2123） | 实车道路验真 |
| `0x21401DCA` | `CLUSTER_POWERFLOW_ENGSTSDISPD` | 发动机运行状态 | 枚举（`5/6/7/9` 运行状态） | 实车道路验真 |
| `0x21401A01` | `CLUSTER_GEAR_GEARLVRINDCN` | 换挡杆位置 | `0=P, 1=R, 2=N, 3=D, 4=M` | 实车道路验真 |
| `0x21403204` | `HU_PTGEARACT` | **3DHT 真实物理挡位** | `1=D1, 2=D2, 3=D3`（实车已测出真实换挡跳变） | 实车道路验真 |
| `0x21401DA4` | `CLUSTER_POWERFLOW_PTFLOWSTS` | **混动能量流模式** | `0=未就绪, 2/5=发动直驱, 6=纯电驱动, 7=静止待机, 9=驻车发电, 10=纯电回收, 11/12=混动回收, 14=串联增程, 15=并联混动` | 实车道路验真 |
| `0x21401DDB` | `CLUSTER_POWERFLOW_TOTDRVPWR` | 综合驱动功率 | `raw - 1000`（kW；负值为动能回收） | 实车道路验真 |
| `0x21401D9F` | `CLUSTER_POWERFLOW_PWRPCT` | 动力输出占比 | `raw × 0.1`（%） | 实车道路验真 |
| `0x21401DA7` | `CLUSTER_POWERFLOW_REGENLVL` | 动能回收等级 | `0~3` 挡 | 实车道路验真 |
| `0x21401A79` | `CLUSTER_FIXDISPLAY_SOC` | 动力电池精确电量 SOC | `raw × 0.1`（%） | 实车道路验真 |
| `0x21401DB9` | `HV_VOLTAGE` | 高压母线电压 | `raw × 0.25`（V） | 实车道路验真 |
| `0x21601DBA` | `HV_CURRENT` | 高压母线电流 | `(raw - 16384) × 0.05`（A；负值为充电） | 实车道路验真 |
| `0x21403238` | `HV_CONV_PWR` | DC/DC 转换功率 | `raw × 0.1`（kW） | 实车道路验真 |

---

## 2. 车速、踏板、转向灯、胎压与保养（HIDL VHAL 只读）

| 属性 ID (Hex) | 原厂信号名 | 含义 | 实车校准公式 / 枚举 | 验真状态 |
| :--- | :--- | :--- | :--- | :--- |
| `0x21401B54` | `CLUSTER_FIXDISPLAY_VEHSPDLGTA` | 仪表车速 | `raw × 0.015`（km/h，与 IPK 误差 `< 0.1 km/h`） | 实车道路验真 |
| `0x21601DC8` | `ACCEL_PEDAL` | 油门踏板开度 | `raw × 0.01`（0–100%） | 实车道路验真 |
| `0x21403196` | `BRAKE_PEDAL` | 刹车踏板开度 | `raw / 64.0`（原始步进 256，`> 0` 即踩刹车） | 实车道路验真 |
| `0x21401CEF` | `STEER_ANGLE` | 方向盘转角 | `raw × 0.1`（°） | 实车道路验真 |
| `0x21401664` | `APA_EXTRLTGSTSTURNINDRLE` | **左转向灯** | `0=灭, 1=亮` *(AOSP `0x11400408` 恒为 0)* | 实车道路验真 |
| `0x21401665` | `APA_EXTRLTGSTSTURNINDRRI` | **右转向灯** | `0=灭, 1=亮` | 实车道路验真 |
| `0x21402009` | `LCM_INDCRDISP` | 灯光控制转向显示 | `0=关, 1=左转, 2=右转` | 实车道路验真 |
| `0x214031CD / CE / CF` | `ODO_TOTAL / EV / ENG` | 总里程 / 纯电 / 用油里程 | `raw × 0.1`（km） | 实车道路验真 |
| `0x214031D1 / D0` | `OIL_HEALTH / OIL_DAYS` | 机油寿命 / 保养剩余天数 | 整数（% / 天） | 实车道路验真 |
| `0x21401B52 / 3157` | `AMBIENT_TEMP / CABIN_TEMP` | 车外温度 / 车内温度 | `raw × 0.1 - 75` / `raw × 0.1 - 50`（°C） | 实车道路验真 |
| `0x21403243` | `HU_EGYAVGCNSDSTSG` | 平均能耗统计窗口 | `0=近50km, 1=近100km` | 实车验真 |
| 四轮胎压 / 胎温 | `TPMS_FL/FR/RL/RR_P & T` | 四轮胎压与胎温 | 胎压 `raw × 1.3725`（kPa），胎温 `raw - 50`（°C） | 实车道路验真 |

---

## 3. 原厂校准油量、续航、能耗与 4 种驾驶模式（`ecarx.adaptapi.jar` 只读）

> **注意**：G733 平台上 AOSP 通用 `FUEL_LEVEL (0x11600307)` 与 `RANGE_REMAINING (0x11600308)` 返回的是写死占位假值（`15000` / `50000`），必须通过只读反射读取 `ecarx.adaptapi.jar`。

| 接口与常量 ID | 原厂常量名 | 含义 | 实车校准公式 / 枚举 | 验真状态 |
| :--- | :--- | :--- | :--- | :--- |
| `ISensor` `1055232` | `SENSOR_TYPE_CAR_SPEED_FROM_IPK` | **仪表精确车速** | `raw × 3.6` *(原值单位为 `m/s`)* | 实车道路验真 |
| `ISensor` `1054976` | `SENSOR_TYPE_ENDURANCE_MILEAGE_EV` | **纯电剩余续航** | 直接整数（km） | 实车道路验真 |
| `ISensor` `1054720` | `SENSOR_TYPE_ENDURANCE_MILEAGE_FUEL` | **燃油剩余续航** | 直接整数（km） | 实车道路验真 |
| `ISensor` `1050624` | `SENSOR_TYPE_ENDURANCE_MILEAGE` | **综合总续航** | 直接整数（km） | 实车道路验真 |
| `IVirtualSensor` `4211968` | `TYPE_FUEL_PERCENTAGE` | **真实油量百分比** | 0–100（%） | 实车道路验真 |
| `IVirtualSensor` `4194560` | `TYPE_AVG_FUEL_CONSUMPTION` | 累计平均油耗 | `raw × 0.1`（L/100km） | 实车道路验真 |
| `IVirtualSensor` `4195328` | `TYPE_AVG_ENERGY_CONSUMPTION` | 平均电耗 | kWh/100km | SDK 核验 |
| `ITripData` `20480` | `IAverageConsumption` | **近 50km / 100km 电耗与油耗数组** | `getAverageConsumptionEn50km/100km()`、`Oil50km/100km()` | SDK 核验 |
| `ICarFunction` `570491136` | `DM_FUNC_DRIVE_MODE_SELECT` | **4 种驾驶模式** | **`570491158`=智能, `570491138`=纯电, `570491137`=增程, `570491139`=性能** | 实车道路验真 |

---

## 4. 智驾 ACC / ICC / TSR 与 11 目标 SR（HIDL VHAL，245 项 `CLUSTER_ADAS_*`）

| 属性 ID (Hex) | 原厂信号名 | 含义 | 实车校准公式 / 枚举 | 验真状态 |
| :--- | :--- | :--- | :--- | :--- |
| `0x21401AC3` | `CLUSTER_ADAS_ASYALGTINDCR` | 纵向巡航指示 | `1=关, 2=激活, 3=待机, 4=超控` | 实车道路验真 |
| `0x21401AC2` | `CLUSTER_ADAS_ASYALATINDCR` | 横向车道居中指示 | `1=关, 2=待机, 6=ICC领航激活` | 实车道路验真 |
| `0x21401AC5` | `CLUSTER_ADAS_ASYAUTDRVCTRLTYP` | 辅助驾驶类型 | `1=ACC, 2=ICC/G-Pilot` | 实车道路验真 |
| `0x21401B9E` | `CLUSTER_ADAS_DISPSPDSETFORLGTCTRL` | **ACC/ICC 设定巡航速度** | **`Math.round(raw × 0.1125)`**（km/h；如 `266→30`, `355→40`） | 实车道路验真 |
| `0x21401B9F` | `CLUSTER_ADAS_DISPTSLLNFOFORLGTCTRL` | 跟车时距挡位 | `1~3` 格 | 实车道路验真 |
| `0x21401A27 / 1AD4` | `SPDLIMFIRST / SPDLIMCAMFIRST` | **TSR 道路限速标志** | 直接整数（km/h） | 实车道路验真 |
| `0x21401B18` | `CLUSTER_ADAS_ASYROADCRVT` | **前方道路曲率** | `raw - 128`（`128` 为直道） | 实车道路验真 |
| `0x21401ADE / 1AFB` | `ASYLINELEPAHPRMA / ASYLINERIPAHPRMA` | 左右车道线横向距离 | `(raw - 3000) × 0.01`（m；如 `+1.9m / -1.9m`） | 实车道路验真 |
| `0x21401AEA/B, 1B03/4` | `ASYLINELE/RI TYP & COLOR` | 车道线虚实与颜色 | 虚线/实线，正常/智驾蓝/预警黄/压线红 | 实车道路验真 |
| `0x21401A19 / 1A1A` | `CLUSTER_CHIME_LCMAINDCNLE / RI` | 左右盲区雷达预警 | `0=无, >0=预警` | SDK 核验 |
| `0x21401B6F..1BC9` | `CLUSTER_ADAS_HMIMOVGOBJ 1..11` | **周围 11 个移动目标 SR** | `TYP`(1=轿车, 2=货车, 3=两轮, 4=行人), `x=(raw-250)×0.1m`, `y=raw-30m`, `hd=raw×0.1°`, `col`(1=ACC锁车) | 实车道路验真 |

---

## 仓库文件说明

- [`README.md`](README.md) — 简体中文版首页（当前文件）。
- [`README.en.md`](README.en.md) — English version.
- [`CATALOG.md`](CATALOG.md) — 全量 2,108 项 VHAL 信号按模块分类目录（含 1,228 项实车可读标记 `✅`）。
- [`signals_verified.json`](signals_verified.json) — 机器可读的结构化校准定义 JSON。
- [`g733_vhal_dict.json`](g733_vhal_dict.json) — 完整 2,108 项 G733 VHAL 属性 ID→原厂名称对照字典。
- [`LICENSE`](LICENSE) — **MIT + NO CLAUDE License (`MITNC-1.0`)**（[`the-shop/mitnc`](https://github.com/the-shop/mitnc)，`SPDX: LicenseRef-MITNC-1.0`；对除 Anthropic, PBC 及其关联实体/爬虫/训练系统之外的所有人提供等同 MIT 的使用、修改与分发权限）。
