# Mid-project Audit — cumulative contract alignment

**Use when:** the user asks whether the work so far actually matches the contract and goal, where the real Verified Frontier is, or whether a next stage can proceed.
**Read with:** `OPERATING_MODEL.md`, `inspection.md`.
**Goal:** a cumulative, evidence-based assessment of an audited range and a next-step verdict.
**Must — report-only:** no changes to code, tests, schema, config, contracts or runtime; no repairs; no starting the next stage. The only possible write is one new authorized report file (§5).

## 1. Effective baseline and incremental coverage

Questions to answer for the specified range: are earlier completion claims supported; did unauthorized meaning, owners or mandatory behavior appear; did unnecessary materialization, fallbacks or semantic corruption creep in; where is the actual Verified Frontier; can an evidenced next stage proceed? Never invent a next stage, requirement or completion from the audit range.

**Effective baseline** = the confirmed product intent + the designated active technical contracts + valid, currently applicable, scoped approved exceptions (subject to OM §2.2). If a transition is partial or unaccepted, keep active-source facts and the last accepted contract separate and report affected acceptance as unresolved rather than PASS against either; assess independent scope normally.

Separate the semantic owner from the decision/approval authority. Read the rules, any owner registry, decisions/exceptions and approval evidence; verify the approver's authority, exact scope, current applicability and superseding decisions. An agent's opinion, existing code or a report claiming approval is not approval.
- **Approved permanent evolution not yet written into the contract:** evidence of authorized direction, not an active replacement. Keep approval, implementation/validation and pending sync separate; it is neither an active-baseline PASS nor automatically a defect.
- **Temporary exception:** applies only within its approved scope; keep its real expiry/review/exit conditions. Do not invent expiry or invalidate it for missing optional fields unless governance requires them. It is not permanent adoption.

Use the exact audited branch/commit, tag/build or file baseline, active contract and rules, implementation, schema/config, tests/fixtures, CI/validation and authorized exceptions. A past Handoff or audit PASS is not current evidence. Recover the latest valid previous audit (baseline, range, frontier) where available and compare. Inspect new or changed work and earlier accepted units actually affected (owner, inputs/outputs, invariants, dependencies, contract/exception, integration, validation). Keep still-valid unaffected coverage and label it inherited versus freshly inspected. If history or applicability cannot be recovered reliably, re-audit only what is needed for a credible cumulative picture. On drift or context loss, re-anchor: requirement → owner → implementation → validation.

## 2. Units and deviations

For each selected unit, identify the required outcome/behavior, technical owner, invariants and completion/validation under the effective baseline. Separate a product-intent gap, a technical-contract gap and a permissible implementation variation — a different valid path is not a defect. Trace real implementation and integration, distinguishing runtime behavior, internal versus canonical/user-facing meaning, schema/config and test-only artifacts. A file, type, schema or test existing does not prove fulfillment. Verify required tests/CI/external evidence at the correct identity; reuse matching prior evidence while integration still supports it. Assess **PASS, FAIL, NOT PROVEN or N/A** per unit, with evidence and downstream impact.

Classify real deviations:
- **Conforming variation** — required behavior, authority and invariants preserved; not a defect.
- **Approved permanent evolution** — valid decision with affected implementation/validation; report any incomplete contract sync separately.
- **Approved temporary exception** — within its scope; no automatic permanent sync.
- **REVIEW REQUIRED** — after evidence closure, approval or applicability remains unresolved.
- **DEFECT** — mandatory baseline violation without valid approval.
- **ARCHITECTURE/SPEC GAP** — a missing or wrong design requirement, assumption, owner or contract needed by the objective. Do not design its solution here.

Report an **authoritative sync requirement** when a valid permanent evolution is implemented/validated but the contract does not yet reflect it: target, decision evidence, affected implementation, downstream impact, and whether it blocks the current dependency. A confirmed but unimplemented decision is a different state.

## 3. Cross-cutting checks

Within the range, verify representative integrated paths and cross-unit meaning:
- **Scope and necessity:** speculative features, fields, providers, validators or abstractions; internal/debug/source identity promoted to canonical or user-facing; duplicate representations; deferred work made mandatory or needed work wrongly deferred.
- **Ownership and semantics:** duplicate or parallel authority; schema/config/code/contract disagreement; source-specific meaning becoming a cross-domain contract; unauthorized required behavior; removed invariants.
- **Failure:** hidden or unauthorized fallbacks; unavailable/malformed/ambiguous input silently turned into other meaning; conflated data/source/provider/transport/implementation failures; obsolete incident-specific gates.
- **Time, state and provenance (where applicable):** timestamp/revision semantics; observation vs publication vs retrieval vs processing time; historical vs current identity; versions and periods; point-in-time reproducibility; lineage through transformations; factual vs generated claims.
- **Quality and uncertainty (where applicable):** missing/partial/malformed/warning status; heuristic confidence vs certainty; blocking useful results unjustifiably or presenting unreliable output as complete; a second quality owner.
- **Validation integrity:** required independent checks on the exact candidate; local/agent/unit PASS not presented as broader acceptance; contradictory reports; unjustified repeated validation; inherited vs fresh evidence.
- **Structural drift:** ambiguous entries or contracts, excess gates/states/branches, redundant owners, accumulated compensations, review or repair becoming the objective (`inspection.md` §2).

A material finding needs current evidence of a contract or representative-path failure, conflicting authority, semantic/state/provenance corruption, unjustified mandatory materialization or unsupported completion. Name the root-cause type (implementation, instructions/transport, source/provider, data quality, design assumption, evaluation artifact, unnecessary materialization, duplicate owner), scoped impact, severity and minimum correction direction. Classify unresolved evidence or approval honestly. No cosmetic, speculative or irrelevant future-optimization findings.

## 4. Report and next-step verdict

State the audited state, prior valid baseline and frontier, effective authority and exceptions; per-unit status (rechecked vs inherited), deviations and evidence; findings and scope, blocking vs non-blocking for a real next dependency; unresolved approvals; sync requirements and design gaps; and the Verified Frontier against the goal.

If a next stage is specified or established by the goal and evidence, assess it: **PROCEED** only if no blocking defect, design gap, required acceptance or review affects its contract; otherwise **FIX FIRST**, **CONTRACT/DESIGN CHANGE FIRST**, **USER DECISION REQUIRED** or **BLOCKED**, with the exact prerequisite. A non-blocking open review can coexist with PROCEED only if it demonstrably cannot affect that stage. If no next stage is established and the goal is not proven complete, say the verdict is not applicable. **MISSION COMPLETE** requires acceptance of every dependency of the original goal, not just the audited range. PROCEED is a recommendation, not execution.

Use the project's report format if it has one; otherwise concise Markdown with baseline, executive verdict, cumulative status, frontier, next-step assessment and findings.

## 5. Saving the report, return and stop

Respect "don't save". Otherwise use the user-specified path, an existing audit archive, or `docs/audits/` only if the project already has `docs/` and no competing archive; do not create unrelated structure. Choosing a path is not authorization. Only with permission, after inspection is complete, write **one new report** (earlier reports untouched; no index, README or manifest updates), named with date, range and audited identity, and read it back. The report's own commit is not a new audited baseline. It remains non-authoritative historical evidence.

If saved, return concise findings, frontier, blockers, sync/gap status, verdict and the saved path without reprinting the report. If not saved, return the complete report and the reason. Stop in every verdict; do not choose or run the repair or next workflow.
