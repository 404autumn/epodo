# epodo 0.1.0-beta.1 — Setup and evaluation

> First public beta. epodo is distributed under the [MIT License](LICENSE) and is free to use. These instructions are for evaluation, not a claim of formal support across all environments. [한국어 안내](BETA.md)

The verification described here applies to this exact candidate. Do not mix files from different candidates, even if they have the same beta version number.

`0.1.0-beta.1+source.980fa5acbf7421b7371e86b4f6a3dcb200f64d8593e3f2b739c84bb13c56fe22`

## 1. Which files do I need?

| File | Purpose |
| --- | --- |
| [`planning-light.txt`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/planning-light.txt) | Start planning in ChatGPT or Claude |
| [`planning.txt`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/planning.txt) | Supply the complete guidance in one file when needed |
| [`sources.zip`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/sources.zip) | Additional original guidance and source manifest |
| [`epodo-codex.zip`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/epodo-codex.zip) | Local Codex plugin |
| [`epodo-claude-code.zip`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/epodo-claude-code.zip) | Local Claude Code plugin |
| [`manifest.json`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/manifest.json), [`delivery.json`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/delivery.json) | Identify and check the matching source and artifact SHA-256 values |

Download matching files from the [official beta release](https://github.com/404autumn/epodo/releases/tag/v0.1.0-beta.1). The source archive contains individual originals under `sources/`; you do not need all of them at the start.

## 2. Start with planning

The planning TXT is OS-independent. Start the same way on Windows, macOS, Linux or another environment where ChatGPT or Claude supports file attachments. Actual planning journeys still require verification.

In a new ChatGPT or Claude chat, attach the lightweight planning file and ask: “Use the attached epodo materials to help me plan my idea.” You do not need a finished plan or a repository. If attachments are unavailable, use verified accessible originals from the same release; never assume missing material was read.

AI can organize your plan and design in as many or as few documents as your project needs. To continue in a new chat, request a handoff, attach the matching planning file and actual handoff materials (plus any necessary separate originals), and paste the supplied first message. A status-only request reports and stops; explicitly ask to continue if that is your intent. Planning alone does not authorize development or adoption of a design.

## 3. Prepare a Windows Sandbox evaluation environment

Windows, macOS and Linux are the initial evaluation targets for the development plugins, which use the same ZIP files on all three. Packaging has been verified on all three, and CLI installation and removal on Linux and macOS. Actual Windows installation and use, signed-in AI use and complete user journeys remain unverified. Use the PowerShell instructions in §4 on Windows, or the terminal instructions in §4.1 on macOS/Linux.

For a Windows Sandbox trial, use a sandbox with the feature enabled, internet access and access to your chosen AI account. Keep test projects separate from important data. Files and settings may disappear when the sandbox closes; save any results you need in a safe location first. Do not include credentials or personal data in feedback.

If the chosen CLI is already installed, keep it and check its version. Otherwise use its official setup instructions:

- Codex CLI: https://learn.chatgpt.com/docs/codex/cli
- Claude Code: https://code.claude.com/docs/en/setup

The local marketplace method below adapts the method verified on Linux and macOS CLI to Windows PowerShell for evaluation. Windows native installation and model invocation have not yet been verified. epodo itself does not require a separate server, Node or Git; your chosen AI or product may have its own requirements.

## 4. Install the local plugin

Check `codex --version` or `claude --version`. After obtaining the matching official ZIP and `delivery.json`, open PowerShell in the folder containing them and select the appropriate `$client`. Verify the trusted source and exact release first; a matching hash is not proof of provenance.

If an `epodo-evaluation` marketplace already exists, verify its owner and location before doing anything. Do not overwrite an unknown registration. The following setup stops if its intended test directory already exists.

```powershell
$client = 'codex' # Claude Code: 'claude-code'
if ($client -notin @('codex','claude-code')) { throw 'Choose codex or claude-code' }
$ErrorActionPreference = 'Stop'
$zip = "epodo-$client.zip"
if ((Get-FileHash -LiteralPath 'delivery.json' -Algorithm SHA256).Hash -ne 'aefc35ce3f3e3a94a88516e81c2c513b16b05d41de0491cbce167ccfbd590d88') { throw 'Wrong delivery index' }
$index = Get-Content -LiteralPath 'delivery.json' -Raw | ConvertFrom-Json
$entry = @($index.artifacts | Where-Object { $_.path -eq $zip })
if ($entry.Count -ne 1 -or $index.releaseId -ne '0.1.0-beta.1+source.980fa5acbf7421b7371e86b4f6a3dcb200f64d8593e3f2b739c84bb13c56fe22') { throw 'Wrong release or index' }
if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne $entry[0].sha256) { throw 'ZIP hash mismatch' }
$root = Join-Path $HOME "epodo-beta-0.1.0-beta.1-$client"
if (Test-Path -LiteralPath $root) { throw 'Existing test folder; inspect before proceeding' }
$plugin = Join-Path $root 'plugins/epodo'
New-Item -ItemType Directory -Path $plugin | Out-Null
Expand-Archive -LiteralPath $zip -DestinationPath $plugin
if ($client -eq 'codex') {
  $market = Join-Path $root '.agents/plugins'
  $descriptor = '{"name":"epodo-evaluation","plugins":[{"name":"epodo","source":{"source":"local","path":"./plugins/epodo"},"policy":{"installation":"AVAILABLE","authentication":"ON_INSTALL"},"category":"Productivity"}]}'
} else {
  $market = Join-Path $root '.claude-plugin'
  $descriptor = '{"name":"epodo-evaluation","owner":{"name":"epodo evaluation"},"plugins":[{"name":"epodo","source":"./plugins/epodo"}]}'
}
New-Item -ItemType Directory -Path $market | Out-Null
[IO.File]::WriteAllText((Join-Path $market 'marketplace.json'), $descriptor, (New-Object System.Text.UTF8Encoding($false)))
```

In the same PowerShell session, run only the commands for your chosen client. If a command fails or permission is denied, resolve the issue before proceeding.

### Codex

```powershell
codex plugin marketplace list --json
# After confirming that no other epodo-evaluation registration exists:
codex plugin marketplace add "$root" --json
codex plugin list --marketplace epodo-evaluation --available --json
codex plugin add epodo@epodo-evaluation --json
codex plugin list --json
```

Official commands: https://learn.chatgpt.com/docs/developer-commands?surface=cli

### Claude Code

```powershell
claude plugin marketplace list
claude plugin validate "$plugin" --strict
# After confirming no other registration exists and validation passed:
claude plugin marketplace add "$root" --scope user
claude plugin install epodo@epodo-evaluation --scope user
claude plugin list --json
```

Official commands: https://code.claude.com/docs/en/plugins/cli-reference

Confirm that the correct version of `epodo@epodo-evaluation` appears in the installed list. Open a signed-in CLI session in a new evaluation project. Explicitly select the actual displayed epodo skill.

| Purpose | Codex | Claude Code |
| --- | --- | --- |
| Use epodo | `$epodo` | `/epodo:epodo` |
| Inspect | `$epodo-inspect` | `/epodo:inspect` |
| Test | `$epodo-test` | `/epodo:test` |
| Handoff | `$epodo-handoff` | `/epodo:handoff` |

The candidate's four skill registrations were verified on Linux and macOS. Actual invocation and adherence with a signed-in AI are still evaluation targets. Ordinary development should not activate epodo when it has not been selected.

### 4.1 Install in a macOS/Linux terminal

Check the installed CLI version. Place the chosen ZIP and `delivery.json` in the same folder and open a terminal there. Verify the official distribution source first. Do not overwrite an existing registration. Preparation creates only a new directory and does not change credentials or existing projects. The following block uses Bash. The CLI lifecycle commands were verified on Linux and macOS runners; a complete signed-in beginner journey using this manual guide remains unverified.

```bash
(
  set -eu
  client=codex # Claude Code: claude-code
  case "$client" in
    codex) expected=251c6eb5296a66140beca1ea312963439e08c230da8e864a34d5d85056016988 ;;
    claude-code) expected=d1c66eb13b96f205a5fed91c4b427850af07b2d7dd58f954d02bd61a7c5587a0 ;;
    *) echo 'Choose codex or claude-code' >&2; exit 1 ;;
  esac
  zip="epodo-$client.zip"
  digest() {
    if command -v shasum >/dev/null 2>&1; then shasum -a 256 "$1" | awk '{print $1}'
    elif command -v sha256sum >/dev/null 2>&1; then sha256sum "$1" | awk '{print $1}'
    else echo 'SHA-256 tool unavailable' >&2; return 1; fi
  }
  [ "$(digest delivery.json)" = 'aefc35ce3f3e3a94a88516e81c2c513b16b05d41de0491cbce167ccfbd590d88' ] || { echo 'Wrong delivery index' >&2; exit 1; }
  [ "$(digest "$zip")" = "$expected" ] || { echo 'ZIP hash mismatch' >&2; exit 1; }
  root="$HOME/epodo-beta-0.1.0-beta.1-$client"
  mkdir "$root" # refuses an existing path
  plugin="$root/plugins/epodo"
  mkdir -p "$plugin"
  unzip -q "$zip" -d "$plugin"
  if [ "$client" = codex ]; then
    market="$root/.agents/plugins"
    descriptor='{"name":"epodo-evaluation","plugins":[{"name":"epodo","source":{"source":"local","path":"./plugins/epodo"},"policy":{"installation":"AVAILABLE","authentication":"ON_INSTALL"},"category":"Productivity"}]}'
  else
    market="$root/.claude-plugin"
    descriptor='{"name":"epodo-evaluation","owner":{"name":"epodo evaluation"},"plugins":[{"name":"epodo","source":"./plugins/epodo"}]}'
  fi
  mkdir -p "$market"
  printf '%s\n' "$descriptor" > "$market/marketplace.json"
  printf 'Prepared: %s\n' "$root"
)
```

Only after preparation succeeds, run the commands for the chosen client. Stop and investigate errors or unfamiliar registrations.

**Codex — check existing registrations**

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-codex"
codex plugin marketplace list --json
```

After confirming that no other `epodo-evaluation` registration exists:

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-codex"
codex plugin marketplace add "$root" --json
codex plugin list --marketplace epodo-evaluation --available --json
codex plugin add epodo@epodo-evaluation --json
codex plugin list --json
```

**Claude Code — check registrations and validate the plugin**

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-claude-code"
claude plugin marketplace list
claude plugin validate "$root/plugins/epodo" --strict
```

After confirming there is no other registration and validation succeeds:

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-claude-code"
claude plugin marketplace add "$root" --scope user
claude plugin install epodo@epodo-evaluation --scope user
claude plugin list --json
```

Check the installed list and follow the skill selection guidance in §4. For removal, run only the applicable client's commands from §6 in your terminal. Verify the actual result and do not delete unfamiliar settings.

## 5. Try a real user journey

For example, build a small offline to-do app that keeps tasks when reopened and allows editing and completing them. Choose the product and approach with AI; no specific programming language or framework is required for this evaluation.

- Start planning, continue in a new chat, hand off to development, and create a usable feature.
- Observe whether AI explains important decisions, respects your intent, chooses technical methods appropriately, supports specialist tools when useful, and verifies actual results.
- Try document inspection, mid-project audit or deep code inspection before testing, as appropriate. Check that the choices and permission boundaries are clear.
- Try a progress test or a final test yourself. Check whether AI explains how to open or run the product, what to try, what to expect and how to report what happened. For final testing, also check independent use and maintenance guidance. Technical checks and user confirmation are distinct; instructions alone are not a passed test. Inspection is not a required first step, and testing does not authorize publication.
- Restore and continue in a new development session, revisit the plan if needed, and try ordinary development without epodo.
- Check that missing or mismatched source materials and denied permissions are reported rather than hidden or used to act on another project.

These are evaluation perspectives, not mandatory ordered stages. Record model/client version, operating system, release, goal, actual requests and outcomes, user corrections, interventions and costs when observable. Judge actual success from evidence.

## 6. Uninstall and beta updates

At the end of evaluation, check the installed list and exact marketplace owner/location. Remove only the verified evaluation registration for the client you installed.

```powershell
# Codex
codex plugin remove epodo@epodo-evaluation --json
codex plugin list --json
codex plugin marketplace remove epodo-evaluation --json
# Or Claude Code
claude plugin uninstall epodo@epodo-evaluation --scope user
claude plugin list --json
claude plugin marketplace remove epodo-evaluation --scope user
```

User project files, AI accounts and unrelated settings are not removal targets. For a later beta, obtain the new files in a separate directory, preserve existing work, and follow the actually supported update or remove-and-reinstall method. Updates have not yet been verified; do not assume automatic updates or success. Do not mix release materials during planning or handoff.

## 7. Beta scope and release conditions

The current candidate passed packaging validation on Linux, macOS and Windows (one existing symlink check was skipped on Windows). On Linux and macOS, Codex 0.177.4 and Claude Code 2.1.346 CLI discovery, installation, exact installed files, four skill registrations and removal were verified; strict Claude Code plugin validation also passed. No authenticated model invocation or visual icon-rendering check was performed. This evidence applies to the same artifacts; published files must be checked at release.

Formal product acceptance, signed-in model adherence, Windows native installation/removal, complete user journeys across environments, updates and all recovery cases remain unverified. epodo is distributed under the [MIT License](LICENSE) and is free to use. The donor MIT license and third-party notices are preserved as historical source attribution; independently applicable third-party terms remain in force. This does not mean the donor runtime dependencies are bundled. AI service and product operating costs are separate.
