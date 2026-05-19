# albedo_parameter_settings.md

## 1. Purpose

本文件记录 CRHM Global LST Inversion Project 中 `albedo_Richard` 模块的参数选择、依据、取值、流程和实现注意事项，供后续 Codex 工程实操使用。

本文件属于“详细参数设置文件”。对应简约状态摘要见 `current_status.md`。

## 2. Scope and Status

模块：`albedo_Richard`

当前状态：已在 GPT 方案核验中暂定收口，用于 3–5 个站点测试阶段。

本模块暂不进行细致反照率过程校订。CRHM 计算 LST 的目标是为后续深度学习任务提供逐日 LST 物理约束输入，因此本阶段优先保证：

1. 参数名称严格符合 CRHM 手册与 CRHMcode；
2. 模块级联能闭合；
3. 参数值采用 CRHMcode 默认候选；
4. 风险可记录、可诊断，但不引入额外调参复杂度。

## 3. Mainline Module Position

已确认顺序：

```text
intcp -> albedo_Richard -> netall
intcp -> albedo_Richard -> pbsmSnobal / SnobalCRHM
```

完整主线模块链：

```text
basin
obs
global
calcsun#1
intcp
albedo_Richard
netall
pbsmSnobal
SnobalCRHM
XG#1
tsurface#2
```

已确认：`albedo_Richard` 放在 `SnobalCRHM` 之前。

物理理解：

```text
上一时段 SnobalCRHM / snow state 中的 SWE
        ↓
当前时段 albedo_Richard 使用 SWE + net_snow + hru_tmean 更新 Albedo
        ↓
当前时段 SnobalCRHM 使用 Albedo 进行雪能量平衡计算
        ↓
更新 SWE，供下一时段使用
```

无雪转有雪的第一个时间步可能存在一小时级 Albedo 滞后；由于最终输出为逐日 LST，该风险对当前目标不作为阻塞项。

## 4. CRHM Manual Interface

根据 `CRHMdoc-1.3.5r.pdf`，`albedo_Richard`：

- Observations: none
- Variables:
  - `Albedo ()` - albedo. State variable.
- Parameters:
  - `Albedo_Bare ()` - albedo for bare soil. Advance parameter.
  - `Albedo_Snow ()` - albedo for snowpack. Advance parameter.
  - `a1 (s)` - Albedo decay time constant for dry cold snow.
  - `a2 (s)` - Albedo decay time constant for melting snow.
  - `amin ()` - Minimum albedo for aged snow.
  - `amax ()` - Maximum albedo for fresh snow.
  - `smin (mm/int)` - Minimum snowfall to refresh snow albedo.
- Variable Inputs:
  - `hru_tmean (°C)` - daily mean temperature, from module obs.
  - `SWE (mm)` - snow water equivalent.
  - `net_snow (mm/int)` - hru_snow less snow interception, from module intcp, Canopy, CanopyClearing, or CanopyClearingGap.

## 5. Final Parameter Choices for 3–5 Station Test

当前全部 `albedo_Richard` 参数均采用 CRHMcode 默认候选值。由于本项目为单 HRU / 单站点 project，以下每个参数在 `.par` 中均为单 HRU 值。

| Parameter | Unit | Selected value | Status | Spatialization | Scope |
|---|---:|---:|---|---|---|
| `Albedo_Bare` | `()` | `0.17` | 暂定用于 3–5 站点测试 | 当前不空间化 | `albedo_Richard` 局部参数 |
| `Albedo_Snow` | `()` | `0.85` | 暂定用于 3–5 站点测试 | 当前不空间化 | `albedo_Richard` 局部参数 |
| `a1` | `(s)` | `1.08e7` | 暂定用于 3–5 站点测试 | 当前不空间化 | `albedo_Richard` 局部参数 |
| `a2` | `(s)` | `7.2e5` | 暂定用于 3–5 站点测试 | 当前不空间化 | `albedo_Richard` 局部参数 |
| `amin` | `()` | `0.5` | 暂定用于 3–5 站点测试 | 当前不空间化 | `albedo_Richard` 局部参数 |
| `amax` | `()` | `0.84` | 暂定用于 3–5 站点测试 | 当前不空间化 | `albedo_Richard` 局部参数 |
| `smin` | `(mm/int)` | `10` | 暂定用于 3–5 站点测试 | 当前不空间化 | `albedo_Richard` 局部参数 |

## 6. Parameter Meaning and Selection Rationale

### 6.1 `Albedo_Bare`

含义：无雪或近似裸地条件下的反照率。CRHMcode 中当 `SWE <= 1.0 mm` 时，`Albedo = Albedo_Bare`。

当前选择：`0.17`。

选择理由：CRHMcode `ClassalbedoRichard.cpp` 的默认值。当前阶段不进行空间化或校准，优先保证 3–5 站点闭环运行。

适用解释：当前将其解释为 open-environment 单 HRU 的无雪背景有效反照率，而不是严格意义上的纯裸土反照率。

已排除：不采用 soil colour / land surface class / soil moisture 推算裸地反照率。

临时探索但不入主线：如后期确需空间化，可另行评估 ERA5-Land `forecast_albedo` 或 snow-free effective surface albedo 的站点 HRU 统计值。该讨论当前不进入 `.par` 实现。

### 6.2 `Albedo_Snow`

含义：积雪初始反照率。CRHMcode 初始化中当 `SWE > 1.0 mm` 时使用该值。

当前选择：`0.85`。

选择理由：CRHMcode 默认值；与 CLASS / Verseghy 文档中 fresh snow 高反照率思路一致，但不在本项目中重新校准。

### 6.3 `a1`

含义：dry cold snow albedo decay time constant。

当前选择：`1.08e7 s`。

选择理由：CRHMcode 默认值。

备注：约为 125 天。主要影响冷干雪条件下雪面反照率衰减速度。

### 6.4 `a2`

含义：melting snow albedo decay time constant。

当前选择：`7.2e5 s`。

选择理由：CRHMcode 默认值。

备注：约为 8.33 天。主要影响融雪期反照率衰减速度。

### 6.5 `amin`

含义：aged snow minimum albedo。

当前选择：`0.5`。

选择理由：CRHMcode 默认值；与 CLASS / Verseghy 文档中 melting snow total albedo 下限思路相近。

### 6.6 `amax`

含义：fresh snow maximum albedo。

当前选择：`0.84`。

选择理由：CRHMcode 默认值；与 CLASS / Verseghy 文档中 fresh snow total albedo 典型值相近。

### 6.7 `smin`

含义：Minimum snowfall to refresh snow albedo。单位为 `mm/int`，即每个 CRHM 时间步内的净降雪量阈值。

当前选择：`10`。

选择理由：CRHMcode 默认值。本项目不对 Albedo 过程进行详细校订，因此不设置 `smin` 敏感性试验。

实现注意：当前 `.obs` 主线为 ERA5-Land hourly forcing，因此 `smin = 10 mm/int` 表示单个小时内 `net_snow` 达到约 10 mm water equivalent 时可强刷新雪面反照率。由于项目最终输出日均 LST，不以单小时 Albedo 响应作为主调参目标。

## 7. Implementation Notes for Codex

### 7.1 `.par` / project 参数写入原则

每个站点一套独立 project / obs / par；每个 project 内：

```text
NHRU = 1
HRU_OBS = 1 1 1 1 1
```

对于 `albedo_Richard`，单 HRU 参数应写为一个值。参数名称必须严格使用：

```text
Albedo_Bare
Albedo_Snow
a1
a2
amin
amax
smin
```

不要写成：

```text
albedo_bare
albedo_snow
Albedo_bare
Albedo_snow
s_min
```

### 7.2 共享 / 局部机制

当前建议全部作为 `albedo_Richard` 模块局部参数管理。

原因：这些参数只服务于 `albedo_Richard`；不主动与其他模块共享；若 CRHM GUI 自动将同名同值参数归为 shared，应以项目文件实际加载结果为准，但不要人为把它们作为跨模块共享参数设计。

### 7.3 不做空间化

当前主线不空间化 `Albedo_Bare`、`Albedo_Snow`、`a1`、`a2`、`amin`、`amax`、`smin`。

后期如用户明确要求空间化 `Albedo_Bare`，另起讨论，不回填当前文件为已执行规则。

### 7.4 不做过程校订

不根据 LST 误差反向校订 `smin` 或雪面衰减参数。

最小检查仅包括：

```text
Albedo 是否在 0–1 合理范围内；
降雪后 Albedo 是否有基本响应；
hru_tsfD 是否出现明显非物理突变。
```

## 8. Minimal Diagnostic Outputs for 3–5 Station Test

建议至少输出或检查：

```text
Albedo
SWE
net_snow
hru_tmean
Qsi
hru_tsf
hru_tsfD
```

其中 `Albedo` 仅作为过程健康检查，不作为本项目主要校准对象。

## 9. Known Risks and Treatment

### 9.1 `Albedo_Bare` 全球异质性

风险：全球不同地表类型的无雪反照率差异较大，统一使用 `0.17` 可能造成区域性 LST 偏差。

当前处理：接受该风险，用于 3–5 站点测试；后期如确需空间化，另行评估 ERA5-Land albedo 或其他数据源。

### 9.2 `smin` 时间步敏感性

风险：同样总降雪量在不同小时分配下，对 Albedo 刷新强度可能不同。

当前处理：接受该风险，不做 `smin` 敏感性试验；只做基本过程健康检查。

### 9.3 无雪转有雪首时步滞后

风险：`albedo_Richard` 使用上一时段 `SWE` 判断是否进入雪面 albedo 更新；无雪转有雪的第一个小时可能仍接近 `Albedo_Bare`。

当前处理：由于最终使用日均 LST，该一小时级风险对当前目标影响较小，不修改拓扑。

## 10. Temporary Explorations Not in Mainline

以下内容仅为提前讨论，不作为当前 Codex 实操任务：

1. 使用 ERA5-Land `forecast_albedo` 统计 snow-free effective surface albedo；
2. 使用 ERA5-Land snow-free / daylight / Qsi-weighted mean 形成空间化 `Albedo_Bare`；
3. 使用 MODIS / GLASS 等遥感反照率产品空间化 `Albedo_Bare`；
4. 对 `smin`、`a1`、`a2`、`amin`、`amax` 做敏感性试验或区域校准。

## 11. Source Basis

主要依据：

- `CRHMdoc-1.3.5r.pdf`：`albedo_Richard` 模块接口、参数名、单位、变量输入与参考文献；
- CRHMcode `ClassalbedoRichard.cpp`：默认参数值与运行逻辑；
- `Verseghy_2017_CLASSv3.6.1_Documentaton.pdf`：CLASS snow albedo / ground albedo 理论背景；
- 当前 GPT 对话中用户确认事项。

## 12. Current Decision Summary

```text
albedo_Richard 参数名：已确认
albedo_Richard 与 SnobalCRHM 顺序：已确认，albedo_Richard 在前
Albedo_Bare：0.17，暂定默认候选
Albedo_Snow：0.85，暂定默认候选
a1：1.08e7 s，暂定默认候选
a2：7.2e5 s，暂定默认候选
amin：0.5，暂定默认候选
amax：0.84，暂定默认候选
smin：10 mm/int，暂定默认候选
当前不做空间化
当前不做详细 albedo 过程校订
```
