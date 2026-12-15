# epodo 0.1.0-beta.2 — Start and evaluate

[한국어](BETA.md) · [Website](https://404autumn.github.io/epodo/#en/home) · [Release](https://github.com/404autumn/epodo/releases/tag/v0.1.0-beta.2)

epodo is free under the MIT License. This guide describes the beta.2 distribution. Actual support is limited to the evidence recorded for that release. AI account, subscription, usage limits and product operating costs are separate.

## 1. Start with an idea

Download the [lightweight planning file](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning-light.txt), attach it to a new ChatGPT or Claude chat, and describe your idea.

> Use the attached epodo materials to help me plan my idea.

No installation, repository or technology choice is required just to plan. Use [full planning text](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning.txt) or the [source archive](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/sources.zip) from the same release if additional originals are needed. To move to another chat or coding agent, bring the actual original materials, plan/design and handoff's first request. Distinguish status-only restoration from continuing work.

If your Claude account offers adding a marketplace in its Plugins UI, you may evaluate the official repository there. Account eligibility, explicit invocation, source access and synchronization to Claude Code still need separate verification. TXT remains available.

## 2. Start building

Open your existing Codex or Claude Code, or follow the provider's official setup guide if you are new. Paste:

```
Read https://github.com/404autumn/epodo/blob/main/INSTALL-FOR-AI.md, install epodo for my environment, and check that it is installed correctly.
```

The [AI installation guide](INSTALL-FOR-AI.md) helps the agent choose an appropriate native route, inspect existing installations, and verify actual results. Make user decisions only when needed.

### Manual installation

The following examples apply once the matching beta.2 release and marketplace catalogs are actually published. See §5 for evidence limits.

Claude Code (supported interactive client):
```
/plugin install epodo --marketplace https://github.com/404autumn/epodo.git
```

Codex (supported CLI):
```sh
codex plugin marketplace add 404autumn/epodo
```
Then install epodo in the supported `/plugins` interface or desktop Plugins Directory.

For a Claude Code client supporting hosted archive catalogs without Git, evaluate the [HTTPS catalog](https://404autumn.github.io/epodo/marketplace-no-git.json) instead. Do not register both sources under the same name. The release ZIPs remain available as alternatives. Verify source, version and permissions and use the actual supported native route described in the [AI installation guide](INSTALL-FOR-AI.md).

## 3. Use and continue

Explicitly select epodo and describe your goal. Reload plugins or start a new session if your client needs it.

| Purpose | Codex | Claude Code |
| --- | --- | --- |
| Main | `$epodo` | `/epodo:epodo` |
| Expert inspection | `$epodo-inspect` | `/epodo:inspect` |
| Guided user testing | `$epodo-test` | `/epodo:test` |
| Handoff | `$epodo-handoff` | `/epodo:handoff` |

Installing does not start work or grant new permissions. Your product is intended to remain usable and maintainable without epodo.

## 4. Manage and alternative files

Ask your agent to check epodo, update it to the appropriate published version, or remove only epodo, using the [AI installation guide](INSTALL-FOR-AI.md). Preserve ongoing work and settings. Verify the actual installation name, source and scope. Do not blindly remove a prior evaluation registration or create duplicates.

| File | Purpose |
| --- | --- |
| [planning-light.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning-light.txt) | Start planning |
| [planning.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning.txt) | Complete planning materials |
| [sources.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/sources.zip) | Individual originals and notices |
| [epodo-codex.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/epodo-codex.zip) | Alternative Codex package |
| [epodo-claude-code.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/epodo-claude-code.zip) | Alternative Claude Code package |
| [manifest.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/manifest.json) · [delivery.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/delivery.json) | Matching release identity and SHA-256 values |

Use the actual published release evidence to verify identity and bytes. A matching hash alone does not prove a trusted source. [Historical beta.1 setup instructions](https://github.com/404autumn/epodo/blob/v0.1.0-beta.1/BETA-en.md) remain at that tag; do not mix release-specific commands or hashes.

## 5. Evidence and limitations

| Area | Evidence and limits |
| --- | --- |
| Earlier beta.1 | Linux/macOS CLI evaluation install, four registered skills, removal, and packaging on three OSs. Not evidence of the new route. |
| beta.2 source and generated packages | See the actual verification record in the matching release notes. |
| GitHub marketplace installation, updates and removal | Requires observed client- and OS-specific results. |
| Claude chat plugin, Codex desktop, mobile | Availability and real use need separate verification. |
| Signed-in AI, planning, building, inspection, testing and handoff | Actual user journeys require verification. A successful build is not proof of these outcomes. |

For early trials, use a separate environment without important data. Report issues with release, client/version, OS, request and observed result in [Issues](https://github.com/404autumn/epodo/issues). Never include secrets, personal information or private project originals.
