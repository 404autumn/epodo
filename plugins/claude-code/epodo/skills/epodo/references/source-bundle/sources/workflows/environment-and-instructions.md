# AI environment setup and project instructions

**Use when:** the user asks to set up the AI development environment for a project (permissions, Skills/agents, MCP connections, hooks, project location, Git author), or to write or reconcile the project's standing instructions (`AGENTS.md` and similar).
**Read with:** `OPERATING_MODEL.md`.
**Goal:** the minimum configuration or instructions that solve a real present need, verified at the level actually reached.
**Not in scope:** product or technical design choices, foundation bootstrap, feature work, epodo's own installation.

Environment setup and instructions are **separate responsibilities** with different owners and effects; a request for one does not authorize the other. A new project, an installed Skill, a new session or a missing conventionally named file does not by itself require either. Both can be used directly in an existing project without repeating research or design.

## 1. Entry and facts

Bind target, permission and current sources (OM §2–3). Establish only what is relevant:
- project goal, scope, authoritative design and any separately owned operational rules; current stack, foundation and validation path;
- the actual client and surface (desktop, CLI, cloud, connected chat), version, OS/shell when relevant, tools, project access and current baseline;
- existing settings, registrations, rules and instruction files, their loading order, overrides/imports and owners — read the originals or verify absence; never infer loading or authority from a filename, attachment or agent report;
- the real need, supported invocation and permissions, cost/account/credential boundary and writable owner. Check current official client documentation for uncertain capabilities or syntax. A mobile, cloud or connected chat cannot modify the user's local machine unless it actually has that access.

Keep development tools separate from the product's own surface, runtime, provider, data, cost and deployment; never change product choices to suit available tools. The client owns its configuration, authentication and permission mechanisms; the project owns its code, rules and contracts.

Configuration that depends on a new project's design waits for that design to be adopted. Design-independent setup (choosing a location, fixing an existing client setting) and read-only advice do not. Instruction writes need the accepted product and technical contracts (or equivalent established authority); if that authority is missing, do not write standing instructions.

## 2. Environment setup

Configure only what solves a present need. Discover what the selected client actually supports; these are investigation areas, not a checklist:
- **Model, session and permission mode:** use the user's authorized native permission mode and project-scoped settings; reduce needless prompts through supported scopes, never through broader silent grants. Session-only controls need no repository files.
- **Skills and subagents:** reuse what is installed. Add one only for a distinct repeatable need or a bounded independent task, with a real invocation path, source, permission and owner. No copied instructions or competing workflow owners.
- **MCP and external tools:** inspect existing registrations and whether they actually work. Add only a needed, supported connection using the real account and credential boundary; never invent tokens. A connection is not permission to act.
- **Hooks, automation, parallel work:** use native hooks for evidenced protection or automation while keeping native consent and project checks. Scheduled or looping work needs a real scheduler, trigger, scope, cost and stop condition; documentation alone runs nothing. Use isolated branches/worktrees for parallel work where useful; parallel agents are never required or free.
- **Shared context across clients:** keep shared facts with their owner and use supported references/imports rather than copying bodies; instruction text is §3's job.

**New project location (beginners).** Suggest an editable name and a real location when useful, and explain ordinary folder, Local Git and remote options in plain language (OM §3.1). Verify root, existing contents, conflicts, Git state and access before authorized creation. **Local Git author:** reuse valid existing author settings. Only when one is missing and an authorized commit needs it, explain that local history needs no online account or real contact details, and offer a project-local placeholder (for example `Local User <local-user@example.invalid>`) or the user's chosen identity. Never invent an identity, edit global/system settings silently or impersonate anyone. Before publishing to a remote, explain the visibility and author consequences of a placeholder. Do not initialize Git, add a remote or set an author just to plan or inspect a folder.

Make the smallest change at the exact owner. Confirm current syntax before giving or running a command. Preserve unrelated user, project, administrator and unknown settings. Distinguish project configuration from user/account/global settings. **Must:** no second installer, permission engine or Git executor, and never use another shell or client to get around a denial.

For an authorized target transition (`design.md` §5), change only the affected client connections, names or settings and verify identity, permission and working connection afterwards; a rename is not a reconnect.

If configuration depends on a foundation, toolchain or validation that does not exist yet, return that dependency to `development.md` and resume afterwards. Conversely, never block implementation on optional configuration or instructions.

## 3. Project instructions

The aim is the **minimum** standing instructions that route, execute and verify work through the project's own authority. They are not a copy of the product intent, the technical contracts or epodo's Operating Model.

**Owner and loading.** Read existing instructions, their actual loading hierarchy, the active design and any operational rules. Prefer one concise, common, project-owned `AGENTS.md` where the selected clients actually load it (verify for Claude Code and others against current official support and settings). Inspect `CLAUDE.md`, nested rules, imports, overrides and other client files only as applicable; create a client-specific file only for genuine compatibility or client-only needs. Do not force conversion, duplicate common bodies, or assume repository instructions change client settings. Historical donor conventions are not active instructions. Report a conflict with a separately owned rule; never delete or bypass it.

**Content.** For existing instructions, retain, remove, consolidate, replace or add only what is necessary; if nothing needs to change, report "no change". Preserve unrelated legitimate rules and all security, data and validation safeguards. Help a later agent find current decisions, open proposals and relevant detail using the project’s own sources, including for follow-up questions. Point to the product and technical contract owners and the change procedure instead of restating stack, surfaces, providers, deployment, costs, CI commands or procedures. If required validation does not exist yet, name the missing dependency rather than declaring its absence acceptable. When both client-level and repository instructions apply, put each meaning with its real owner; keep only entry, pointers and environment-specific execution/permission notes where the client can read the full owner. Separate work routes only for genuinely independent work groups with different authoritative sources. Write what you add or change as OM §6.4 describes for an AI reader: where it changes how agents work in this project, state in the project's own terms what they should achieve, which boundaries and required results are fixed, and what is left to their judgment — not a slogan or a copy of epodo's principles.

**Independence from epodo.** **Must:** the instructions work when epodo is not installed. Ordinary work uses the project's own design, rules, user scope, repository evidence, native permissions, protections, verification and change procedure. Remove or narrow inherited text that would automatically invoke epodo or donor workflows (Mission, Next Task, Operating Model, Session Start, Handoff, Memory procedures) just because epodo was used before; do not import their bodies or make them a gate. An optional pointer may remain for explicitly selected epodo operations. Keep historical reports as evidence. When the project is epodo itself, its own contracts and sources are legitimate project rules.

**Delivery.** One coherent output at the selected owner with routing, authority, scope, evidence and stop boundaries — not explanatory duplication. For a file write, establish exact path, baseline and permission; without write access, return the complete text marked "not applied". Before finishing, ask of each sentence whether removing it would lose useful meaning about the goal, loading, routing, authority, protection, required results, agent judgment or verification; remove what serves none of these. If a client setting is a real prerequisite for loading, return that to §2 rather than changing settings as a side effect. epodo's public packages offer no private configuration operations.

## 4. Verify and return

Report the level actually reached; these are distinct facts, not a state machine:
- **Drafted:** a candidate exists; not applied.
- **Applied:** exact owner/path and content or diff verified.
- **Loaded/connected:** verified through the client's real mechanism — a file existing is not loading.
- **Permitted:** the native permission for the claimed capability is confirmed — loading is not a grant.
- **Working:** a bounded relevant behavior observed, where available and permitted.

Mark not applicable, unverified, unsupported or denied honestly; do not broaden effects just to check a later level. Confirm unrelated settings and rules were preserved and no authority or architecture changed.

Return: project, client/surface, responsibility, the reason for each change or no-change, the changed owner/path (or the unapplied text), the evidence reached, and the nearest unresolved prerequisite. Save a separate stage report only when later work, recovery, a consequential decision or the user needs it. A standalone request ends at its scope; a request covering both responsibilities may continue to the other after confirming its own prerequisites. When called from broader work, return the result; never start foundation or development work from here. Never report project completion from setup or instructions.
