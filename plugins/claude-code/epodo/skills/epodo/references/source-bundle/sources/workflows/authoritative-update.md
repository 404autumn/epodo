# Authoritative update — adopting a reviewed contract change

**Use when:** an already decided and authorized change must be written into the project's active product-intent or technical contract (from `design.md`, an inspection's Frozen Update Scope, or a confirmed decision awaiting materialization).
**Read with:** `OPERATING_MODEL.md`. Read `inspection.md` §2 and `inspection-document.md` §2 as quality criteria (using criteria is not running an inspection).
**Goal:** the exact reviewed change is active at its owner, read back and verified.
**Not in scope:** deciding new product or technical meaning, running other workflows, ordinary non-authoritative document edits (those need no special route).

## 1. Entry

Bind the project, management mode, active authoritative path/version (or verified absence for a first materialization), root/ref/HEAD and the relevant file/working-state baseline (OM §3). Establish the confirmed purpose, minimum scope, decision evidence, permitted effect, required review/validation and dependent pointers or companion documents. Read the affected contracts directly; reuse complete prior reviews and settled decisions. For a received candidate or Frozen Update Scope, verify its exact identity, baseline, scope and prerequisites; a changed identity or meaning requires reconciling the affected evidence, never silent expansion.

Preparing a candidate and adopting it are distinct effects. One authorization can cover both (for example an authorized design-to-development request); access that suffices for one does not imply the other. A cloud agent or worktree may prepare and submit a candidate where authorized, but cannot grant maintainer approval, protected-branch writes or merges.

**Must:** do not start writing if target, active source, authorized meaning, permission or verification cannot be established — report the missing prerequisite. Reconcile drift and existing unrelated edits first. For several coupled documents or pointers, prepare them in dependency order and review the coherent set together; several files do not require repeated approvals. Product and technical contracts may change separately; reconcile coupled meaning without rewriting an unchanged owner.

## 2. Prepare and review the candidate

Keep the original active content recoverable. Follow the project's change control:
- **Git with review or protected branches, or a broad/high-risk change:** use an authorized separate work branch, not a direct edit of the authoritative branch.
- **Solo Local Git with a clean tree and no review process, for a bounded change:** committing on the current branch is acceptable, because the prior baseline remains recoverable from history; verify that before writing. Project rules requiring a branch or a distinct integration step always apply. Do not commit directly to a protected or project-reserved branch.
- **Ordinary folder:** capture the exact before-state and confined path (including verified absence for a new file). When prior content must remain recoverable and existing history or recovery mechanisms cannot restore it, establish an authorized recovery copy before the active write; no artificial Git, branch or staging system.
- No bypass of a required first commit when HEAD is absent (OM §3.2).

Change, consolidate or remove only the approved meaning in its owner, applying the simplification and document-quality criteria. Preserve required normative strength, safeguards, authority, validation, failure and stop meaning. Keep internal provenance, parameters and debug identifiers internal unless an approved need promotes them. Leave no competing old/new contracts or second owner, and change no unrelated rules.

Inspect the actual difference against the bound baseline (the materialized work-branch diff for Git; the proposed difference against the captured before-state for a folder, with a real post-write diff still required). Verify every changed meaning, omission, addition/deletion, scope, cross-document consistency and dependent pointers. Reuse identical earlier review rather than repeating it. Correct only this operation's own defects; **never** revert or absorb unrelated pre-existing work — if it makes the update unsafe or unprovable, stop the affected adoption.

Freeze one final reviewed text, exact target identity and companion set. Finalize content before computing any required hash or updating dependent pointers; synchronize only contractually required paths, versions and hashes. A confirmed product-intent owner is never "optional derived material"; genuinely optional derived views are not a gate. A changed candidate needs affected re-review before it is eligible. Review readiness does not authorize adoption.

## 3. Materialize

Immediately before each authoritative effect (write, integration/merge, pointer change), re-observe the exact target/ref/root and relevant before-content, the reviewed candidate set, current authorization, and required review, validation and change-control conditions. Reconcile only affected drift; stop the dependent effect if requirements no longer hold. Earlier preparation does not establish later preconditions.

Write through the project's native authorized path (GitHub work-branch/blob route, Local Git working tree and index, or a confined native file write) directly from the reviewed text, not by re-authoring an uploaded artifact. If a user-facing copy is needed, derive it from the same text and check they match. Importing exact reviewed text is fine when identity, target, scope, diff and readback prove the same bytes.

Read back and verify the exact content. For Git, use the project's review/merge or local integration process, required checks and reviewer authority; a prepared commit or PR is not adoption. Integrate a coupled set as one reviewed change where supported. For folders, use native writes and recovery mechanisms and do not assume atomicity across files. No extra transaction, write or permission engine.

**Uncertain or partial transitions** (OM §2.2 and OM §7.4): observe the active ref/root/path, changed and unchanged files and pointers; distinguish isolated candidate, active bytes changed with acceptance pending, partial set and unknown. Preserve the reviewed set, before-state, last accepted baseline and pending checks. Complete or restore only what evidence and authority support, without replaying confirmed effects. No automatic rollback or force update.

## 4. Verify after adoption

Verify the authoritative source at its active branch/root/path and revision: final content equality, required pointer/companion identity and contractual consistency. For Git, re-observe the authoritative ref after integration (a success response is not enough); for folders, read back and compare before/after. When a transition requires a recoverable prior baseline (for example broad reorganization), confirm the prior content is still recoverable through history or the existing recovery mechanism — no duplicate backups or destructive restore test. Complete the post-change inspection of active meaning and required validation; content equality is not semantic correctness, and candidate review is not adoption review. Keep negative evidence where a check cannot close.

## Done when / Return

Report accepted adoption only when scope, materialization, required recovery evidence, post-review and validation are all supported. Return the changed owners/files, baseline and resulting identity, diff/validation/consistency evidence, and remaining work or the exact blocker. If only preparation or review was possible, deliver the reviewed content/diff and name the unapplied integration and verification. If an effect happened but acceptance is still open, say so.

A standalone update ends here. Within broader authorized work, return the result so that work can choose its next dependency without new approval for unchanged scope. An adoption does not by itself authorize implementation, release or another contract change.
