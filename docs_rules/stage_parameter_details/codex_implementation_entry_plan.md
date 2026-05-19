# Codex Implementation Entry Plan

CRHM Global LST Inversion Project

## 1. Purpose

This file gives Codex a staged engineering entry plan after GPT-side module cascade, meteorological forcing, and static-parameter matrix closure.

This file does not replace the detailed rule files.

Codex must use `AGENTS.md` and `RULE_INDEX.md` first, then read only the task-specific files required by `RULE_INDEX.md`.

## 2. Source Files

Core status and global rules:

```text
AGENTS.md
RULE_INDEX.md
docs_rules/global_rules/current_status.md
docs_rules/global_rules/ai_collaboration_rules.md
docs_rules/global_rules/stage_closure_protocol.md
```

Detailed parameter and coding rules:

```text
docs_rules/stage_parameter_details/static_parameter_matrix_closure.md
docs_rules/stage_parameter_details/shared_parameter_settings.md
docs_rules/stage_parameter_details/albedo_parameter_settings.md
docs_rules/stage_parameter_details/netall_parameter_settings.md
docs_rules/stage_parameter_details/pbsmSnobal_parameter_settings.md
docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md
docs_rules/stage_parameter_details/XG_parameter_settings.md
docs_rules/stage_parameter_details/tsurface_parameter_settings.md
docs_rules/coding_rules/terrain_coding_rules.md
```

Original references:

```text
references/manuals/CRHMdoc-1.3.5r.pdf
references/official_examples/Badlake.prj
references/official_examples/Badlake73_76.obs
```

Reference files are read-only and must not be edited.

## 3. Non-Negotiable Scope Boundaries

Do not start with full-site batch processing.

Do not start by downloading all ERA5-Land data for all stations and all years.

Do not silently change module topology, variable names, or parameter names.

Do not introduce `Soil`, `SoilX`, `frostdepth`, macro modules, or extra forcing variables unless the construct test fails and the GPT project explicitly re-approves the design.

Do not use ERA5-Land `skin_temperature` or soil temperature variables as CRHM LST forcing.

Do not use ERA5-Land net radiation fields as replacements for `Qsi` / `Qli`.

Do not use ERA5-Land snowfall as a replacement for the confirmed CRHM `obs` rain/snow split.

Do not create deep-learning inputs unless explicitly instructed by the user.

## 4. Recommended Repository Skeleton

Use the current repository structure:

```text
crhm_global_lst/
  AGENTS.md
  RULE_INDEX.md
  config/
  docs_rules/
    global_rules/
      current_status.md
      ai_collaboration_rules.md
      stage_closure_protocol.md
    stage_parameter_details/
      codex_implementation_entry_plan.md
      static_parameter_matrix_closure.md
      shared_parameter_settings.md
      albedo_parameter_settings.md
      netall_parameter_settings.md
      pbsmSnobal_parameter_settings.md
      SnobalCRHM_parameter_settings.md
      XG_parameter_settings.md
      tsurface_parameter_settings.md
    coding_rules/
      terrain_coding_rules.md
  references/
    manuals/
      CRHMdoc-1.3.5r.pdf
    official_examples/
      Badlake.prj
      Badlake73_76.obs
  experiments/
  logs/
    current_status_backups/
  outputs/
  src/
  scripts/
  tests/
  feedback_to_gpt/
```

`README.md`, `data/`, detailed log subfolders, source package subfolders, test subfolders, config files, and feedback tracking files may be added later only when there is a concrete task need or explicit user approval. Empty feedback placeholder files are not required during Phase 0.

The exact folder names may be adjusted only if the user approves. The staged logic is mandatory.

## 5. Phase 0 — Workspace and Rule-File Setup

Goal: prepare the local engineering workspace before model construction.

Tasks:

1. Verify that `AGENTS.md` and `RULE_INDEX.md` exist in the repository root.
2. Verify the expected `docs_rules/`, `references/`, `experiments/`, `logs/`, `outputs/`, and `feedback_to_gpt/` folders.
3. Verify that required rule files have been copied into the correct folders.
4. Verify that original reference files are under `references/` and are not edited.
5. Create feedback tracking files only when there is substantive content to record or the user explicitly asks for placeholders.

Stop conditions:

- Required rule files are missing.
- Original references are not available.
- The workspace is not under a controlled local project folder.

Forbidden actions:

- Do not generate `.par`, `.obs`, or `.prj`.
- Do not run CRHMcode.
- Do not download ERA5-Land.
- Do not implement GEE code.

## 6. Phase 1 — CRHMcode Installation / Build Check

Goal: prove that the engineering environment can access and run CRHMcode.

Tasks:

1. Record OS.
2. Record Python version.
3. Record CRHMcode source path.
4. Record CRHMcode version / commit if available.
5. Record CRHM executable path if available.
6. Check compiler or build environment if a build is needed.
7. Save all logs to `logs/build/` or `logs/build_checks/`.

Stop conditions:

- CRHMcode source cannot be located.
- CRHM executable cannot be called reproducibly.
- Required build environment is missing.
- A build failure cannot be explained from logs.

Do not modify CRHM source code unless explicitly instructed.

## 7. Phase 2 — Official Badlake Example Run

Goal: verify that the installed CRHMcode can parse or run a known official example before project-specific construction.

Inputs:

```text
references/official_examples/Badlake.prj
references/official_examples/Badlake73_76.obs
```

Tasks:

1. Copy official examples into `experiments/00_badlake_official/`.
2. Run the copied example if the user authorizes.
3. Save run logs.
4. Save output files.
5. Record whether the output format can be parsed.

Outputs:

```text
logs/build_checks/badlake_run.log
outputs/badlake/
experiments/00_badlake_official/result_summary.md
```

Stop conditions:

- Official example files are missing.
- CRHMcode cannot parse or run a known valid example.
- Output files are not generated or cannot be located.

Do not edit original files under `references/official_examples/`.

## 8. Phase 3 — Tiny `.obs` Filter Compatibility Test

Goal: verify the installed CRHMcode behavior for the current `ea`-based humidity workflow before real station forcing preparation.

Tasks:

1. Use a tiny synthetic test only.
2. Follow `CRHMdoc-1.3.5r.pdf`, installed CRHMcode source / behavior, `current_status.md`, and `netall_parameter_settings.md` exactly.
3. Test whether the candidate humidity compatibility path works in the actual CRHMcode GUI / CLI version.
4. Record all messages and errors.

Outputs:

```text
experiments/01_tiny_obs_filter_test/
logs/build_checks/tiny_obs_filter_test.log
experiments/01_tiny_obs_filter_test/result_summary.md
```

Stop conditions:

- The candidate humidity compatibility path fails.
- The actual CRHMcode behavior conflicts with the manual or confirmed rule files.
- The result requires changing the confirmed forcing scheme.

Any stop condition must be returned to GPT review before changing the mainline.

## 9. Phase 4 — Single-Station Minimal CRHM Build

Goal: validate model topology and interface closure before real data preparation.

Use one test station and a very short test period.

Minimum checks:

1. Confirmed module cascade can construct:
   ```text
   basin -> obs -> global -> calcsun#1 -> intcp -> albedo_Richard -> netall -> pbsmSnobal -> SnobalCRHM -> XG#1 -> tsurface#2
   ```
2. `XG#1` does not unexpectedly request `hru_tsf`.
3. `XG#1` interface risks involving `soil_moist`, `soil_rechr`, `soil_moist_max`, and `soil_rechr_max` are identified.
4. `SnobalCRHM` default-pending parameters are exposed and recorded if needed.
5. `tsurface#2` exposes `hru_tsfD` or `hru_tsf_D`.
6. `netall.netD -> tsurface#2` closes.
7. `XG#1.Zdt -> tsurface#2` closes.
8. `SnobalCRHM.z_s / rho / T_s / G -> tsurface#2` closes.
9. `pbsmSnobal` and `SnobalCRHM` coupling can construct.

Outputs:

```text
logs/build_checks/minimal_construct_report.md
logs/build_checks/exposed_parameters.csv
logs/build_checks/exposed_outputs.csv
experiments/02_single_station_minimal/result_summary.md
```

Stop conditions:

- `XG#1` requires `hru_tsf` upstream.
- `soil_moist` / `soil_rechr` are unresolved and cannot be satisfied by current confirmed parameters.
- `SnobalCRHM` / `pbsmSnobal` coupling cannot construct.
- Output variables needed for LST diagnosis are unavailable or ambiguous.

Any stop condition must be returned to GPT before modifying the model.

## 10. Phase 5 — Select 3-5 Representative Test Stations

Goal: choose a small station set that stresses the confirmed model workflow.

Choose 3-5 stations covering, if available:

1. Snow-rich cold site.
2. Seasonal snow / thaw site.
3. Warm or low-snow site.
4. Mountain or high-slope site.
5. Coastal or near-water site only if the terrain mask can be tested safely.

Station table minimum columns:

```text
station_id
RUN_ID
lon
lat
```

Optional columns may be kept but must not affect confirmed parameter rules unless explicitly approved.

Output:

```text
config/station_test_list.csv
experiments/03_three_to_five_sites/station_selection_report.md
```

## 11. Phase 6 — Static Terrain Extraction for 3-5 Stations

Goal: prepare only small-sample static terrain parameters.

Use:

```text
docs_rules/coding_rules/terrain_coding_rules.md
docs_rules/stage_parameter_details/shared_parameter_settings.md
```

Inputs:

```text
station_id
RUN_ID
lon
lat
```

Outputs:

```text
data/interim/terrain_parameters/test_station_terrain.csv
logs/terrain/terrain_extraction_report.md
logs/terrain/failed_stations.csv
```

Required fields:

```text
station_id
RUN_ID
lon
lat
hru_area
basin_area
hru_lat
hru_elev
hru_GSL
hru_ASL
obs_elev
Time_Offset
```

Rules:

- Use GEE `COPERNICUS/DEM/GLO30` according to `terrain_coding_rules.md`.
- Exclude water and shoreline/coastal pixels according to the confirmed terrain rules.
- Do not download global DEM locally.
- Do not snap HRU center to the ERA5-Land grid.

## 12. Phase 7 — Small ERA5-Land Forcing Preparation

Goal: prepare only enough forcing for the 3-5 test stations.

Use confirmed variables:

```text
t
p
u
ea
Qsi
Qli
```

Hard exclusions:

```text
skin_temperature
soil_temperature_level_*
ERA5-Land net radiation as replacement for Qsi/Qli
ERA5-Land snowfall as replacement for CRHM obs rain/snow split
independent raw rh column
```

Before large-scale ERA5-Land download, generate or confirm:

```text
docs_rules/stage_parameter_details/forcing_implementation_rules.md
```

Until then, implement only a small test extraction based on confirmed rules and record every conversion in a forcing report.

Outputs:

```text
data/interim/forcing_hourly_sample/<station_id>_forcing_hourly.csv
logs/forcing/forcing_conversion_report.md
logs/forcing/forcing_qc.csv
```

Minimum QC:

- contiguous hourly intervals
- full days only
- no missing data
- units match the confirmed CRHM forcing scheme
- `p` is `mm/int` per hourly interval
- `ea` is `kPa`
- `Qsi` and `Qli` are `W/m^2`
- time convention is documented

## 13. Phase 8 — Generate 3-5 Station CRHM Input Files

Goal: generate only the 3-5 station test `.obs`, `.par`, and `.prj` files after the previous checks pass.

### `.obs` rule

Generate `.obs` files strictly according to:

1. `CRHMdoc-1.3.5r.pdf`
2. the installed CRHMcode source / behavior
3. `current_status.md`
4. relevant confirmed project rule files

Do not add additional `.obs` assumptions here. If manual, source, and confirmed rules conflict, stop and return the issue to GPT review.

### `.par` rule

Use `static_parameter_matrix_closure.md` and module-specific parameter files as the source of truth.

Rules:

- Generate only 3-5 station `.par` files first.
- Preserve exact CRHM parameter names.
- Do not invent missing parameter names.
- Use shared parameters where the project rules say shared.
- Record any default value inserted from GUI/source inspection.
- For `SnobalCRHM` default-pending parameters, write only values verified from the actual CRHMcode version.
- For `XG#1`, do not invent a workaround for unresolved `soil_moist` / `soil_rechr`.

Required report:

```text
logs/build_checks/par_generation_report.md
```

### `.prj` rule

Use official examples as style references, not as blind text substitution templates.

Rules:

- Module cascade must match confirmed topology.
- Selected output variables must include diagnostic outputs for first tests.
- Project points to the correct `.obs` and `.par`.
- `NHRU = 1`, `nlay = 4`, and `nobs = 1`, unless a later confirmed rule changes this.
- Output paths must be station-specific.
- Logs must be station-specific.

## 14. Phase 9 — Run and Diagnose 3-5 Stations

First run a very short date range, then a longer but still limited test period.

Minimum diagnostic outputs:

```text
hru_tsf
hru_tsfD or hru_tsf_D
hru_t
hru_ea
hru_u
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
snowcover
snow_store
snowmelt_int
SWE_tc
SWE_density
```

Run reports:

```text
logs/runs/<station_id>_run.log
outputs/three_to_five_sites/<station_id>_diagnostics_summary.md
outputs/three_to_five_sites/<station_id>_daily_lst.csv
```

Return to GPT review if any of the following occurs:

- model construct fails
- the candidate humidity compatibility path does not work
- `XG#1` creates a feedback loop or requires unresolved soil variables
- `hru_tsf` is constant, NaN, explosive, or physically implausible
- `netD` phase is wrong relative to local solar time
- `SWE`, `z_s`, or `rho` behave inconsistently
- `hru_drift` or `hru_subl` are non-zero under inhibited settings without explanation
- `hru_tsfD` / `hru_tsf_D` disagrees with hourly `hru_tsf` daily averaging beyond expected tolerance

## 15. Phase 10 — Pre-Batch Engineering Design

Only after the 3-5 station workflow is verified:

1. Generalize to all station metadata.
2. Add resumable batch orchestration.
3. Add per-station failure logs.
4. Add retry rules.
5. Add checksums / provenance metadata.
6. Expand ERA5-Land data extraction to the full approved period.
7. Design full station batch processing.

Full-site processing is not part of the immediate next step.

Do not launch full-site processing until the user explicitly confirms the 3-5 station results.
