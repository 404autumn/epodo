# Continuity — Handoff and Session Start

**Use when:** the user asks to move work to a new chat, session, machine or coding agent (**Handoff**), or to find out where things stand (**Session Start**: "where are we?", a status request, a new chat with transfer material).
**Read with:** `OPERATING_MODEL.md`.
**Goal:** another session can continue the same goal without losing decisions or repeating accepted work — with current state recovered from real evidence, not from the previous session's claims.

| | Handoff (§3) | Session Start (§4) |
|---|---|---|
| Selected by | The user's request or assent | A start or status request, or transfer material arriving |
| Effects | Writes the transfer record (and authorized issue/Memory updates); **ends this invocation** — never starts the recorded next work, even if the request mentions it | **Read-only by default:** restore, report, stop. Explicit "continue" allows still-applicable authorized work afterwards |

Navigation, ordinary delegation, context loss, old continuity instructions or earlier use do not select either. Neither one completes the Mission. "Ends the invocation" does not mean the chat app is closed.

## 1. Identity and sources (both)

**Bound project.** Establish the current user-selected target and management mode (OM §3.1) before reading project-local continuity. A recent file, working directory, old report or connected repository does not select it; do not switch target because an old Handoff names another. Folders: canonical root and file evidence. Git: repository/worktree, branch or detached state, HEAD, tracked/untracked changes and relevant remote/ref. Read remote state only as far as applicability, permission and receipt require; report unavailable freshness separately. Local readback is not cross-machine receipt; shared Git objects are not shared uncommitted files.

**Unbound planning.** Establish the specific goal and the research/design/review state; no invented project, archive or Git. A planning receiver may use portable evidence without write access to the originating project. Distinguish an inaccessible bound project from genuinely unbound planning. Reading a repository through a connector or attachment does not by itself select it as a write target or archive owner. Without a selected target and actual write authority, deliver the applicable portable Handoff (§2, §3.4), retaining any unresolved storage obligation.

**Source roles** (OM §8): contracts govern meaning, current files/systems establish facts, a Handoff records verified history, issues own open work, Memory holds lessons. Reports, chat and attachments never override these. Read the applicable current authority, instructions and continuity originals completely, plus any originals a record says the Mission, frontier, blockers or next dependency depend on. Defer execution-only checks until an explicit continuation. Keep direct reads, supplied/reported, stale, inaccessible and unverified evidence distinct.

**Versions.** Identify the originating and receiving guidance release. If they differ, reconcile the affected contract and prerequisites using the exact originals; keep valid earlier decisions and evidence with their provenance; do not restart or rerun accepted work. A version string is not proof of installation.

## 2. What a transfer must carry (both)

Keep a coherent, recoverable record of the following meaning (no fixed template, no empty placeholders):
- the Mission and how the current unit relates to it; target, applicable contract/baseline, source/release identities, date and the Verified Frontier;
- material work and results with effect/validation evidence; confirmed choices, constraints, scope, authority and adoption status — marked **CONFIRMED**, **UNVERIFIED**, **NOT_EXECUTED** or **BLOCKED** (no permitted route); reported facts are not verified facts;
- due obligations (with IDs/status where they exist), pending external checks, exact open evidence, non-omission requirements with source pointers, rejected or deferred approaches with reasons and revisit conditions. Never replace an unrecovered obligation set with an empty one;
- the nearest required dependency, the first verification or decision needed, and a usable next-work instruction (executor, scope, prohibitions, authority, prerequisites, required results, validation, acceptance, and what is left to the receiver's judgment — OM §6.4) — for authorized later work, not the receiver's default first action;
- the necessary originals or exact accessible references, reading limitations and changed durable records.

Use originals instead of copying all reports. A reference suffices only if the receiver can actually reach it; otherwise include the files or copyable content. Never expose secrets, irrelevant private data or another project's content. Missing originals stay missing, however well described.

**Portable planning transfer.** Include the research and product-intent text, the technical candidate and review when available, the continuity record and needed companions, each with its own identity and confirmation/adoption status; a provisional candidate stays provisional. Generate real files where supported, otherwise complete copyable text.

**Completeness** is judged against the stage actually reached and the intended receiver: a complete transfer may truthfully contain partial planning or open work if the material, status, omissions and next prerequisites are supplied. Keep delivered material, durable archive/readback and receiving access/binding as separate facts.

## 3. Handoff

### 3.1 Receiver and evidence

Reuse the user's chosen receiving purpose and client; resolve only an undecided material choice. Planning can move before any development environment exists. Explain the supported way to open or attach materials at the receiver; never call an unsupported client official or treat a CLI check as full desktop acceptance. A known release update may be recommended for the receiver but not installed during Handoff. Local development: give the accessible root; remote: the exact repository. No speculative commands, silent client changes, forced installs or credential assumptions.

Recover the Mission, current request, evidence and identity (§1). Before contracts are adopted, use confirmed planning inputs without treating a reviewed draft as authority. If a required source cannot be read or a baseline cannot be established, record the exact gap and make the receiver's first step verification. Choose the next dependency from current evidence (OM §4.2), not the issue list; if the Mission relation is unknown, the next entry is the minimum verification. A decided but unwritten contract change stays "authoritative sync pending" with its owner and route — do not ask again.

### 3.2 Open work and lessons

Carry every applicable unresolved obligation in the Handoff — including confirmed contract or authority breaches, unauthorized external effects, gate bypasses or false completions that still need repair, prevention, cleanup or decisions, even when not blocking. Speculation, unexplained failed reports or unrelated optimizations are not confirmed issues. Handoff never edits contracts or repairs code; confirmed but unapplied decisions are carried as pending. Include meaningful active-baseline transitions from this session in order (previous/new identity, evidence, structural/behavioral classification, reason, essential changed and preserved meaning). A version change alone is not a lesson. Include the authorized reason and actual post-sync evidence or change reference for each material baseline transition; identify mixed structural/behavioral changes as such.

**Issues, when warranted.** Create or update a separate issue record only when its durable role, a project rule or downstream need warrants it. Reuse the project's issue system; if a bound project needs one and has none, a simple project-local file (for example `docs/issues/OPEN_ISSUES.md`) is enough. Record problem, evidence, impact/blocking, status, next action and references; mark a needed contract change rather than authoring it. Create only warranted new unresolved items; update a matching record for changed evidence, status or resolution; leave current records unchanged. Resolved work does not create a new open issue. If a separate record is unnecessary, carry the obligation and material deferral reason in the Handoff. No empty owners, duplicates or per-item CREATE/UPDATE/SKIP reports. Another project's obligation stays with its owner, and writing there needs separate authority.

**Long-term Memory, when warranted.** Store a lesson only if all hold: likely useful in later sessions; not easily and accurately recoverable from a current owner; material to future judgment; not a duplicate; based on reviewed, decided or resolved work. Keep rationale, decisive evidence, conditions and revisit boundary — never progress, frontier, next action, open issues, raw logs/diffs/Handoffs, speculation, secrets or directly readable facts. Reuse the project's Memory; for a genuinely eligible first entry, one Markdown file (for example `LONG_TERM_MEMORY.md`) suffices. Store or consolidate eligible lessons, and correct materially stale/conflicting relevant knowledge within authority. A closed incident is neither automatically eligible nor ineligible; its reusable lesson is distinct from unresolved repair. No Memory for unbound work or merely because a session ended; no search or reorganization merely to prove no change. If actual retrieval/edit/consistency friction warrants later consolidation, record the evidence and minimal candidate, not a mandatory next action. A large file alone is no reason.

Any issue or Memory write uses its owner, authorized scope, current content (or verified absence), a native write and readback, preserving unrelated content. Without authorization or verification, record it as pending with exact owner, path and change. Include material record changes and consequential unapplied updates in the single Handoff, without duplicating existing records. With no bound owner, preserve material in portable continuity, not a fictional file or another project's archive.

### 3.3 Write, verify, make reachable

Before writing, check that §2 content is sufficient, target and authority are fixed, limits are explicit, obligations are accounted for and the next entry is the real dependency or required verification. For an uncertain earlier mutation, reconcile first (OM §7.4).

**Bound work:** reuse the project's Handoff archive or create `docs/handoffs/`. Verify destination identity, confined path and an unused filename immediately before writing; write a new complete date/session-named Markdown record titled "Handoff" — **never overwrite earlier Handoffs**. Prefer a direct repository/file write over an attachment. Read back the exact content at the target.

If the receiver works on another machine, remote or worktree, verify that continuity-critical material (the new Handoff, referenced candidates, files/commits, changed issue/Memory owners) is actually reachable there. If a shared remote is the project's real continuity owner, publish under its authorized contract and verify the branch/head. **Must:** never merge, promote, commit unrelated changes, expose secrets, reset/rebase/stash/force-push or delete work just to transfer; no new remote just for a Handoff. If archive or receiving access cannot be established, record the originating project and local-only paths/refs, the exact gap and the receiver's first check, and provide complete portable material — no fallback to another archive or forced publication.

### 3.4 Report and end

Report the outcome in plain language, distinguishing:
- **Complete durable transfer** — archive written and read back, receiver access verified, originals and obligations preserved.
- **Complete portable transfer** — everything required at the stage reached delivered in usable form, with no missing original and no unmet archive requirement (unbound planning needs no archive). Say that the new session's reading cannot be observed from here.
- **Limited transfer** — name the exact missing source, archive, access or proof and provide what is available. If portable material is complete but a required archive failed, report those two facts separately.

Unfinished project work does not make a transfer incomplete. If a saved, reachable record suffices, give its location and the essential position without reprinting it. Otherwise give the complete portable material. If the client transfers context automatically and verifiably, use it. Otherwise give **one copyable first message** for the new session in the user's language: receiving intent and target (or planning goal), the materials to attach, stage/review status and the first check, ending with Session Start's restore-report-stop. Explain only the necessary opening/attachment steps; do not promise unsupported slash commands. Then end — do not start the next dependency.

## 4. Session Start

### 4.1 Intent

A plain start, status or "where are we?" request means **restore and report, no mutation**: no branches/worktrees, edits, sync/import, installs, validation/CI or workflow stages just to report readiness. A previous "ready" verdict or a Handoff's continuation instruction is not current authority. A request to continue, resume or keep working ("restore and continue") allows the still-applicable work without a second confirmation, within prerequisites and permission. When restoration is a step of another operation, return its result to that operation (§4.5).

**Planning receipt** stays non-mutating toward any project: establish the goal, intended continuation or reopened scope and origin; read the receiving planning sources and the transferred research, candidate and review material completely; keep partial/reviewed status. A portable file does not prove repository freshness, adoption or admission. Then report, or — when explicitly asked — continue the non-mutating research/design. Moving into development later requires a selected target and adoption prerequisites.

### 4.2 Project and continuity originals

For bound receipt, establish target, current client instructions and project authority (§1) before reading continuity. Read the current product-intent and technical contracts (or equivalent owners) completely; before the first adopted design, read the research/design originals and candidate — design evidence is not adoption.

Find the latest applicable Handoff only in the exact target's own archive; check newer entries if picking an older one and note why they do not apply; dates and names alone do not prove applicability. Verify its stated target and identity; read it completely. If none exists, reconstruct only supported facts and say so — create, edit or move no record. If it names a different worktree, check that content is reachable without rebinding; inaccessible local state stays unknown.

Read material attachments and directly required originals (§1). Consult project Memory for relevant rationale and issue records for open work as needed — no exhaustive inventory, no creating or updating either during restoration. Stale Memory alone is not a blocker. Never assume missing local-only work was deleted, merged or accepted elsewhere.

**Portable or limited transfers** (including older no-repository or "LIMITED HANDOFF" reports): keep the real origin, whether it was bound, limitations and supplied originals; read the full report and research/design materials; reconcile release and current baseline; verify product-intent confirmation, the technical/cost choice or delegation, and final review before treating a candidate as reviewed. Keep incomplete stages and decisions; do not re-ask what is verified and unchanged. Recover established required actions and any earlier effect or acceptance claims from trusted evidence where available and authorized. A copied status label (for example ACCEPTED or RETURN_VERIFIED) or a filename is not proof of admission or acceptance. If an older transfer relies on proof this environment cannot verify, report exactly what is missing; never invent it or start anything just to reconstruct it. A missing archive does not invalidate accessible planning input.

### 4.3 Git/file state and drift

For Local Git, establish repository/worktree, branch or detached state, HEAD, tracked/untracked changes, relevant upstream and its relation (aligned, behind, ahead, diverged) when freshness matters, using the minimum read-only remote comparison. Restoration never updates refs for mutation, integrates or syncs. **Must:** never reset, rebase, stash, force-update, delete or overwrite dirty/ahead/diverged/detached state; identify and preserve local-only work. With explicit continuation, a clean, simply-behind checkout may fast-forward non-destructively where the project permits and it is needed; verify the result. If the remote is unreachable, do not promote last-known status.

Reconcile the active contract and current facts with the Handoff, reports and issues; apply OM §2.2 when the active source differs from the last accepted contract. Current facts supersede stale claims but do not make normative changes accepted. Restore evidence qualifications, confirmed choices, progression, frontier, rejected/deferred paths, open work and next instruction. If an older record lacks a Mission, recover it from the current goal and authority, not the session's bounded purpose. Do not redo work or tests just to reproduce an accepted frontier.

Name each mismatch or missing source, authority, contract, target, obligation set, baseline, evidence, Mission or dependency, using CONFIRMED / UNVERIFIED / NOT_EXECUTED / BLOCKED. A FAIL or BLOCKED report is not repair permission. Block only dependent work; a non-blocking discrepancy does not stop restoration. Never guess or silently empty the obligation list.

### 4.4 Report

Keep the full restoration evidence internally (and in existing owners); give the user, by default, only:
1. where the project stands relative to the goal — the target and the last verified meaningful result, in plain language;
2. any material open prerequisite, limitation, unexpected change or real blocker;
3. the recommended next work and why, with a required user action only if needed.

A few sentences usually suffice. No routine lists of files read, hashes, branch/HEAD, internal verdicts, repeated Handoff text or empty categories — include exact identifiers only when a decision, discrepancy, effect or recovery needs them. Do not invent blockers; never hide material uncertainty, pending acceptance, wrong-target risk or an actual mutation. With explicit continuation, give the essential position briefly and proceed. Create no restoration report file.

For a planning transfer received in a development project: restoration-only reports what remains (target/baseline, evidence storage, unfinished research/design/review, adoption) without creating or importing files. Explicit continuation stores and reads back the necessary supplied originals and review evidence at the project's owners, preserving existing material and resolving real conflicts, reconciles the baseline and resumes unfinished work before adoption; only a reviewed, current candidate can go to `authoritative-update.md`. Optional setup or bootstrap never comes before necessary design and adoption.

### 4.5 Return and continuation

**Called by another operation:** return restoration evidence, target, frontier, obligations and next prerequisites to that operation; never start a different successor.

**Reopened design:** keep the old next action only as evidence, apply OM §4.4 after restoration, and route to the needed research/design/inspection only within authorized scope. If the request was only for restoration or route advice, stop after the result.

**Standalone:**
- **Restore only:** stop after the report and recommendation. Report needed mutations rather than doing them.
- **Explicit continuation:** confirm the still-applicable Mission/dependency, target, authority, capability and required sources/validation; reuse the carried next instruction and executor when still valid, re-evaluating only what changed; do not change routes for preference or restore again. Missing prerequisite → its minimum verification or decision; real blocker → report it. A different next target needs current authorized binding. Use `development.md` for external-agent instructions.
- **Planning continuation:** stays within the selected planning scope; no project writes or admission claims.

Never let issue or Memory administration replace the goal, promote unverified results, skip required validation, retry rejected approaches without new reason, or manufacture unrelated repairs. A completed restoration is not proof of readiness or completion.
