# pbsmSnobal Parameter Settings

## 1. Module and Status

Module:

```text
pbsmSnobal
```

Status:

```text
Confirmed for current mainline / static-parameter verification stage closed
```

Current role in the CRHM Global LST Inversion Project:

```text
保留原始 pbsmSnobal，用于满足 SnobalCRHM 对 hru_drift / hru_subl 的输入接口；
通过 inhibit_bs = 1 与 inhibit_subl = 1 关闭实际 blowing snow 与 sublimation 过程。
```

The module is retained as part of the snow-process branch:

```text
pbsmSnobal -> SnobalCRHM -> XG#1 -> tsurface#2 -> hru_tsf / hru_tsfD
```

This document records detailed parameter settings for Codex-side implementation and later 3–5 site testing. It does not authorize `.par` auto-generation yet.

## 2. Confirmed Mainline Decisions

Confirmed by user in the `pbsmSnobal` review:

```text
1. 保留原始 pbsmSnobal；
2. 设置 inhibit_bs = 1；
3. 设置 inhibit_subl = 1；
4. 设置 inhibit_evap = 0；
5. distrib = 1；
6. fetch / Ht / distrib / N_S / A_S 仅作为 CRHM 合法占位参数保留，当前不空间化；
7. basin_area / hru_area 使用已确认共享参数；
8. fetch = 300；
9. Ht = 0.1；
10. N_S = 1；
11. A_S = 0.003。
```

Interpretation:

```text
hru_drift / hru_subl 仍由 pbsmSnobal 声明并输出，用于满足 SnobalCRHM 输入闭合；
但在当前 NHRU = 1 且 inhibit_bs = 1、inhibit_subl = 1 的主线中，它们应作为零过程量输入，
而不是作为需要真实模拟的风吹雪输移或升华通量。
```

## 3. Direct Static Parameters

The following parameter names must strictly follow `CRHMdoc-1.3.5r.pdf`.

| Parameter | Unit | CRHM manual meaning | Current mainline value | Spatialized? | Status / implementation note |
|---|---:|---|---:|---|---|
| `fetch` | `m` | fetch distance | `300` | No | Legal placeholder. Manual note: `fetch` cannot be less than 300 m. |
| `Ht` | `m` | vegetation height | `0.1` | No | Legal placeholder only; not interpreted as globally true vegetation height. |
| `distrib` | `()` | distribution fractions. Value for HRU 1 controls snow transport into the basin | `1` | No | Single-HRU placeholder. Current mainline does not enable active snow redistribution. |
| `N_S` | `1/m^2` | vegetation number density | `1` | No | Legal placeholder only; not spatialized. |
| `A_S` | `m` | stalk diameter | `0.003` | No | Legal placeholder only; not spatialized. |
| `basin_area` | `km2` | basin area | from shared parameter workflow | Yes / shared | Must remain identical to confirmed basin/shared parameter. |
| `hru_area` | `km2` | HRU area | from shared parameter workflow | Yes / shared | Must remain identical to confirmed 0.1° HRU geodesic area workflow. |
| `inhibit_evap` | `flag` | output parameter set true when SWE > 0; used to inhibit evaporation from evaporation modules | `0` | No | Current mainline has no evaporation module; retain for declaration/compatibility only. |
| `inhibit_bs` | `flag` | input inhibiting blowing snow when set equal to 1 | `1` | No | Mainline switch to close actual blowing snow process. |
| `inhibit_subl` | `flag` | input inhibiting sublimation when set equal to 1 | `1` | No | Mainline switch to close actual blowing-snow sublimation process. |

Parameters listed by the manual as Variation #2 and #3 only are not part of the current original `pbsmSnobal` mainline:

```text
u_D
Drift_offset
Drift_slope
Subl_offset
Subl_slope
```

They should not be added to the current original `pbsmSnobal` parameter matrix unless the project explicitly changes to a corresponding variation later.

## 4. Parameter Lines for Later `.par` Construction

This section is only a future implementation reference. It is not permission to start automatic `.par` generation.

For each station-level project with `NHRU = 1`, the candidate local/static settings are:

```text
pbsmSnobal fetch 300
pbsmSnobal Ht 0.1
pbsmSnobal distrib 1
pbsmSnobal N_S 1
pbsmSnobal A_S 0.003
pbsmSnobal inhibit_evap 0
pbsmSnobal inhibit_bs 1
pbsmSnobal inhibit_subl 1
```

Shared parameters must come from the already confirmed shared mechanism:

```text
pbsmSnobal basin_area <shared basin_area>
pbsmSnobal hru_area <shared hru_area>
```

If `basin_area` and `hru_area` are consolidated as CRHM Shared parameters, the final `.par` structure should follow the project-wide shared-parameter rule rather than forcing local module copies unnecessarily.

## 5. Upstream Inputs and Closure

Original `pbsmSnobal` requires the following variable inputs:

| Variable input | Unit | Source in current topology | Closure status |
|---|---:|---|---|
| `hru_t` | `°C` | `obs` | Closed by ERA5-Land `t` through `obs`. |
| `hru_ea` | `kPa` | `obs` | Closed by ERA5-Land-derived `ea` through `obs`. |
| `hru_u` | `m/s` | `obs` | Closed by ERA5-Land wind speed `u` through `obs`. |
| `net_snow` | `mm Dt` | `intcp` | Closed by current open-environment interception / precipitation path. |
| `SWE` | `mm` | `SnobalCRHM` state variable via `declputvar` | Requires 3–5 site test confirmation of put/state connection. |
| `z_s` | `m` | `SnobalCRHM` state variable via `declputvar` | Requires 3–5 site test confirmation of put/state connection. |
| `rho` | `kg/m^3` | `SnobalCRHM` state variable via `declputvar` | Requires 3–5 site test confirmation of put/state connection. |

Important implementation note:

```text
SWE / z_s / rho are not ordinary upstream outputs in a purely one-way chain;
they are SnobalCRHM state variables accessed by pbsmSnobal using declputvar.
The 3–5 site test must verify that CRHMcode resolves this put/state coupling correctly.
```

## 6. Outputs Relevant to Downstream SnobalCRHM

`pbsmSnobal` declares and outputs several variables. The outputs most relevant to `SnobalCRHM` input closure are:

```text
hru_drift
hru_subl
```

Current mainline interpretation:

```text
hru_drift: retained as SnobalCRHM input interface; expected effective process value = 0 under inhibit_bs = 1 and NHRU = 1.
hru_subl: retained as SnobalCRHM input interface; expected effective process value = 0 under inhibit_subl = 1 and NHRU = 1.
```

Other diagnostic outputs to track during 3–5 site testing:

```text
Drift_out
Drift_in
cumDrift
cumDriftIn
cumSubl
BasinSnowLoss
cumBasinSnowLoss
cumBasinSnowGain
snowdepth
Prob
DrySnow
SnowAge
cumSno
```

## 7. Expected Influence Path Under Current Mainline

The expected process path is:

```text
pbsmSnobal
  -> hru_drift / hru_subl as interface variables
  -> SnobalCRHM snow mass / SWE / z_s / rho calculations
  -> XG#1 snow-related ground-surface temperature path
  -> tsurface#2
  -> hru_tsf / hru_tsfD
```

With current switches:

```text
inhibit_bs = 1
inhibit_subl = 1
NHRU = 1
```

expected behavior is:

```text
No active blowing snow redistribution;
No active blowing-snow sublimation loss;
hru_drift and hru_subl remain available as zero-process interface inputs for SnobalCRHM.
```

## 8. Multi-Site Batch Risks

Key risks to track before expanding beyond 3–5 sites:

1. **Parameter declaration risk**  
   Even when blowing snow and sublimation are disabled, `pbsmSnobal` parameters still need to be available to the CRHM project/parameter system.

2. **Switch failure risk**  
   If `inhibit_bs` or `inhibit_subl` is written incorrectly, dimensioned incorrectly, omitted, or overridden, `hru_drift` / `hru_subl` may become nonzero unexpectedly.

3. **Module variation risk**  
   The current mainline uses original `pbsmSnobal`, not `pbsmSnobal#1`, `pbsmSnobal#2`, or `pbsmSnobal#3`. Variation-specific parameters must not leak into the current parameter matrix.

4. **Shared/local parameter conflict**  
   `basin_area` and `hru_area` should remain consistent with shared parameter rules. Accidental local overrides could break reproducibility across modules.

5. **Placeholder over-interpretation risk**  
   `fetch`, `Ht`, `N_S`, and `A_S` are current legal placeholders only. They should not be analyzed as true global vegetation or exposure parameters in this mainline.

6. **Single-HRU transport interpretation risk**  
   With `NHRU = 1`, active snow redistribution would have weak physical meaning for inter-HRU transport. This is one reason active blowing snow remains disabled.

7. **Put/state coupling risk**  
   `pbsmSnobal` accesses `SWE`, `z_s`, and `rho` from `SnobalCRHM` through `declputvar`. This must be checked in CRHMcode flow diagram/log during 3–5 site testing.

8. **Diagnostic misunderstanding risk**  
   A zero or near-zero `hru_drift` / `hru_subl` should be interpreted as intended interface closure, not as model failure, under current mainline assumptions.

## 9. Minimum Diagnostics for 3–5 Site Testing

During 3–5 site tests, output at least:

```text
pbsmSnobal.hru_drift
pbsmSnobal.hru_subl
pbsmSnobal.Drift_out
pbsmSnobal.Drift_in
pbsmSnobal.cumDrift
pbsmSnobal.cumDriftIn
pbsmSnobal.cumSubl
pbsmSnobal.BasinSnowLoss
pbsmSnobal.cumBasinSnowLoss
pbsmSnobal.cumBasinSnowGain
pbsmSnobal.Prob
pbsmSnobal.snowdepth
SnobalCRHM.SWE
SnobalCRHM.z_s
SnobalCRHM.rho
obs.hru_t
obs.hru_ea
obs.hru_u
intcp.net_snow
```

Minimum checks:

```text
1. hru_drift and hru_subl should behave as zero-process inputs under inhibit_bs = 1 and inhibit_subl = 1.
2. Drift_out / Drift_in / BasinSnowLoss should not show unexpected active snow transport.
3. cumDrift / cumSubl should not accumulate unexpected losses.
4. SWE / z_s / rho should remain available and physically plausible for SnobalCRHM.
5. No CRHMcode warning should indicate missing hru_drift, hru_subl, SWE, z_s, rho, hru_t, hru_ea, hru_u, or net_snow.
6. High-wind + snowfall intervals should be specifically inspected because these would otherwise be likely blowing-snow trigger periods.
```

## 10. Rejected or Excluded Options

The following options are excluded from the current mainline:

```text
1. Enabling active blowing snow simulation in pbsmSnobal.
2. Enabling active blowing-snow sublimation simulation in pbsmSnobal.
3. Spatializing fetch / Ht / distrib / N_S / A_S for global station runs at this stage.
4. Using pbsmSnobal variations #1 / #2 / #3.
5. Adding variation-only parameters u_D / Drift_offset / Drift_slope / Subl_offset / Subl_slope to the original pbsmSnobal mainline.
6. Interpreting placeholder vegetation parameters as calibrated vegetation or snow-transport parameters.
```

## 11. Temporary Explorations Not in Mainline

No temporary `pbsmSnobal` spatialization scheme is included in the current mainline.

Future exploration may revisit active blowing snow only if the project explicitly changes scope to snow redistribution physics or if 3–5 site tests reveal that `SnobalCRHM` requires nonzero `hru_drift` / `hru_subl` for numerical stability. Such a change would require a separate confirmation stage.

## 12. Next Stage Entrance

Next parameter block:

```text
Original SnobalCRHM parameter verification
```

Boundary:

```text
Do not proceed to .par auto-generation, .obs batch generation, CRHM formal runs, GEE/ERA5-Land code, or full-site batch processing until the full static parameter system has been confirmed.
```

