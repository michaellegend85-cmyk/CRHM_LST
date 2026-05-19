# CRHM Global LST Inversion Project
## 第一批共享参数设定规范：basin / obs / global / calcsun#1 / intcp

**版本状态**：主线待定稿，已完成本轮确认。  
**适用阶段**：静态参数体系核验。  
**适用范围**：每站点一个独立 CRHM project / obs / par，每个 project 内 `NHRU = 1`。  
**禁止范围**：本文不负责 `.par` 自动生成、不负责 `.obs` 生成、不负责 CRHM 批处理运行、不负责后续 `albedo_Richard`、`pbsmSnobal`、`SnobalCRHM`、`XG#1`、`tsurface#2` 参数设定。

---

## 1. 当前已确认的工程结构

### 1.1 单站点单 HRU 结构

本项目采用：

```text
每个站点一套独立 project / obs / par
每个 project 内 NHRU = 1
每个 project 内 HRU_OBS = 1 1 1 1 1
```

该结构用于保证 2000+ 站点批处理时，每个站点的输入、参数、输出和日志均可独立追踪。

### 1.2 批处理标识规则

```text
RUN_ID     = 站点清单中的稳定整数 ID
basin_name = station_id 字符串
hru_names  = station_id 字符串
```

要求：

1. `RUN_ID` 必须稳定、唯一、可复现，不使用随机数。
2. `basin_name` 和 `hru_names` 均使用站点清单中的 `station_id`。
3. 单 HRU 情况下，`hru_names` 只有一个值。

---

## 2. 第一批共享参数总表

| 参数 | 单位 | 所属模块 | 共享/局部 | 当前主线设定 | 状态 |
|---|---:|---|---|---|---|
| `basin_area` | `km^2` | `basin`, `obs`, `intcp` | 共享 | `basin_area = hru_area` | 已确认 |
| `hru_area` | `km^2` | `basin`, `obs`, `intcp` | 共享 | 站点周围 `0.1° × 0.1°` HRU polygon 的 geodesic area | 已确认 |
| `hru_lat` | `°` | `basin`, `global` | 共享 | 站点纬度 | 已确认 |
| `hru_elev` | `m` | `basin`, `obs`, `global` | 共享 | GLO30 地形参数流程输出 | 已确认 |
| `hru_GSL` | `°` | `basin`, `global` | 共享 | GLO30 派生坡度聚合结果 | 已确认 |
| `hru_ASL` | `°` | `basin`, `global` | 共享 | GLO30 派生坡向圆形平均结果 | 已确认 |
| `Time_Offset` | `h` | `global` | 模块局部 | `longitude / 15`，东经为正，西经为负 | 主线候选，需 3–5 站点相位核验 |
| `obs_elev` | `m` | `obs` | `obs` 局部 | `obs_elev = hru_elev` | 已确认 |
| `HRU_OBS` | `()` | `obs` | `obs` 局部 | `1 1 1 1 1` | 已确认 |
| `snow_rain_determination` | `()` | `obs` | `obs` 局部 | `0`，空气温度法 | 已确认 |
| `tmax_allrain` | `°C` | `obs` | `obs` 局部 | `2` | 已确认 |
| `tmax_allsnow` | `°C` | `obs` | `obs` 局部 | `0` | 已确认 |
| `catchadjust` | `()` | `obs` | `obs` 局部 | `0`，不做雨量筒捕获订正 | 已确认 |
| `ppt_daily_distrib` | `()` | `obs` | `obs` 局部 | `0` | 已确认 |
| `lapse_rate` | `°C/100m` | `obs` | `obs` 局部 | `0` | 已确认 |
| `ElevChng_flag` | `()` | `obs` | `obs` 局部 | `0` | 已确认 |
| `precip_elev_adj` | `1/100m` | `obs` | `obs` 局部 | `0` | 已确认 |
| `ClimChng_t` | `°C` | `obs` | `obs` 局部 | `0` | 已确认 |
| `ClimChng_flag` | `()` | `obs` | `obs` 局部 | `1` | 已确认 |
| `ClimChng_precip` | `()` | `obs` | `obs` 局部 | `1` | 已确认 |

---

## 3. `basin` 参数设定

### 3.1 参数清单

`basin` 模块中，本项目第一批确认的参数为：

```text
basin_area
hru_area
hru_lat
hru_elev
hru_GSL
hru_ASL
basin_name
hru_names
RUN_ID
```

### 3.2 面积参数

```text
hru_area   = 站点周围 0.1° × 0.1° HRU polygon 的 geodesic area，单位 km^2
basin_area = hru_area
```

说明：

1. `hru_area` 不使用全球固定常数。
2. `hru_area` 随纬度变化。
3. 单 HRU 情况下，`basin_area` 与 `hru_area` 相等。

### 3.3 地形参数

地形参数由已确认的 GLO30 静态地形处理流程生成。核心设定为：

```text
HRU polygon 中心 = 站点 lon/lat
数据源 = GEE COPERNICUS/DEM/GLO30
不下载全球 DEM 到本地
不进行本地 GIS 手动裁剪或投影
正式输出到 Google Cloud Storage
```

写入 CRHM 的参数为：

```text
hru_elev = GLO30 聚合高程，单位 m
hru_GSL  = GLO30 派生坡度聚合结果，单位 °
hru_ASL  = GLO30 派生坡向圆形平均结果，单位 °
```

已确认的地形聚合约束：

```text
1. 聚合计算时不采用水体像元；
2. 聚合计算时不采用 shoreline/coastal pixels；
3. 不做平坦区域特殊处理；
4. 不计算 aspect_concentration_R；
5. 城市/森林区域不做额外诊断；
6. hru_ASL 使用面积 × 坡度强度加权圆形平均。
```

详细代码规范另见：`coding_rules.md`。

### 3.4 命名参数

```text
RUN_ID     = 站点清单中的稳定整数 ID
basin_name = station_id
hru_names  = station_id
```

---

## 4. `obs` 参数设定

### 4.1 参数清单

`obs` 模块本轮确认的参数为：

```text
basin_area
hru_area
hru_elev
obs_elev
HRU_OBS
snow_rain_determination
tmax_allrain
tmax_allsnow
catchadjust
ppt_daily_distrib
lapse_rate
ElevChng_flag
precip_elev_adj
ClimChng_t
ClimChng_flag
ClimChng_precip
```

### 4.2 共享空间参数

`obs` 中的以下参数与 `basin` 共享同一 HRU 空间定义：

```text
basin_area
hru_area
hru_elev
```

### 4.3 观测高程

```text
obs_elev = hru_elev
```

说明：

1. 当前主线不对 ERA5-Land 强迫进行 CRHM 内部额外高程订正。
2. 因此不使用 ERA5-Land 原始模型地形作为 `obs_elev`。
3. `obs_elev` 与 `hru_elev` 保持一致，可避免隐蔽的二次高程订正。
4. `obs_elev` 对 `t/rh/ea` 和 `p/ppt` 两组观测均取相同的 `hru_elev`。

### 4.4 HRU_OBS

```text
HRU_OBS = 1 1 1 1 1
```

含义：

```text
第 1 类：t / rh / ea -> 第 1 组观测
第 2 类：p / ppt     -> 第 1 组观测
第 3 类：u           -> 第 1 组观测
第 4 类：Q           -> 第 1 组观测
第 5 类：special use -> 第 1 组观测
```

本项目正式 `.obs` 中各气象强迫变量维度均为 1：

```text
t   1
p   1
u   1
ea  1
Qsi 1
Qli 1
```

因此每个单站点单 HRU project 内，`HRU_OBS = 1 1 1 1 1` 是固定主线。

### 4.5 雨雪划分

已确认采用空气温度法：

```text
snow_rain_determination = 0
```

已确认雨雪阈值：

```text
tmax_allsnow = 0 °C
tmax_allrain = 2 °C
```

含义：

1. 当温度 `<= tmax_allsnow` 时，降水全为雪。
2. 当温度 `>= tmax_allrain` 时，降水全为雨。
3. 中间温度区间由 CRHM `obs` 模块按其内部逻辑处理雨雪混合。

说明：

1. 当前不使用 ERA5-Land `snowfall` 直接驱动 CRHM。
2. 当前主线由 CRHM `obs` 模块根据 `p` 和温度阈值生成 `hru_rain` 与 `hru_snow`。

### 4.6 降水捕获订正

```text
catchadjust = 0
```

含义：不做雨量筒捕获订正。

理由：ERA5-Land 降水不是雨量筒观测序列，不应使用 CRHM 的雨量筒捕获订正选项。

### 4.7 daily precipitation 分配

```text
ppt_daily_distrib = 0
```

说明：

1. 当前主线 `.obs` 使用逐小时 `p 1 (mm/int)`。
2. 当前主线不使用 daily `ppt`。
3. 因此该参数在当前主线下对 LST 预测影响很小或无实际影响，但仍需在参数文件中给定固定值。

### 4.8 高程订正相关参数

已确认不做额外高程订正：

```text
lapse_rate = 0
ElevChng_flag = 0
precip_elev_adj = 0
```

说明：

1. ERA5-Land 强迫已经作为格点气象输入。
2. 当前不在 CRHM 内部把气象强迫从某个观测高程订正到 HRU 高程。
3. `obs_elev = hru_elev` 与上述设定共同保证不触发实质性高程修正。

### 4.9 气候扰动相关参数

当前不是气候情景试验，因此固定为：

```text
ClimChng_t = 0
ClimChng_flag = 1
ClimChng_precip = 1
```

说明：

1. `ClimChng_t = 0` 表示不对温度做加性扰动。
2. `ClimChng_precip = 1` 表示不对降水做乘性扰动。
3. 在 `ClimChng_t = 0` 且 `ClimChng_precip = 1` 时，`ClimChng_flag` 不会改变主线气象强迫。

---

## 5. `global` / `calcsun#1` 参数设定

### 5.1 `global` 参数

`global` 使用：

```text
hru_lat
hru_elev
hru_GSL
hru_ASL
Time_Offset
```

其中以下参数与 `basin` 共享：

```text
hru_lat
hru_elev
hru_GSL
hru_ASL
```

### 5.2 Time_Offset

当前主线候选：

```text
Time_Offset = longitude / 15
```

约定：

```text
longitude 单位为 degrees
东经为正
西经为负
Time_Offset 单位为 h
```

示例：

```text
lon = 0°     -> Time_Offset = 0
lon = 90°E   -> Time_Offset = +6
lon = 90°W   -> Time_Offset = -6
lon = 120°E  -> Time_Offset = +8
lon = 75°W   -> Time_Offset = -5
```

状态：

```text
主线候选，需在 3–5 个样本站点中核验太阳辐射相位。
```

核验目标：

```text
lon ≈ 0°   时，理论太阳辐射峰值应接近 12 UTC
lon ≈ +90° 时，理论太阳辐射峰值应接近 06 UTC
lon ≈ -90° 时，理论太阳辐射峰值应接近 18 UTC
```

若 CRHM 输出相位与预期反向，则需重新审议符号，候选替代为：

```text
Time_Offset = -longitude / 15
```

在 3–5 站点核验完成前，不得把符号规则视为最终锁定。

### 5.3 `calcsun#1`

```text
calcsun#1 无静态参数。
```

说明：

1. `calcsun#1` 使用 `.obs` 中的 `Qsi` 及 `global` 生成的理论辐射变量。
2. 因此它不需要单独参数，但高度依赖 `global` 的空间参数与 `Time_Offset`。

---

## 6. `intcp` 参数设定

`intcp` 本轮确认的参数为：

```text
basin_area
hru_area
```

二者均与 `basin` 共享：

```text
basin_area = hru_area
hru_area   = 站点 0.1° × 0.1° HRU polygon geodesic area
```

当前主线解释：

```text
intcp 用作 open environment 的雨雪通道。
```

传递关系：

```text
hru_rain -> net_rain
hru_snow -> net_snow
hru_p    -> net_p
```

当前不引入冠层截留参数，不加入 `LAI`、`Sbar`、`Ht`、`WidthJ` 等其他冠层模块参数。

---

## 7. 第一批共享参数机制

### 7.1 应共享的参数

以下参数应保持跨模块一致：

```text
basin_area
hru_area
hru_lat
hru_elev
hru_GSL
hru_ASL
```

使用模块：

```text
basin_area: basin, obs, intcp
hru_area:   basin, obs, intcp
hru_lat:    basin, global
hru_elev:   basin, obs, global
hru_GSL:    basin, global
hru_ASL:    basin, global
```

原则：

1. 同一个站点 / HRU 的空间属性必须在所有模块中一致。
2. 不允许同一参数在不同模块中出现不同值，除非后续有明确物理理由并被单独确认。
3. 生成 `.par` 或 `.prj` 参数段时，应优先使用 shared parameter 机制或保证同名参数数值完全一致。

### 7.2 应局部化的参数

以下参数不作为跨模块共享空间参数：

```text
RUN_ID
basin_name
hru_names
obs_elev
HRU_OBS
snow_rain_determination
tmax_allrain
tmax_allsnow
catchadjust
ppt_daily_distrib
lapse_rate
ElevChng_flag
precip_elev_adj
ClimChng_t
ClimChng_flag
ClimChng_precip
Time_Offset
```

说明：

1. `RUN_ID`、`basin_name`、`hru_names` 是识别和命名参数。
2. `obs_*` 与 `HRU_OBS` 是观测映射和订正控制参数。
3. `Time_Offset` 是 `global` 的时间基准参数，不作为通用空间属性共享。

---

## 8. 3–5 站点测试时的必要检查

在进入全站点批处理前，第一批参数至少需要在 3–5 个样本站点中检查：

```text
1. basin_area 与 hru_area 是否一致；
2. hru_area 是否随纬度合理变化；
3. hru_lat 是否等于站点纬度；
4. hru_elev / hru_GSL / hru_ASL 是否来自 GLO30 地形流程输出；
5. obs_elev 是否等于 hru_elev；
6. HRU_OBS 是否为 1 1 1 1 1；
7. hru_t / hru_ea / hru_u / hru_p 是否在无订正情况下与 .obs 输入一致；
8. hru_rain + hru_snow 是否与 hru_p 闭合；
9. net_rain / net_snow / net_p 是否与 intcp open environment 逻辑一致；
10. Time_Offset 是否使理论太阳辐射相位与站点经度一致。
```

---

## 9. 当前第一批参数收口结论

第一批参数机制已完成主线确认：

```text
basin:              已完成
obs:                已完成
global / calcsun#1: 已完成；Time_Offset 为主线候选，需小样本相位核验
intcp:              已完成
共享机制:           已完成
```

下一步应进入：

```text
albedo_Richard 参数核验
```

不得自动进入 `.par` 文件生成、`.obs` 批量生成、CRHM 运行或全站点批处理。
