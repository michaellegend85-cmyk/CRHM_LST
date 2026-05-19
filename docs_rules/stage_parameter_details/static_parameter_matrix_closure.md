# Static Parameter Matrix Closure

CRHM Global LST Inversion Project

## 1. Status

This file closes the current GPT-side static-parameter verification stage at the scheme-rule level.

It is not a `.par` generator. It is a Codex-facing rule matrix that tells implementation scripts what must be written, what must be shared, what must remain at CRHMcode defaults, and what must be checked before 3–5 station runs.

Current closure status:

```text
Static parameter matrix: stage-closed for 3–5 station implementation preparation
Full-site batch processing: not authorized yet
```

## 2. Confirmed Module Cascade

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

Required high-level closure:

```text
netall.netD -> tsurface#2
XG#1.Zdt -> tsurface#2
SnobalCRHM.SWE -> XG#1 and tsurface#2
SnobalCRHM.z_s / rho / T_s / G -> tsurface#2
pbsmSnobal.hru_drift / hru_subl -> SnobalCRHM
```

## 3. Project-Level Dimensions and Naming

| Item | Confirmed value / rule | Status |
|---|---|---|
| `NHRU` | `1` per station project | Confirmed |
| `nobs` | `1` for one observation set per station | Confirmed |
| `nlay` | `4` | Confirmed for `XG#1` current mainline |
| `HRU_OBS` | `1 1 1 1 1` | Confirmed |
| `RUN_ID` | stable integer ID from station list | Confirmed |
| `basin_name` | `station_id` string | Confirmed |
| `hru_names` | `station_id` string | Confirmed |
| Project structure | one project / obs / par per station | Confirmed |

## 4. Shared / First-Batch Static Parameters

Detailed rules: `shared_parameter_settings.md`, `下载地形参数coding_rules.md`.

| Parameter | Unit | Module scope | Confirmed setting | Shared? | Spatialized? | Status |
|---|---:|---|---|---|---|---|
| `basin_area` | `km^2` | `basin`, `obs`, `intcp`, `pbsmSnobal`, `SnobalCRHM` where required | `basin_area = hru_area` | Yes | Station-specific | Confirmed |
| `hru_area` | `km^2` | `basin`, `obs`, `intcp`, `pbsmSnobal`, `SnobalCRHM` where required | 0.1° × 0.1° HRU geodesic area | Yes | Station-specific | Confirmed |
| `hru_lat` | `°` | `basin`, `global` | station latitude | Yes | Station-specific | Confirmed |
| `hru_elev` | `m` | `basin`, `obs`, `global`, `SnobalCRHM` where required | GLO30 aggregation | Yes | Station-specific | Confirmed |
| `hru_GSL` | `°` | `basin`, `global` | GLO30-derived slope aggregation | Yes | Station-specific | Confirmed |
| `hru_ASL` | `°` | `basin`, `global` | GLO30-derived weighted circular aspect | Yes | Station-specific | Confirmed |
| `obs_elev` | `m` | `obs` | `obs_elev = hru_elev` | Local to `obs` but same value | Station-specific | Confirmed |
| `Time_Offset` | `h` | `global` | `longitude / 15` | Local to `global` | Station-specific | Candidate; test solar phase |
| `snow_rain_determination` | `()` | `obs` | `0` | No | No | Confirmed |
| `tmax_allrain` | `°C` | `obs` | `2` | No | No | Confirmed |
| `tmax_allsnow` | `°C` | `obs` | `0` | No | No | Confirmed |
| `catchadjust` | `()` | `obs` | `0` | No | No | Confirmed |
| `ppt_daily_distrib` | `()` | `obs` | `0` | No | No | Confirmed |
| `lapse_rate` | `°C/100m` | `obs` | `0` | No | No | Confirmed |
| `ElevChng_flag` | `()` | `obs` | `0` | No | No | Confirmed |
| `precip_elev_adj` | `1/100m` | `obs` | `0` | No | No | Confirmed |
| `ClimChng_t` | `°C` | `obs` | `0` | No | No | Confirmed |
| `ClimChng_flag` | `()` | `obs` | `1` | No | No | Confirmed |
| `ClimChng_precip` | `()` | `obs` | `1` | No | No | Confirmed |

`calcsun#1` has no direct static parameters in the current matrix.

`intcp` is retained as an open-environment rain/snow through-path and uses confirmed shared area parameters.

## 5. `albedo_Richard` Static Parameters

Detailed rules: `albedo_parameter_settings.md`.

| Parameter | Unit | Value | Shared? | Spatialized? | Calibration? | Status |
|---|---:|---:|---|---|---|---|
| `Albedo_Bare` | `()` | `0.17` | No | No | No | Confirmed for 3–5 tests |
| `Albedo_Snow` | `()` | `0.85` | No | No | No | Confirmed for 3–5 tests |
| `a1` | `s` | `1.08e7` | No | No | No | Confirmed for 3–5 tests |
| `a2` | `s` | `7.2e5` | No | No | No | Confirmed for 3–5 tests |
| `amin` | `()` | `0.5` | No | No | No | Confirmed for 3–5 tests |
| `amax` | `()` | `0.84` | No | No | No | Confirmed for 3–5 tests |
| `smin` | `mm/int` | `10` | No | No | No | Confirmed for 3–5 tests |

Excluded from current mainline:

```text
soil-colour-based Albedo_Bare
land-cover-class-based Albedo_Bare
soil-moisture-based Albedo_Bare
ERA5-Land albedo spatialization
snow-albedo detailed calibration
```

## 6. `netall` Static Parameters

Detailed rules: `netall_parameter_settings.md`.

Conclusion:

```text
netall has no direct static parameters.
```

Implementation rule:

```text
Do not add netall-specific parameter lines to .par.
```

Required linkage to verify:

```text
albedo_Richard.Albedo -> netall
obs.hru_t / hru_ea / Tday / EAday -> netall
global / calcsun#1 radiation geometry variables -> netall
netall.netD -> tsurface#2
```

`.obs` compatibility issue:

```text
Use raw ea, not independent raw rh.
If CRHMcode requires rh/RHday, use $rh rh(t, ea) in the header.
```

## 7. `pbsmSnobal` Static Parameters

Detailed rules: `pbsmSnobal_parameter_settings.md`.

| Parameter | Unit | Value / rule | Shared? | Spatialized? | Status |
|---|---:|---|---|---|---|
| `fetch` | `m` | `300` | No | No | Confirmed placeholder |
| `Ht` | `m` | `0.1` | No | No | Confirmed placeholder |
| `distrib` | `()` | `1` | No | No | Confirmed placeholder |
| `N_S` | `1/m^2` | `1` | No | No | Confirmed placeholder |
| `A_S` | `m` | `0.003` | No | No | Confirmed placeholder |
| `basin_area` | `km^2` | shared `basin_area` | Yes | Station-specific | Confirmed |
| `hru_area` | `km^2` | shared `hru_area` | Yes | Station-specific | Confirmed |
| `inhibit_evap` | flag | `0` | No | No | Confirmed |
| `inhibit_bs` | flag | `1` | No | No | Confirmed |
| `inhibit_subl` | flag | `1` | No | No | Confirmed |

Current interpretation:

```text
hru_drift and hru_subl are retained as SnobalCRHM interface variables.
They are expected to behave as zero-process quantities under inhibit_bs = 1 and inhibit_subl = 1.
```

Do not use current `pbsmSnobal` to simulate real blowing snow redistribution or sublimation.

## 8. Original `SnobalCRHM` Static Parameters

Detailed rules: `SnobalCRHM_parameter_settings.md`.

| Parameter | Unit | Value / rule | Shared? | Spatialized? | Status |
|---|---:|---|---|---|---|
| `relative_hts` | `()` | `0` | No | No | Confirmed |
| `z_T` | `m` | `2` | No | No | Confirmed |
| `z_u` | `m` | `10` | No | No | Confirmed |
| `T_g_or_G_flux` | `()` | `1` | No | No | Confirmed |
| `hru_F_g` | `W/m^2` | `0` | No | No | Confirmed |
| `rain_soil_snow` | `()` | `1` | No | No | Confirmed |
| `z_g` | `m` | CRHMcode GUI / source default | No | No | Implementation check |
| `hru_T_g` | `°C` | CRHMcode GUI / source default | No | No | Implementation check; inactive under current boundary setting |
| `z_0` | `m` | CRHMcode GUI / source default | No | No | Implementation check |
| `max_z_s_0` | `m` | CRHMcode GUI / source default | No | No | Implementation check |
| `max_h2o_vol` | `()` | CRHMcode GUI / source default | No | No | Implementation check |
| `hru_rho_snow` | `kg/m^3` | CRHMcode GUI / source default | No | No | Implementation check |
| `basin_area` | `km^2` | shared `basin_area` | Yes | Station-specific | Confirmed |
| `hru_area` | `km^2` | shared `hru_area` | Yes | Station-specific | Confirmed |
| `hru_elev` | `m` | shared `hru_elev` | Yes | Station-specific | Confirmed |

Observation exclusion:

```text
Do not write T_g into .obs.
Do not write F_g into .obs.
```

Current boundary condition:

```text
T_g_or_G_flux = 1
hru_F_g = 0
```

Meaning: approximate zero ground heat-flux lower boundary for the snowpack energy balance, avoiding external soil-temperature forcing.

## 9. `XG#1` Static Parameters

Detailed rules: `XG_parameter_settings.md`.

Confirmed routing:

```text
obs.hru_t + SnobalCRHM.SWE -> XG#1 -> Zdt -> tsurface#2
```

Do not use:

```text
hru_tsf -> XG#1
```

Confirmed dimensions:

```text
nlay = 4
N_Soil_layers = 2
```

Default-candidate matrix for 3–5 station tests:

| Parameter | Unit | Current rule / candidate | Status |
|---|---:|---|---|
| `Trigthrhld` | `ºC*d` | `100.0` | CRHMcode default candidate |
| `N_Soil_layers` | `()` | `2` | Confirmed |
| `depths` | `m` | `0.5` default candidate; check layer behavior | CRHMcode default candidate |
| `por` | `()` | `0.5` | CRHMcode default candidate |
| `theta_default` | `m^3/m^3` | `0.5` | CRHMcode default candidate |
| `theta_min` | `m^3/m^3` | `0.001` | CRHMcode default candidate |
| `soil_solid_km` | `W/(m*K)` | `2.5` | CRHMcode default candidate |
| `soil_solid_km_ki` | `W/(m*K)` | `2.5` | CRHMcode default candidate |
| `soil_solid_km_kw` | `W/(m*K)` | `2.5` | CRHMcode default candidate |
| `SWE_k` | `W/(m*K)` | `0.35` | CRHMcode default candidate |
| `Zdf_init` | `m` | `0` | CRHMcode default candidate |
| `Zdt_init` | `m` | `0` | CRHMcode default candidate |
| `Zpf_init` | `m` | `2` | CRHMcode default candidate |
| `freeze_kw_ki_update` | `()` | `0` | CRHMcode default candidate |
| `thaw_ki_kw_update` | `()` | `0` | CRHMcode default candidate |
| `k_update` | `()` | `0` | CRHMcode default candidate |
| `n_factor_a` | `()` | `0.5` | CRHMcode default candidate |
| `n_factor_b` | `()` | `0.54` | CRHMcode default candidate |
| `n_factor_c` | `()` | `0.05` | CRHMcode default candidate |
| `soil_rechr_max` | `mm` | manual/source interface risk | Must verify before `.par` generation |
| `soil_moist_max` | `mm` | manual/source interface risk | Must verify before `.par` generation |
| `calc_coductivity` | `()` | `0` if exposed | Source-only/manual mismatch risk |

High-priority implementation check:

```text
If Construct / Check requires soil_moist or soil_rechr variables, stop and return to scheme review.
Do not silently add Soil, SoilX, or macro modules.
```

## 10. `tsurface#2` Static Parameters

Detailed rules: `tsurface_parameter_settings.md`.

| Parameter | Unit | Value | Source | Shared? | Spatialized? | Status |
|---|---:|---:|---|---|---|---|
| `W_a` | `()` | `0.77` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No | Confirmed |
| `W_b` | `()` | `0.02` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No | Confirmed |
| `W_c` | `()` | `7.0` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No | Confirmed |
| `W_d` | `()` | `0.03` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No | Confirmed |

Required upstream dependencies:

| Required variable | Source module | Status |
|---|---|---|
| `hru_t` | `obs` | Closed |
| `SWE` | `SnobalCRHM` | Closed; unit-label check required |
| `netD` | `netall` | Closed |
| `Zdt` | `XG#1` | Closed if XG construct passes |
| `z_s` | `SnobalCRHM` | Closed |
| `rho` | `SnobalCRHM` | Closed |
| `T_s` | `SnobalCRHM` | Closed |
| `G` | `SnobalCRHM` | Closed; diagnostic priority |

Do not add as `tsurface#2` parameters:

```text
Lag
Zdt_max
soil_type
Albedo_Bare
n_factor_a
n_factor_b
n_factor_c
```

## 11. Required 3–5 Station Diagnostic Outputs

Minimum diagnostic exports for first tests:

```text
hru_tsf
hru_tsfD or hru_tsf_D
hru_t
hru_ea
hru_u
hru_rain
hru_snow
netD
Albedo
SWE
z_s
rho
T_s
G
Zdt
Zdt_last
hru_drift
hru_subl
Drift_out
Drift_in
BasinSnowLoss
cumDrift
cumSubl
snowcover
snow_store
snowmelt_int
melt_direct_cum
m_rain_cum
m_snow_cum
SWE_tc
SWE_density
```

Optional XG diagnostics during first tests:

```text
Zdf
Zd_front
nfront
Bfr
Bth
theta
layer_h2o
n_factor_T
n_factor
```

## 12. Implementation-Blocking Checks Before 3–5 Station Runs

Before running scientific 3–5 site simulations, Codex should perform a minimal technical construct test and report:

1. CRHMcode version / commit / executable path;
2. Whether `Badlake.prj` with `Badlake73_76.obs` runs successfully;
3. Whether the target module cascade constructs without unresolved variables;
4. Whether `$rh rh(t, ea)` works in the installed version;
5. Whether `XG#1` asks for `hru_tsf`, `soil_moist`, or `soil_rechr` unexpectedly;
6. Whether `soil_moist_max` / `soil_rechr_max` appear as local XG parameters, shared parameters, or unresolved requirements;
7. Whether `calc_coductivity` appears in parameter panels or project files;
8. Actual default values exposed for SnobalCRHM parameters marked as default-pending;
9. Actual output variable name for daily LST: `hru_tsfD` or `hru_tsf_D`;
10. Whether hourly `hru_tsf` can be exported reliably for fallback daily averaging.

## 13. What This Closure Authorizes

Authorized next work:

```text
Codex-side engineering preparation
one-station minimal construct test
3–5 station static terrain extraction
3–5 station small forcing preparation
3–5 station CRHM run and diagnostics
```

Not authorized yet:

```text
full 2000+ site batch processing
full 2017–2022 global data download for all sites before small tests pass
mass .par/.obs/.prj generation for all sites
parameter calibration or spatialization not already confirmed
changing module topology without GPT review
```
