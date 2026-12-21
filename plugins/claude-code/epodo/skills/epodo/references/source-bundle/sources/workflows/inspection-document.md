# Document Inspection (DI)

**Use when:** the user (or an authorized calling operation) asks to inspect the quality, consistency or completeness of a document such as a Blueprint, technical contract, instruction file or workflow.
**Read with:** `OPERATING_MODEL.md`, `inspection.md`.
**Goal:** evidence-based findings and a verdict; if changes are warranted, an exact Frozen Update Scope.
**Must — read-only:** no file, branch, commit, PR, merge, configuration, code, schema or test changes; no formatting fixes, report file or immediate repair.

## 1. The target

Confirm each target, its role (active or non-authoritative), stable identity (path, version/blob or equivalent), baseline and relevant caller/consumer relationships. A proposed replacement is a candidate, not authority. For a contract headed for first materialization, verify the complete candidate and the actual before-state (absence for a new path; current content, role and authority for an existing file, including adding a first technical contract to an existing product-intent source). Never invent a Git revision for a folder. For unbound review, identify the supplied text and declared role and keep project readiness unresolved; a missing repository does not block reviewing the document's meaning.

Read each target completely and keep its findings separate. Order the work by real dependencies; independent targets need not be serial. For a replacement contract, read the complete candidate and separately inspect the active contract as authority and comparison baseline. In a combined document, assess product and technical meanings separately without requiring another file. Check cross-document consistency after the individual inspections, limited to materially connected sources.

## 2. Quality axes

Inspect each target on all of these, without inventing problems:
- **Interpretation:** materially competing readings; ambiguous conditions, entries, exceptions or stops; what the model cannot decide alone. Keep warranted judgment; demand concrete criteria only where ambiguity changes execution.
- **Execution simplicity and gate density:** unnecessary dependencies, stages, branches, approvals, recovery flows, or mandatory repeated reads/research/validation without an invalidating change or distinct acceptance — while checking whether a "redundant" recheck actually proves something different.
- **Text efficiency and ownership:** irrelevant background or examples, rules repeated across entry/body/return, scattered or conflicting responsibilities, another document redefining an existing owner.
- **Simplification:** deletion, consolidation, correcting an existing contract, moving an owner or reuse before any new schema, state, validator, workflow or rule.
- **Model executability:** clear originals, authority, scope, dependency order, user-owned decisions, evidence, continuation, stop and completion criteria. Favor reliable execution over ornamental exposition. Can a fresh reader follow standing instructions to current details, recognize the limits of historical records and distinguish decisions from proposals without prior chat history?
- **Strength and latitude:** hard boundaries, required results and evidence, open methods and recommendations are distinguishable in the text; each obligation is stated at its real strength; a prescribed method, sequence or tool has a real dependency, protection or acceptance reason; the text fits its reader and role (OM §6.4). Do not demand a style, and keep precise legal, security, permission and technical terms.

**Product intent:** check recognizable outcome, experience, scope, constraints and observable success criteria; do not demand implementation detail. **Technical contracts:** check minimum sufficient coverage against the product intent by meaning, not headings — purpose/scope/non-scope, authority/owners, component boundaries, state/data, execution and integrations, failure/recovery/security/permissions, validation/acceptance, change/deferral/non-goals, necessary dependencies (not a work order) and invariants/safeguards. Detect duplicate or competing old/new meaning, internal details promoted to canonical contract, ambiguous scope and second authorities. Do only the minimum repository checks needed to judge a specific finding (referenced path, owner, validation entry, obvious drift) — not a code audit. Missing repository evidence means NEEDS_EVIDENCE, not a speculative defect.

**Connected documents:** verify upstream outputs against downstream inputs, caller/callee requirements, verdict meanings, stops and scope, surviving obsolete contracts and duplicate owners. Unrelated documents need not share a format. For an explicit cross-project comparison, inspect each target independently first; recurrence alone does not justify standardization.

## 3. Verdict and Frozen Update Scope

A finding is **CHANGE_READY** only when its evidence, execution impact and smallest viable change are established and no open decision or evidence affects its correctness; otherwise it is NEEDS_EVIDENCE or NEEDS_DECISION. Keep clear, correct contracts and explain material no-change. Never force a rewrite or cosmetic cleanup because an inspection happened.

Verdicts:
- **NO_CHANGE** — nothing material to change.
- **UPDATE_READY** — one or more independently safe CHANGE_READY findings; independent blocked findings may be listed separately.
- **BLOCKED_NEEDS_EVIDENCE / BLOCKED_NEEDS_DECISION** — required proof or an authorized choice prevents a responsible ready scope.

For UPDATE_READY, freeze only the ready findings as the **Frozen Update Scope**: exact target path, candidate/active baseline, owner, exact change meaning, evidence and smallest correction, explicitly excluding unresolved or unrelated improvements. A materially changed baseline later requires reconciliation, not expansion.

## Return and stop

Return the baseline and role, material findings with evidence, the verdict, any Frozen Update Scope, and no-change targets. Then stop in every verdict. Readiness grants no write permission, design approval or authority to start `authoritative-update.md`; that requires the caller's own authority.
