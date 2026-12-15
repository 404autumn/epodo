# Pre-test Code Inspection — adversarial correctness

**Use when:** the user explicitly asks for a deep inspection of code before live/manual testing (or an authorized caller selected it with that intent). Especially valuable for AI-generated, automated-repair or broad changes.
**Read with:** `OPERATING_MODEL.md`, `inspection.md`. If the project has its own pre-test plan, read it fully and follow its boundaries.
**Goal:** find real defects and missing proof before the user tests; repair only what is proven and authorized.
**Not in scope:** live/manual testing (`user-testing.md`), new design, opportunistic refactoring.

## 1. Map the change and derive the contract

Verify target and baseline, affected owners, relevant open issues, authorized inspection and repair scope, the Verified Frontier and required validation.

Map what actually changed: files, tests, dependencies, config, schema/interfaces, runtime/provider, persistence/migrations and user-visible effects. Look for unrelated refactors, opportunistic cleanup, speculative frameworks or fields, compatibility wrappers for removed behavior, invented documentation and weakened tests.

**Derive requirements from current authority before treating the implementation as correct:** trigger, valid and invalid inputs, owner, currentness, state transitions, external calls, persistence, success/partial/failure outcomes, recovery, user decisions and prohibited effects. Generated code does not settle a missing contract — mark it SEMANTIC_GAP.

Trace real paths from trigger (UI/API/CLI) through validation, handler and owner, currentness and context resolution, provider or deterministic processing, parsing, persistence, state/authority transition, acknowledgement and recovery — including alternate entry points and downstream consumers. At each material step, establish who decides, on what evidence, what is durable or transient, where races or partial success can occur, and what the caller sees. Never infer behavior from comments or names.

## 2. Adversarial probes

Apply every relevant axis, going deeper at trust boundaries, authority-changing effects, persistence/recovery, concurrency, auth/secrets, runtime routing, schema/migration, broad refactors or dependency changes, repeated generated repairs, tests and production changed together, copied owners, or observed serious failures.

**Intent, ownership and identity.** Exact requested behavior; unrequested effects; removed or weakened guards; obsolete semantics; duplicate state, caches, selectors or owners; adapters or UI taking domain authority. Where a parent (repository, tenant, project, aggregate) is part of identity, never trust a child ID alone: test the same ID with a different body, source, parent, revision or lineage. Check that composed or transformed results have real lineage for the identity they claim.

**Currentness and ordering.** Identify the freshest authoritative version and legitimate working-versus-accepted precedence. Challenge: stale requests overwriting newer state; an older accepted baseline overriding newer work; append/ID/UI order mistaken for semantic order; expired proof reused; same ID with changed content; ABA resurrection (A → B → A). Compare derived evidence with what actually shaped it.

**Async and races.** Delayed hydration, out-of-order responses, switching project/account/context mid-flight, concurrent edits or background work, double submit, refresh/save races, close/reload mid-operation, stale closures, late results after ownership changed. Check guards at the final effect, not only at an earlier step.

**Persistence and state construction.** Atomicity, durability acknowledgement, write/HEAD ordering, preserving old values, real rollback, orphans, idempotency, filesystem behavior. Where durability matters, re-read authoritative storage — a caller-held object, matching ID, serialization or hash does not prove persistence. Check invariants on every construction path: decoding, deserialization, import, restore, resume, migration, recovery. A malformed, impossible or partially persisted state must never become COMPLETE, terminal or resumable through reconstruction.

**Partial failure and uncertain effects.** Explicitly model "primary commit succeeds, response lost" and "primary succeeds, secondary (lineage/index/cache/materialization) fails" for every persistent or external effect. Distinguish definite failure, definite success, primary success with secondary failure, and unknown. Reconcile the source system before retrying; never blindly replay authority-changing operations. Verify recovery ownership, checkpoint/rollback/compensation and what the user is told; never hide a primary success or a secondary failure.

**Providers, dependencies and security.** Real API/package existence and installed versions; schemas, structured output, parsers, transport; provider/model selection and the effective request; retry, timeout, cancellation; hidden fallbacks; token/capacity assumptions; credentials and data boundaries. Unauthorized authority-changing endpoints, secret logging/storage, command/path/template/SQL injection, unsafe deserialization, privilege or CI-token expansion, supply-chain risk. Supported OS/browser/filesystem and case sensitivity, Windows/POSIX paths, timezone/locale, incompatible runtime imports, machine-specific assumptions. No blanket compatibility rules for platforms that are not supported.

**Cross-boundary proof.** Check both ends of each boundary — UI/application, draft/accepted, selector/resolver, provider success/local persistence, candidate/canonical artifact, settings/projection, writer/reader schema, import/storage, retry/idempotency, browser/service — for identity, currentness, provenance, owner, success/error/retry, null/empty and schema/version meaning. Follow proof-bearing meaning through adapters, projections, summaries, caches and derived artifacts to the final consumer; a derived layer cannot invent proof. Alternate entries (import, restore, resume, history, preview, recovery, direct adapter) must not bypass the normal trust invariant.

**Complexity.** Duplicate validation, catch-all or silent errors, fallback frameworks born from one failure, dead compatibility, speculative extension points, generated comments, new owners where fixing an existing one suffices (`inspection.md` §2). Never remove a required protection to simplify.

## 3. Falsify the tests

For each affected test, ask: what is the smallest incorrect production change that should make this test fail — and would it? Check that assertions and fixtures reach the protected owner, not just an HTTP 200, a visible element, a mock shortcut, a snapshot or an agent report. Cover happy, negative, stale/currentness, failure/recovery, race, persistence/restart and real integration paths as relevant. Look for tests that stay green when the central guard is removed, weakened or deleted assertions, skip/fixme, timeouts masking races and contaminated fixtures. Mutation-testing tools are optional.

Write bounded probes in the project's terms. At material trust boundaries consider: same ID with a different body or foreign parent; previously valid but stale/ABA proof; caller-asserted durability; malformed or impossible reconstruction; alternate restore/import/recovery entry; a surviving derived artifact whose original proof expired. Keep exact RED reproducers as regression evidence. A RED probe may itself be wrong (fixture, construction, assertion) — fix it to reach the real boundary before classifying. GREEN proves only that route. Similar-looking code is not an independent defect without reproduction; several failing routes may share one owner-level root cause.

## 4. Classify, then repair only what is proven

- **CONFIRMED_DEFECT** — the contract is unambiguous and a source trace or reproducer proves the violation.
- **TEST_COVERAGE_GAP** — behavior appears correct but required proof is missing; name the exact test scope. No product change without defect evidence.
- **LIVE_ONLY_UNCERTAINTY** — only a real provider/browser/runtime/environment can decide; state the precise live question. No guess-fix.
- **SEMANTIC_GAP** — a fix needs undecided meaning, ownership, state, gate or failure contract; return it to the decision/document owner. Do not implement missing design.
- **NO_MATERIAL_FINDING** — current evidence closes the unit.

A finding alone authorizes no write. When the request and authority cover the fix (production code for defects; test files for coverage gaps), do it in the existing owner: reproduce → evidence and root cause → smallest change → targeted regression → actual diff/readback → affected validation. Afterwards re-check for duplicate owners, changed authority/currentness/persistence, hidden provider calls, surviving obsolete gates and unintended effects. Reclassify any new semantic gap rather than adding speculative fallbacks, validators, state machines or IDs. If an authorized repair cannot finish, report the open obligation; never downgrade it to a pass.

## 5. Depth, closure and return

Choose proof layers by risk (OM §7): source/diff, unit, integration, browser/E2E, persistence/restart/recovery, supported platforms, provider contract, and exact-head/merge-tree where required. Record exactly which checks ran and their scope. **Must:** do not run live/manual tests unless the current request explicitly includes them with authority; a pre-test pass is not a live pass.

For a whole-product objective, use the project's inspection phases or coherent sequential units. Deepen within scope when a fix changed shared trust/currentness/persistence/recovery, a seam or alternate entry is untested, new root classes appear, or an independent deeper pass is requested; reuse old reproducers as regression rather than repeating them. Widen only on shared/systemic evidence. A pass closes only its scope; it does not prove absence of defects. No fixed number of rounds.

Close a unit when authority and paths are established, relevant risks examined, deterministic evidence proves the affected meaning, no confirmed defect or due coverage gap remains, uncertainties are bounded, and further same-scope investigation is unlikely to change the decision. Otherwise report what is missing — not PASS.

Return: baseline, authority, scope, frontier and any local plan; inspected paths and classified findings; repairs (files, root cause, necessity, excluded scope); checks performed and not performed; the scoped verdict; and the remaining live/manual or independent inspection question. Use the project's vocabulary where it has one. A pre-test report never claims Mission completion or a broader pass. Stop at the scoped result unless further testing was explicitly authorized; when called from broader work, return the result without starting a successor.
