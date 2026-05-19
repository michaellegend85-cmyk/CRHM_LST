# SnobalCRHM Parameter Settings

## 1. Module and Status

模块名称：原始 `SnobalCRHM`

当前状态：**已确认收口**

当前用途：在已确认主线中，`SnobalCRHM` 作为能量平衡雪过程模块，接收气象强迫、到达地表的净雨雪、反照率以及 `pbsmSnobal` 提供的 `hru_drift` / `hru_subl` 接口量，计算雪包状态；其关键状态量 `SWE` 进入 `XG#1`，同时 `SWE`、`z_s`、`rho` 与 `pbsmSnobal` 保持接口耦合。

当前主线局部链路：

```text
albedo_Richard + pbsmSnobal -> SnobalCRHM -> XG#1 -> tsurface#2
```

耦合关系：

```text
SnobalCRHM state(SWE, z_s, rho) -> pbsmSnobal
pbsmSnobal(hru_drift, hru_subl) -> SnobalCRHM
SnobalCRHM(SWE) -> XG#1
```

## 2. Source Basis

主要依据：

- `CRHMdoc-1.3.5r.pdf` 中 `SnobalCRHM` 的 observations、variables、parameters、variable inputs 与 notes；
- 已确认的 `current_status.md`；
- 已确认的 `pbsmSnobal_parameter_settings.md`；
- 已确认的 `albedo_parameter_settings.md`；
- 已确认的 `netall_parameter_settings.md`；
- 当前对话中用户对 `relative_hts`、`rain_soil_snow`、下边界方案和结构参数默认值策略的确认。

## 3. Confirmed Module Variation

采用：

```text
SnobalCRHM
```

不采用：

```text
SnobalCRHM#1
SnobalCRHM#2
SnobalCRHM#3
```

含义：当前主线使用 `.obs` 中的 `Qsi` 与 `Qli` 作为入射短波与入射长波；不使用 `Qsisn_Var`、`Qlisn_Var`、`QliVt_Var`、`QsiS_Var` 作为当前主线输入。

## 4. Direct Static Parameters

| Parameter | Unit | CRHM manual meaning | Current setting / rule | Shared or local | Spatialized? | Status |
|---|---:|---|---|---|---|---|
| `relative_hts` | `()` | Measurement heights `z_T` and `z_u` relative to snow: `0 -> use z_T`, `1 -> use z_T - z_s` | `0` | Module local | No | Confirmed |
| `z_g` | `m` | Depth of soil temperature measurement | Retain legal/default value; inactive under `T_g_or_G_flux = 1` and `hru_F_g = 0` | Module local | No | Default pending check |
| `hru_T_g` | `°C` | Assumed constant ground temperature when `T_g` unavailable | Retain legal/default value; inactive under `T_g_or_G_flux = 1` and `hru_F_g = 0` | Module local | No | Default pending check |
| `hru_F_g` | `W/m^2` | Assumed constant ground heat flux when `F_g` unavailable | `0` | Module local | No | Confirmed |
| `T_g_or_G_flux` | `()` | Flag for missing `T_g` / `F_g`: `0` calculate flux from ground temperature, `1` use ground flux value | `1` | Module local | No | Confirmed |
| `z_u` | `m` | Height of wind measurement | `10` | Module local | No | Confirmed |
| `z_T` | `m` | Height of air temperature and vapour pressure measurements | `2` | Module local | No | Confirmed |
| `z_0` | `m` | Roughness length | CRHMcode GUI / source default | Module local | No | Default pending check |
| `max_z_s_0` | `m` | Maximum active layer thickness | CRHMcode GUI / source default | Module local | No | Default pending check |
| `max_h2o_vol` | `()` | Maximum liquid water content as volume ratio | CRHMcode GUI / source default | Module local | No | Default pending check |
| `basin_area` | `km^2` | Basin area | Use confirmed shared parameter | Shared | Station-specific | Confirmed |
| `hru_area` | `km^2` | HRU area | Use confirmed shared parameter | Shared | Station-specific | Confirmed |
| `hru_elev` | `m` | HRU altitude | Use confirmed shared parameter | Shared | Station-specific | Confirmed |
| `hru_rho_snow` | `kg/m^3` | Density of snowfall | CRHMcode GUI / source default | Module local | No | Default pending check |
| `rain_soil_snow` | `()` | `0` handle only snow; infiltration routine handles rain. `1` handle snow and rain; rain is added to snowpack | `1` | Module local | No | Confirmed |

## 5. Confirmed Boundary Condition

Current mainline:

```text
Do not write T_g into .obs
Do not write F_g into .obs
T_g_or_G_flux = 1
hru_F_g = 0
```

Interpretation:

- `SnobalCRHM` uses the prescribed ground heat flux path when `T_g` / `F_g` observations are unavailable;
- the prescribed ground heat flux is set to zero;
- this gives an approximate zero ground heat flux boundary for the snowpack energy balance;
- this avoids importing external soil temperature information into the LST inversion chain.

Implementation implication:

- `z_g` and `hru_T_g` still exist as legal module parameters, but they are not active physical controls under the confirmed `T_g_or_G_flux = 1` and `hru_F_g = 0` setting;
- keep `z_g` and `hru_T_g` at CRHMcode GUI / source default values unless GUI / CLI requires explicit numeric entries in the generated project.

## 6. Confirmed Measurement Heights

Current mainline:

```text
relative_hts = 0
z_T = 2
z_u = 10
```

Interpretation:

- `z_T = 2` corresponds to 2 m air temperature and vapour pressure height;
- `z_u = 10` corresponds to 10 m wind height;
- `relative_hts = 0` means the model uses fixed `z_T` and `z_u` rather than reducing them by snow depth `z_s`.

Reasoning:

- ERA5-Land forcing variables are gridded diagnostic variables at standard reference levels rather than local tower sensors whose height above snow surface changes as snow accumulates;
- `relative_hts = 0` is therefore more robust for global multi-site batch processing;
- `relative_hts = 1` would use `z_T - z_s` and `z_u - z_s`, which could be unstable or physically inconsistent in deep snow if `z_s` approaches the nominal reference height.

## 7. Confirmed Rain Handling

Current mainline:

```text
rain_soil_snow = 1
```

Interpretation:

- `SnobalCRHM` handles both snow and rain;
- rain is added to the snowpack process rather than being delegated to an infiltration routine.

Reasoning:

- The current LST inversion chain does not include an infiltration module;
- setting `rain_soil_snow = 0` would follow the manual logic that rain is handled by an infiltration routine, but such a routine is not in the current mainline;
- `rain_soil_snow = 1` is therefore the more closed option for rain-on-snow energy and mass effects in the current chain.

Risk:

- In warm-season pure rainfall or snow-free cases, `rain_soil_snow = 1` must be checked to ensure it does not create unrealistic snow storage or persistent SWE.

Required 3–5 site diagnostics:

```text
SWE
snowcover
snow_store
snowmelt_int
melt_direct_cum
m_rain_cum
m_snow_cum
```

## 8. Observations

Original `SnobalCRHM` observations listed by the manual:

```text
T_g
F_g
Qsi
Qli
```

Current mainline handling:

| Observation | Current handling |
|---|---|
| `T_g` | Do not write into `.obs`; excluded from mainline |
| `F_g` | Do not write into `.obs`; excluded from mainline |
| `Qsi` | Provided by ERA5-Land hourly forcing after confirmed unit conversion |
| `Qli` | Provided by ERA5-Land hourly forcing after confirmed unit conversion |

## 9. Required Variable Inputs and Their Sources

| Variable input | Source in current mainline | Status |
|---|---|---|
| `Albedo` | `albedo_Richard` | Closed |
| `hru_t` | `obs` from `.obs` variable `t` | Closed |
| `hru_ea` | `obs` from `.obs` variable `ea` | Closed |
| `hru_u` | `obs` from `.obs` variable `u` | Closed |
| `net_p` | `intcp` | Closed |
| `net_rain` | `intcp` | Closed |
| `net_snow` | `intcp` | Closed |
| `hru_drift` | `pbsmSnobal` | Closed; zero-process quantity in current mainline |
| `hru_subl` | `pbsmSnobal` | Closed; zero-process quantity in current mainline |

Variation-related variables not used in current mainline:

```text
Qsisn_Var
Qlisn_Var
QliVt_Var
QsiS_Var
```

## 10. Output / State Variables Relevant to Current Chain

### 10.1 Core downstream state

```text
SWE
```

Purpose:

- key `SnobalCRHM -> XG#1` state;
- snow water equivalent controls the snow-cover branch used by `XG#1`.

### 10.2 Coupling states for `pbsmSnobal`

```text
SWE
z_s
rho
```

Purpose:

- `pbsmSnobal` uses `SnobalCRHM` snow state variables for interface coupling;
- current mainline disables actual blowing snow and sublimation, but the interface must remain closed.

### 10.3 Recommended 3–5 site diagnostic variables

```text
SWE
z_s
rho
layer_count
snowcover
isothermal
snowmelt_int
snowmeltD
cumsnowmelt
melt_direct_cum
stop_no_snow
snow_store
m_precip_cum
m_rain_cum
m_snow_cum
m_drift_cum
m_subl_cum
```

Purpose:

- diagnose snowpack realism;
- check whether small precipitation is immediately melted (`melt_direct_cum`);
- check whether rain handling produces abnormal snow storage;
- check whether disabled `pbsmSnobal` processes remain effectively zero;
- check unit and state continuity in the `SnobalCRHM -> XG#1` link.

### 10.4 Internal variables not elevated to mainline dependency

The manual lists many internal energy and layer variables such as:

```text
R_n
H
L_v_E
G
M
delta_Q
T_s
T_s_0
T_s_l
h2o
h2o_vol
h2o_max
T_rain
T_snow
S_n_L
I_lw_L
T_a_L
e_a_L
u_L
P_a
```

These are useful for debugging but are not direct mainline dependencies for the current `SnobalCRHM -> XG#1 -> tsurface#2` closure.

## 11. Interaction with Upstream Modules

### `albedo_Richard -> SnobalCRHM`

Provides:

```text
Albedo
```

Status: closed.

### `intcp -> SnobalCRHM`

Provides:

```text
net_p
net_rain
net_snow
```

Status: closed.

### `obs -> SnobalCRHM`

Provides:

```text
hru_t
hru_ea
hru_u
Qsi
Qli
```

Status: closed under the confirmed ERA5-Land forcing scheme and `.obs` header candidate.

### `pbsmSnobal -> SnobalCRHM`

Provides:

```text
hru_drift
hru_subl
```

Status: closed. In current mainline these are zero-process interface quantities because `inhibit_bs = 1` and `inhibit_subl = 1`.

## 12. Interaction with Downstream Modules

### `SnobalCRHM -> XG#1`

Provides:

```text
SWE
```

Status: closed from `SnobalCRHM` side. Detailed `XG#1` parameter and variable audit is the next stage.

### `SnobalCRHM -> pbsmSnobal`

Provides or exposes:

```text
SWE
z_s
rho
```

Status: closed for interface coupling.

## 13. Multi-site Batch Implications

Confirmed non-spatialized parameters:

```text
relative_hts
z_g
hru_T_g
hru_F_g
T_g_or_G_flux
z_u
z_T
z_0
max_z_s_0
max_h2o_vol
hru_rho_snow
rain_soil_snow
```

Station-specific shared parameters:

```text
basin_area
hru_area
hru_elev
```

Implementation note:

- Do not calibrate `SnobalCRHM` parameters by station at this stage;
- do not introduce ERA5-Land soil temperature into `T_g` or `hru_T_g`;
- do not spatialize snow structural parameters without a separate confirmed evidence base;
- keep exact CRHM parameter names unchanged.

## 14. Pending Implementation Checks Before 3–5 Site Test

These items do not block moving to `XG#1` parameter audit, but must be checked before formal 3–5 site testing:

1. Read CRHMcode GUI parameter panel or source defaults for:
   ```text
   z_0
   max_z_s_0
   max_h2o_vol
   hru_rho_snow
   z_g
   hru_T_g
   ```
2. Verify that `.obs` without `T_g` and `F_g` runs with:
   ```text
   T_g_or_G_flux = 1
   hru_F_g = 0
   ```
3. Verify that `relative_hts = 0`, `z_T = 2`, `z_u = 10` produce stable snow turbulent exchange behavior across snow regimes.
4. Verify that `rain_soil_snow = 1` does not cause unrealistic warm-season snow storage.
5. Verify unit consistency for `SWE`: manual lists `SnobalCRHM.SWE` as `kg/m^2`; downstream modules may label SWE as `mm`. Numerically these are usually equivalent for water equivalent (`1 kg/m^2 = 1 mm`), but output units must be checked in CRHM logs.

## 15. Excluded or Rejected Options

Excluded from current mainline:

- writing `T_g` into `.obs`;
- writing `F_g` into `.obs`;
- using ERA5-Land `soil_temperature_level_*` to force `SnobalCRHM`;
- using ERA5-Land `skin_temperature` as upstream LST forcing;
- using `relative_hts = 1` for the current ERA5-Land global batch mainline;
- using `rain_soil_snow = 0` in the current chain without an infiltration routine;
- adopting `SnobalCRHM` variations requiring `Qsisn_Var`, `Qlisn_Var`, `QliVt_Var`, or `QsiS_Var`.

## 16. Summary for Codex Implementation Later

Do not implement yet. When implementation begins, the `.par` / project generation logic should treat this module as follows:

```text
SnobalCRHM relative_hts = 0
SnobalCRHM T_g_or_G_flux = 1
SnobalCRHM hru_F_g = 0
SnobalCRHM z_T = 2
SnobalCRHM z_u = 10
SnobalCRHM rain_soil_snow = 1
SnobalCRHM z_0 = CRHMcode default after verification
SnobalCRHM max_z_s_0 = CRHMcode default after verification
SnobalCRHM max_h2o_vol = CRHMcode default after verification
SnobalCRHM hru_rho_snow = CRHMcode default after verification
SnobalCRHM z_g = CRHMcode default after verification; inactive in current boundary setting
SnobalCRHM hru_T_g = CRHMcode default after verification; inactive in current boundary setting
```

Shared parameters are supplied from the confirmed shared parameter table:

```text
basin_area
hru_area
hru_elev
```
