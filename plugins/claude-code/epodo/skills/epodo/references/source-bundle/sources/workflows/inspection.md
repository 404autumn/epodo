# Inspection — shared discipline

Shared by three separately selectable modes. This file is not an operation by itself; load it with exactly one mode file (or each explicitly requested mode).
**Read with:** `OPERATING_MODEL.md` and the selected mode file.

## 1. Modes and boundaries

| Mode | File | Effects |
|---|---|---|
| **Document Inspection (DI)** — quality and execution meaning of a document and its connected documents | `inspection-document.md` | Read-only. Returns findings, a verdict and any Frozen Update Scope. |
| **Pre-test Code Inspection** — explicitly requested deep, adversarial examination of code before live/manual testing | `inspection-pretest.md` | May make authorized minimum repairs of proven defects and authorized test improvements. Never starts live testing. |
| **Mid-project Audit** — cumulative comparison of implementation and validation against the active contract and goal | `inspection-audit.md` | Report-only; at most one authorized new report file. |

**Must:** a request for one mode neither grants the effects of nor triggers another. Findings are not permission to change anything. DI and audit never start a repair or a successor operation; a pre-test result never starts live testing. Pre-test inspection is never an automatic consequence of review, bug fixing, finishing implementation, testing or a CI failure.

When the request does not make the purpose clear, offer the three modes in plain language and ask only for the missing scope; do not infer a whole-project audit or a live test from a bare request.

## 2. Common discipline

**Baseline.** Establish the selected project (if bound), authorized scope, objective, baseline and authoritative owners (OM §2–3): branch/HEAD, designated revision or release/build identity, or canonical root and file evidence for folders. An unbound document-only review may use the supplied complete text and its declared role, without inventing a repository; report project-specific readiness as unresolved. Pre-test and audit still require real implementation evidence. A prior report, agent claim, Handoff or candidate does not establish current state. If the project has its own inspection specialization, read it completely; its scope, order and acceptance take precedence over this guidance. Do not create a design document just to enter inspection.

**Scope.** Inspect the requested targets and their affected dependencies, consumers, authority and risks. Keep still-valid accepted evidence; reopen only for a changed source or contract, drift, conflicting evidence, a newly exposed interaction, invalid evidence or a requested independent check. No repository census every session. Close existing evidence (OM §2.3) before claiming a contract gap or asking for a human decision; an inaccessible source is a limitation, not proof of a defect.

**Findings.** Investigate evidence, not a quota of findings. Length, style, prettier abstractions, more tests, unused future options or a past incident are not defects by themselves. For each material finding give: exact location and revision; the evidence; the applicable contract/owner; the concrete failure or execution impact; affected scope; disposition; and the smallest justified correction. Distinguish confirmed violation, plausible improvement, missing evidence and an unresolved authority or semantic choice. One root cause is one finding. Rate severity against the goal and current mandatory acceptance. "No finding" is a normal successful result.

**Simplification lens.** In documents and code, look for ambiguity, unclear ownership, inputs/outputs, currentness, authority, failure/stop semantics, scope, validation and acceptance — and for unnecessary stages, states, branches, repeated equivalent checks, duplicated authority, surviving obsolete contracts, speculative abstractions and accumulated incident-specific fallbacks or gates. Prefer, in order: delete, consolidate, correct the existing owner or move responsibility, reuse an existing mechanism, then the minimum justified addition. Keep required protections, permissions, consent for irreversible actions, real proof and genuinely distinct acceptance — two checks on the same artifact may prove different things. Do not turn every judgment into a mandatory machine rule.
