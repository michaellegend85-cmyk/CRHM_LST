# RULE_INDEX.md

## Purpose

This file tells Codex which rule files to read for each task.

Do not read all rule files by default.

For every task:

1. Read root `AGENTS.md`.
2. Read root `RULE_INDEX.md`.
3. Read only the files listed for the current task type.
4. If the task type is unclear, ask the user before proceeding.

---

## Expected Directory Layout

Global rule files:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/global_rules/stage_closure_protocol.md`

Stage and parameter detail files:

- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `docs_rules/stage_parameter_details/static_parameter_matrix_closure.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`
- `docs_rules/stage_parameter_details/albedo_parameter_settings.md`
- `docs_rules/stage_parameter_details/netall_parameter_settings.md`
- `docs_rules/stage_parameter_details/pbsmSnobal_parameter_settings.md`
- `docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md`
- `docs_rules/stage_parameter_details/XG_parameter_settings.md`
- `docs_rules/stage_parameter_details/tsurface_parameter_settings.md`

Coding rule files:

- `docs_rules/coding_rules/terrain_coding_rules.md`

Reference files:

- `references/manuals/CRHMdoc-1.3.5r.pdf`
- `references/official_examples/Badlake.prj`
- `references/official_examples/Badlake73_76.obs`

Feedback files:

- `feedback_to_gpt/issues_for_review.md`
- `feedback_to_gpt/confirmed_findings.md`
- `feedback_to_gpt/rejected_or_failed_trials.md`
- `feedback_to_gpt/next_questions.md`

Reference files are read-only. Do not edit files under `references/`.

---

## Default Minimal Read Set

For most tasks, start with:

- `docs_rules/global_rules/current_status.md`

Also read `docs_rules/global_rules/ai_collaboration_rules.md` when the task involves:

- CRHM module names
- CRHM variable names
- CRHM parameter names
- `.prj`, `.obs`, or `.par` structure
- workflow boundaries
- code generation
- scientific scheme decisions

Read `docs_rules/global_rules/stage_closure_protocol.md` only when creating or updating a stage summary, status file, or closure document.

---

## Task Type: Workspace and Rule-File Setup

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`

Do not read module-specific parameter files unless explicitly requested.

Do not read `CRHMdoc-1.3.5r.pdf` unless explicitly requested.

Allowed actions:

- Create project directories.
- Create placeholder documentation files.
- Create `feedback_to_gpt/` tracking files.
- Check which files are present or missing.

Forbidden actions:

- Do not generate `.par`, `.obs`, or `.prj`.
- Do not download ERA5-Land.
- Do not implement GEE code.
- Do not run CRHMcode.
- Do not start full-site batch processing.

---

## Task Type: Stage Closure or `current_status.md` Update

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/global_rules/stage_closure_protocol.md`

Also read only the stage-specific or module-specific detail files needed for the stage being summarized.

Required output:

- concise `current_status.md`
- updated or newly created detail files under `docs_rules/stage_parameter_details/` or `docs_rules/coding_rules/` if detailed rules are needed

Rules:

- Keep `current_status.md` concise.
- Put detailed parameter values, procedures, diagnostics, risks, and implementation constraints into separate detail files.
- Classify information as Confirmed, Pending, Rejected, or Temporary.
- Do not place temporary explorations into the mainline.
- Do not proceed to the next stage automatically.

---

## Task Type: CRHMcode Installation or Build Check

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `references/manuals/CRHMdoc-1.3.5r.pdf`

Use only the CRHMcode installation, build, GUI, or CLI sections of the manual if possible.

Required checks:

- OS
- Python version
- CRHMcode source location
- CRHMcode version or commit if available
- CRHM executable path if available
- build command and build logs if a build is attempted

Allowed actions:

- Check local CRHMcode source location.
- Check compiler or build environment.
- Try build commands only if the user explicitly authorizes.
- Save build logs under `logs/build/` or `logs/build_checks/`.

Forbidden actions:

- Do not modify CRHM source code unless explicitly instructed.
- Do not generate project-specific `.par`, `.obs`, or `.prj`.
- Do not proceed to station simulations.

---

## Task Type: Official Badlake Example Run

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `references/manuals/CRHMdoc-1.3.5r.pdf`
- `references/official_examples/Badlake.prj`
- `references/official_examples/Badlake73_76.obs`

Allowed actions:

- Copy official example files into `experiments/00_badlake_official/`.
- Run the copied example if the user authorizes.
- Save logs under `logs/runs/` or `logs/build_checks/`.
- Save outputs under `outputs/badlake/`.

Forbidden actions:

- Do not edit original files under `references/official_examples/`.
- Do not adapt Badlake into the project mainline.
- Do not infer project module settings from Badlake unless confirmed by project rules.

---

## Task Type: Tiny `.obs` Filter Compatibility Test

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/stage_parameter_details/netall_parameter_settings.md`
- `references/manuals/CRHMdoc-1.3.5r.pdf`

Purpose:

- Test the candidate humidity compatibility path defined by the confirmed project rules in the actual CRHMcode GUI / CLI version.
- Confirm whether the current `ea`-based forcing workflow is accepted by the installed CRHMcode version.

Allowed actions:

- Create only a tiny synthetic compatibility test under `experiments/01_tiny_obs_filter_test/`.
- Follow the CRHM manual, installed CRHMcode source / behavior, and confirmed project rule files exactly.
- Save run logs and observed errors.

Forbidden actions:

- Do not change the mainline forcing scheme without GPT-side review.
- Do not generate full-period `.obs`.
- Do not proceed to real station forcing preparation.

If the test fails, record the exact error in:

- `feedback_to_gpt/issues_for_review.md`

---

## Task Type: Single-Station Minimal CRHM Build

Read first:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `docs_rules/stage_parameter_details/static_parameter_matrix_closure.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`

Then read module-specific files only as needed:

- `docs_rules/stage_parameter_details/albedo_parameter_settings.md`
- `docs_rules/stage_parameter_details/netall_parameter_settings.md`
- `docs_rules/stage_parameter_details/pbsmSnobal_parameter_settings.md`
- `docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md`
- `docs_rules/stage_parameter_details/XG_parameter_settings.md`
- `docs_rules/stage_parameter_details/tsurface_parameter_settings.md`

Primary checks:

- The confirmed module cascade can be constructed.
- `XG#1` does not require `hru_tsf`.
- `XG#1` interface risks are identified.
- `SnobalCRHM` default-value requirements are identified.
- The `tsurface#2` output name is checked: `hru_tsfD` vs `hru_tsf_D`.
- `netall.netD -> tsurface#2` is checked.
- `XG#1.Zdt -> tsurface#2` is checked.
- `SnobalCRHM.z_s / rho / T_s / G -> tsurface#2` is checked.

Required reports if the task is executed:

- `logs/build_checks/minimal_construct_report.md`
- `logs/build_checks/exposed_parameters.csv`
- `logs/build_checks/exposed_outputs.csv`

Forbidden actions:

- Do not scale to multiple stations.
- Do not download full ERA5-Land.
- Do not generate full-site `.par`, `.obs`, or `.prj`.
- Do not introduce new modules to solve interface risks without GPT-side review.

---

## Task Type: Select 3-5 Representative Stations

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`

Selection should cover, if available:

- snow-rich cold site
- seasonal snow / thaw site
- warm or low-snow site
- mountain or high-slope site
- coastal or near-water site only if terrain masking can be tested safely

Required minimum station table columns:

- `station_id`
- `RUN_ID`
- `lon`
- `lat`

Optional columns may be retained but must not alter confirmed parameter rules unless explicitly approved.

---

## Task Type: Static Terrain Parameter Extraction

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`
- `docs_rules/coding_rules/terrain_coding_rules.md`

Allowed scope:

Only terrain-related static parameters:

- `hru_area`
- `basin_area`
- `hru_lat`
- `hru_elev`
- `hru_GSL`
- `hru_ASL`
- `obs_elev`
- `Time_Offset` if required by the confirmed shared-parameter workflow

Forbidden actions:

- Do not download global DEM locally.
- Do not implement ERA5-Land forcing download.
- Do not generate `.obs`, `.par`, or `.prj`.
- Do not create deep learning input files.

Expected small-sample outputs:

- `data/interim/terrain_parameters/` or `data_intermediate/terrain/`
- `logs/terrain/terrain_extraction_report.md`
- `logs/terrain/failed_stations.csv`

---

## Task Type: ERA5-Land Small-Sample Forcing Preparation

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `docs_rules/stage_parameter_details/netall_parameter_settings.md`
- `docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md`

Before large-scale ERA5-Land download, create or confirm:

- `docs_rules/stage_parameter_details/forcing_implementation_rules.md`

Allowed scope:

- Small sample only.
- One station or 3-5 stations only.
- Short test period or explicitly approved test years.

Minimum QC:

- contiguous hourly intervals
- full days only
- no missing data
- units match the confirmed CRHM forcing scheme
- `p` is `mm/int` per hourly interval
- `ea` is `kPa`
- `Qsi` and `Qli` are `W/m^2`
- time convention is documented

Forbidden actions:

- Do not download full 2017-2022 data for all stations.
- Do not use ERA5-Land `skin_temperature`.
- Do not use ERA5-Land `soil_temperature_level_*`.
- Do not replace `Qsi` and `Qli` with net radiation variables.
- Do not use independent raw `rh`.

Expected raw `.obs` columns remain:

- `t`
- `p`
- `u`
- `ea`
- `Qsi`
- `Qli`

---

## Task Type: 3-5 Station CRHM Input Generation

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `docs_rules/stage_parameter_details/static_parameter_matrix_closure.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`
- module-specific parameter files as needed
- `references/manuals/CRHMdoc-1.3.5r.pdf`
- official examples if using style references

Rules:

- Generate only 3-5 station `.obs`, `.par`, and `.prj` test files.
- `.obs` generation must strictly follow the CRHM manual, installed CRHMcode source / behavior, and confirmed project rules.
- `.par` generation must preserve exact CRHM parameter names.
- `.par` generation must use verified values for default-pending parameters.
- `.prj` generation must follow the confirmed module cascade.
- Official examples may be used as style references, not as blind text-substitution templates.
- `NHRU = 1`, `nlay = 4`, and `nobs = 1` unless a later confirmed rule changes this.
- Output paths and logs must be station-specific.

Forbidden actions:

- Do not generate all-site files.
- Do not invent missing parameter names.
- Do not invent a workaround for unresolved `soil_moist` / `soil_rechr`.
- Do not introduce new modules without GPT-side review.

---

## Task Type: 3-5 Station Run Diagnostics

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`
- `docs_rules/stage_parameter_details/static_parameter_matrix_closure.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`
- `docs_rules/stage_parameter_details/netall_parameter_settings.md`
- `docs_rules/stage_parameter_details/pbsmSnobal_parameter_settings.md`
- `docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md`
- `docs_rules/stage_parameter_details/XG_parameter_settings.md`
- `docs_rules/stage_parameter_details/tsurface_parameter_settings.md`

Read `albedo_parameter_settings.md` if diagnostics involve `Albedo`.

Key diagnostic variables include:

- `hru_tsf`
- `hru_tsfD`
- `hru_tsf_D`
- `hru_t`
- `hru_ea`
- `hru_u`
- `netD`
- `Albedo`
- `SWE`
- `z_s`
- `rho`
- `T_s`
- `G`
- `Zdt`
- `Zdt_last`
- `hru_drift`
- `hru_subl`
- `snowcover`
- `snow_store`
- `snowmelt_int`
- `SWE_tc`
- `SWE_density`

Potential issues must be written to:

- `feedback_to_gpt/issues_for_review.md`

Forbidden actions:

- Do not start full-site batch processing.
- Do not silently change module settings.
- Do not add new modules without review.

---

## Task Type: Pre-Batch Engineering Design

Read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/global_rules/ai_collaboration_rules.md`
- `docs_rules/stage_parameter_details/codex_implementation_entry_plan.md`

Also read diagnostic summaries from:

- `outputs/three_to_five_sites/`
- `feedback_to_gpt/confirmed_findings.md`
- `feedback_to_gpt/issues_for_review.md`

Allowed actions:

- Design logging.
- Design resumable execution.
- Design failure tracking.
- Design QA/QC.
- Design station-level manifests.
- Design retry rules.
- Design checksums and provenance metadata.
- Design batch configuration.

Forbidden actions:

- Do not launch all-site batch processing until the user explicitly confirms the 3-5 station results.

---

## Keyword-Based Local Rule Lookup

If the task mentions `.obs`, read:

- `docs_rules/stage_parameter_details/netall_parameter_settings.md`
- `references/manuals/CRHMdoc-1.3.5r.pdf`

If the task mentions `.par`, read:

- `docs_rules/stage_parameter_details/static_parameter_matrix_closure.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`

Then read only the module-specific parameter files needed for that `.par`.

If the task mentions `.prj`, read:

- `docs_rules/global_rules/current_status.md`
- `docs_rules/stage_parameter_details/static_parameter_matrix_closure.md`
- `references/official_examples/Badlake.prj`

If the task mentions terrain, DEM, GLO30, GEE, slope, aspect, or elevation, read:

- `docs_rules/coding_rules/terrain_coding_rules.md`
- `docs_rules/stage_parameter_details/shared_parameter_settings.md`

If the task mentions `albedo_Richard`, read:

- `docs_rules/stage_parameter_details/albedo_parameter_settings.md`

If the task mentions `netall`, `netD`, `Tday`, `EAday`, `RHday`, or humidity compatibility filters, read:

- `docs_rules/stage_parameter_details/netall_parameter_settings.md`

If the task mentions `pbsmSnobal`, `hru_drift`, or `hru_subl`, read:

- `docs_rules/stage_parameter_details/pbsmSnobal_parameter_settings.md`

If the task mentions `SnobalCRHM`, `SWE`, `z_s`, `rho`, `T_s`, `G`, `Qsi`, or `Qli`, read:

- `docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md`

If the task mentions `XG#1`, `Zdt`, `soil_moist`, `soil_rechr`, `soil_moist_max`, or `soil_rechr_max`, read:

- `docs_rules/stage_parameter_details/XG_parameter_settings.md`

If the task mentions `tsurface#2`, `hru_tsf`, `hru_tsfD`, `hru_tsf_D`, `W_a`, `W_b`, `W_c`, or `W_d`, read:

- `docs_rules/stage_parameter_details/tsurface_parameter_settings.md`

---

## Conflict Handling

If any conflict appears between:

- CRHM manual
- CRHMcode source or actual GUI / CLI behavior
- official examples
- project rule files
- generated output

then stop, do not patch silently, and record the issue in:

- `feedback_to_gpt/issues_for_review.md`

The issue record should include:

- date
- task name
- files read
- command or operation attempted
- expected behavior
- actual behavior
- error message
- affected CRHM module / variable / parameter
- recommended question for GPT review

---

## End-of-Task Report Template

At the end of every task, report:

- Task
- Files read
- Files created
- Files modified
- Commands run
- Outputs
- Tests/checks
- Issues recorded
- Next recommended step

Do not proceed to the next task automatically.
