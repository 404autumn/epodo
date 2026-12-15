# Technical design and review

**Use when:** a confirmed product needs its technical design, an existing project's technical contracts must be revised or broadly reorganized, or a different target/foundation is being considered.
**Read with:** `OPERATING_MODEL.md`; `templates/blueprint.md` only if a starter helps. For a broad reorganization also `inspection.md` + `inspection-document.md`.
**Goal:** a reviewed, minimum sufficient technical design that realizes the confirmed product intent, ready for adoption.
**Not in scope:** writing the active contract, importing foundation code, implementing. A reviewed candidate is not adopted, written or proven.

Specify what must hold — principal choices, owners, essential flows, verifiable contracts, protection boundaries — and leave methods, work order and interchangeable implementation choices to the implementer.

## 0. Entry

Recover the research results or still-valid existing evidence, the complete confirmed product intent, constraints, foundation qualification, cost findings, preserved-meaning dispositions and the originals they point to, plus any existing design. Do not repeat settled research.

- If product confirmation is missing, contradictory or materially changed, resolve that specific gap with `research.md` first.
- If a required qualification or disposition is unresolved, stop the affected part and keep provisional work. A choice that is properly due in design (§1) is not a missing research result.
- Reorganizing an existing design that already has adequate product, technical and foundation evidence needs no new research or product confirmation.
- **Broad reorganization** of existing contracts: first run a complete document inspection of the affected active contracts. If it finds nothing material and no authorized change applies, report "no change". If a frozen local correction suffices, send it to `authoritative-update.md` instead of redesigning. Reorganize only when the change would otherwise risk omission, overlap, drift or unsound meaning.

Use the Blueprint starter only if it helps; an existing adequate structure may be better. Coverage, not headings, is what review checks. Remove authoring prompts from the final text.

## 1. Agree the principal direction with the user

Before adopting a new or reopened direction, explain in plain language:
- the proposed language/major stack, primary and genuinely needed supporting surfaces, actual runtime and deployment model, local/hosted services and external dependencies;
- real alternatives and their consequences for the user's experience, installation/access, maintenance, data/security and cost, with a recommendation (or why only one option fits);
- costs separately — development/setup, one-time distribution/deployment, ongoing operation/maintenance and costs triggered by product users — including payer, included versus additional spend, mandatory versus optional services, assumptions and uncertainty. State explicitly whether a server, database, paid API or always-on process is needed or avoidable; "not applicable" does not mean "free". Re-verify any changed pricing or entitlement against current official sources.

**Must:** obtain the user's informed choice or a bounded delegation for this direction and its cost assumptions (OM §5.2), even when evidence strongly favors one option. Offer a one-step path for beginners: "I recommend X because …; it costs …; say yes, or tell me what matters more." Delegation can cover several choices at once; never make the user pick among interchangeable libraries. Delegating design does not authorize purchases, credentials or external effects.

While a required choice is unresolved, keep alternatives provisional and do not mark the design reviewed. If later work would change the chosen use, main requirements, stack, runtime, data/credential boundary, provider selection, principal cost or required services beyond what was agreed, explain and reconcile before finalizing.

## 2. Use only the foundation the goal justifies

- **Greenfield:** no external product-wide foundation; ordinary dependencies and qualified bounded reuse are still fine.
- **REFERENCE:** bounded evidence, never an adopted codebase or authority.
- **BASE:** only as qualified in `research.md` §4 (complete teardown with `CROSS_SYSTEM_SYNTHESIS_READY: YES` at the exact identity, exact source, verified reuse rights and build/runtime evidence). Check for material changes since qualification. Otherwise reuse only ideas or bounded mechanisms with their limits.

For bounded source reuse, specify the interface/behavior used, exact identity and lawful scope, retained or adapted responsibility, dependencies, limitations and how it will be validated. Do not infer rights from REFERENCE, bypass product-wide qualification through piecemeal imports, or impose a full teardown on a verified ordinary dependency. "No BASE" is a valid result; a NO_USE candidate is not revived without new evidence.

**With a BASE**, compare the goal with the reconstructed responsibilities, workflows, state, interfaces, failure/recovery and source structure, and record the delta: **KEEP** compatible behavior and reusable code; **REMOVE** unnecessary or conflicting features, layers, state and coupling; **REPLACE** incompatible contracts or implementation; **ADD** only what is genuinely missing. Specify exact source repository/tag/commit, reusable scope, notices, private components, build/runtime/provider dependencies, open constraints and later bootstrap work. Use one coherent foundation.

**Existing contracts:** apply OM §2.2 to separate active source, last accepted contract and candidate. Compare retained, changed, removed and new meaning by current evidence and user value; do not assume the old design is right or silently implement around it.

**Own staged assets:** extend the KEEP/REMOVE/REPLACE/ADD comparison to the project's own staged code or contracts with exact source/path/content, intended final path, disposition, provenance and rights (including any original external restrictions), compatibility, validation and exclusions. Evaluate target-specific differences if alternatives remain and reconcile path dispositions with the actual final target before adoption or foundation use. Staging is not KEEP or import. Keep reviewed dispositions in existing review evidence, not a second ledger; hand them to `development.md` for authorized application.

### 2.1 Reconcile preserved meaning

Where research or the caller established non-omission requirements, map each material item to its owner in the new design, an adapted owner, a deferral with trigger and owner, or a reasoned exclusion, and say whether its meaning changed. Read an original directly when it carries meaning beyond the research summary. Preserve material capability, owner/authority, input/output, state/currentness/precedence, influence/dependency chains, failure/recovery and human-decision relationships. A generic component label does not preserve a mechanism or relationship. A missing disposition blocks final review of that coverage. Keep this lightweight: no sentence-by-sentence ledger, no copying upstream detail into the contract.

### 2.2 Broad reorganization map

Before drafting a broad reorganization, establish the exact recoverable old active content (Git commit/blob or ordinary-file evidence; if project history cannot recover it, for example in an ordinary folder without backups, establish an authorized recovery copy before adoption), its rules, decisions and exceptions, the Verified Frontier and existing inspection/validation evidence. Keep the old contract active and unchanged during candidate work. Map every materially moved, changed or removed obligation and every at-risk retained meaning: old location and meaning, new location or removal, disposition, whether normative strength or behavior changes, the governing authority and evidence, and impacts on implementation, validation, companion documents and pointers. Distinguish a pure move, a consolidation, a rule made obsolete by real superseding authority (drift alone does not obsolete a valid rule), removal of a separate representation that preserves its necessary meaning, an authorized change, and a change needing a decision. "Structural" or "deletion" labels do not exempt real behavioral changes from review. Preserve normative strength unless a change is authorized. Begin settled authoring only when affected meaning, decisions, required recovery and impacts are established; otherwise preserve provisional work. Reuse the actual diff and unchanged evidence.

## 3. Design what the product needs

Author the minimum coherent technical contract that realizes the confirmed intent: complete the Blueprint or use existing/justified separate owners. Keep confirmed product intent and reviewed technical meaning distinct even in one document. For complex products, choose a set of linked owners with explicit scope and relationships; specialist-tool outputs may become owners only when their meaning, authority and review are established. Reference actual schema, interface, configuration and validation owners where they already define a contract. Write and review in whatever order the dependencies suggest; revisit earlier sections as decisions evolve. Show the user how the design delivers the confirmed experience.

For a persisted broad reorganization, use an isolated branch or a confined non-active path (normally the existing authoritative filename on that branch); otherwise deliver a usable candidate without claiming a write. No code, schema or validator changes during design.

Cover these dimensions where they apply (a coverage guide, not required headings):

**3.1 Delivery, environment and cost.** Language, distribution, environments, data/regulation, operating envelope, performance/recovery/quality and hard constraints that govern implementation. Separate the primary surface, the runtime/provider and local/browser/cloud/background responsibilities. Define who selects a material provider, the supported integration and entitlement/account owner, credential ownership/storage/transfer, data leaving the project, offline behavior and failure boundaries. With several providers, define user-visible differences, selection and cost visibility, needed capabilities and permitted fallback — no generic provider framework without a requirement. Turn research into stable cost/dependency contracts (payer, cost-causing operations, included scope, behavior at quota, optional paid extensions, user consent, infrastructure responsibility); keep volatile prices in evidence, incidental package versions in manifests, and decision rationale in review notes.

**3.2 Owners, state, interfaces and flows.** Define major responsibilities, trust and authority boundaries, canonical data/state owners, lifecycles and interfaces (inputs, outputs, invariants, dependencies, failures, ownership of effects). Trace representative paths: user → surface → application/domain owner → data/persistence → runtime/provider → result and recovery, plus exceptional paths that affect correctness. Clarify authoritative versus derived/transient meaning, identity, ordering/currentness, persistence and synchronization where needed. Contracts must be precise enough for an independent implementer. Do not promote internal or debug identifiers into canonical fields or UI just because they exist. For every added concept or safeguard, name the real need and why an existing owner is insufficient.

**3.3 Security, failure and operation.** User/system/external boundaries, security and privacy, sensitive data, privileged effects and their permission owners, failure detection, degraded operation, backup/rollback/recovery, and the minimum observability needed to tell real effects, errors and unknown outcomes apart. Deployment, configuration ownership, migration and compatibility constraints where material. Safeguards must protect something real; no ritual checks or universal fallback services.

**3.4 Independence.** The project's product and technical contracts must suffice to implement, validate and operate the product without epodo, private sources, a mandatory external prompt or a Handoff. Keep stable design separate from current facts, open work, history and lessons (OM §8): no live "frontier / blocker / next action" fields in contracts. When epodo itself is the target, its own contracts and development rules are legitimately retained.

**3.5 Validation and dependencies.** For executable software, define an early repeatable validation entrypoint: affected tests, type/build/lint/schema/data checks as needed, representative integration, negative and recovery tests, and distinct runtime, human or live acceptance. For Git-backed executable projects, design CI by default (ordinary folders use local validation); specify its scope, triggers, checked candidate identity, credentials/environment, unique purpose and what it cannot prove, reusing the same entrypoints rather than duplicating tests. If no repeatable target applies, say why. Name only real implementation dependencies, protected boundaries and acceptance prerequisites (including foundation/bootstrap) so an implementer can choose work autonomously — no prescribed roadmap. Leave unknowns labeled as user decision, evidence needed, implementation verification, or deferral with owner and timing.

## 4. Review

Optional diagrams or maps may explain surfaces, owners, persistence, runtime, cost and recovery; derive them from the reviewed sources, label them non-authoritative, and fix the source first if a view reveals a gap.

Review against the confirmed product and evidence, not headings. Final review must establish:
- representative use delivers the confirmed outcomes and constraints; product intent and technical contracts agree; changed decisions are reconciled; the principal direction/cost consultation or delegation is recoverable and respected;
- foundation and original evidence are qualified for their claimed scope; preserved meanings have dispositions; no unsupported BASE, imported authority or missing required artifact; every relevant dimension in §3 is covered by this design or an existing owner;
- owners, state, flows, contracts, data/permissions, failure/recovery and cost/dependency boundaries are coherent, implementable and verifiable — no contradictions, duplicate authority, hidden costs, unjustified abstractions or circular dependencies, and every safeguard has a purpose;
- the contracts stand on their own, validation and acceptance are defined, any derived view matches its source, and history/research detail stays out of authoritative text.

Fix problems at their owner and re-check what they affect. Further research only for genuine remaining gaps (including changed price, license or buildability). If a required decision, qualification, source or coverage is unresolved, review does not pass.

**Broad reorganization review.** Inspect the entire candidate with a complete document inspection, using the frozen old active text as a separately inspected comparison baseline; only an authorized author applies UPDATE_READY corrections and re-inspects (inspection never edits). The final candidate inspection must be NO_CHANGE. Separately reconcile the complete old/new difference against the §2.2 map and decision evidence: every moved, removed, added or changed normative or behavioral meaning, its strength, authority and validation. Reject unmapped material change, duplicate owners, unexplained contradictions and unapproved behavior. Pure examples or rationale need no mapping. Candidate inspection, difference reconciliation and later adoption/post-review prove different facts.

## 5. Target and foundation transitions

Read-only comparison needs no staging. If persistent candidates are needed, prefer an authorized isolated branch or non-active path in the selected project; use a separate temporary target only for a genuine alternative or a real isolation/access need. Establish the temporary target identity, purpose and permission. Stage only necessary inputs with exact source/path/ref or content, lawful scope and readback — no bulk copy, early merge or pointer change. Staging adopts nothing.

When a target or management-mode transition changes the design or foundation, complete the applicable reviewed design and asset dispositions first. For a move without design change, establish the retained project requirements and actual assets; no new design or review stage is required. Compare the current and justified alternative targets by future value, cost, maintainability, feasibility, integration, access, risk and recoverable evidence — not sunk cost or novelty; never manufacture a second target. An ordinary push to an existing selected remote is not a target migration. **Must:** promote a temporary target only when it is established, better serves the reviewed design (for a move without design change, the retained project requirements), its carry-forward evidence is recoverable, the user has selected it (or delegated within bounds), and final identity, baseline, access and connections are verified before dependent adoption. Route connection changes to `environment-and-instructions.md`, contract adoption to `authoritative-update.md` and code to `development.md`. Distinguish observed target/connection changes from accepted replacement under OM §2.2. A rename, assertion, prepared candidate or portable transfer is not a promotion. Return missing human-only approval, credentials or transfer capability rather than silently rebinding.

Carry forward decisions and the reason for authority transfer, exact originals, preservation/disposition evidence, provenance/rights and open obligations; update the old target only under separate authority with readback; keep staged inputs until their application is verified. Clean up old or staged content only after authorized replacement and required recovery, provenance and pending-work ownership are verified, and with separate authority. Repository or project-folder deletion is the user's action; no universal cleanup gate. Report old, staging and final identities, the old target's remaining role, the decision, verified effects, kept/rejected evidence and open obligations.

## Done when

Final review (§4) passes for the agreed scope with the principal direction agreed (§1), or the exact unresolved decision, qualification or evidence is reported with provisional work preserved.

## Return

Provide the confirmed product intent and the reviewed technical contract set (supplied once if combined), with status of each meaning, plus: exact candidate/active identities and materialization status; decisions and rationale, alternatives rejected and revisit conditions, the user's choice or delegation and its bounds, cost assumptions and uncertainty, changes since research; foundation delta and preserved/deferred meaning with evidence pointers; open obligations and the exact next prerequisite. Do not copy full research, volatile prices or trivial decisions into stable contracts.

For a bound project, save review evidence where the project keeps it and read it back. For unbound planning, hand over the research inputs, complete candidate and review, identities, decisions and open work without inventing a path or revision; a partial review may transfer early only with accurate status.

Passing review does not adopt the design. For planning-only work, recommend moving to a development environment (`continuity.md` Handoff on request) or continue planning; otherwise report and stop. Within an already authorized design-to-development request, continue to `authoritative-update.md` once review, target and adoption authority hold. Only after verified adoption may design-dependent environment setup, project instructions, foundation bootstrap or implementation begin; design-independent prerequisites (target selection, Git initialization, local author) may happen earlier under their own authority. Never declare adoption or product completion from design review.
