# Stage Closure Protocol

## 1\. Purpose

This file is a supplemental protocol for stage closure in the CRHM Global LST Inversion Project.

It defines what must be preserved when a research or implementation stage is closed and summarized into `current\_status.md` or related closure documents.

## 2\. Relationship to Root Rule Files

When this file is used inside the Codex workspace, apply the rule hierarchy below:

1. `AGENTS.md` defines repository-wide behavior, stage-status documentation principles, implementation restrictions, response language, and end-of-task reporting.
2. `RULE\_INDEX.md` defines which files to read for a `Stage Closure` or `current\_status.md` update task.
3. This file only defines the stage-closure content logic and evidence-preservation requirements.

If this file conflicts with `AGENTS.md` or `RULE\_INDEX.md`, stop and ask for GPT-side review rather than silently merging the rules.

## 3\. Trigger Condition

Use this protocol only when the user explicitly indicates that a stage, module block, parameter block, or major workflow block should be closed, summarized, or converted into a status file.

Typical trigger phrases include:

* “该部分已确认”
* “这一阶段可以结束”
* “这个板块确认无误”
* “请总结当前阶段”
* “更新 `current\_status.md`”
* any equivalent instruction that clearly means the current stage should be summarized and frozen for continuity

Do not treat ordinary discussion, temporary exploration, debugging attempts, or unconfirmed suggestions as a stage closure.

## 4\. Closure Scope

For each closure task, determine the exact scope before writing:

* whole project stage
* module-specific parameter block
* shared-parameter block
* forcing-data block
* Codex implementation-preparation block
* diagnostic or test block

If the scope is ambiguous, ask the user before editing or generating a closure document.

## 5\. Evidence and Retrieval Requirements

A closure summary must be grounded in accessible evidence.

Use the files required by `RULE\_INDEX.md` for the current task type, plus only the stage-specific or module-specific detail files needed for the block being summarized.

When summarizing, explicitly preserve the distinction between:

* what was confirmed by the user
* what remains pending or implementation-dependent
* what was rejected
* what was only temporary or exploratory
* what evidence or file each major conclusion depends on

If relevant history or required source files are not accessible, state that limitation inside the closure output instead of filling the gap by inference.

## 6\. `current\_status.md` Boundary

`current\_status.md` should remain a concise continuity file.

It should identify the current project position, confirmed nodes, pending issues, rejected items, dependencies, next-stage entrance.

Detailed parameter values, formulas, file-format procedures, diagnostics, implementation logs, or long risk tables should be placed in the appropriate detail file under:

* `docs\_rules/stage\_parameter\_details/`
* `docs\_rules/coding\_rules/`
* `feedback\_to\_gpt/`
* `logs/`

Do not duplicate large detail-file content inside `current\_status.md`.

## 7\. Detail-File Boundary

When a closure task produces detailed rules, place them in a separate file that matches the content type:

* module or parameter rules: `docs\_rules/stage\_parameter\_details/`
* coding or extraction rules: `docs\_rules/coding\_rules/`
* implementation findings requiring GPT review: `feedback\_to\_gpt/`
* run/build/test evidence: `logs/`

A detail file may contain exact parameter names, units, values, calculation procedures, implementation cautions, diagnostic variables, and known risks.

Do not write CRHM scientific or interface decisions into a detail file as confirmed unless the user has explicitly confirmed them.

## 8\. Mainline Protection

Temporary tests, local debugging workarounds, exploratory comparisons, or convenience assumptions must not enter the confirmed mainline.

They may be documented only as `Temporary` or as an issue for GPT-side review.

If actual CRHMcode behavior conflicts with the manual, official examples, or confirmed rule files, record the conflict for GPT-side review and do not patch the scheme silently.

## 9\. Closure Output Checklist

A closure output should, where applicable, cover:

* project or block name
* closure scope
* completed work
* confirmed conclusions
* pending issues
* rejected items
* temporary or exploratory items not entering the mainline
* dependency files and evidence base
* unresolved risks
* next-stage entrance
* short restart prompt
* retrieval scope and inaccessible-history note, if any

The checklist is a content guide, not permission to make `current\_status.md` verbose. Use detail files for long content.

## 10\. Feedback Tracking Rule

Before a closure task is considered complete, update the feedback tracking files when they have substantive content:

* Append confirmed conclusions, completed nodes, and stable findings to `feedback\_to\_gpt/confirmed\_findings.md`.
* Rewrite `feedback\_to\_gpt/next\_questions.md` when a stage is successfully closed, when preparing to enter the next stage, or when temporarily closing work for later continuation.
* Treat `next\_questions.md` as the current handoff question list, not as an append-only history file. It should keep only the latest-stage pending questions, next-stage decisions, restart questions, and new-conversation handoff items.
* Record blockers, unresolved conflicts, or questions requiring GPT-side review in `feedback\_to\_gpt/issues\_for\_review.md`.
* Record rejected approaches, failed trials, abandoned workarounds, or exploratory tests that must not enter the mainline in `feedback\_to\_gpt/rejected\_or\_failed\_trials.md`.
* If an item both failed and still requires future review, record the failed or rejected trial in `rejected\_or\_failed\_trials.md` and the forward-looking review question in `issues\_for\_review.md`.
* Do not create empty placeholder feedback files unless the user explicitly requests placeholders.

## 11\. Post-Closure Rule

After a closure file or `current\_status.md` is generated or updated:

* do not automatically proceed to the next stage
* wait for user confirmation
* if the user finds the closure inaccurate, revise only the affected part unless the user requests a broader rewrite
