# Confirmed Findings

## 2026-05-18 - Phase 0 Workspace and Rule-File Setup

Status: Confirmed

- Workspace root is `E:\AI_setting\CRHM_codex`.
- Phase 0 directory skeleton has been created and verified.
- Root control files are present:
  - `AGENTS.md`
  - `RULE_INDEX.md`
- Rule files have been placed under:
  - `docs_rules/global_rules/`
  - `docs_rules/stage_parameter_details/`
  - `docs_rules/coding_rules/`
- Reference files have been placed under:
  - `references/manuals/`
  - `references/official_examples/`
- Reference files must remain read-only.
- `project_scope_and_boundaries.md` was intentionally removed by the user, and `RULE_INDEX.md` has been updated accordingly.
- `README.md` is not currently present and is not required for Phase 0 completion.
- `docs_rules/global_rules/current_status.md` substantial updates now require a prior verbatim backup under `logs/current_status_backups/`.
- No formal `.par`, `.obs`, or `.prj` project files were generated during Phase 0.
- No ERA5-Land data were downloaded.
- CRHMcode was not run.

## 2026-05-18 - Feedback Tracking Rule Registration

Status: Confirmed

- `AGENTS.md` now requires closure tasks to update `feedback_to_gpt/confirmed_findings.md` with confirmed conclusions and completed findings.
- `AGENTS.md` now requires successful stage closure, next-stage handoff, or temporary closure tasks to rewrite `feedback_to_gpt/next_questions.md` as the latest handoff question list.
- `feedback_to_gpt/next_questions.md` is not an append-only history file; it should keep only the latest-stage pending questions, next-stage decisions, and new-conversation handoff items.
- `AGENTS.md` now requires unresolved review items that must continue in a new conversation to be recorded in `feedback_to_gpt/issues_for_review.md`.
- `AGENTS.md` now requires rejected approaches, failed trials, abandoned workarounds, or exploratory tests that must not enter the mainline to be recorded in `feedback_to_gpt/rejected_or_failed_trials.md`.
- `docs_rules/global_rules/stage_closure_protocol.md` now mirrors the same feedback tracking requirements for stage-closure tasks.

## 2026-05-19 - Local Git Repository Setup

Status: Confirmed

- System-level `git` was not available in PowerShell.
- Package managers `winget`, `choco`, and `scoop` were not available.
- Git was installed as official `PortableGit` under `tools/PortableGit/` inside the workspace instead of the Windows default install location.
- The downloaded `PortableGit-2.54.0-64-bit.7z.exe` archive matched the published SHA-256 hash from the Git for Windows release page.
- The local repository was initialized at `E:\AI_setting\CRHM_codex` with branch `main`.
- `.gitignore` excludes `tools/PortableGit/` and `tools/installers/`, so the local Git runtime and installer archive should not be committed.
