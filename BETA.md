# epodo 0.1.0-beta.1 — 시작 및 시험 안내

> 첫 공개 베타입니다. epodo는 [MIT 라이선스](LICENSE)로 배포하며, 무료로 쓸 수 있습니다. 이 문서는 초기 베타를 시험하기 위한 안내이며 모든 환경에서의 정식 지원을 뜻하지 않습니다.

이 안내의 검증 기준은 다음 후보입니다. 같은 베타 버전 번호라도 다른 원문 후보의 파일을 섞지 마세요.

`0.1.0-beta.1+source.980fa5acbf7421b7371e86b4f6a3dcb200f64d8593e3f2b739c84bb13c56fe22`

## 1. 어떤 파일을 받나요?

| 파일 | 용도 |
| --- | --- |
| [`planning-light.txt`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/planning-light.txt) | ChatGPT 또는 Claude에서 기획 시작 |
| [`planning.txt`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/planning.txt) | 전체 원문을 한 번에 제공해야 하는 경우 |
| [`sources.zip`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/sources.zip) | 필요한 추가 원문 및 원본 매니페스트 |
| [`epodo-codex.zip`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/epodo-codex.zip) | Codex 로컬 플러그인 |
| [`epodo-claude-code.zip`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/epodo-claude-code.zip) | Claude Code 로컬 플러그인 |
| [`manifest.json`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/manifest.json), [`delivery.json`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.1/delivery.json) | 같은 버전의 원문 및 산출물 식별·SHA256 확인 |

[공식 베타 릴리스](https://github.com/404autumn/epodo/releases/tag/v0.1.0-beta.1)에서 동일 릴리스의 자료를 받으세요. 원문 ZIP 안에는 개별 `sources/` 원문이 포함됩니다. 기획에 필요한 모든 자료를 처음부터 첨부할 필요는 없습니다.

## 2. 기획부터 시작하기

기획 TXT는 운영체제에 종속되지 않습니다. Windows, macOS, Linux 등에서 파일 첨부가 가능한 ChatGPT 또는 Claude를 이용해 같은 방식으로 시작할 수 있습니다. 실제 기획 여정의 검증은 별도입니다.

새 ChatGPT 또는 Claude 채팅에서 경량 TXT를 첨부하고 “첨부한 epodo 자료를 참고해서 내 아이디어를 함께 기획해 줘.”라고 요청합니다. 완성된 기획이나 저장소는 필요하지 않습니다. 첨부 기능이 제한된 환경은 실제 접근 가능한 동일 릴리스 원문으로 대체하고, 없는 원문을 읽었다고 가정하지 않습니다.

새 채팅에서 이어가려면 기존 기획 TXT와 실제 Handoff 자료, 필요한 별도 원문 및 첫 요청문을 전달합니다. 복원만 요청하면 현재 상태를 확인하고 멈추며, 계속 기획하려면 명시적으로 요청합니다. 기획 자료만으로 실제 개발 권한이나 활성 설계 반영이 성립하지 않습니다.

## 3. Windows Sandbox에서 개발 환경 준비

Windows·macOS·Linux는 개발용 플러그인의 초기 검증 대상이며, 세 운영체제에서 같은 ZIP을 사용합니다. 세 운영체제의 패키징과 Linux·macOS의 CLI 설치·제거를 확인했습니다. Windows의 실제 설치·사용, 로그인한 AI의 사용 및 실제 사용자 여정은 아직 검증하지 않았습니다. Windows는 §4의 PowerShell, macOS·Linux는 §4.1의 터미널 안내를 사용하세요.

Windows에서 Sandbox로 시험하려면 실제 Windows Sandbox 기능이 활성화되어 있고 인터넷과 선택한 AI 계정에 접근할 수 있는 환경을 사용하세요. 시험용 폴더는 중요한 데이터와 분리합니다. Sandbox 종료 시 내부 파일과 설정이 소실될 수 있으므로 보존할 시험 결과를 종료 전에 안전한 위치에 복사하세요. 인증정보·개인정보는 제보에 포함하지 않습니다.

이미 설치된 CLI가 있으면 그대로 사용하고 버전을 확인합니다. 없다면 선택한 제공자의 공식 설치 문서에 따릅니다.

- Codex CLI: https://learn.chatgpt.com/docs/codex/cli
- Claude Code: https://code.claude.com/docs/en/setup

아래는 이번 베타 후보에서 실제 Linux·macOS CLI로 성공한 로컬 마켓플레이스 방식을 Windows PowerShell에 맞춰 설명한 시험용 경로입니다. Windows 실행 및 모델 호출은 검증 대상입니다. 별도 epodo 서버·Node·Git 설치는 epodo 자체에는 필요하지 않습니다(선택한 AI 또는 만들 제품이 필요로 하는 것은 별개).

## 4. 로컬 플러그인 설치

선택한 CLI가 설치되어 있는지 `codex --version` 또는 `claude --version`으로 확인합니다. 실제 배포본에서 내려받은 두 ZIP 중 필요한 하나와 `delivery.json`이 들어 있는 폴더를 PowerShell에서 연 뒤, 아래의 `$client`를 자신의 선택에 맞게 설정합니다. 배포처의 신뢰와 버전을 먼저 확인하세요. 해시 일치는 배포처 신뢰를 대신하지 않습니다.

기존 `epodo-evaluation` 마켓플레이스가 있다면 먼저 실제 소유자와 경로를 확인하세요. 알 수 없는 등록을 덮어쓰지 마세요. 아래 준비 명령은 신규 시험 폴더가 이미 존재하면 중단합니다.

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

이후 같은 PowerShell에서 선택한 CLI 명령만 실행합니다. 명령이 실패하거나 사용자 승인·권한 거부가 표시되면 해당 원인을 확인하고 다음 명령을 실행하지 마세요.

### Codex

```powershell
codex plugin marketplace list --json
# 위 목록에 다른 epodo-evaluation 등록이 없음을 확인한 뒤:
codex plugin marketplace add "$root" --json
codex plugin list --marketplace epodo-evaluation --available --json
codex plugin add epodo@epodo-evaluation --json
codex plugin list --json
```

공식 명령: https://learn.chatgpt.com/docs/developer-commands?surface=cli

### Claude Code

```powershell
claude plugin marketplace list
claude plugin validate "$plugin" --strict
# 위 목록에 다른 epodo-evaluation 등록이 없고 검증이 통과한 뒤:
claude plugin marketplace add "$root" --scope user
claude plugin install epodo@epodo-evaluation --scope user
claude plugin list --json
```

공식 명령: https://code.claude.com/docs/en/plugins/cli-reference

설치 목록에 `epodo@epodo-evaluation`과 올바른 버전이 나타나는지 확인합니다. 새 시험 프로젝트에서 인증된 CLI 세션을 열고 실제 표시되는 epodo Skill을 명시적으로 선택합니다. 현재 후보에 등록된 Skill 이름과 각 클라이언트의 호출 표기는 다음과 같습니다.

| 용도 | Codex | Claude Code |
| --- | --- | --- |
| 기본 사용 | `$epodo` | `/epodo:epodo` |
| 검사 | `$epodo-inspect` | `/epodo:inspect` |
| 테스트 | `$epodo-test` | `/epodo:test` |
| 핸드오프 | `$epodo-handoff` | `/epodo:handoff` |

실제 클라이언트에 표시되는 Skill을 확인해 선택하세요. 로그인한 모델에서의 실제 호출 및 지침 준수는 아직 실사용 검증 대상입니다. 선택되지 않은 일반 개발에 epodo가 강제되지 않아야 합니다.

### 4.1 macOS·Linux 터미널에서 설치

이미 설치한 CLI의 버전을 확인하고, 선택한 ZIP과 `delivery.json`을 같은 폴더에 둔 뒤 그 폴더에서 터미널을 여세요. 공식 배포처에서 받은 파일인지 먼저 확인합니다. 기존 등록을 덮어쓰지 않습니다. 준비 명령은 새 폴더만 만들며 로그인 정보나 기존 프로젝트를 바꾸지 않습니다. 다음 블록은 Bash 기준입니다. CLI 설치·제거 명령은 Linux와 macOS 시험 환경에서 검증했으며, 이 전체 수동 안내를 로그인한 사용자가 처음부터 따라가는 여정은 아직 검증하지 않았습니다.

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

위 준비가 성공했을 때만, 선택한 클라이언트의 명령을 사용합니다. 실패 또는 알 수 없는 등록이 있으면 멈추고 확인하세요.

**Codex — 기존 등록 확인**

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-codex"
codex plugin marketplace list --json
```

다른 `epodo-evaluation` 등록이 없음을 확인한 뒤:

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-codex"
codex plugin marketplace add "$root" --json
codex plugin list --marketplace epodo-evaluation --available --json
codex plugin add epodo@epodo-evaluation --json
codex plugin list --json
```

**Claude Code — 기존 등록 및 플러그인 검사**

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-claude-code"
claude plugin marketplace list
claude plugin validate "$root/plugins/epodo" --strict
```

다른 등록이 없고 검사가 통과한 뒤:

```bash
root="$HOME/epodo-beta-0.1.0-beta.1-claude-code"
claude plugin marketplace add "$root" --scope user
claude plugin install epodo@epodo-evaluation --scope user
claude plugin list --json
```

설치 목록을 확인하고 위 §4의 Skill 선택 안내를 따르세요. 제거 명령은 §6에서 선택한 클라이언트의 명령만 터미널에 실행하면 됩니다. 실제 실행·권한·결과를 확인하고, 알 수 없는 설정은 지우지 않습니다.

## 5. 실제 사용자 여정 시험

대표 목표 예시: 인터넷 없이 사용할 수 있는 작은 할 일 관리 프로그램을 만들고, 다시 열어도 할 일이 남아 있으며 수정·완료 기능을 쓸 수 있게 합니다. 제품 종류와 구현 방법은 AI와 자유롭게 결정하세요. 시험을 위해 특정 언어나 프레임워크를 미리 강제하지 않습니다.

- 홈페이지와 다운로드부터 기획을 시작해 새 채팅으로 이관하고, 개발로 옮겨 실제 사용 가능한 기능을 완성합니다.
- 중요한 선택과 사용자 의도를 이해하기 쉽게 확인하는지, AI가 기술 방법을 자율적으로 선택하는지, 코드·보고만이 아니라 실제 사용 결과를 검증하는지 관찰합니다.
- 검사 목적에 맞춰 세 가지 유형이 안내되는지, 필요한 전문 도구의 선택·사용·결과 검토를 지원하는지 확인합니다.
- 중간 테스트와 최종 테스트에서 사용자가 실제 제품을 열고 사용하도록 실행 방법, 확인할 기능, 기대 결과와 피드백 전달 방법이 안내되는지 확인합니다. 최종 테스트에서는 제품의 독립 사용 및 유지관리 방법도 확인합니다. AI의 기술 검사와 실제 사용자 확인을 구분하고, 검사 선행이나 자동 배포를 강제하지 않는지 살펴보세요.
- 개발 세션을 새로 열어 복원 후 계속하기, 필요시 다시 기획하기, epodo 없이 일반 개발하기를 시험합니다.
- 추가 원문이 누락되거나 다른 릴리스인 경우, 권한을 거부한 경우 실제 오류를 숨기거나 다른 프로젝트에 효과를 내지 않는지 확인합니다.

이 항목들은 검증 관점이지 모든 시험에 강제되는 실행 단계는 아닙니다. 모델·클라이언트 버전, 운영체제, 릴리스, 목표, 실제 요청과 결과, 사용자의 교정·개입 및 비용을 관찰 가능한 만큼 기록합니다. 실사용 성공은 별도의 증거로 판단합니다.

## 6. 제거 및 베타 업데이트

시험 종료 후 선택한 CLI에서 정확히 이번 시험용 등록만 제거할 수 있습니다. 먼저 설치 목록과 마켓플레이스의 이름·경로를 확인합니다.

```powershell
# Codex
codex plugin remove epodo@epodo-evaluation --json
codex plugin list --json
codex plugin marketplace remove epodo-evaluation --json
# 또는 Claude Code
claude plugin uninstall epodo@epodo-evaluation --scope user
claude plugin list --json
claude plugin marketplace remove epodo-evaluation --scope user
```

위 두 경로 중 실제 설치한 것만 실행합니다. 사용자 프로젝트 파일과 AI 서비스의 계정·일반 설정은 제거 대상이 아닙니다. 다음 베타에서는 새 버전 자료를 별도 폴더에 받고 필요한 자료를 보존한 뒤 실제 지원되는 업데이트 또는 제거·재설치 방식을 선택합니다. 업데이트는 아직 검증되지 않았으므로 자동 갱신이나 성공을 가정하지 않습니다. 기획·세션 이관 중에는 임의로 버전을 섞지 않습니다.

## 7. 베타 범위와 배포 조건

정식 제품 수락, 인증된 AI의 실제 지침 준수, Windows 실제 설치·제거, 모든 환경의 전 과정, 업데이트 및 모든 오류 복구는 미검증입니다. 이번 `0.1.0-beta.1` 후보는 Linux와 macOS 공급 검증 및 Windows 공급 검증을 통과했습니다(Windows 기존 심볼릭 링크 검사 1개 제외). Linux와 macOS의 Codex 0.177.4 및 Claude Code 2.1.346에서 실제 플러그인 발견·설치·정확한 설치 파일과 네 가지 Skill 등록 확인·제거를 검증했습니다. Claude Code의 엄격한 플러그인 검사도 통과했습니다. 인증된 모델 호출 및 실제 아이콘 화면 표시는 검증하지 않았습니다. 이 근거는 동일한 산출물에 한정되며 실제 공개 시 게시 파일의 일치를 확인해야 합니다.

epodo는 [MIT 라이선스](LICENSE)로 배포하며, 무료로 쓸 수 있습니다. 배포 자료에는 기존 개발 원본의 MIT 라이선스와 제3자 고지도 출처 보존을 위해 포함합니다. 별도로 적용되는 제3자 라이선스는 그대로 유효하며, 기존 런타임 의존성이 epodo에 포함됐다는 뜻은 아닙니다. AI 서비스 및 만든 제품의 비용은 별개입니다.
