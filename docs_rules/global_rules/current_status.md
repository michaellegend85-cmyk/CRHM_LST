# Current Status

## 1. Project Goal

CRHM Global LST Inversion Project.

The project goal is to build a reproducible CRHM workflow for estimating daily land surface temperature for global multi-site applications.

Target output:

- Daily `hru_tsf`.
- Prefer `hru_tsfD` or `hru_tsf_D` if exposed and stable in the installed CRHMcode version.
- If no stable daily output is available, compute daily mean LST from hourly `hru_tsf` during post-processing.

Each station is represented as one independent `0.1° × 0.1°` HRU, with station-specific CRHM project files, observation files, parameter files, outputs, and logs when later stages are reached.

The workflow must remain staged and must not jump directly to full-site batch processing.

## 2. Current Stage

Status: **Confirmed**

Current stage:

```text
Phase 0 — Workspace and Rule-File Setup
```

Phase 0 has completed the local workspace skeleton setup, rule-file and reference-file classification, target placement, and current-status backup-rule registration.

The project is ready for user review before entering Phase 1. Do not proceed to Phase 1 automatically.

## 3. Completed Nodes

Status: **Confirmed**

- The workspace root is `E:\AI_setting\CRHM_codex`.
- The required directory skeleton has been created and verified.
- Root `AGENTS.md` and `RULE_INDEX.md` are present.
- The required rule files have been copied into `docs_rules/` target folders.
- The required reference files have been copied into `references/` target folders.
- Root copies of the placed files were intentionally retained.
- `project_scope_and_boundaries.md` was removed by the user, and `RULE_INDEX.md` was updated accordingly.
- `README.md` is currently not present.
- `logs/current_status_backups/` has been created.
- A verbatim backup of the previous `docs_rules/global_rules/current_status.md` was created before this update.
- `AGENTS.md` now records the rule that substantial `current_status.md` updates require a prior verbatim backup under `logs/current_status_backups/`.

Latest backup made before this update:

```text
logs/current_status_backups/phase0_workspace_rule_file_setup__current_status__backup_20260518_2038.md
```

## 4. Confirmed Conclusions

Status: **Confirmed**

Required target files are now present at:

```text
docs_rules/global_rules/current_status.md
docs_rules/global_rules/ai_collaboration_rules.md
docs_rules/global_rules/stage_closure_protocol.md
docs_rules/stage_parameter_details/codex_implementation_entry_plan.md
docs_rules/stage_parameter_details/static_parameter_matrix_closure.md
docs_rules/stage_parameter_details/shared_parameter_settings.md
docs_rules/stage_parameter_details/albedo_parameter_settings.md
docs_rules/stage_parameter_details/netall_parameter_settings.md
docs_rules/stage_parameter_details/pbsmSnobal_parameter_settings.md
docs_rules/stage_parameter_details/SnobalCRHM_parameter_settings.md
docs_rules/stage_parameter_details/XG_parameter_settings.md
docs_rules/stage_parameter_details/tsurface_parameter_settings.md
docs_rules/coding_rules/terrain_coding_rules.md
references/manuals/CRHMdoc-1.3.5r.pdf
references/official_examples/Badlake.prj
references/official_examples/Badlake73_76.obs
```

Reference files under `references/` are original source materials and must remain read-only.

The confirmed mainline module cascade remains:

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

The confirmed raw `.obs` forcing columns remain:

```text
t
p
u
ea
Qsi
Qli
```

No `.par`, `.obs`, or `.prj` project files were generated during Phase 0.

## 5. Pending Issues

Status: **Pending**

- User review is required before entering Phase 1.
- Phase 1 must verify the local CRHMcode installation, source or executable location, version or commit if available, and official example availability.
- Official Badlake execution has not started.
- Tiny `.obs` / humidity filter compatibility testing has not started.
- Single-station minimal CRHM construction has not started.
- Static terrain extraction has not started.
- ERA5-Land small-sample forcing preparation has not started.
- 3-5 station diagnostics have not started.
- Full-site batch processing is not authorized.

## 6. Rejected Items

Status: **Rejected**

The following remain outside the current mainline unless the user explicitly changes the project rules:

- Do not use `frostdepth` in the current mainline.
- Do not add `Soil`, `SoilX`, macro modules, or extra forcing variables as silent interface workarounds.
- Do not add an independent raw `rh` data column.
- Do not use ERA5-Land `skin_temperature` as CRHM LST forcing input.
- Do not use ERA5-Land `soil_temperature_level_*` as CRHM LST forcing input.
- Do not use ERA5-Land net radiation fields to replace `Qsi` or `Qli`.
- Do not use ERA5-Land snowfall as a direct replacement for the confirmed CRHM `obs` rain/snow split.
- Do not create deep-learning input files in the current CRHM workflow stage.

## 7. Temporary Items

Status: **Temporary**

- Root copies of copied rule and reference files remain in place because the user requested that they not be deleted.
- These retained root copies are not a reason to bypass the target paths defined in `RULE_INDEX.md`.

No temporary test result or exploratory CRHM assumption has entered the confirmed mainline during this update.

## 8. Dependency Files

Status: **Confirmed**

Root control files:

```text
AGENTS.md
RULE_INDEX.md
```

Global rules:

```text
docs_rules/global_rules/current_status.md
docs_rules/global_rules/ai_collaboration_rules.md
docs_rules/global_rules/stage_closure_protocol.md
```

Stage and parameter detail rules:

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

Coding rules:

```text
docs_rules/coding_rules/terrain_coding_rules.md
```

Reference files:

```text
references/manuals/CRHMdoc-1.3.5r.pdf
references/official_examples/Badlake.prj
references/official_examples/Badlake73_76.obs
```

Status backups:

```text
logs/current_status_backups/
```

## 9. Next-Stage Entrance

Status: **Pending User Review**

Next stage:

```text
Phase 1 — CRHMcode Installation or Build Check
```

Phase 1 may begin only after the user reviews and confirms Phase 0 status.

Phase 1 must not generate formal `.par`, `.obs`, or `.prj` files, must not download ERA5-Land data, must not implement Google Earth Engine code, and must not start station simulations.

## 10. Short Restart Prompt

```text
Read AGENTS.md and RULE_INDEX.md first.

Current task: Review the latest docs_rules/global_rules/current_status.md for the CRHM Global LST Inversion Project.

Phase 0 workspace setup, rule-file/reference-file classification, file placement, and current_status backup-rule registration are complete.

Do not enter Phase 1 until the user explicitly confirms. Do not generate .par, .obs, or .prj files. Do not download ERA5-Land data. Do not implement Google Earth Engine code. Do not run CRHMcode. Do not start full-site batch processing.
```
