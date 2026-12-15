<!--
Blueprint starter — optional, non-authoritative authoring aid for workflows/design.md.
Use it only if it helps. An existing project structure may be better. Merge, rename, drop or
split sections (into linked owners) by actual relevance; never fill a section for form's sake.
One owner per meaning. Delete this comment and every unused prompt from the final document.
The finished document must stand on its own without epodo.
-->

# [Project] Blueprint

> Path, version/status and date per project convention. A reviewed candidate is not an adopted contract.

## 1. Product intent

Confirmed purpose, users and roles, capabilities, experience, representative flows, scope and exclusions, and observable success criteria (from research). Keep open ideas visibly separate from confirmed meaning. If a product-intent document already exists, reference it instead.

Which quality, accessibility, compatibility, performance, availability, durability or cost requirements actually shape design and acceptance?

## 2. What this contract governs

What this document owns, and what is owned elsewhere (schema, configuration, runtime, other documents). Decision and change authority, normative strength and conflict handling if needed. Stable intended meaning only — current facts, open work and history live with their own owners (link them only where relevant).

## 3. Surfaces, runtime and deployment

Actors and responsibility boundaries. Primary and necessary supporting surfaces; where and when execution happens; required local/hosted services; installation, access and updates; offline needs; platforms; accepted dependencies and lock-in. Keep user need, product surface, product runtime and development tools distinct.

Principal technical choices and the user's decision or bounded delegation (incidental versions stay in manifests). Accounts/entitlements, credentials, persistence and data transfer responsibilities.

Lifecycle cost: development, deployment, operation, who pays, what triggers cost, included/paid limits, behavior at quota, required services. Link current pricing evidence rather than freezing prices here.

## 4. Responsibilities, contracts and data

Only the necessary components: responsibility, owned data, explicit non-ownership, invariants and verifiable interfaces (reference exact schema/config/API owners rather than duplicating them).

Representative paths: user action → surface → owner → processing → persistence/runtime/external effect → result → recovery, plus exceptional paths that affect correctness.

Canonical vs derived/transient data, readers/writers, lifetime, identity, ordering/time, provenance, versions, invalidation and synchronization — only where they matter.

## 5. Trust, effects and recovery

Human, AI, deterministic and external decision/authorization boundaries. Authentication and access, sensitive data and secrets, external transmission, privileged effects. Failure classes, detection, partial/unknown effects, retry, recovery, migration/compatibility, backup/rollback, degraded modes. Only the safeguards, signals and audit evidence that real risks need.

## 6. Foundation and evolution

Existing assets, ordinary dependencies and bounded reuse that are justified. If an external product-wide foundation (BASE) is used: qualified exact source, reuse boundary, rights, dependencies and KEEP/REMOVE/REPLACE/ADD. What counts as a change needing review here (new shared concepts, responsibility, security, behavior, delivery) versus interchangeable implementation. Sequencing only where a real dependency, recovery or validation requires it.

## 7. Validation and acceptance

Repeatable validation entrypoint; behavioral, negative and failure tests; distinct runtime, integration, user or live evidence. CI where applicable: purpose, trigger, candidate identity, cumulative coverage, and what a pass cannot prove (ordinary folders use local checks). Completion evidence for the intended outcome. Deployment/lifecycle checks and observability where needed.

## 8. Open design questions and references

Only material open questions: owner, impact, when they must be resolved. Decision rationale and source identities live with existing evidence owners; link them. Optional diagrams must agree with this text and own no competing meaning.
