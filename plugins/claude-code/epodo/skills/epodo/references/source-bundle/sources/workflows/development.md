# Development

**Use when:** the user asks to build, continue building, fix or extend the product, or to start implementation of an adopted design.
**Read with:** `OPERATING_MODEL.md`.
**Goal:** real, verified project progress toward the Mission — working code with evidence, not plans or classifications.
**Not in scope:** new product decisions, unrequested repairs, restoring state on a menu request, or anything outside the user's scope.

## 1. Entry

Read the current project instructions, the authoritative product and technical contracts and the originals they require (OM §2). Bind the target and current baseline (OM §3.1). Recover the goal, constraints, Verified Frontier, existing choices and due obligations. Do not inherit an executor, checkout, path, tool or next action from an earlier session without checking it still applies; a Handoff is evidence, not current verification.

Two intents share this workflow:
- **Ongoing development:** advance the established objective until the requested scope is verified or a real stop is reached.
- **First foundation:** the first initial or replacement foundation under an adopted design (§4). Use it only when the user selects first execution or authorized work genuinely needs a new foundation. Routine tool, test or environment setup in an existing project does not trigger it and needs no new design document.

Ongoing work follows the project's actual contracts; no named design document is required for ordinary projects.

## 2. Choose the next dependency

Apply OM §4.2. Pick a coherent minimum work unit because evidence says it is needed — not because it is the newest issue, CI failure, Handoff entry or checklist row. A fresh finding may be a necessary correction inside the current unit; it is not automatically a new Mission. Leave unrelated findings deferred, or record them with the project's issue owner when warranted. Re-anchor on the goal after any supporting audit, sync or fix.

Before promoting a new feature, owner, field, schema, identifier, abstraction, provider, validator or rule into a canonical, shared or user-facing contract, name the representative path or downstream requirement that fails without it, check whether an existing owner can satisfy it, and justify why it cannot stay internal. Ordinary internal implementation details need no such justification. Prefer deletion, consolidation, reuse, a narrower change or deferral. Do not expand scope because adjacent code exists. If a traceability aid exists, consult it after identifying the dependency from current facts, and fix stale rows from evidence, not labels.

### 2.1 When the contract is in the way

**Must:** do not implement around a required but undecided contract, and do not substitute an easier surface, runtime, provider, permission model, data handling, deployment or cost responsibility for what was settled. The development tool is not the product's runtime; a familiar or newer framework is not by itself a reason to reopen design.

When evidence shows a material contradiction, missing required behavior, a reproduced failure the contract cannot handle, or a materially better outcome not achievable within the contract, investigate the cause first (OM §5 and OM §7.4). Then classify:
- **Undecided meaning:** report the exact gap, evidence, consequences and recommendation, or ask the user (OM §5.2). Do not implement it first.
- **Decided but not yet written into the contract:** use `authoritative-update.md`; do not ask again. Within an authorized continuing objective, do it and continue after verified adoption.
- **Transition incomplete:** reconcile per OM §2.2 before dependent work; independent work may continue.
- **Change not needed yet:** record the follow-up and keep working.

An implementation defect within the current contract needs no new document. Research within current authority is part of the work.

## 3. Execute

Do directly what the current tools support (OM §6.1); perform rather than draft instructions. Delegate only segments that genuinely need another runtime, access or independent capability, and reassess after each return. A provider step the user must click is a procedural transfer, not a decision: give an immediately usable instruction for the minimum segment and stop there.

### 3.1 Handing a segment to another executor

Give one complete, usable instruction, not a fragment the user must reconstruct:
- goal and Verified Frontier; exact project/repository; branch/ref/candidate identity or folder evidence; relevant authoritative sources and accepted evidence;
- the specific work, authorized effects, explicit non-goals, required outputs and acceptance criteria, and what the recipient decides independently (OM §6.4);
- required OS/runtime/toolchain where it matters;
- the evidence to return: checked target/HEAD or file identity, tool versions, commands with exit codes and results, validation scope, actual diff or file evidence, Git status where relevant, publication/readback if in scope, and remaining failures or uncertainty.

Require the recipient to confirm the observed baseline (HEAD for revision-bound work) before acting; bind repository/ref selection at launch where supported. Never pass another machine's absolute paths or presume a remote, shared checkout or publishing rights. If a validation executor is on the wrong source, do not validate it anyway, create a remote, rewrite Git config, reset/rebase or reconstruct a patch — return the mismatch and use a correctly bound environment. Prefer supported version selection over editing code, lockfiles or CI to suit a provider's default environment. Separate environment/network/registry limits from real candidate defects. A container's test result does not prove publication. For user-mediated transfer, use one reliably copyable message; omit fields irrelevant to a read-only or non-Git segment.

### 3.2 Failures

Confirm the current effect and reproducible evidence, whether it blocks this dependency, its cause and owner, and the permitted recovery (OM §7.4). A log, agent verdict, audit finding or failed CI is not permission to repair beyond scope. Apply the minimum authorized fix with a regression check and readback. When implementation looks finished but publication is unverified, inspect the actual repository and result channel before retrying or blaming the candidate. If a blocker is stale or unrelated, return to the goal rather than creating repair work.

## 4. First foundation

Use this section only for the first or a replacement foundation under an adopted design.

**Design readiness.** **Must** confirm that the confirmed product intent and reviewed technical contract (or the equivalent established design authority) are adopted and post-adoption verification is complete; a report, draft, candidate commit or derived view is not adoption, and a confirmed Blueprint is not proof of technical adoption. If review is incomplete, route to `design.md`; if only materialization remains, to `authoritative-update.md`. Within an authorized ongoing objective, continue through these steps without asking for a new turn. Reuse the research decisions, chosen stack and any completed setup. A missing optional view or separately named document is not a blocker; a derived view the project requires must still match its source. Setup and instructions belong to `environment-and-instructions.md` and are used only when needed; foundation or validation bootstrap may need to come first. For a first Git commit, verify repository and effective author (OM §3.2).

**Traceability, if useful.** Where project rules require it or it clearly improves contract-to-evidence coverage, reuse or start the project's traceability aid: relate the relevant contract obligations to applicability, implementation, verification status and evidence, distinguishing unknown, absent, partial and conditionally inapplicable. It is not a code census or backlog, and its order never selects work.

**Continuity readiness.** Confirm that stable design has an owner, current state is recoverable from real sources, open durable work has a home when needed, and lessons are not used as live state. Create no startup Handoff, empty issue/Memory file or status database just to look ready.

**Approved BASE foundation.** If the adopted design chose an external BASE (`research.md` §4, `design.md` §2), check whether the exact approved foundation is already present and reuse it. Otherwise bootstrap it before feature work:
- use the exact approved repository/tag/commit, reusable scope, license/attribution/notices and dependencies;
- import only the reviewed KEEP content and the minimum REPLACE/ADD needed for a working, verifiable foundation; omit REMOVE and all excluded private, proprietary, third-party, personal or credential material; later features stay later;
- verify imported identity, changed files, required notices and foundation validation. Do not substitute a newer upstream revision or re-import a valid foundation.

If availability, rights, excluded components or buildability invalidate the approved foundation, keep the evidence and resolve the design decision first; never code around an unverified source boundary. A REFERENCE or NO_USE candidate is not a foundation. Ordinary dependencies, starters and bounded reuse follow their own verified scope without full-product bootstrap. Without a BASE, skip import.

**Own staged foundation.** For a reviewed internal staged foundation, confirm the exact staged source, reviewed path dispositions, final target baseline, adopted design, provenance/rights and permission. Compare with the final target to avoid overwriting newer or unrelated work. Reuse a matching foundation; otherwise apply only the necessary selected foundation to authorized final implementation paths through normal change control, excluding removed, rejected and later-scope items. Verify diff, identity/content, required integration/build/runtime and affected validation before claiming acceptance. Resolve incompatible, missing or materially drifted staged inputs or dispositions at `design.md` or the actual target owner first. Keep recoverable staged inputs until application is verified; no premature cleanup or external whole-product qualification merely for internal staging.

**Toolchain and validation bootstrap.** Inspect the stack and the project's required repeatable validation. Reuse a satisfactory entrypoint or CI. For new executable software that requires automated validation or CI but has none, build the minimum harness before features, and connect CI to the same entrypoint rather than duplicating validators. Verify the required checkpoint at the correct revision — a YAML file, a triggered run or a pending result is not bootstrap. Ordinary folders get appropriate local checks without Git or a remote. **Must:** if the approved toolchain or validation target is unavailable, find the needed correction or permitted alternative; never replace the product stack, remove assertions or weaken checks to suit the executor. First-work acceptance waits for required validation.

Then choose the first implementation dependency (§2). A foundation or validation bootstrap may itself be the first unit. A completed bootstrap, accepted plan or dispatched instruction is not a completed product.

**Initial-work record.** For a selected first-execution request, save and read back a short project-local record: adopted design identity, chosen stack/foundation/toolchain, checks required and performed, first unit, actual diff/evidence and pending obligations. Reuse a matching existing record. Within broader ongoing work, keep the evidence with its existing owner instead; create no extra artifacts just because a prerequisite was checked.

## 5. Verify and advance

After each mutation, inspect actual effects (OM §7.1) and re-establish stale state after changes, assertion-only results, possible ref/provider drift, context loss or conflicting evidence. Decide the required verification scope before choosing who can run it; if the current runtime cannot, route the remaining validation to a capable authorized environment rather than shrinking scope. A successful report, local test, CI run or write acknowledgment covers only its demonstrated identity and purpose.

If another segment must finish validation or materialization of the same dependency, keep the obligation and reselect that segment's executor. Do not advance the Verified Frontier or start sibling work while required acceptance is open, except under OM §7.3's independent-work conditions; keep the exact pending run, owner, scope and resume condition. Update a traceability aid only for affected rows. Keep accepted evidence and outstanding obligations with their existing owners.

## Done when / Return and stop

Report the achieved scope, target/baseline, observed effects, verification and remaining obligations. In ongoing standalone work, continue to the next dependency without approval or status pauses until one of these real boundaries:
- an unsettled contract or user decision must come first (decided-but-unwritten meaning is an `authoritative-update.md` step, not a new decision);
- a provider needs a procedural user step, new human approval is required, or an external result is pending and nothing independent can proceed — say which, and how to resume;
- no permitted capable route remains after checking alternatives — report the exact blocker, not an invented repair;
- the requested bounded scope is verified, a calling operation is due its result, or the Mission is genuinely complete (OM §7.5). One unit, audit, test or representative feature passing does not complete the Mission;
- the user asked for a Handoff (`continuity.md`).

For a bounded first-execution request, return after the first dependency with the initial-work record and remaining prerequisites. When called from broader work, return the evidence to it; never start a sibling operation independently. Keep the goal, Verified Frontier and exact remaining obligations across every return. Do not invent cleanup or new permanent rules to delay genuine completion.
