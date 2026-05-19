# AGENTS.md

## Project Identity

This repository supports the CRHM Global LST Inversion Project.

The project goal is to build a reproducible CRHM workflow for estimating daily land surface temperature for global multi-site applications.

The target CRHM output is `hru_tsf` at daily scale. Use `hru_tsfD` or `hru_tsf_D` if exposed by the installed CRHMcode version. If the daily variable is unavailable or unstable, compute daily mean LST from hourly `hru_tsf` during post-processing.

Each station is represented as one independent `0.1° × 0.1°` HRU.

Each station should eventually have its own CRHM project, observation file, parameter file, output files, and logs.

The workflow must be scalable to 2000+ stations, but implementation must proceed in stages.

Do not jump directly to full-site batch processing.

Deep learning is downstream background only. Do not discuss or implement deep learning model structure, training, tuning, or input construction unless explicitly instructed by the user.

---

## Mandatory Workflow

The implementation order is:

1. Prepare the local engineering workspace.
2. Verify CRHMcode installation and official examples.
3. Test a tiny `.obs` / filter example.
4. Build one single-station minimal CRHM case.
5. Prepare and run 3-5 representative stations.
6. Only after successful diagnostics, design and execute full-site batch processing.

Do not skip the small-test stages.

Do not proceed to the next stage automatically.

---

## Mandatory Reading Rule

Before starting any task:

1. Read this `AGENTS.md`.
2. Read `RULE_INDEX.md`.
3. Read only the rule files required for the current task.
4. Do not read all parameter-setting files by default.

If the task scope is unclear, stop and ask the user before editing files or running commands.

---

 ## Response Language Rule

For all normal explanations, progress reports, task summaries, questions, and user-facing reasoning, respond in Simplified Chinese.

Keep the following content in its original form and do not force-translate it into Chinese:

- CRHM module names, variable names, parameter names, and file-format keywords
- file paths, filenames, directory names, commands, code, configuration keys, and logs
- generated code files
- generated rule files, including `AGENTS.md`, `RULE_INDEX.md`, and files under `docs_rules/`
- quoted source text, error messages, terminal output, and CRHMcode output

When generating or editing rule files, code files, configuration files, shell commands, or logs, use the language and syntax appropriate for those files.

When explaining those files to the user, use Simplified Chinese.

## Rule File Layout

Use the current repository layout:

- `docs_rules/global_rules/`
- `docs_rules/stage_parameter_details/`
- `docs_rules/coding_rules/`
- `references/manuals/`
- `references/official_examples/`

Global rules define project status, boundaries, and collaboration rules.

Stage parameter details define confirmed or tentative CRHM module and parameter settings.

Coding rules define implementation-specific rules.

Reference files are original source materials. Do not edit files under `references/`.

---

## Source Priority

For CRHM module names, variable names, parameter names, units, file structures, and variation names, use the following source priority:

1. `references/manuals/CRHMdoc-1.3.5r.pdf`
2. Official examples in `references/official_examples/`
3. Confirmed project rule files in `docs_rules/`
4. User instructions in the current task

Do not invent approximate CRHM names.

Do not silently rename CRHM variables or parameters.

If the manual, CRHMcode source, official examples, confirmed rule files, or observed CRHMcode behavior conflict, stop and record the issue in:

- `feedback_to_gpt/issues_for_review.md`

Do not make an unconfirmed scientific or CRHM-design decision.

---

## Confirmed Mainline Module Cascade

The confirmed mainline CRHM module cascade is:

- `basin`
- `obs`
- `global`
- `calcsun#1`
- `intcp`
- `albedo_Richard`
- `netall`
- `pbsmSnobal`
- `SnobalCRHM`
- `XG#1`
- `tsurface#2`

Do not add, remove, rename, or replace modules unless explicitly instructed by the user after GPT-side review.

Do not use `frostdepth` in the current mainline.

Do not add `Soil`, `SoilX`, macro modules, or extra forcing variables to solve an interface issue unless the issue has been returned to GPT-side review and explicitly confirmed by the user.

---

## Confirmed Mainline Forcing Scope

The current `.obs` raw forcing columns are:

- `t`
- `p`
- `u`
- `ea`
- `Qsi`
- `Qli`

Any `.obs` file construction or compatibility test must strictly follow `CRHMdoc-1.3.5r.pdf`, the installed CRHMcode source / behavior, and the confirmed project rule files.

Do not add an independent raw `rh` data column unless the user explicitly changes the mainline.

Do not use ERA5-Land `skin_temperature` as CRHM LST forcing input.

Do not use ERA5-Land `soil_temperature_level_*` as CRHM LST forcing input.

Do not use ERA5-Land net radiation fields to replace `Qsi` or `Qli`.

Do not use ERA5-Land snowfall as a direct replacement for the confirmed CRHM `obs` rain/snow split.

---

## Current Implementation Restrictions

Unless explicitly instructed by the user:

- Do not generate formal `.par` files.
- Do not generate formal `.obs` files.
- Do not generate formal `.prj` files.
- Do not download full ERA5-Land data.
- Do not implement Google Earth Engine code.
- Do not run full-site batch processing.
- Do not create deep-learning input files.

---

## Stage Status and Documentation Rule

If the user asks to generate, update, or close a stage with `current_status.md`, do the following:

Whenever `docs_rules/global_rules/current_status.md` is generated or substantially updated, the previous version must first be copied verbatim into `logs/current_status_backups/`. The backup filename must include a clear stage prefix and timestamp, for example `phase0_workspace_rule_file_setup__current_status__backup_YYYYMMDD_HHMM.md`. The backup must be created before overwriting `current_status.md`. Old backups must not be deleted automatically.

1. Summarize all confirmed and completed information relevant to the current stage.
2. Keep `current_status.md` concise.
3. Use `current_status.md` only for:
   - project goal
   - current stage
   - completed nodes
   - confirmed conclusions
   - pending issues
   - rejected items
   - dependency files
   - next-stage entrance
   - short restart prompt
4. Do not place detailed parameter values, calculation procedures, long implementation notes, or full diagnostic tables into `current_status.md`.
5. Write or update detailed constraint files separately under:
   - `docs_rules/stage_parameter_details/`
   - `docs_rules/coding_rules/`
6. Classify information as:
   - Confirmed
   - Pending
   - Rejected
   - Temporary
7. Temporary tests or exploratory assumptions must not enter the mainline unless explicitly confirmed by the user.
8. After generating or updating `current_status.md`, do not automatically proceed to the next stage.
9. When the user confirms that a stage, module block, parameter block, diagnostic block, or major workflow block is closed, update `feedback_to_gpt/confirmed_findings.md` with the confirmed conclusions and completed findings that are useful for future continuity.
10. When a stage is successfully closed, when preparing to enter the next stage, or when temporarily closing work for continuation later, rewrite `feedback_to_gpt/next_questions.md` as the current handoff question list. This file is not an append-only history file; it should keep only the latest-stage pending questions, next-stage decisions, and new-conversation handoff items.

---

## Engineering Requirements

All project code should be modular, reusable, testable, and suitable for future batch operation.

Use Python unless the task explicitly concerns CRHMcode source/build behavior.

Prefer modular functions over long scripts.

Use `pathlib.Path` for path handling.

Use logging instead of `print` for production workflow code.

Never hard-code station-specific absolute paths.

Do not assume all stations have complete time series.

Avoid loading global-scale NetCDF files entirely into memory.

Every batch-oriented step must support:

- success log
- failure log
- checkpoint or resumable marker
- station-level failure tracking

Every experiment directory should preserve:

- `input_manifest.md`
- `run_log.md`
- `result_summary.md`
- `known_issues.md`

If a new function is added, add or update a minimal test using small synthetic or example data when practical.

Do not overwrite original reference files.

Do not delete existing files unless explicitly instructed.

Do not modify files outside the current project workspace.

---

## Feedback-to-GPT Rule

If an issue affects the confirmed scientific scheme or CRHM scheme, record it in:

- `feedback_to_gpt/issues_for_review.md`

When a task creates blockers, unresolved conflicts, unresolved decisions, or review items that must continue in a new conversation, record them in `feedback_to_gpt/issues_for_review.md` before ending the task. When the task is successfully closed, handed off to the next stage, or temporarily closed for later continuation, rewrite `feedback_to_gpt/next_questions.md` with the latest current-stage or next-stage questions; do not wait for a failure before updating it.

When a task produces rejected approaches, failed trials, abandoned workarounds, or exploratory tests that should not enter the mainline, record them in `feedback_to_gpt/rejected_or_failed_trials.md`. If the same item also requires GPT-side review or follow-up in a new conversation, also record the review question in `feedback_to_gpt/issues_for_review.md`.

When a task confirms stable findings that should carry forward, record them in `feedback_to_gpt/confirmed_findings.md`.

Issues that must be returned to GPT-side review include:

- model construct fails
- the actual CRHMcode behavior conflicts with the manual or confirmed rule files
- `XG#1` unexpectedly requires `hru_tsf`
- `XG#1` requires unresolved `soil_moist` or `soil_rechr`
- `soil_moist_max` / `soil_rechr_max` interface differs from the confirmed rule files
- the candidate humidity compatibility path fails in the actual CRHMcode version
- `SnobalCRHM` exposes unexpected required parameters
- `hru_tsfD` and `hru_tsf_D` naming differs from expectations
- `netall.netD` does not connect to `tsurface#2`
- `XG#1.Zdt` does not connect to `tsurface#2`
- `SnobalCRHM.z_s`, `rho`, `T_s`, or `G` do not connect to `tsurface#2`
- `hru_tsf` is constant, NaN, explosive, or physically implausible
- `netD` solar phase is wrong relative to local solar time
- `hru_drift` or `hru_subl` are non-zero under inhibited settings without explanation
- `hru_tsfD` / `hru_tsf_D` disagrees with hourly `hru_tsf` daily averaging beyond expected tolerance

Do not silently patch these issues.

---

## End-of-Task Report

At the end of every task, report:

- Task completed
- Files read
- Files created
- Files modified
- Commands run
- Outputs produced
- Tests/checks passed or failed
- Issues recorded in `feedback_to_gpt/`
- Recommended next step

Do not automatically start the next task.
