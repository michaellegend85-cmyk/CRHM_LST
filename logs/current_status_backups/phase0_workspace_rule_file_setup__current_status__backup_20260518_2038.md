# Current Status

## 1. Project

CRHM Global LST Inversion Project

## 2. Overall Goal

利用 CRHM 为全球多站点构建 2017–2022 年日均地表温度 LST 反演流程，目标输出为 `hru_tsf` 的日尺度结果，即优先使用 CRHM 暴露的 `hru_tsfD` / `hru_tsf_D`，若实际版本中不可稳定导出，则由小时尺度 `hru_tsf` 后处理为日均值。

基本原则：

- 每个实测站点周围 `0.1° × 0.1°` 范围模拟为一个 HRU；
- 每个站点对应一个独立 CRHM project / obs / par；
- 每个 project 内 `NHRU = 1`，当前 `XG#1` 主线采用 `nlay = 4`；
- 项目设计兼容 2000+ 站点，但实施顺序必须是先完成 1 个极短样例 / 1 个站点最小构建核验，再完成 3–5 个站点成功运行、核验与稳定复现，最后才扩展到全站点批处理；
- 模型内部逐小时计算，最终输出日均 LST；
- 深度学习仅为后续应用背景，不属于当前 CRHM 主线。

## 3. Current Stage

当前阶段状态：

```text
Codex 实操准备阶段 / 本地工程目录与规则文件部署入口已确认
```

前一阶段已经完成阶段性收口：

1. 模块级联拓扑确认；
2. ERA5-Land 气象强迫变量与单位方案确认；
3. 静态参数第一批：`basin`、`obs`、`global / calcsun#1`、`intcp` 与共享参数机制确认；
4. `albedo_Richard` 参数板块确认 / 暂定收口；
5. `netall` 参数穿透性核查完成；
6. `pbsmSnobal` 参数板块确认收口；
7. 原始 `SnobalCRHM` 参数板块确认收口；
8. `XG#1` 参数板块确认收口；
9. `tsurface#2` 参数板块确认收口；
10. 完整静态参数矩阵完成阶段性收口；
11. Codex 侧工程目录组织、规则文件组织、`AGENTS.md`、`RULE_INDEX.md` 和更新后的 `codex_implementation_entry_plan.md` 已完成规划。

当前下一步入口：

```text
在本地 Codex App 中按已确认目录框架部署项目工程骨架，并检查规则文件组织是否完整。
```

在完成本地工程目录部署、规则文件复制与 Codex App 检查前，不进入 CRHM 正式运行、ERA5-Land 下载、GEE 代码实现或全站点批处理。

## 4. Confirmed Codex-Side Repository Layout

采用新版本地 Codex 工程目录框架：

```text
crhm_global_lst/
├── AGENTS.md
├── RULE_INDEX.md
├── README.md
├── config/
├── docs_rules/
│   ├── global_rules/
│   ├── stage_parameter_details/
│   └── coding_rules/
├── references/
│   ├── manuals/
│   └── official_examples/
├── src/
├── scripts/
├── tests/
├── experiments/
├── logs/
├── outputs/
└── feedback_to_gpt/
```

目录功能：

- `AGENTS.md`：Codex App 的根目录行为规则，约束不得抢跑、不得擅自改 CRHM 名称、不得跳过小样本测试、冲突必须回流 GPT；
- `RULE_INDEX.md`：Codex App 的任务级读文件导航，规定不同任务只读取相关规则文件，避免每次读取全部参数细节文件；
- `docs_rules/global_rules/`：全局规则与阶段状态文件；
- `docs_rules/stage_parameter_details/`：静态参数矩阵、各模块参数规则、Codex 实施入口计划；
- `docs_rules/coding_rules/`：具体代码规则，例如 GLO30 地形参数提取；
- `references/manuals/`：CRHM 用户手册等原始参考资料，只读；
- `references/official_examples/`：Badlake 官方示例，只读；
- `experiments/`：Badlake、tiny `.obs`、单站最小构建、3–5 站点测试等分阶段实验；
- `logs/`：编译、运行、诊断、错误日志；
- `outputs/`：可复查输出；
- `feedback_to_gpt/`：Codex 发现的问题、确认结果、失败试验和下一步问题，用于回流 GPT 审阅。

## 5. Confirmed Codex Rule Files Now Available

当前已经形成或确认应放入本地 Codex 工程的核心规则文件如下。

### 5.1 Root-level Codex control files

```text
AGENTS.md
RULE_INDEX.md
```

状态：已生成新版，可直接复制到本地 Codex App workspace 根目录。

用途：

- `AGENTS.md`：最高优先级项目行为规则；
- `RULE_INDEX.md`：任务类型到规则文件的索引，控制 Codex 分阶段、按需读取文件。

### 5.2 Global rules

建议放入：

```text
docs_rules/global_rules/current_status.md
docs_rules/global_rules/ai_collaboration_rules.md
docs_rules/global_rules/project_scope_and_boundaries.md
docs_rules/global_rules/stage_closure_protocol.md
```

状态：已存在项目规则来源；`current_status.md` 本文件为当前最新状态文件。

### 5.3 Stage / parameter detail rules

建议放入：

```text
docs_rules/stage_parameter_details/codex_implementation_entry_plan.md
docs_rules/stage_parameter_details/static_parameter_matrix_closure.md
docs_rules/stage_parameter_details/shared_parameter_settings.md
docs_rules/stage_parameter_details/albedo_parameter_settings.md
docs_rules/stage_parameter_details/netall_parameter_settings.md
docs_rules/stage_parameter_details/pbsmSnobal_parameter_settings.md
docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md
docs_rules/stage_parameter_details/XG_parameter_settings.md
docs_rules/stage_parameter_details/tsurface_parameter_settings.md
```

状态：

- `codex_implementation_entry_plan.md` 已生成新版；
- 各模块 `*_parameter_settings.md` 已完成阶段性确认；
- `static_parameter_matrix_closure.md` 已在项目状态中登记为完整静态矩阵收口文件。若本地 Codex workspace 尚未有该文件，需从项目来源或前一轮输出中补齐后再进入 `.par` 构建相关任务。

### 5.4 Coding rules

建议放入：

```text
docs_rules/coding_rules/terrain_coding_rules.md
```

说明：

- 来源文件可由 `下载地形参数coding_rules.md` 重命名得到；
- 重命名仅为减少路径编码和中英文文件名带来的工程风险，不改变规则内容。

### 5.5 Reference files

建议放入：

```text
references/manuals/CRHMdoc-1.3.5r.pdf
references/official_examples/Badlake.prj
references/official_examples/Badlake73_76.obs
```

状态：作为原始依据，只读，不应被 Codex 修改。

## 6. Confirmed Module Cascade

当前主线模块级联为：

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

主线过程理解：

```text
共同上游：
basin + obs + global + calcsun#1 + intcp + albedo_Richard

辐射支路：
albedo_Richard -> netall -> netD -> tsurface#2

雪过程 / 冻融支路：
pbsmSnobal -> SnobalCRHM -> XG#1 -> Zdt -> tsurface#2
SnobalCRHM.z_s / rho / T_s / G -> tsurface#2

终点：
tsurface#2 -> hru_tsf / hru_tsfD 或 hru_tsf_D
```

已确认模块选择：

- 保留 `albedo_Richard`，并放在 `SnobalCRHM` 之前；
- 使用原始 `SnobalCRHM`，不采用 `SnobalCRHM` variations；
- 使用原始 `pbsmSnobal`，但通过开关关闭实际 blowing snow 与 sublimation；
- 使用 `XG#1`，不采用原始 `XG`；
- 使用 `tsurface#2`；
- 删除 / 不使用 `frostdepth` 主线；
- 不引入 `Soil`、`SoilX` 或宏模块，除非后续实际构建检查显示 `XG#1` 接口无法闭合并经用户重新确认。

## 7. Confirmed Meteorological Forcing Strategy

`.obs` 原始数据列主线为：

```text
t
p
u
ea
Qsi
Qli
```

已确认原则：

- 使用 ERA5-Land hourly 数据；
- 使用 `ea` 作为主线湿度信息来源；
- `$rh rh(t, ea)` 仅作为兼容性 filter，是否可用必须在实际 CRHMcode GUI / CLI 中用极短样例核验；
- 不额外写入独立来源的原始 `rh` 列；
- 不使用 ERA5-Land `skin_temperature` 或 `soil_temperature_level_*` 作为 CRHM LST 强迫输入；
- 不使用 ERA5-Land net radiation 字段替代 `Qsi` / `Qli`；
- 不使用 ERA5-Land `snowfall` 直接替代 CRHM `obs` 雨雪划分主线。

`.obs` 文件格式本身不在 `current_status.md` 中展开细节；后续实现必须严格依据 `CRHMdoc-1.3.5r.pdf`、实际 CRHMcode 源码 / 行为和已确认规则文件。

## 8. Confirmed Static Parameter Blocks

详细参数文件与状态如下：

| Block | Detailed rule file | Status |
|---|---|---|
| `basin / obs / global / calcsun#1 / intcp` shared settings | `shared_parameter_settings.md` + `terrain_coding_rules.md` | Confirmed |
| `albedo_Richard` | `albedo_parameter_settings.md` | Confirmed / tentative for 3–5 tests |
| `netall` | `netall_parameter_settings.md` | Confirmed: no direct static parameters |
| `pbsmSnobal` | `pbsmSnobal_parameter_settings.md` | Confirmed |
| Original `SnobalCRHM` | `SnobalCRHM_parameter_settings.md` | Confirmed, with default-value checks deferred to implementation |
| `XG#1` | `XG_parameter_settings.md` | Confirmed, with interface-risk checks deferred to implementation |
| `tsurface#2` | `tsurface_parameter_settings.md` | Confirmed |
| Full static matrix closure | `static_parameter_matrix_closure.md` | Generated / should be placed in `stage_parameter_details/` |

## 9. Confirmed Rejections / Exclusions

当前已排除或不进入主线：

- 不使用 `frostdepth`；
- 不使用独立来源的原始 `rh` 数据列；
- 不用任意常数或虚假值作为 `rh` 占位；
- 不使用 ERA5-Land `skin_temperature` 作为 LST 输入；
- 不使用 ERA5-Land 深层或表层土温作为 LST 反演强迫输入；
- 不在 `SnobalCRHM` 中写入或使用外部 `T_g` / `F_g` 观测列；
- 不直接使用 ERA5-Land `snowfall` / `rainfall` 替代 CRHM `obs` 雨雪划分主线；
- 不把全部站点塞入一个 CRHM project；
- 不下载全球 DEM 到本地进行 GIS 手工处理；
- 当前不为了解决 `soil_moist` / `soil_rechr` 接口风险而擅自引入 `Soil`、`SoilX` 或宏模块；若构建检查失败，必须返回方案层面重新确认；
- 在 3–5 站点测试通过前，不进入全站点批处理；
- 当前不进入深度学习模型结构、训练、调参或输入构建。

## 10. Pending / Implementation-Phase Checks

这些不是新的方案选择，但必须在 Codex 实操中逐步核查：

1. 本地 Codex App workspace 是否已按新版目录组织；
2. `AGENTS.md`、`RULE_INDEX.md`、`codex_implementation_entry_plan.md` 是否已放入正确位置；
3. 所有 global rules、stage parameter details、coding rules 和 references 是否已复制完整；
4. CRHMcode GUI / CLI 是否可在本地环境运行；
5. Badlake 官方示例是否可运行或至少可稳定解析；
6. `$rh rh(t, ea)` 在实际 CRHMcode GUI / CLI 版本中是否可用；
7. `XG#1` 在实际 Construct / Check 中是否仍要求 `hru_tsf`、`soil_moist`、`soil_rechr` 或其他未闭合变量；
8. `soil_moist_max` / `soil_rechr_max` 在实际版本中应如何提供，是否需要 shared parameter；
9. 原始 `SnobalCRHM` 的 CRHMcode GUI / source 默认值；
10. `tsurface#2` 实际暴露的日均输出名是 `hru_tsfD` 还是 `hru_tsf_D`；
11. 日均输出是否与小时 `hru_tsf` 后处理平均一致；
12. 3–5 代表站点是否覆盖 snow-rich cold、seasonal snow / thaw、warm or low-snow、mountain / high-slope，以及必要时 coastal / near-water terrain-mask case。

## 11. Current Dependency Files

当前主要依据：

```text
CRHMdoc-1.3.5r.pdf
Badlake.prj
Badlake73_76.obs
AGENTS.md
RULE_INDEX.md
project_scope_and_boundaries.md
ai_collaboration_rules.md
stage_closure_protocol.md
codex_implementation_entry_plan.md
static_parameter_matrix_closure.md
shared_parameter_settings.md
terrain_coding_rules.md
albedo_parameter_settings.md
netall_parameter_settings.md
pbsmSnobal_parameter_settings.md
SnobalCRHM_parameter_settings.md
XG_parameter_settings.md
tsurface_parameter_settings.md
```

## 12. Next-Stage Entrance

下一阶段建议名称：

```text
Codex App 本地工程目录实际部署阶段
```

本阶段第一步：

```text
在本地 Codex App workspace 中创建 / 检查项目目录骨架，并把已确认规则文件复制到约定位置。
```

本阶段不得做：

- 不生成正式 `.par` / `.obs` / `.prj`；
- 不下载 ERA5-Land；
- 不实现 GEE 代码；
- 不运行全站点批处理；
- 不进入深度学习相关实现。

建议阶段顺序：

1. Phase 0：Workspace and Rule-File Setup；
2. Phase 1：CRHMcode Installation or Build Check；
3. Phase 2：Official Badlake Example Run；
4. Phase 3：Tiny `.obs` Filter Compatibility Test；
5. Phase 4：Single-Station Minimal CRHM Build；
6. Phase 5：Static Terrain Parameter Extraction；
7. Phase 6：ERA5-Land Small-Sample Forcing Preparation；
8. Phase 7：3–5 Station Run Diagnostics；
9. Phase 8：Pre-Batch Engineering Design。

## 13. New GPT-Conversation Starter Prompt

```text
请基于项目文件中的最新 current_status.md 继续协助推进 CRHM Global LST Inversion Project。

当前任务：进入 Codex App 本地工程目录实际部署阶段。我已经在本地安装好了 Codex App，并已经有新版 AGENTS.md、RULE_INDEX.md 和 codex_implementation_entry_plan.md。

请先读取 current_status.md，确认当前已完成模块级联、ERA5-Land 气象强迫方案、静态参数矩阵和 Codex 规则文件规划。然后只协助我规划如何在 Codex App 中按新版目录创建本地项目 workspace、复制规则文件、检查文件完整性，并准备 Phase 0：Workspace and Rule-File Setup。

不要进入正式 .par/.obs/.prj 生成；不要下载 ERA5-Land；不要实现 GEE 代码；不要运行 CRHMcode；不要进入全站点批处理；不要讨论深度学习模型结构、训练或调参。
```

## 14. Codex App First-Task Prompt

下面这段可直接复制到 Codex App 中，用于开启本地项目目录实际架构部署：

```text
Read AGENTS.md and RULE_INDEX.md first.

Current task: Phase 0 — Workspace and Rule-File Setup for the CRHM Global LST Inversion Project.

I have installed Codex App locally. You are working inside the local project workspace.

Please do only the following:
1. Show the current working directory.
2. List the current directory tree up to depth 3.
3. Check whether the following expected folders exist:
   - docs_rules/global_rules/
   - docs_rules/stage_parameter_details/
   - docs_rules/coding_rules/
   - references/manuals/
   - references/official_examples/
   - config/
   - src/
   - scripts/
   - tests/
   - experiments/
   - logs/
   - outputs/
   - feedback_to_gpt/
4. If any expected folder is missing, propose the exact folder-creation plan first. Do not create files until I confirm.
5. Check whether the required rule files and reference files are present.
6. Report missing files in a checklist.

Do not generate .par, .obs, or .prj files.
Do not download ERA5-Land data.
Do not implement Google Earth Engine code.
Do not run CRHMcode.
Do not edit files under references/.
Do not start full-site batch processing.

At the end, report:
- files read
- folders found
- folders missing
- required files found
- required files missing
- whether the workspace is ready for the next Phase 0 action
- recommended next step, but do not proceed automatically
```

## 15. Retrieval Scope and Basis for This Status Update

本次状态更新依据：

- 当前对话中用户确认采用新版 Codex 目录结构、`AGENTS.md`、`RULE_INDEX.md` 和新版 `codex_implementation_entry_plan.md` 的内容；
- 用户已说明本地已安装 Codex App；
- 最新 `current_status.md` 中关于静态参数体系完成收口、下一步进入 3–5 站点最小闭环实操准备阶段的记录；
- `ai_collaboration_rules.md` 中关于 `current_status.md` 简约更新、详细参数文件另行沉淀、Codex 负责实操实现的规则；
- `stage_closure_protocol.md` 中关于 Confirmed / Pending / Rejected / Temporary 分类、不得自动进入下一阶段的规则；
- 已生成的新版 `AGENTS.md`、`RULE_INDEX.md`、`codex_implementation_entry_plan.md`；
- 已完成的模块参数设置文件：`shared_parameter_settings.md`、`albedo_parameter_settings.md`、`netall_parameter_settings.md`、`pbsmSnobal_parameter_settings.md`、`SnobalCRHM_parameter_settings.md`、`XG_parameter_settings.md`、`tsurface_parameter_settings.md`；
- `下载地形参数coding_rules.md`，在 Codex 本地工程中建议重命名为 `terrain_coding_rules.md`。

本文件为简约版状态文件。详细工程规则请查看 `AGENTS.md`、`RULE_INDEX.md` 和 `codex_implementation_entry_plan.md`；详细模块参数与代码规则请查看对应 `*_parameter_settings.md` 与 `terrain_coding_rules.md`。
