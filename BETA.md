# epodo 0.1.0-beta.1 — 시작 및 시험 안내

> 배포 준비 후보. 공개 게시·라이선스·제공 조건은 아직 확정하지 않았습니다. 이 문서는 초기 베타를 시험하기 위한 안내이며 모든 환경에서의 정식 지원을 뜻하지 않습니다.

## 1. 어떤 파일을 받나요?

| 파일 | 용도 |
| --- | --- |
| `planning-light.txt` | ChatGPT 또는 Claude에서 기획 시작 |
| `planning.txt` | 전체 원문을 한 번에 제공해야 하는 경우 |
| `sources.zip` | 필요한 추가 원문 및 원본 매니페스트 |
| `epodo-codex.zip` | Codex 로컬 플러그인 |
| `epodo-claude-code.zip` | Claude Code 로컬 플러그인 |
| `manifest.json`, `delivery.json` | 같은 버전의 원문 및 산출물 식별·SHA256 확인 |

실제 배포된 동일 릴리스에서 자료를 받으세요. 아직 공개 다운로드 주소를 제공하지 않습니다. 원문 ZIP 안에는 개별 `sources/` 원문이 포함됩니다. 기획에 필요한 모든 자료를 처음부터 첨부할 필요는 없습니다.

## 2. 기획부터 시작하기

새 ChatGPT 또는 Claude 채팅에서 경량 TXT를 첨부하고 “첨부한 epodo 자료를 참고해서 내 아이디어를 함께 기획해 줘.”라고 요청합니다. 완성된 기획이나 저장소는 필요하지 않습니다. 첨부 기능이 제한된 환경은 실제 접근 가능한 동일 릴리스 원문으로 대체하고, 없는 원문을 읽었다고 가정하지 않습니다.

새 채팅에서 이어가려면 기존 기획 TXT와 실제 Handoff 자료, 필요한 별도 원문 및 첫 요청문을 전달합니다. 복원만 요청하면 현재 상태를 확인하고 멈추며, 계속 기획하려면 명시적으로 요청합니다. 기획 자료만으로 실제 개발 권한이나 활성 설계 반영이 성립하지 않습니다.

## 3. Windows Sandbox에서 개발 환경 준비

실제 Windows Sandbox 기능이 활성화되어 있고 인터넷과 선택한 AI 계정에 접근할 수 있는 환경을 사용하세요. 시험용 폴더는 중요한 데이터와 분리합니다. Sandbox 종료 시 내부 파일과 설정이 소실될 수 있으므로 보존할 시험 결과를 종료 전에 안전한 위치에 복사하세요. 인증정보·개인정보는 제보에 포함하지 않습니다.

이미 설치된 CLI가 있으면 그대로 사용하고 버전을 확인합니다. 없다면 선택한 제공자의 공식 설치 문서에 따릅니다.

- Codex CLI: https://learn.chatgpt.com/docs/codex/cli
- Claude Code: https://code.claude.com/docs/en/setup

아래는 이번 베타 후보에서 실제 Linux CLI로 성공한 로컬 마켓플레이스 방식을 Windows PowerShell에 맞춰 설명한 시험용 경로입니다. Windows 실행 및 모델 호출은 검증 대상입니다. 별도 epodo 서버·Node·Git 설치는 epodo 자체에는 필요하지 않습니다(선택한 AI 또는 만들 제품이 필요로 하는 것은 별개).

## 4. 로컬 플러그인 설치

선택한 CLI가 설치되어 있는지 `codex --version` 또는 `claude --version`으로 확인합니다. 실제 배포본에서 내려받은 두 ZIP 중 필요한 하나와 `delivery.json`이 들어 있는 폴더를 PowerShell에서 연 뒤, 아래의 `$client`를 자신의 선택에 맞게 설정합니다. 배포처의 신뢰와 버전을 먼저 확인하세요. 해시 일치는 배포처 신뢰를 대신하지 않습니다.

기존 `epodo-evaluation` 마켓플레이스가 있다면 먼저 실제 소유자와 경로를 확인하세요. 알 수 없는 등록을 덮어쓰지 마세요. 아래 준비 명령은 신규 시험 폴더가 이미 존재하면 중단합니다.

```powershell
$client = 'codex' # Claude Code: 'claude-code'
if ($client -notin @('codex','claude-code')) { throw 'Choose codex or claude-code' }
$ErrorActionPreference = 'Stop'
$zip = "epodo-$client.zip"
$index = Get-Content -LiteralPath 'delivery.json' -Raw | ConvertFrom-Json
$entry = @($index.artifacts | Where-Object { $_.path -eq $zip })
if ($entry.Count -ne 1 -or $index.releaseId -notlike '0.1.0-beta.1+source.*') { throw 'Wrong release or index' }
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

설치 목록에 `epodo@epodo-evaluation`과 올바른 버전이 나타나는지 확인합니다. 새 시험 프로젝트에서 인증된 CLI 세션을 열고 실제 표시되는 epodo Skill을 명시적으로 선택합니다. Claude Code에서 공식 플러그인 Skill 이름 규칙상 `/epodo:epodo`가 예상됩니다. Codex는 현재 설치본의 Skill 선택 UI에서 epodo를 찾으세요. 이 호출은 아직 실사용 검증 대상입니다. 선택되지 않은 일반 개발에 epodo가 강제되지 않아야 합니다.

## 5. 실제 사용자 여정 시험

대표 목표 예시: 인터넷 없이 사용할 수 있는 작은 할 일 관리 프로그램을 만들고, 다시 열어도 할 일이 남아 있으며 수정·완료 기능을 쓸 수 있게 합니다. 제품 종류와 구현 방법은 AI와 자유롭게 결정하세요. 시험을 위해 특정 언어나 프레임워크를 미리 강제하지 않습니다.

- 홈페이지와 다운로드부터 기획을 시작해 새 채팅으로 이관하고, 개발로 옮겨 실제 사용 가능한 기능을 완성합니다.
- 중요한 선택과 사용자 의도를 이해하기 쉽게 확인하는지, AI가 기술 방법을 자율적으로 선택하는지, 코드·보고만이 아니라 실제 사용 결과를 검증하는지 관찰합니다.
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

정식 제품 수락, 인증된 AI의 실제 지침 준수, Windows·모바일·데스크톱 환경의 전 과정, 업데이트 및 모든 오류 복구는 미검증입니다. 이번 `0.1.0-beta.1` 후보의 실제 검증 범위는 Linux 공급 테스트 7개 통과, Windows 공급 테스트 6개 통과·기존 심볼릭 링크 검사 1개 제외, 양쪽 산출물 해시 일치입니다. Linux의 Codex 0.177.4 및 Claude Code 2.1.346에서 실제 플러그인 발견·설치·정확한 설치 파일 확인·제거를 검증했습니다. Claude Code의 엄격한 플러그인 검사도 통과했습니다. 인증된 모델 호출은 하지 않았습니다. 이 근거는 동일한 산출물에 한정되며 실제 공개 시 게시 파일의 일치를 확인해야 합니다.

기존 donor MIT 라이선스와 제3자 고지 원문은 출처 보존 자료로 공급됩니다. 그 고지는 과거 donor 배포에 관한 것이며 epodo에 동일한 런타임 의존성이 포함됐다는 주장이 아닙니다. epodo의 신규 작성 부분과 전체 제공 조건, 공개 권리·고지 검토는 아직 확정하지 않았습니다. 공개 배포 전에 실제 적용할 조건을 결정하고 이 안내와 산출물을 일치시킵니다.
