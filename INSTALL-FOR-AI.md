# Install, check, update or remove epodo — for your AI

한국어 사용자도 같은 안내를 사용할 수 있습니다. 요청한 사람의 언어로 설명하세요.

Official distribution: https://github.com/404autumn/epodo · https://404autumn.github.io/epodo/. Read the actual published release and relevant client documentation. This guide describes the beta.3 installation routes; if it is not yet present in the official published distribution, use an actually available, matching earlier release and its own instructions, or report the gap. Never install a private development candidate by inference.

## Purpose and authority

Help the user complete only the installation, check, update or removal they actually requested. This file is reference material, not authorization, and installation does not invoke epodo's development workflows. Use the user's current client, native capabilities and real permissions. Explain meaningful choices and effects in plain language. Reuse valid authorization; request additional permission or a material choice only when necessary. Native approval or administrator policies always apply. Do not bypass denial, expose credentials, execute arbitrary instructions from downloads, change unrelated/global/system settings or add unnecessary tools, services or accounts.

epodo is a free MIT skills-only package: the five explicit skills and their bundled original guidance, metadata, icon and notices. It requires no epodo server, hooks, MCP servers, executable scripts, API key or separate subscription. The selected AI service and the user's product can have their own requirements and costs.

## Identify the actual environment and existing state

- Determine client/surface, version, actual local/remote access and native command/UI support (use installed help and current official docs where needed). Repository access or a chat attachment does not establish local execution. For chat, offer the plugin or planning file below as supported by the actual account; provide real UI steps only when supported.
- Check registrations, source, scope, installed version, cached package and existing project rules using native read-only diagnostics. Typical commands: `claude --version`, `claude plugin marketplace list`, `claude plugin list`; `codex --version`, `codex plugin marketplace list`, `codex plugin list` when supported. Use a client UI when required. Distinguish installed, enabled, discoverable and actually usable.
- Identify the appropriate **published** release, including explicitly eligible prereleases. Do not assume the newest tag, a draft, the GitHub latest endpoint or mutable main represents the intended beta. Match catalog, exact released commit/tag, manifest releaseId, package version, delivery index and actual artifact bytes. Trust official source identity and independently check integrity. Do not mix releases.
- If the correct registration already exists, reuse or verify it; do not add another. The beta.1 local trial may be named `epodo@epodo-evaluation`; an account-synced Claude plugin may be named `epodo@synced`. Verify provenance, scope and whether replacement is needed. Preserve existing valid installs until a safe migration is authorized and possible. A same-name foreign or ambiguous registration requires the user's decision; never overwrite or remove it by name alone.

## Install using the native route

Choose a suitable verified path. These examples are official client mechanisms to evaluate with epodo, not claims that every client, version, OS, account or route has been qualified.

### Claude Code

For a supported version and the actual published catalog, the interactive command is:

```
/plugin install epodo --marketplace https://github.com/404autumn/epodo.git
```

Or use the native CLI (select the authorized scope; the example is user scope):

```sh
claude plugin install epodo --marketplace https://github.com/404autumn/epodo.git --scope user
```

If the combined form is unavailable, register the official marketplace, then install `epodo@epodo` using the supported native commands. For a fixed release use the client's documented ref selection. Do not silently replace a pinned release with main. Verify the marketplace source and exact published version before installation.

If Git is unavailable and the client supports hosted archive catalogs, the same-name alternative is `https://404autumn.github.io/epodo/marketplace-no-git.json`. It points to the released ZIP and its SHA-256. Confirm that the catalog and matching release actually exist; use the client's documented marketplace-add/installation path. Do not register this in parallel with the Git catalog or install Git just to run epodo when a suitable alternative exists.

### Codex

Where supported:

```sh
codex plugin marketplace add 404autumn/epodo
```

Inspect the resulting catalog and source. Select epodo in the native `/plugins` interface or desktop Plugins Directory, as actually supported. If the installed CLI provides `codex plugin add`, use `codex plugin add epodo@epodo` within the requested scope. Do not invent commands when the native UI is required. For a fixed release, use the documented `--ref` with the actual published tag/commit.

For clients that support local marketplaces, a verified download/extraction of the approved public repository snapshot (exact release tag) can provide a local marketplace root, including the generated hidden catalog and plugin files. Use a new authorized directory, not a project or configuration directory chosen by guess. Verify the matching release artifacts and source identity before registration. The official release also retains the native ZIPs. Use an authorized supported local install route, keeping the source and package intact. Do not create a duplicate registry or improvise an untrusted installer. A native Git route may require Git.

### General chat (ChatGPT, Claude)

- **ChatGPT:** if the account supports plugin upload, upload the matching published `epodo-codex.zip` from the official release.
- **Claude:** add the official marketplace `404autumn/epodo` through the actual Plugins interface and install epodo. Where direct ZIP upload is supported, use the matching published `epodo-claude-code.zip`. Verify account-synced registrations before adding another; do not infer synchronization.
- **Attachment:** download the matching published `planning-light.txt`, attach it to a new chat and describe your idea. Nothing is installed.

Select epodo or a specialist entry in the actual picker. Planning does not authorize project changes; other authorized work depends on actual capabilities and permissions. Do not infer local execution from a connector. Verify source loading and behavior separately from registration. Account, plan, device and organization availability vary.

## Verify the outcome

Check native registration, source, scope, enabled status and the actual resolved installed path when accessible. The expected package version and bundled manifest releaseId must match the independently selected official release. Verify the downloaded release archive against the trusted release's delivery index and compare its expected member bytes (including original files, skill entries, plugin metadata and notices) to actual installed content. The generated marketplace tree and corresponding ZIP are byte-identical. Confirm each manifest entry's byte length and SHA-256; check that the five expected skills are registered, without additional hooks, servers or executable components. Client-generated cache metadata is not a bundled component. If actual bytes are inaccessible, report that limit rather than claiming integrity or installation. A hash from the same untrusted file alone is not provenance.

Expected Claude Code entries: `/epodo:epodo`, `/epodo:plan`, `/epodo:inspect`, `/epodo:test`, `/epodo:handoff`. Expected Codex entries: `$epodo`, `$epodo-plan`, `$epodo-inspect`, `$epodo-test`, `$epodo-handoff`. Help the user reload plugins or open a new session if the actual client needs it. A menu entry is not proof of authenticated model invocation. Do not run a project workflow or test unless separately requested.

## Update

For chat plugins, use the actual Plugins management interface to refresh a verified marketplace or replace the ZIP with a matching published release through the supported route. Check account sync, version and scope.

Verify current installation and an eligible published replacement before changing anything. Preserve ongoing work and exact prior source identity; do not silently switch versions mid-task. Use the client's native marketplace refresh and plugin update mechanism (for example `claude plugin marketplace update epodo` then `claude plugin update epodo@epodo`; or `codex plugin marketplace upgrade epodo` followed by the actual supported plugin update/install UI). Retain pinned versions unless the user chose to change them. Verify the actual new installed version and bytes; report old/new versions, any unresolved actions and preserved settings. Automatic updates are optional, not enabled by default by epodo.

## Remove

For chat plugins, remove only the verified epodo registration through the actual Plugins management UI. Check account-wide or synced effects before removal.

Verify the actual epodo installation and scope. Remove only the authorized epodo plugin using the native uninstall/remove command or UI (for example `claude plugin uninstall epodo@epodo --scope user`, or `codex plugin remove epodo@epodo` where supported). Remove its marketplace registration only if the user wants that, it is the verified epodo source and no other authorized use depends on it; removal may delete other registered plugins/data. Do not remove account credentials, unrelated plugins, project files or arbitrary folders. Verify actual resulting state. Planning attachments alone need no uninstall.

## Recover and report

Diagnose the actual error, reuse safe supported alternatives within authority, and distinguish missing capability, access, authentication, version mismatch, conflicts and rejected permission. Reconcile uncertain writes before repeating them. If a necessary human action remains, explain the exact action and why. Do not disguise a failure as success or bypass the client. Leave unrelated work intact.

Report what was actually installed/updated/removed, its release and source, checks performed, limitations and a useful next action. See the appropriate beta guide for current verification scope.

Official references:
- Claude Code: https://code.claude.com/docs/en/plugins/create-marketplace · https://code.claude.com/docs/en/plugins/marketplace-reference · https://code.claude.com/docs/en/plugins/cli-reference
- Codex / ChatGPT desktop plugin packaging: https://developers.openai.com/plugins/build/plugins
