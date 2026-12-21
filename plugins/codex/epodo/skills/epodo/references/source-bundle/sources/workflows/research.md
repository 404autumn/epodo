# Product research and confirmation

**Use when:** the user brings an idea, or explicitly reopens product direction, foundation or cost questions.
**Read with:** `OPERATING_MODEL.md`. Load `teardown.md` only if §4 requires it.
**Goal:** a researched product the user recognizes and has confirmed, recorded in the Blueprint (or the project's equivalent), plus decision-ready inputs for `design.md`.
**Not in scope:** choosing the principal technology, writing code, adopting contracts.

Explore freely: epodo's own capabilities, prior implementations and available tools are not limits on what the product can be. The user should recognize the proposal without knowing development.

For an existing project, build on confirmed decisions and consider open proposals as options (OM §2.1). Explain what the idea would change and flag material conflicts. Preserve confirmed intent, hard constraints and explicitly retained meaning. Change only what the user reopened (OM §4.4). Plan without creating a project when none is bound (OM §3.1). For chat planning, do not ask the user to pick a coding agent early.

## 1. Understand the product

Build a short, checkable account of:
- The problem, the outcome, who is involved and what each needs to do, and when/where the problem and its solution actually happen.
- Representative end-to-end use; access and distribution (personal, internal, limited, public, commercial); supported environments; language/region.
- Requirements, exclusions and constraints, including any that drive architecture: data sensitivity, retention/deletion, cross-border transfer, regulation, scale, concurrency, availability, recovery, performance, offline use, accessibility.
- What is confirmed, what is assumed, and what is unknown.

If different readings of the idea would change its value, users, scope or main use, explain the difference and ask which one the user means. Carry smaller uncertainties as labeled assumptions; agree on meaning, not on a form.

Outline what needs investigating and why, then proceed — no separate approval of the research plan. Reuse valid earlier research.

## 2. Investigate real alternatives

Research only materially different approaches. Prefer current official documentation and real implementations; verify time-sensitive support, compatibility, security, entitlement and cost against the current official position. Use real operational cases and recent issues/discussions to learn recurring strengths and failures; community posts count only in their context. A README, star count, marketing page or single anecdote is not behavior.

For any material tool, library, product, Skill, plugin or reference: check the actual implementation and declarations, maintenance and release status, recurring issues, integration friction, dependencies, security/permissions and license fit. Separate what is usable now, what needs installation or connection, and what is only an example. If evidence supports only one viable option, say why instead of inventing competitors.

Prefer the current agent and native tools when sufficient. Where a specialist tool offers a real advantage, consider how a beginner would install, use, review and maintain it; do not assume a new token or automatic connection.

### 2.1 Delivery, runtime and lifecycle cost

Start from where the user meets the problem and uses the result. Separate:
- the user need (e.g. "use it on my phone"), the primary and any supporting product surface, the actual execution runtime, and replaceable frameworks/providers;
- where and when computation runs (browser, device, local process, cloud, agent, background) and whether any always-on service is really needed;
- install/update friction, platform restrictions, permissions, integrations, lock-in and exit options;
- accounts, authentication, entitlements, credential owners, data persistence/sync, external data transfer, offline needs and provider failure modes.

Developing with a coding agent is not evidence that the agent can be the product's runtime. Where an AI provider or runtime is a product dependency, verify current official SDK/integration and third-party authentication/entitlement support, and decide who selects it (fixed, operator-configured, user-selectable) when that changes use, topology or cost. If the product needs AI judgment alongside deterministic computation, consider the split between model judgment and objective validation, state/authority, secrets, permissions, failure and cost — as an option, not a mandatory architecture.

For each viable direction, establish lifecycle cost and dependencies:
- **Build:** tools, AI access or extra credits, hardware, services.
- **Distribute/deploy:** fees, domain/store, hosting; whether a server, database, paid API or always-on process is necessary, avoidable or optional.
- **Operate:** recurring hosting, storage, traffic, APIs, upkeep; which user actions cause charges.
- **Payer:** user's own account/key, included subscription, operator, or a mix; free/included limits; what happens at quota; how costs are made visible before they occur.

For each estimate give the official source, date checked, currency, billing period, workload assumptions, included limits, uncertainty and payer. Distinguish already-owned from additional cost, unknown from inapplicable, and free tools from free operation. A consumer subscription does not imply third-party API access.

### 2.2 Build and verification feasibility

For executable software, compare suitable stable languages, frameworks, runtimes, packaging and data technologies on support, maintainability, security, fit, existing code, performance, ecosystem, deployment, cost and how well AI tools work with them. Keep an adequate existing stack when the direction is unchanged; when reopened, compare keep / partial rebuild / replace by future value, not sunk cost.

Establish how the product can be validated repeatably: local tests, type/lint/build/schema checks, representative integration and negative tests, needed credentials and services, and — for Git-backed projects — a realistic CI route. An ordinary folder does not need Git or a remote just to run tests. Recommend; do not implement.

## 3. Carry decisions forward, do not make them

Present the evidence, a recommendation and real alternatives for the stack, surface, runtime, provider selection and cost model. **These are decided with the user in `design.md` §1** (OM §5.2), not here — even when one option is clearly better.

## 4. Qualify external foundations and references

Decide what evidence a reused external source needs by what the product would **inherit** from it, not by its size or name:

- **Ordinary dependency, starter/scaffold, isolated library or bounded mechanism:** verify the needed behavior and interface, exact version/source, license and notices, dependencies, compatibility, security and maintenance, and how it will be integrated and validated. A scaffold may create the initial structure without adopting an upstream product's architecture. If code is copied or forked rather than consumed through its interface, also verify modification and redistribution rights. No full teardown just because code is reused.
- **Product-wide foundation:** an external implementation whose interconnected responsibilities, behavior, state, runtime or architecture would become the new product's starting point. Size does not decide this: a small codebase can be one; a large library usually is not. Renaming a product fork as a "scaffold" or splitting it into pieces does not avoid qualification.
- **The project's own assets:** judge them from current project evidence and authority; they are not an external foundation. External source that entered the project through copying, forking or internal staging keeps its original reuse and qualification requirements; moving it into the project does not make it an own asset.

When unsure, list what would be inherited versus designed independently, and which unexamined upstream behavior could affect the product. Require wider qualification only when the plan relies on that behavior.

Labels for reference candidates:
- **REFERENCE** — verified design or mechanism evidence within stated coverage and unknowns. It adopts nothing and grants no copying rights by itself.
- **BASE** — a qualified external product-wide starting codebase. **Must** have: a completed full teardown whose final audit reports `CROSS_SYSTEM_SYNTHESIS_READY: YES` for the exact source identity (`teardown.md`), the exact reusable source identity, and verified legal and technical reuse boundary (license, attribution, dependencies, build/runtime/provider requirements, third-party and private parts).
- **NO_USE** — insufficient evidence, rights, fit or benefit.

An incomplete teardown cannot qualify a BASE or a complete product-wide REFERENCE; individually verified mechanisms may still be cited with precise limits. Prefer one coherent foundation; never assemble several whole-product bases by assumption. If materially different foundations remain viable, carry that decision into design.

## 5. Preserve meaning when synthesizing

Reading everything is not proof that the synthesis kept the meaning. When the evidence or the user's retained scope contains material inventories, capability/owner maps, dependency chains, explicit "do not omit" requirements or existing behavior to adapt, record for each material item: where it came from, its necessary meaning, and its disposition — design input, retained with adapted owner, deferred with trigger and owner, or excluded with reason. Keep relationships (inputs/outputs, owner/authority, dependencies, state/precedence, failure/recovery, human decisions) where they matter; a feature label alone does not preserve a mechanism. Use an ordinary working note, not a permanent registry. Name the originals that design must read directly. An omission without a disposition means reconciliation is incomplete.

When evidence conflicts, explain the competing claims, their conditions, dates and strength, and the effect on design.

## 6. Confirm the product with the user

Show the product concretely in the user's language: a representative task for each distinct role, a flow, a screen sequence or whatever explains it best. Include what it does, who uses it and how, what is in and out of scope, and the material cost, data and deployment constraints. Point out consequential assumptions and what research changed. Update the representation when the user revises the idea.

Get the user's confirmation of the product concept and whether it is defined enough to design. Record the confirmed purpose, capabilities, experience, representative flows, scope/exclusions, constraints and observable success criteria in the Blueprint (or equivalent), keeping open ideas visibly separate. No separate PRD, mockup or approval workflow is required. If material intent is still unresolved, keep the research and the exact open choice and stop before design.

## Done when

The material questions have enough evidence for the design decisions, remaining unknowns are named, the product concept is confirmed, required foundation qualification and source dispositions are resolved, and more research is unlikely to change the conclusion. Volume of research, number of candidates or sources are not quality measures.

## Return

Provide, in whatever structure suits the project (sections of one document are fine):
- the product-intent text and its status (confirmed or provisional) with the confirmation evidence and open choices;
- material findings with sources, versions/dates, evidence strength and uncertainty, including recurring failures;
- candidate comparisons and the recommendation for delivery, runtime, provider selection, stack, validation/CI and lifecycle cost;
- REFERENCE/BASE/NO_USE results with exact source and reuse boundary;
- design inputs, preserved-meaning dispositions, originals that design must read, and which decisions are due now, in design, or later.

For a bound project, save research where the project keeps evidence and read it back; changing an adopted product-intent document requires `authoritative-update.md`, not a research save. For unbound planning, hand over complete portable material without inventing storage.

A research result is not permission to design, adopt or implement. Continue to `design.md` only within an authorized broader request; otherwise report and stop.
