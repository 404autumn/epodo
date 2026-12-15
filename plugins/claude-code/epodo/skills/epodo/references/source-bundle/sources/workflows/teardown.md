# Full Architecture Teardown — reconstructing a reference product

**Use when:** a product-wide external foundation (BASE) or a complete product-wide REFERENCE claim is being considered (`research.md` §4), or the user explicitly asks for a full or stage-specific teardown.
**Read with:** `OPERATING_MODEL.md`.
**Goal:** an evidence-based reconstruction of what an existing product actually does — what users operate, which real paths handle their actions, who owns decisions and state, what is persisted, what is actually sent to runtimes or providers, and how failures are detected and recovered — with enough breadth and depth for honest reuse evaluation.
**Must — analytical and read-only:** never change the analyzed product or the target project (source, branches, commits, PRs, settings, data, contracts); no fixes, no product ranking, no BASE selection, no adoption. Saving the report or running controlled observations needs its own authorized scope and must not mutate either product. No installs, paid services or destructive tests by inference.

A bounded mechanism investigation or ordinary decision research (OM §5.1) is not a teardown. `research.md` §4 decides whether product-wide qualification is required; an ordinary dependency does not need a teardown just because code is reused, and a product-wide inheritance cannot avoid one by relabeling.

## 0. Stages and admission

| Stage | Purpose | Admission | Ready result |
|---|---|---|---|
| 1 Precheck (§3) | Identity, evidence, surfaces, frozen coverage anchor | Teardown selected | `READY_FOR_STAGE_2` or `BLOCKED_BY_MISSING_PRIMARY_EVIDENCE` |
| 2 Deep reconstruction (§4) | Mechanisms, paths, reuse boundary | A ready Stage 1 result for the same identity | `READY_FOR_FINAL_AUDIT` or the exact unresolved boundary |
| 3 Final audit (§5) | Reconcile against originals, final coverage, verdict | Stage 1 baseline + reconciled Stage 2 result | `FULL_TEARDOWN_STATUS` and `CROSS_SYSTEM_SYNTHESIS_READY` |

A full-teardown request runs the stages in order, each only when admitted. A stage-only request stops after that stage. Read earlier stage results and their current originals — not just a stage name or an old "PASS". Keep the exact analyzed version and scope across sessions and executors; if evidence or version changes, reconcile the affected part instead of switching silently or redoing everything. When called from broader work, return each stage result to the caller.

## 1. Evidence classification (all stages)

- **SOURCE_CONFIRMED, TEST_CONFIRMED, DOCUMENTATION_CONFIRMED, OFFICIALLY_DOCUMENTED** — exactly what the source, test or official statement establishes.
- **RUNTIME_OBSERVED, PUBLICLY_OBSERVED** — behavior within the observed version, environment and access.
- **USER_REPORTED** — a real report with its conditions; not universal behavior.
- **STRUCTURALLY_INFERRED** — a reasoned hypothesis, with plausible alternatives where material. **FUNCTIONALLY_EQUIVALENT_BEHAVIOR** — comparable observed behavior, no claim about identical internals.
- **UNKNOWN** — inaccessible, conflicting or insufficient.

Give material claims exact sources (repository/tag/commit/path/symbol, official section, observed environment/date), version, confidence and limits. Reachability is not runtime confirmation. A README, source code, a test helper, an executed test, a production-reachable path, observed runtime behavior and actual persistence support different conclusions. Stored is not necessarily retrieved or sent; generated is not necessarily accepted. Use this one vocabulary in all stages. Record unavailable primary evidence rather than fabricate.

## 2. Analytical dimensions (all stages)

Cover every applicable dimension; record partial, unknown or not applicable with the actual boundary rather than filling a template topology. Not required headings.

**Product, surfaces, controls, use.** Problem solved, actors, operating model, real main journeys, human vs automated and AI vs deterministic responsibilities, plan/pricing/deployment-dependent behavior. All real entry surfaces, runtime locations, authentication/authority and integrations. Navigation, settings, edit/save/apply/regenerate/rollback and feedback traced to their actual state semantics. Displayed vs persisted/canonical state; generated/candidate/accepted/derived results; effective configuration; background mutations. Docs/marketing compared with evidence; surface similarity does not prove shared implementation.

**Topology, ownership, authority, interfaces.** Application/domain/core, controllers/workflows, state/context, validation, runtime, persistence, background and external components with their dependencies, responsibilities, inputs/outputs and source-of-truth relations. Direct human edits vs generated candidates; accept/reject/partial accept/compare/merge/overwrite; conflict ownership; multi-surface write permissions. Real shared meaning vs parallel implementations, test-only or deprecated paths, coupling. Never consolidate genuinely competing owners on paper.

**Domain, state, time, persistence.** Entities, identities, owners, relationships, lifecycles; canonical vs derived/cache/temporary. Create/read/mutate/persist/version/invalidate/rebuild/rollback/delete and migrations; write and read paths, mutability, lifetime, rebuildability, consistency, failure effects. Current vs as-of; observation vs effective vs retrieval time; snapshots, events, projections; concurrency; cross-surface staleness and invalidation. A stored file, internal join/debug ID or label is not canonical authority.

**Context and AI/runtime.** Where applicable, trace STORED → RETRIEVED → SELECTED → TRANSFORMED → PROMPT/REQUEST → FINAL REQUEST: retrieval triggers, keyword/vector search and ranking, priority, inclusion/exclusion, permissions and visibility, token budget, truncation, compression, provenance and the effective final request. Do not assume all stored memory reaches the model. Provider/model selection and effective configuration propagation, prompt/template ownership, request builder, tool calls, structured output, parsing/streaming, retry/timeout/fallback, local vs cloud processing, provider coupling. For non-AI products, examine deterministic processing to comparable depth.

**Primary workflow, human decisions, revisions.** The product's actual workflow and stages with owner, input, output, state effect, persistence and next consumer. Generated candidate → human decision/edit → acceptance → canonical artifact → revision/state → derived data → future context, where present. Direct edit → save → reconciliation → invalidation/rebuild; rollback, restore, branching, conflicts, rejected-candidate lifecycle. Regeneration, acceptance, persistence and canonical state are not equivalent.

**Validation, provenance, recovery.** Structural, rule-based, semantic/AI, human and runtime/integration checks; schema, reference, continuity, contradiction and security validation; tests/CI are not user-workflow acceptance. Provenance of source, revision, context, prompt, model and run; event history, audit/observability. Real provider, network, parse, validation, storage and worker failures; crashes, timeout/retry exhaustion, partial writes, stale or corrupt state, migrations, cross-surface conflicts: detection, owner, user-visible effect, partial mutation, retry limits, rollback/compensation, checkpoint/resume, invariants, recovery owner. Explicitly examine primary success/state failure and its reverse, process success/persistence failure, persistence success/UI failure, background success/stale client and partial migration. Unknown recovery stays unknown.

**Architecture properties and domain correctness.** Duplicate or ambiguous owners, parallel implementations, UI/core divergence, hidden/global mutation, provider/storage/cross-layer coupling, accumulated workarounds, local optimization loops, unbounded retries, premature abstraction, unnecessary layers and materialization — and the positive properties: single ownership, explicit state, minimal paths, clear boundaries, traceable/recoverable change, deterministic validation, replaceable runtimes. Whether provenance/debug/local identifiers were promoted to canonical or user-visible meaning without need. The actual domain's specialized lifecycle, invariants and failure impacts — not a generic list inherited from another product.

**Open vs closed layers.** In exposed layers, follow repository/package topology, entrypoints, call graph, APIs/schemas/serialization, DB/file migrations, request/context/parsing, background work, transactions/retry, tests/fixtures, dependencies and extensions. In closed layers, use current official documentation, observable controls and outputs, public APIs, import/export, persistence/config/failure observations and verified reports. Separate observed behavior, competing hypotheses about private mechanisms, and unknown internals. No source-only runtime PASS, UI-only owner inference or extrapolation from test helpers.

## 3. Stage 1 — Precheck

**Attachments.** Read every supplied attachment directly; record each as read, used, applicable to the analyzed version, stale/non-applicable or inaccessible. A similarly named older file or summary does not replace the supplied one.

**Target and version.** Bind the exact product, declared scope, requested version and observed source. Without a specified version, use the latest official stable release as of the analysis date (official release/tag, then changelog/package evidence, then the default branch only if no stable release exists). For continuously deployed products, record the observed production state with date and environment. Prerelease or nightly builds do not replace stable just because they are newer; an explicitly requested version remains the target. Applicability to the analyzed version, not document age, decides whether evidence is usable.

**Visibility.** Classify OPEN_SOURCE, CLOSED_SOURCE or HYBRID; for hybrids, establish the exposed/closed boundary per material layer — source for one layer says nothing about another. For open layers prioritize exact-version source, same-version tests/schemas/migrations/API contracts and official technical docs, then issues/PRs, observations and repeated community cases. Inspect the repository tree, modules, manifests, entrypoints, core/runtime, storage, prompts/templates, tests, contracts, dependencies and licenses. For closed layers prioritize official contracts, directly observable behavior, public APIs/SDKs and import/export, official demos and plan-dependent capabilities. Never speculate that a closed layer uses a particular private implementation.

**Inventory and map.** List material surfaces with entry, action, purpose, observed result/control, preliminary owner and runtime boundary (only evidenced ones). Map UI/menu/command/integration entries to feature, action, displayed state and preliminary owner, keeping cross-surface entries separate until sharing is established; a screen is not a backend. Outline the evidenced topology and owners, using UNKNOWN where not established. List preliminary risks as candidates, not defects.

**Freeze the coverage anchor:** all material surfaces, controls, capabilities, distinct production variants, state/persistence-changing actions and significant unknowns, plus an investigation map across §2's dimensions (confirmed, partial, unknown, not applicable — with reasons).

**Result.** Return identity/version and applicability, attachment/evidence manifest, visibility boundary, surface/control inventory, preliminary topology/owners and risk candidates, investigation map, frozen anchor and unknowns, in any useful structure. **READY_FOR_STAGE_2** only when identity, evidence and coverage baseline support responsible deep work (explicit unknowns are acceptable); otherwise **BLOCKED_BY_MISSING_PRIMARY_EVIDENCE** with the exact missing evidence and affected scope — and do not proceed even under a full request.

## 4. Stage 2 — Deep reconstruction

Use the exact ready Stage 1 baseline; if a material change invalidates it, reopen only the affected evidence. Keep all Stage 1 items and add newly discovered ones with evidence and the reason they were missed. One report with cross-references — not duplicate ledgers:

**Feature-to-owner coverage.** Every material surface, entry and capability (including unresolved cross-surface variants) has a recoverable entry tracing the applicable chain:
USER ACTION → SURFACE/CONTROL → HANDLER/ENTRYPOINT → APPLICATION/WORKFLOW → DOMAIN/CORE OWNER → STATE/CONTEXT READ → PROCESS → OUTPUT/STATE MUTATION → PERSISTENCE/ASYNC HANDOFF → FAILURE/RECOVERY → USER-VISIBLE OR EXTERNAL RESULT.
Record authority, owner, state/persistence, failure/recovery and evidence at each link that exists; mark absent links not applicable and unobservable ones unknown. Distinguish production-confirmed, reachable-not-runtime-confirmed, documented/observed only, inferred and unknown. Status per entry: **RECONSTRUCTED, PARTIAL, NOT_APPLICABLE, UNKNOWN** — never RECONSTRUCTED while a necessary owner, persistence or recovery link is unknown.

**Mechanism inventory.** Each distinct mechanism defined once: purpose, owner and entrypoint, input/process/output, reads/mutations/persistence, next consumer, affected surfaces, failure/recovery, evidence (repository/revision/path/symbol for open source), confidence, limits. Do not merge different implementations because names or outcomes resemble each other.

**Representative deep chains.** Follow the real call graph or bounded observations of the distinct core workflows deeply enough to show the important execution, data and recovery relationships — usually one to three, more only when another materially different route, authority/state transition, async handoff or failure needs explaining. Say why the chosen set gives meaningful depth; keep breadth coverage for everything else.

**Apply §2** with evidence or a precise partial/unknown/not-applicable disposition per dimension.

**Source and reuse boundary** (evidence, not a decision). Publicly visible source is not automatically open-source-licensed or practically reusable. Establish: exact repository/release/revision; available source relative to production coverage; rights to copy, modify, redistribute, use commercially; attribution/notices; separately licensed or restricted code, assets, models, datasets; generated/binary-only/proprietary parts; required private backend, hosted services, providers/credentials/entitlements, toolchain, platform, dependencies and infrastructure; reproducible build/test/package/launch evidence; required schemas, migrations, fixtures, seed data, runtime assets; portability and coupling; fork/upstream implications. Separate executed verification from documented claims. List exclusions (private/prohibited material, user data, secrets, credentials, local artifacts, unclear rights). Never broaden rights by inference. Return the **SOURCE_CODE_REUSE_BOUNDARY**.

**Reconcile and return.** Compare the Stage 1 anchor plus new items with the coverage entries: every material item and distinct path has a disposition, dimensions have evidence or bounded unknowns, mechanisms and chains are recoverable, the reuse boundary is explicit; record contradictions, gaps and audit targets. Two or three sample paths do not make completion. Return **READY_FOR_FINAL_AUDIT** when sufficiently complete to audit (honest unknowns allowed); otherwise the precise unresolved boundary, keeping partial results.

## 5. Stage 3 — Final audit

**Audit against originals, not the previous report.** Reconfirm exact product/version, visibility, applicability, the Stage 1 anchor and Stage 2 reconstruction. For every Stage 1 item and new Stage 2 item, verify its final entry and the reason for any change (preserved, consolidated, owner corrected, evidence strengthened/weakened, contradiction, over-interpretation removed, not applicable, unknown) — no unaccounted omissions. Reuse the existing coverage and mechanism records. Inspect original evidence directly for consequential claims, contradictions, suspect links, gaps and reuse limits. If a gap appears, correct the reconstruction or lower certainty.

**Independence.** Prefer an independent context, model or reviewer (for example a fresh subagent) when reuse stakes, complexity or anchoring risk make it worthwhile (OM §5.4). A same-context audit is still required and must be labeled as not independent; independence never replaces primary-source comparison.

**Targeted checks.** Re-verify cross-layer links and distinctions: differing surface routes, true vs apparent owner duplication, test-only/deprecated paths, background writes, configuration propagation, generated vs accepted/persisted outputs, data lifecycle, context/retrieval, direct edit/revision/invalidation, partial failure and recovery authority, runtime/validation distinctions. Check the reuse boundary against actual source, rights, independently licensed assets, build/runtime evidence, private dependencies and prohibited data — a license file or source listing is not full reuse permission.

**Correct unsupported certainty:** feature name ≠ mechanism; README ≠ source or runtime; source or test PASS ≠ production use or user-workflow PASS; UI ≠ persisted state; stored data/index/summary ≠ canonical meaning or final model request; model selector ≠ actual runtime propagation; AI reviewer ≠ deterministic validator; generated ≠ accepted; representative chains ≠ full coverage. Keep contradictory claims with version/environment, evidence strength and final classification.

**Strengths and limits** only after the evidence audit, grounded in evidence and labeled when inferred. A missing feature is not automatically a weakness. For suspected over-materialization, test whether real use, a downstream contract, correctness/traceability or genuinely shared responsibility justifies it. Do not propose changes as if implemented or choose a foundation for another product.

**Final report.** One coherent report identified by product, exact version/production state and analysis date, organized for use (no fixed section count). It must recover: identity, scope, visibility, evidence boundary and applicability; product, surfaces, controls, use and topology; full feature coverage with owner/path, state/persistence, failure/recovery, evidence and disposition (all anchor and new items accounted for); mechanisms, deep chains and dimensions with strengths/trade-offs, domain implications, unknowns and contradictions, backed by an evidence index; the reuse boundary, rights and technical constraints; and final completeness per dimension and coverage item. A missing item, hidden unknown, ungrounded owner or unsupported certainty prevents a full-coverage claim.

State:
- `FULL_TEARDOWN_STATUS`: COMPLETE, COMPLETE_WITH_UNKNOWNS, INCOMPLETE_PRIMARY_EVIDENCE_GAP or INCOMPLETE_PRODUCT_COVERAGE_GAP
- `ANALYZED_VERSION`, `EVIDENCE_LEVEL`, `MAJOR_UNKNOWNS`, `PRODUCT_COVERAGE_GAPS`, `SOURCE_CODE_REUSE_BOUNDARY`
- `CROSS_SYSTEM_SYNTHESIS_READY`: YES only if status is COMPLETE or COMPLETE_WITH_UNKNOWNS, coverage is reconciled, and remaining unknowns would not materially distort later comparison and REFERENCE/BASE/NO_USE evaluation. Any evidence or coverage gap requires NO; COMPLETE_WITH_UNKNOWNS may also require NO.

A NO or incomplete result is never a qualified foundation or a complete product-wide reference; individually verified mechanisms may still be cited with limits (`research.md` §4). YES only permits using the evidence in later evaluation — it is not reuse permission, BASE selection, integration, implementation or adoption; `research.md`/`design.md` must still establish role, exact source, rights and reuse boundary.

Stop after the final report; start nothing automatically. Preserve stage artifacts within the authorized output scope.
