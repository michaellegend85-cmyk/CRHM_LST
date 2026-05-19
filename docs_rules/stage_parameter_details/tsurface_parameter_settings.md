# `tsurface#2` Parameter Settings and Implementation Rules

## 1. Status

Confirmed for the CRHM Global LST Inversion Project static-parameter review.

This file records the confirmed `tsurface#2` module settings for the current mainline. It is intended as a Codex-facing implementation reference, not as a `.par` generator by itself.

Current scope:

- One HRU per station.
- Hourly CRHM simulation.
- Final target: daily mean LST via `hru_tsfD` / `hru_tsf_D` if exposed by the running CRHMcode version, or daily average of `hru_tsf` if needed.
- First implementation target: 3–5 test stations only.
- No full-site batch processing until the small-site workflow is verified.

## 2. Module Identity

Use:

```text
tsurface#2
```

Do not use:

```text
tsurface original
tsurface#1
tsurface#3
tsurface#4
tsurface#5
```

Rationale:

- `tsurface#2` uses the `SnobalCRHM` snowpack branch during snow-covered periods.
- It uses the Williams et al. (2015) radiative–conductive–convective (RCC) relationship during snow-free periods.
- It is consistent with the confirmed mainline module cascade:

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

## 3. Direct Static Parameters

`tsurface#2` has four direct static parameters in the current mainline:

| Parameter | Unit | Confirmed value | Source | Spatialized? | Calibration? |
|---|---:|---:|---|---|---|
| `W_a` | `()` | `0.77` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No |
| `W_b` | `()` | `0.02` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No |
| `W_c` | `()` | `7.0` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No |
| `W_d` | `()` | `0.03` | Williams et al. (2015) Eq. (7); CRHMcode default | No | No |

These values map to the RCC equation coefficients:

```text
W_a = a = 0.77
W_b = b = 0.02
W_c = c = 7.0
W_d = d = 0.03
```

Williams et al. (2015) Eq. (7):

```text
Ts = [0.77 Ta + 0.02 Rn] * [tan^-1(7(FT + 0.03)) / 90]
```

CRHMcode uses the equivalent radian form:

```text
hru_tsf = (W_a*hru_t + W_b*Qn) * atan(W_c*(Zdt_last + W_d)) * 2.0 / pi
```

where CRHMcode converts:

```text
Qn = netD * 1E6 / 86400
```

from `MJ/m^2*d` to `W/m^2`.

## 4. Parameters Explicitly Excluded from `tsurface#2`

Do not add the following as `tsurface#2` direct parameters in the current mainline:

```text
Lag
Zdt_max
soil_type
Albedo_Bare
n_factor_a
n_factor_b
n_factor_c
```

Notes:

- `Lag` and `Zdt_max` are excluded from the current mainline.
- `n_factor_a`, `n_factor_b`, and `n_factor_c` belong to other `tsurface` variations and to the already-confirmed `XG#1` parameter block where relevant. They are not `tsurface#2` parameters in this workflow.
- `Albedo_Bare` belongs to `albedo_Richard`, not `tsurface#2`.

## 5. Required Upstream Inputs

The following upstream variables are required for the current `tsurface#2` chain:

| Required variable | Unit in CRHM documentation/source context | Source module | Role |
|---|---:|---|---|
| `hru_t` | `°C` | `obs` | Air temperature input to snow-free RCC calculation |
| `SWE` | Manual: `mm`; `SnobalCRHM`: `kg/m^2`; CRHMcode `tsurface` source checks as snow/no-snow state | `SnobalCRHM` | Snow/no-snow switch and snow branch context |
| `netD` | `MJ/m^2*d` | `netall` | Daily net radiation for RCC branch; converted internally to `W/m^2` |
| `Zdt` | `m` | `XG#1` | Frost/thaw depth input for RCC branch |
| `z_s` | `m` | `SnobalCRHM` | Snowpack thickness for snow-covered branch |
| `rho` | `kg/m^3` | `SnobalCRHM` | Snow density for snowpack thermal conductivity |
| `T_s` | `°C` | `SnobalCRHM` | Snowpack temperature accumulator for snow-covered branch |
| `G` | `W/m^2` | `SnobalCRHM` | Snow/ground conductive flux term in snow-covered branch |

Confirmed mainline closure:

```text
netall.netD -> tsurface#2
XG#1.Zdt -> tsurface#2
SnobalCRHM.z_s / rho / T_s / G -> tsurface#2
obs.hru_t -> tsurface#2
SnobalCRHM.SWE -> tsurface#2
```

## 6. Main Outputs and Output-Name Compatibility

Manual-level target outputs:

```text
hru_tsf
hru_tsfD
```

CRHMcode source-level note:

- The uploaded CRHM manual names the daily mean output as `hru_tsfD`.
- The checked CRHMcode source declares the daily mean variable as `hru_tsf_D`.

Implementation rule:

1. In research documentation, keep the manual name `hru_tsfD` when referring to the CRHM manual.
2. In actual GUI / CLI output selection, use whichever variable name is exposed by the installed CRHMcode version.
3. During 3–5 station tests, export both:

```text
hru_tsf
hru_tsfD or hru_tsf_D
```

4. Verify whether `hru_tsfD` / `hru_tsf_D` equals the daily average of hourly `hru_tsf` within expected rounding tolerance.
5. If the daily variable is unavailable or inconsistently named in batch export, compute daily mean LST from hourly `hru_tsf` in post-processing.

## 7. Key Internal / Diagnostic Variables

The following are not formal final outputs for full batch processing, but should be exported during 3–5 station tests:

```text
hru_tsf
hru_tsfD or hru_tsf_D
hru_tsf_acc
hru_T_s_D
hru_T_s_acc
Zdt_last
SWE_tc
SWE_density
netD
Zdt
SWE
z_s
rho
T_s
G
```

Diagnostic goals:

- Confirm `netD` has plausible daily radiation magnitude.
- Confirm `Zdt` and `Zdt_last` do not show abnormal jumps, constant zero values, or seasonal inversions.
- Confirm snow-covered `hru_tsf` behaves consistently with `T_s`, `G`, `z_s`, `rho`, `SWE_tc`, and `SWE_density`.
- Confirm snow-free `hru_tsf` follows the RCC relationship with `hru_t`, `netD`, and `Zdt_last`.
- Confirm `hru_tsfD` / `hru_tsf_D` matches daily aggregation of `hru_tsf`.

## 8. CRHMcode Interface Risks to Check Before 3–5 Station Runs

### 8.1 `hru_tsfD` vs `hru_tsf_D` name mismatch

Manual and source naming may differ. Treat this as an output-selection compatibility issue, not a physics issue.

Action:

- Check actual variable list in CRHMcode GUI / CLI for the installed version.
- Record exposed output name in the run log.

### 8.2 `SWE` unit-label mismatch

Known labels:

- `tsurface` manual input: `SWE (mm)`.
- `SnobalCRHM` manual variable: `SWE (kg/m^2)`.
- CRHMcode `tsurface` source uses `SWE` mainly as a snow/no-snow switch in `tsurface#2`.

Action:

- Do not manually convert `SWE` between modules.
- Let CRHM internal variable linkage operate directly.
- During tests, inspect `SWE`, `z_s`, and `rho` together for physical consistency.

### 8.3 `Zdt` linkage nuance

CRHMcode source uses a non-obvious declaration for `Zdt` in `tsurface`, with a source comment indicating it is used as a get-like variable while allowing flexible module loading.

Action:

- Keep the confirmed conceptual order `XG#1 -> tsurface#2`.
- In GUI / CLI construct checks, verify that `Zdt` is provided by `XG#1` and that `tsurface#2` receives physically plausible `Zdt` values.
- Export `Zdt` and `Zdt_last` during 3–5 station tests.

### 8.4 Snow-branch sensitivity to `G`

`tsurface#2` uses `SnobalCRHM.G` in the snow-covered branch. The project has already confirmed `SnobalCRHM` near-zero geothermal lower-boundary settings:

```text
T_g_or_G_flux = 1
hru_F_g = 0
```

Action:

- Check `G` magnitude and sign during snow-covered periods.
- Confirm snow-period `hru_tsf` does not show nonphysical spikes.
- If `G` causes abnormal snow-period surface temperatures, return to GPT-level scheme review before changing parameters.

## 9. Spatialization and Calibration Strategy

Current confirmed strategy:

```text
Do not spatialize W_a / W_b / W_c / W_d.
Do not calibrate W_a / W_b / W_c / W_d.
Use the Williams et al. (2015) / CRHMcode default values globally for the first 3–5 station tests.
```

Reason:

- The RCC relationship was proposed to reduce site-specific calibration compared with n-factor approaches.
- This project’s current priority is to build a stable, reproducible CRHM LST pipeline before considering regional tuning.

Risk:

- The coefficients were derived/tested mainly in Canadian cold-region environments.
- Global application may introduce bias in some land-cover, canopy, or climate regimes.
- Bias assessment should occur after 3–5 station pipeline validation and later multi-site diagnostics, not during the current static-parameter setup.

## 10. Implementation Rules for Codex

Codex should use this file as a rule source when generating project files and diagnostics.

Do:

- Include `W_a`, `W_b`, `W_c`, and `W_d` for `tsurface#2`.
- Use the confirmed values `0.77`, `0.02`, `7.0`, and `0.03`.
- Preserve upstream dependencies from `netall`, `XG#1`, and `SnobalCRHM`.
- Export diagnostic variables during 3–5 station tests.
- Log the exposed daily-output variable name (`hru_tsfD` or `hru_tsf_D`).

Do not:

- Add `Lag` or `Zdt_max` to `tsurface#2`.
- Add `n_factor_a/b/c` to `tsurface#2`.
- Replace `netD` with `Qnsn`.
- Use ERA5-Land `skin_temperature` or soil temperature variables as CRHM LST forcing.
- Change `W_a / W_b / W_c / W_d` by land cover or region before the 3–5 station tests.
- Move directly to full-site batch processing.

## 11. Minimal 3–5 Station Test Diagnostics

For each test station, inspect at least:

1. Run success / failure and CRHM log messages.
2. Exposed output variable names.
3. `hru_tsf` hourly time series.
4. `hru_tsfD` / `hru_tsf_D` or post-processed daily mean.
5. `hru_t`, `netD`, `Zdt`, `Zdt_last` during snow-free periods.
6. `SWE`, `z_s`, `rho`, `T_s`, `G`, `SWE_tc`, `SWE_density` during snow-covered periods.
7. Daily aggregation consistency between hourly `hru_tsf` and daily output.
8. Seasonal transition behavior at snow onset and snow disappearance.
9. Any abnormal discontinuities in `hru_tsf` around the snow/no-snow switch.

## 12. References Used for This Rule File

- `CRHMdoc-1.3.5r.pdf`, section `tsurface`.
- Williams, T. J., Pomeroy, J. W., Janowicz, J. R., Carey, S. K., Rasouli, K., & Quinton, W. L. (2015). *A radiative–conductive–convective approach to calculate thaw season ground surface temperatures for modelling frost table dynamics*. Hydrological Processes, 29, 3954–3965. DOI: 10.1002/hyp.10573.
- CRHMcode source file checked: `crhmcode/src/modules/Classtsurface.cpp`.
- Project files: `current_status.md`, `shared_parameter_settings.md`, `albedo_parameter_settings.md`, `netall_parameter_settings.md`, `pbsmSnobal_parameter_settings.md`, `SnobalCRHM_parameter_settings.md`, `XG_parameter_settings.md`.
