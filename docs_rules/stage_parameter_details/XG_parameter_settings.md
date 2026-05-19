# XG#1 Parameter Settings

## 1. Module and Status

Module: `XG#1`

Status: **confirmed for current mainline static-parameter review**

Current role in the CRHM Global LST Inversion Project:

```text
SnobalCRHM.SWE + obs.hru_t
        -> XG#1
        -> XG#1.Zdt
        -> tsurface#2
```

`XG#1` is used to provide `Zdt` for `tsurface#2`. It is not used as an LST-output module, and it should not create a feedback loop through `hru_tsf`.

## 2. Mainline Decision Summary

Confirmed decisions:

1. Use `XG#1`, not original `XG`.
2. `XG#1` direct inputs in the current mainline are `hru_t` and `SWE`.
3. Do not use `hru_tsf` as an `XG#1` input in the current mainline.
4. The core downstream output is `Zdt`.
5. Other `XG` variables are not required in formal batch output if the model runs normally without exporting them.
6. Other `XG` variables may be exported only in the 3–5 site testing stage for diagnosis.
7. For 3–5 site testing, use CRHMcode default candidate values for `XG#1` parameters.
8. Do not spatialize `XG#1` parameters in the current mainline.
9. If later testing shows strong sensitivity of LST to `Zdt`, revisit only a small subset of physically meaningful parameters first: `por`, `theta_default`, and, if required by implementation, `soil_moist_max` / `soil_rechr_max`.
10. Use project dimension `nlay = 4` for the `XG#1` mainline.
11. Use `N_Soil_layers = 2` as the CRHMcode default candidate.
12. Treat `calc_coductivity` as a CRHMcode source-only / manual mismatch risk, not as a manually spatialized mainline parameter.
13. If the actual GUI / CLI version exposes `calc_coductivity`, fix it at its source default `0`.
14. Preserve a high-priority implementation risk for `soil_moist_max` / `soil_rechr_max`, because the manual and source interface differ.

## 3. Manual-Based Interface

According to the CRHM manual section for `XG`, the module belongs to the soil moisture balance module group and is defined as a thaw-freeze algorithm.

### 3.1 Variables and states relevant to current mainline

Mainline downstream variable:

| Variable | Unit | Current role |
|---|---:|---|
| `Zdt` | `m` | Active thawing front; passed to `tsurface#2` |

Diagnostic variables for 3–5 site testing only:

| Variable | Unit | Diagnostic use |
|---|---:|---|
| `Zdf` | `m` | Active freezing front |
| `Zd_front` | `m` | Freezing/thawing front depths |
| `nfront` | `()` | Number of freezing/thawing fronts |
| `Bfr` | `ºC*d` | Freezing degree days |
| `Bth` | `ºC*d` | Thawing degree days |
| `theta` | `m^3/m^3` | Volumetric water / saturation-related state used internally |
| `layer_h2o` | `kg/m^3` | Layer water content |
| `n_factor_T` | `()` | Variation #1 diagnostic: days after start of thaw |
| `n_factor` | `()` | Variation #1 calculated value from `n_factor_a/b/c` |

Do not add these diagnostic variables to formal all-site output unless a later QA/QC need is confirmed.

### 3.2 Manual parameter list

Manual-listed XG parameters:

| Parameter | Unit | Physical / algorithmic meaning | Current mainline treatment |
|---|---:|---|---|
| `Trigthrhld` | `ºC*d` | Trigger reference level in degree days | Use CRHMcode default candidate |
| `depths` | `m` | Thicknesses of soil layers | Use CRHMcode default candidate; no spatialization |
| `por` | `()` | Soil porosity | Use CRHMcode default candidate; possible later spatialization only if needed |
| `N_Soil_layers` | `()` | Number of soil layers; must be <= `nlay` | Confirmed `2` for current mainline |
| `theta_default` | `m^3/m^3` | Default `theta` where soil moisture is not assigned by `SoilX` | Use CRHMcode default candidate; possible later spatialization only if needed |
| `theta_min` | `m^3/m^3` | Lower bound to avoid divide-by-zero | Use CRHMcode default candidate |
| `soil_solid_km` | `W/(m*K)` | Dry soil thermal conductivity | Use CRHMcode default candidate |
| `soil_solid_km_ki` | `W/(m*K)` | Saturated frozen soil thermal conductivity | Use CRHMcode default candidate |
| `soil_solid_km_kw` | `W/(m*K)` | Saturated unfrozen soil thermal conductivity | Use CRHMcode default candidate |
| `SWE_k` | `W/(m*K)` | Snow thermal conductivity | Use CRHMcode default candidate |
| `Zdf_init` | `m` | Initial freezing-front depth | Use CRHMcode default candidate |
| `Zdt_init` | `m` | Initial thawing-front depth | Use CRHMcode default candidate |
| `Zpf_init` | `m` | Initial permafrost-front depth | Use CRHMcode default candidate |
| `freeze_kw_ki_update` | `()` | Conductivity update switch behind freezing front | Use CRHMcode default candidate |
| `thaw_ki_kw_update` | `()` | Conductivity update switch behind thawing front | Use CRHMcode default candidate |
| `k_update` | `()` | Conductivity update mode | Use CRHMcode default candidate |
| `soil_rechr_max` | `mm` | Maximum water holding capacity of soil recharge zone | Interface-risk parameter; see Section 7 |
| `soil_moist_max` | `mm` | Maximum water holding capacity of rooting zone | Interface-risk parameter; see Section 7 |

Variation #1-only parameters:

| Parameter | Unit | Manual meaning | Current mainline treatment |
|---|---:|---|---|
| `n_factor_a` | `()` | Constant ratio of surface to air temperature | Use CRHMcode default candidate |
| `n_factor_b` | `()` | Constant ratio of surface to air temperature | Use CRHMcode default candidate |
| `n_factor_c` | `()` | Constant ratio of surface to air temperature | Use CRHMcode default candidate |

### 3.3 Manual input-variable distinction

Manual-listed general `XG` input:

```text
hru_tsf (ºC) - surface temperature, from module tsurface
```

Manual-listed Variation #1 input:

```text
hru_t (ºC) - air temperature used with SWE in variations #1 and with modifiers n_factors
SWE (kg/m^2) - Snow water equivalent
```

Current mainline therefore uses the Variation #1 pathway:

```text
obs.hru_t + SnobalCRHM.SWE -> XG#1 -> Zdt -> tsurface#2
```

This is the key anti-feedback choice. If the actual CRHMcode GUI / CLI check still asks `XG#1` for `hru_tsf`, stop and return to the scheme-review stage. Do not silently accept a feedback loop.

## 4. CRHMcode Default Candidate Values

The following candidate values come from the inspected `ClassXG.cpp` source interface. They should be treated as CRHMcode default candidates, and must still be verified against the exact GUI / CLI version used in the 3–5 site test.

| Parameter | Default candidate | Unit | Current treatment |
|---|---:|---:|---|
| `Trigthrhld` | `100.0` | `ºC*d` | Use default |
| `N_Soil_layers` | `2` | `()` | Confirmed current mainline |
| `calc_coductivity` | `0` | `()` | Source-only risk; use default if exposed |
| `depths` | `0.5` | `m` | Use default candidate; see note below |
| `por` | `0.5` | `m^3/m^3` in source / dimensionless in manual | Use default candidate |
| `theta_default` | `0.5` | `m^3/m^3` | Use default candidate |
| `theta_min` | `0.001` | `m^3/m^3` | Use default candidate |
| `soil_solid_km` | `2.5` | `W/(m*K)` | Use default candidate |
| `soil_solid_km_ki` | `2.5` | `W/(m*K)` | Use default candidate |
| `soil_solid_km_kw` | `2.5` | `W/(m*K)` | Use default candidate |
| `SWE_k` | `0.35` | `W/(m*K)` | Use default candidate |
| `Zdf_init` | `0` | `m` | Use default candidate |
| `Zdt_init` | `0` | `m` | Use default candidate |
| `Zpf_init` | `2` | `m` | Use default candidate |
| `freeze_kw_ki_update` | `0` | `()` | Use default candidate |
| `thaw_ki_kw_update` | `0` | `()` | Use default candidate |
| `k_update` | `0` | `()` | Use default candidate |
| `n_factor_a` | `0.5` | `()` | Use default candidate |
| `n_factor_b` | `0.54` | `()` | Use default candidate |
| `n_factor_c` | `0.05` | `()` | Use default candidate |

Important implementation note:

- Source inspection indicates that `nlay` should be `4` or greater to give one or more fronts.
- Source inspection also indicates `N_Soil_layers` must not exceed `nlay`.
- Current confirmed setting: `nlay = 4`, `N_Soil_layers = 2`.
- Source inspection also suggests that at the first time step, the last used soil layer depth may be internally set to a large value to ensure the front remains in the last layer. Codex must verify this behavior in the exact CRHMcode version before interpreting `depths = 0.5` as a simple uniform finite-layer profile.

## 5. Spatialization Decision

Current mainline: **do not spatialize `XG#1` parameters**.

Reasoning:

1. `XG#1` is included mainly to provide `Zdt` for `tsurface#2`, not to calibrate a full soil hydrothermal model.
2. Spatializing many uncertain soil thermal parameters at this stage would add uncertainty before the module chain is proven stable.
3. The project is still before the 3–5 site test stage, so stability and traceability have priority over global heterogeneity.
4. Several XG soil-moisture-related inputs may not yet be interface-stable in the current topology because `Soil` / `SoilX` are not included.

Possible later spatialization priority, only if 3–5 site testing shows `Zdt` has strong influence on LST or fails physically:

| Priority | Parameter(s) | Possible source concept | Status |
|---:|---|---|---|
| 1 | `por` | SoilGrids / OpenLandMap bulk density and texture-derived porosity | Later optional |
| 2 | `theta_default` | Soil water retention / representative saturation assumptions | Later optional |
| 3 | `soil_moist_max`, `soil_rechr_max` | Soil available water capacity / rooting-zone water capacity | Only if implementation requires |
| 4 | `soil_solid_km*` | Pedotransfer / thermal-conductivity model | Not recommended for current mainline |
| 5 | `n_factor_a/b/c` | Empirical calibration by region / snow-climate class | Not recommended for current mainline |

No spatialized `XG#1` parameter should be generated by Codex until the user explicitly reopens this decision after the 3–5 site tests.

## 6. Direct Input / Output Closure

### 6.1 Upstream closure

| XG#1 required item | Source in current topology | Status |
|---|---|---|
| `hru_t` | `obs`, from `.obs` column `t` | Closed |
| `SWE` | original `SnobalCRHM` | Closed in scheme; check units/warnings in test |

### 6.2 Downstream closure

| XG#1 output | Downstream module | Status |
|---|---|---|
| `Zdt` | `tsurface#2` | Closed in scheme |

### 6.3 Unit warning

The manual text for `XG#1` lists `SWE` as `kg/m^2`, while source inspection may use `(mm)` for `SWE` in `ClassXG.cpp`. For water equivalent, numerical equivalence is often expected, but the actual CRHMcode run must be checked for unit warnings or unintended conversion assumptions.

Codex test action:

```text
During 3–5 site test, inspect CRHM log for SWE unit warnings in:
SnobalCRHM.SWE -> XG#1.SWE -> tsurface#2.SWE
```

## 7. High-Priority Interface Risk: `soil_moist_max` / `soil_rechr_max`

This risk must be preserved for Codex implementation and testing.

### 7.1 Manual view

The CRHM manual lists the following under `XG` parameters:

```text
soil_rechr_max (mm) - Maximum available water holding capacity of the soil recharge zone.
soil_moist_max (mm) - Maximum available water holding capacity of rooting zone.
```

A manual-only reading would suggest these are ordinary `XG` parameters.

### 7.2 Source-interface view

In the inspected `ClassXG.cpp` source, these are not declared like the main local XG parameters. Instead, they are obtained using wildcard parameter access:

```text
declgetparam("*", "soil_moist_max", "(mm)", &soil_moist_max);
declgetparam("*", "soil_rechr_max", "(mm)", &soil_rechr_max);
```

The same source also obtains these variables:

```text
declgetvar("*", "soil_moist", "(mm)", &soil_moist);
declgetvar("*", "soil_rechr", "(mm)", &soil_rechr);
```

This means the current topology may have an implementation risk because the mainline does not include `Soil`, `SoilX`, or another module that obviously provides `soil_moist` and `soil_rechr`.

### 7.3 Why this matters

Potential failure modes:

1. The GUI / CLI Construct check may report unsatisfied `soil_moist` or `soil_rechr` variable inputs.
2. The model may require `soil_moist_max` / `soil_rechr_max` to be supplied as shared parameters, but not expose them as local XG parameters.
3. If Codex writes these values as local `XG` parameter rows when the executable expects wildcard/shared parameters, the `.par` may not behave as intended.
4. If Codex ignores `soil_moist` / `soil_rechr`, the model may fail construction or use unintended defaults, depending on executable behavior.
5. If Codex silently adds `Soil`, `SoilX`, or a macro to solve this, it changes the confirmed topology and must be reviewed first.

### 7.4 Codex-prevention checklist

Before 3–5 site production testing, Codex must perform a minimal construct / run probe for `XG#1` with the confirmed topology:

```text
basin -> obs -> global -> calcsun#1 -> intcp -> albedo_Richard -> netall -> pbsmSnobal -> SnobalCRHM -> XG#1 -> tsurface#2
```

Check and record:

1. Does Construct / Check accept `XG#1` without `Soil` / `SoilX`?
2. Are `soil_moist` and `soil_rechr` reported as missing variable inputs?
3. Are `soil_moist_max` and `soil_rechr_max` exposed in the GUI parameter panel under `XG`, under `Shared`, or not exposed?
4. If exposed, what values are loaded by default?
5. If not exposed, does adding shared parameter rows with these names work, or are they ignored?
6. Does the run log show warnings or errors related to `soil_moist`, `soil_rechr`, `soil_moist_max`, or `soil_rechr_max`?
7. Does `Zdt` remain finite and physically plausible during the short test?

### 7.5 Do not decide silently

If the probe fails because of this interface risk, Codex must not silently change the topology. The result should be returned to the GPT project for a specific decision among options such as:

- add a minimal constant provider for `soil_moist` / `soil_rechr`;
- introduce `Soil` or `SoilX` with controlled parameters;
- revise the `XG#1` configuration;
- reconsider whether `tsurface#2` can be driven differently without violating the anti-feedback principle.

None of these contingency options is currently part of the mainline.

## 8. Source-Only / Manual Mismatch Risk: `calc_coductivity`

`calc_coductivity` appears in inspected CRHMcode source but was not found in the current manual XG parameter list.

Important details:

- Keep the exact source spelling: `calc_coductivity`.
- Do not correct it to `calc_conductivity` in `.par`, documentation, or code.
- Treat it as source-only unless the actual GUI / CLI parameter panel exposes it.
- If exposed, use the source default value:

```text
calc_coductivity = 0
```

- Do not spatialize it.
- Do not promote it to the manual-based parameter list.

Codex action:

```text
During GUI / CLI parameter-panel verification, check whether calc_coductivity appears.
If yes, keep 0. If no, do not add it manually unless required by the actual .prj/.par export behavior.
```

## 9. Recommended 3–5 Site Diagnostic Outputs

Formal all-site output should focus on LST outputs from `tsurface#2`. However, during 3–5 site testing, add temporary `XG#1` diagnostics.

Minimum diagnostic outputs:

```text
XG.Zdt
```

Recommended temporary diagnostics if available without destabilizing the output process:

```text
XG.Zdf
XG.nfront
XG.Bfr
XG.Bth
XG.theta
XG.n_factor
XG.n_factor_T
```

Optional diagnostics specifically for the `soil_moist` / `soil_rechr` interface probe:

```text
XG.XG_moist
XG.XG_max
XG.check_XG_moist
XG.XG_moist_d
XG.XG_rechr_d
```

These diagnostics are temporary. They should not be included in the formal all-site output list unless the user confirms a later QA/QC requirement.

## 10. Expected Behavior in Testing

Expected broad behavior:

1. `Zdt` should remain finite.
2. `Zdt` should not show arbitrary extreme jumps caused by missing soil water state.
3. `Zdt` should vary seasonally in cold / seasonal-freeze sites.
4. `Zdt` may remain small or inactive in warm sites, but this should be physically interpretable.
5. `nfront` and `Zdf` should not indicate pathological oscillation every hour unless forced by meteorology.
6. `theta` should not collapse to zero due to missing `soil_moist` / `soil_rechr`; `theta_min` should not become the dominant state everywhere unless that is understood.

Failure flags:

- Construct / Check requires `hru_tsf` for `XG#1`.
- Construct / Check requires `Soil` / `SoilX` before `XG#1` can be built.
- `soil_moist` / `soil_rechr` are unresolved.
- `Zdt` is constant for all sites and seasons without a physical explanation.
- `Zdt` jumps to unrealistic values at the start of the simulation.
- `XG` logs warnings about too few layers or undefined soil moisture parameters.

## 11. Parameter Matrix Guidance for Codex

For the current 3–5 site test candidate, Codex should prepare parameters conceptually as follows.

Confirmed dimensions:

```text
NHRU = 1
nlay = 4
N_Soil_layers = 2
```

Default-candidate policy:

```text
Use CRHMcode GUI / source defaults for XG#1 unless a value has been explicitly confirmed otherwise.
```

Do not spatialize:

```text
Trigthrhld
depths
por
theta_default
theta_min
soil_solid_km
soil_solid_km_ki
soil_solid_km_kw
SWE_k
Zdf_init
Zdt_init
Zpf_init
freeze_kw_ki_update
thaw_ki_kw_update
k_update
n_factor_a
n_factor_b
n_factor_c
```

Do not manually force source-only parameter unless actual executable requires or exposes it:

```text
calc_coductivity
```

Special interface-risk parameters:

```text
soil_moist_max
soil_rechr_max
soil_moist
soil_rechr
```

Codex should treat these as a construction-test target, not as ordinary settled `.par` rows.

## 12. Temporary Explorations Not in Mainline

The following are not part of the current mainline:

1. Spatializing `por` / `theta_default` with SoilGrids or OpenLandMap.
2. Spatializing `soil_solid_km*` through pedotransfer or soil thermal-conductivity models.
3. Regional calibration of `n_factor_a/b/c`.
4. Adding `Soil`, `SoilX`, or a macro module to satisfy `soil_moist` / `soil_rechr`.
5. Replacing `XG#1` with original `XG`.
6. Using `hru_tsf` as an upstream input to `XG#1`.

These may only be reopened if 3–5 site testing shows the current confirmed pathway cannot run or produces physically unacceptable `Zdt` behavior.

## 13. Source and Retrieval Basis

This file was prepared from:

- current project status and confirmed user decisions in the XG#1 parameter-review dialogue;
- `CRHMdoc-1.3.5r.pdf`, especially the `XG` section for variables, parameters, Variation #1 inputs, and notes;
- inspected CRHMcode `ClassXG.cpp` master-branch source for default candidate values, `declgetparam`, `declgetvar`, `nlay` checks, and `calc_coductivity` exposure;
- previously confirmed topology and parameter-setting summaries for `albedo_Richard`, `netall`, `pbsmSnobal`, and original `SnobalCRHM` as recorded in `current_status.md`.

If the exact CRHMcode executable used in later testing differs from the inspected source, GUI / CLI behavior takes priority and the discrepancy must be reported before batch generation.
