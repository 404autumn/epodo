# epodo 0.1.0-beta.4 — Start and evaluate

[한국어](BETA.md) · [Website](https://404autumn.github.io/epodo/#en/home) · [Release](https://github.com/404autumn/epodo/releases/tag/v0.1.0-beta.4)

epodo is free under the MIT License. This guide describes the beta.4 distribution. Actual support is limited to the evidence recorded for that release. AI account, subscription, usage limits and product operating costs are separate.

## 1. Install

Install the epodo plugin in the AI you already use. Install the ChatGPT and Claude plugins in a desktop web browser. Available menus and methods vary by account, plan and organization settings. Check existing and account-synced registrations to avoid duplicates.

### Ask your AI to install

If you use a coding agent, ask it to install epodo using the request below. This is the simplest method. If you are new to coding agents, follow the service’s official setup guide first.

```
Read https://github.com/404autumn/epodo/blob/main/INSTALL-FOR-AI.md, install epodo for my environment, and check that it is installed correctly.
```

The [AI installation guide](INSTALL-FOR-AI.md) helps the agent choose an appropriate native route, inspect existing installations, and verify actual results. Make user decisions only when needed.

### Install directly

| AI | How to install |
| --- | --- |
| ChatGPT | Download [epodo-codex.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-codex.zip), then use Plugins → Add → Upload plugin archive. ChatGPT uses the same file as Codex. |
| Claude | In Plugins → Add → Add marketplace → Add from repository, enter `https://github.com/404autumn/epodo`, sync and add epodo. Where ZIP upload is supported, use [epodo-claude-code.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-claude-code.zip) instead. |
| Codex | Run `codex plugin marketplace add 404autumn/epodo`, then `codex plugin add epodo@epodo` in a supported CLI, or select epodo from the Plugins directory. |
| Claude Code | Run `/plugin install epodo --marketplace https://github.com/404autumn/epodo.git`. |

See the [website installation guide](https://404autumn.github.io/epodo/#en/docs/install) for the ChatGPT and Claude screen-by-screen examples and detailed installation routes. The GIFs illustrate installation based on beta.2 screens, not recordings of completed beta.4 installations.

### Other installation routes and checks

The following examples apply once the matching beta.4 release and marketplace catalogs are actually published. See §5 for evidence limits.

For a Claude Code client supporting hosted archive catalogs without Git, evaluate the [HTTPS catalog](https://404autumn.github.io/epodo/marketplace-no-git.json) instead. Do not register both sources under the same name. The release ZIPs remain available as alternatives. Verify source, version and permissions and use the actual supported native route described in the [AI installation guide](INSTALL-FOR-AI.md).

## 2. Select epodo

Select epodo in the chat or session where you want to work. You do not need to start a new project.

| AI | How to select |
| --- | --- |
| ChatGPT | Type `@epodo` and choose epodo from the results |
| Claude | `+` → Plugins → Epodo → epodo |
| Codex | `$epodo` |
| Claude Code | `/epodo:epodo` |

Display names and menus may vary by app or account. Reload plugins or start a new session if needed.

## 3. Ask as usual

Select epodo and ask as usual: ask questions, write documents, plan, develop or improve existing work.

Plan, Inspect, Test and Handoff are useful optional shortcuts. You do not have to use them or follow a fixed order.

In chat, select the relevant feature. In a coding agent, use the shortcuts below. Feature names and selection methods may vary by chat app.

| Purpose | Codex | Claude Code |
| --- | --- | --- |
| Main | `$epodo` | `/epodo:epodo` |
| Planning and design | `$epodo-plan` | `/epodo:plan` |
| Expert inspection | `$epodo-inspect` | `/epodo:inspect` |
| Guided user testing | `$epodo-test` | `/epodo:test` |
| Handoff | `$epodo-handoff` | `/epodo:handoff` |

Installing does not start work or grant new permissions. Choosing Plan does not authorize project changes.

When your current environment cannot do the work you need, continue in another chat or coding agent with a handoff. Bring the required same-release guidance, planning and design materials, and the supplied first message. Distinguish status-only restoration from continuing work. Your product is intended to remain usable and maintainable without epodo.

## 4. Manage and alternative files

### When plugins are unavailable

To start without installing anything, attach the [planning file `planning-light.txt`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning-light.txt) to a new chat.

> Use the attached epodo materials to help me plan my idea.

It includes guidance for planning, design and continuing work. If you need more materials, use the [full planning text](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning.txt) or [archive of individual guidance files](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/sources.zip) from the same release. No installation, repository or technology choice is required just to plan.

Ask your agent to check epodo, update it to the appropriate published version, or remove only epodo, using the [AI installation guide](INSTALL-FOR-AI.md). Preserve ongoing work and settings. Verify the actual installation name, source and scope. Do not blindly remove a prior evaluation registration or create duplicates.

| File | Purpose |
| --- | --- |
| [planning-light.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning-light.txt) | Start planning |
| [planning.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning.txt) | Complete planning materials |
| [sources.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/sources.zip) | Individual originals and notices |
| [epodo-codex.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-codex.zip) | For ChatGPT upload or alternative Codex installation |
| [epodo-claude-code.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-claude-code.zip) | For alternative installation in Claude chat or Claude Code |
| [manifest.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/manifest.json) · [delivery.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/delivery.json) | Matching release identity and SHA-256 values |

Use the actual published release evidence to verify identity and bytes. A matching hash alone does not prove a trusted source. [Historical beta.1 setup instructions](https://github.com/404autumn/epodo/blob/v0.1.0-beta.1/BETA-en.md) remain at that tag; do not mix release-specific commands or hashes.

Update or remove chat plugins through the app's Plugins management interface. For ZIP installs, use the supported way to replace the package with the latest official ZIP. First check Claude account synchronization and existing registrations. Do not mix materials from different versions during ongoing work.

## 5. Evidence and limitations

| Area | Evidence and limits |
| --- | --- |
| beta.3 candidate (development trial) | Installation, registration and removal tested with pre-release candidates in Claude Code 2.1.348 and Codex CLI 0.178.0 on Linux. Five skills observed in Claude Code. Public-address installation and signed-in AI use are unverified. |
| Earlier beta.1 | Linux/macOS CLI evaluation install, four registered skills, removal, and packaging on three OSs. Not evidence of the new route. |
| beta.4 source and generated packages | See the actual verification record in the matching release notes. |
| GitHub marketplace installation, updates and removal | Requires observed client- and OS-specific results. |
| Claude chat plugin | A beta.2 user report describes successful installation, guidance-file reads, explicit Handoff invocation and transfer file creation. Actual beta.4 behavior still needs verification. |
| ChatGPT plugin | A user report from a beta.2 test ZIP with only product metadata changed describes successful skill registration, instruction-file reads and explicit Handoff invocation. The cause of the internal read error during a natural-language request remains unknown. Actual beta.4 use still needs verification. |
| Desktop and mobile | Actual use still needs verification. |
| Signed-in AI, planning, building, inspection, testing and handoff | Actual user journeys require verification. A successful build is not proof of these outcomes. |

For early trials, use a separate environment without important data. Report issues with release, client/version, OS, request and observed result in [Issues](https://github.com/404autumn/epodo/issues). Never include secrets, personal information or private project originals.

## 6. Contact

For general questions, suggestions or collaboration, email [404autumn.dev@gmail.com](mailto:404autumn.dev@gmail.com) or see the [contact section on the website](https://404autumn.github.io/epodo/#en/docs/beta/contact). Post public bug reports and suggestions in [Issues](https://github.com/404autumn/epodo/issues), and [report security problems privately](https://github.com/404autumn/epodo/blob/main/SECURITY.md). Please don't send passwords, tokens, personal information or private project files. Your email address and message are used only to respond to you.

epodo itself does not collect usage data. The website saves the AI you select in your browser (localStorage) and loads fonts from Google Fonts.
