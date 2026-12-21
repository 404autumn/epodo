# epodo 0.1.0-beta.4 — 시작 및 베타 안내

[English](BETA-en.md) · [홈페이지](https://404autumn.github.io/epodo/) · [릴리스](https://github.com/404autumn/epodo/releases/tag/v0.1.0-beta.4)

epodo는 MIT 라이선스로 무료 배포합니다. 아래는 beta.4 배포용 안내이며 실제 지원 범위는 해당 릴리스의 확인된 기록을 기준으로 합니다. AI 서비스의 계정·요금제·사용량과 만들려는 제품의 운영 비용은 별개입니다.

## 1. 설치하기

평소 쓰는 AI에 epodo 플러그인을 설치하세요. ChatGPT와 Claude 플러그인은 PC 웹브라우저에서 설치하세요. 설치 메뉴와 방법은 계정, 요금제, 조직 설정에 따라 다를 수 있습니다. 먼저 기존 등록과 계정 동기화 여부를 확인해 중복 설치를 피하세요.

### AI에게 설치 요청하기

코딩 에이전트를 쓰고 있다면 아래 요청을 입력해 설치를 맡겨 보세요. 가장 간단한 방법입니다. 코딩 에이전트가 처음이라면 해당 서비스의 공식 안내에 따라 먼저 설정하세요.

```
https://github.com/404autumn/epodo/blob/main/INSTALL-FOR-AI.md 를 읽고, 내 환경에 맞게 epodo를 설치한 뒤 확인까지 해 줘.
```

[AI용 설치 안내](INSTALL-FOR-AI.md)는 실제 환경·기존 설치를 확인하고 적합한 공식 경로를 선택하도록 돕습니다. 권한이나 중요한 설정 변경은 실제 필요한 경우에만 결정하면 됩니다.

### 직접 설치하기

| AI | 설치 방법 |
| --- | --- |
| ChatGPT | [epodo-codex.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-codex.zip)을 내려받아 플러그인 → 추가 → 플러그인 압축 파일 업로드에서 설치합니다. ChatGPT도 Codex와 같은 파일을 씁니다. |
| Claude | 플러그인 → 추가 → 마켓플레이스 추가 → 저장소에서 추가를 차례로 열고, `https://github.com/404autumn/epodo`를 입력해 동기화한 뒤 epodo를 추가합니다. ZIP 업로드를 지원한다면 [epodo-claude-code.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-claude-code.zip)을 써도 됩니다. |
| Codex | `codex plugin marketplace add 404autumn/epodo`로 마켓플레이스를 추가한 뒤, 지원하는 CLI에서는 `codex plugin add epodo@epodo`로 설치합니다. 명령을 쓸 수 없다면 플러그인 목록에서 고릅니다. |
| Claude Code | `/plugin install epodo --marketplace https://github.com/404autumn/epodo.git` 명령으로 설치합니다. |

[홈페이지 설치 안내](https://404autumn.github.io/epodo/#ko/docs/install)에서 ChatGPT와 Claude의 화면별 설치 예시와 환경별 자세한 방법을 볼 수 있습니다. GIF는 beta.2 화면을 바탕으로 다시 그린 참고 자료이며, beta.4 설치를 확인한 영상은 아닙니다.

### 다른 설치 방법과 확인 사항

공식 저장소가 제공하는 마켓플레이스를 이용합니다. 아래 명령은 해당 beta.4 릴리스와 설치 목록이 실제 공개된 뒤 사용하는 예시입니다. 새로운 경로의 실제 환경 검증 범위는 §5를 확인하세요.

Git이 없는 Claude Code 환경에서는 [HTTPS 배포 목록](https://404autumn.github.io/epodo/marketplace-no-git.json)을 지원하는 클라이언트로 시험할 수 있습니다. Git 등록과 같은 이름을 사용하므로 두 경로를 동시에 등록하지 않습니다. 기존 ZIP 방식도 대체 경로로 남아 있습니다. 정확한 출처·버전과 권한을 확인하고 [AI용 설치 안내](INSTALL-FOR-AI.md)에 따라 실제 클라이언트가 지원하는 방식을 사용합니다.

## 2. epodo 고르기

설치한 AI에서 작업할 채팅이나 세션을 열고 epodo를 고르세요. 새 프로젝트를 시작할 필요는 없습니다.

| AI | 고르는 법 |
| --- | --- |
| ChatGPT | `@epodo`를 입력하고 목록에서 epodo 선택 |
| Claude | `+` → 플러그인 → Epodo → epodo |
| Codex | `$epodo` |
| Claude Code | `/epodo:epodo` |

앱이나 계정에 따라 표시와 메뉴가 다를 수 있습니다. epodo가 보이지 않으면 플러그인을 새로고침하거나 새 세션을 여세요.

## 3. 평소처럼 요청하기

epodo를 고르고 평소처럼 요청하세요. 질문, 문서 작성, 새 기획, 개발, 하던 작업 개선까지 모두 됩니다.

기획, 검사, 테스트, 핸드오프는 필요할 때 골라 쓰는 유용한 기능입니다. 꼭 써야 하거나 순서대로 거쳐야 하는 것은 아닙니다.

채팅에서는 해당 기능을 고르고, 코딩 에이전트에서는 아래 명령어를 쓰면 됩니다. 채팅 앱마다 기능 이름과 고르는 방법이 다를 수 있습니다.

| 목적 | Codex | Claude Code |
| --- | --- | --- |
| 기본 | `$epodo` | `/epodo:epodo` |
| 기획·설계 | `$epodo-plan` | `/epodo:plan` |
| 전문 검사 | `$epodo-inspect` | `/epodo:inspect` |
| 직접 사용 테스트 | `$epodo-test` | `/epodo:test` |
| 다른 세션으로 전달 | `$epodo-handoff` | `/epodo:handoff` |

설치 자체가 작업을 시작하거나 추가 권한을 부여하지 않습니다. 기획(Plan)을 골랐다고 프로젝트를 바꿔도 된다는 뜻은 아닙니다.

지금 환경에서 할 수 없는 일이 생기면 핸드오프로 다른 채팅이나 코딩 에이전트에서 이어갈 수 있습니다. 같은 버전의 필요한 지침, 기획·설계 자료와 핸드오프의 첫 요청문을 함께 쓰세요. 상태 확인과 이어서 작업하기는 구분합니다. epodo 없이도 사용자 프로젝트를 개발하고 운영할 수 있도록 설계합니다.

## 4. 관리 및 대체 배포 자료

### 플러그인을 쓸 수 없을 때

설치 없이 시작하려면 [기획 자료 `planning-light.txt`](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning-light.txt)를 새 채팅에 첨부하세요.

> 첨부한 epodo 자료를 참고해서 내 아이디어를 함께 기획해 줘.

기획, 설계, 작업 이어가기에 필요한 지침이 들어 있습니다. 자료가 더 필요하면 같은 버전의 [전체 기획 자료](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning.txt)나 [개별 지침 파일 ZIP](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/sources.zip)을 쓰세요. 설치, 저장소, 개발 언어를 먼저 정할 필요는 없습니다.

사용 중인 AI에게 “epodo를 확인해 줘”, “적절한 최신 공개 버전으로 업데이트해 줘”, “epodo만 제거해 줘”라고 요청하고 [AI용 설치 안내](INSTALL-FOR-AI.md)를 함께 제공하세요. 이미 진행 중인 작업과 사용자 설정을 보호하고, 등록 이름·출처·범위를 확인한 뒤 처리합니다. 이전 베타의 시험용 등록을 무조건 지우거나 새 등록을 중복 생성하지 않습니다.

| 파일 | 용도 |
| --- | --- |
| [planning-light.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning-light.txt) | 기획 시작 |
| [planning.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/planning.txt) | 전체 기획 원문 |
| [sources.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/sources.zip) | 개별 원문과 고지 |
| [epodo-codex.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-codex.zip) | ChatGPT 업로드용, Codex 대체 설치용 |
| [epodo-claude-code.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/epodo-claude-code.zip) | Claude 채팅·Claude Code 대체 설치용 |
| [manifest.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/manifest.json) · [delivery.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.4/delivery.json) | 동일 릴리스 식별 및 SHA-256 확인 |

정확한 원문과 배포 파일의 해시는 해당 공개 릴리스의 기록을 사용하세요. 일치하는 해시만으로 출처의 신뢰가 성립하지는 않습니다. 이전 시험 설치의 버전별 안내는 [beta.1 기록](https://github.com/404autumn/epodo/blob/v0.1.0-beta.1/BETA.md)에 보존됩니다. 버전별 명령과 해시를 섞어 쓰지 마세요.

채팅 플러그인은 앱의 Plugins 관리 화면에서 업데이트하거나 제거하세요. ZIP으로 설치했다면 지원하는 방법에 따라 최신 공식 ZIP으로 교체하세요. Claude 계정 동기화 범위와 기존 등록을 먼저 확인하고, 진행 중인 작업에 버전이 다른 자료를 섞지 마세요.

## 5. 검증 범위

| 범위 | 증거와 한계 |
| --- | --- |
| 이전 beta.1 | Linux·macOS CLI의 시험 설치·4개 Skill 등록·제거 및 3개 OS 패키징 확인. 새 경로의 검증을 대신하지 않습니다. |
| beta.4 원문·배포 생성 | 해당 릴리스 노트의 실제 검증 기록 참조. |
| beta.3 후보 (개발 측 시험) | Linux의 Claude Code 2.1.348과 Codex CLI 0.178.0에서 공개 전 후보의 설치·등록·제거를 시험함. Claude Code에서 스킬 5개 확인. 공개 주소로 설치하는 과정과 로그인한 AI에서의 실행은 아직 확인하지 않음. |
| GitHub 마켓플레이스 설치·업데이트·제거 | 클라이언트·OS별 실제 결과를 확인해야 합니다. |
| Claude 채팅 플러그인 | beta.2 사용자 시험에서 설치, 지침 파일 읽기, 핸드오프 단축 기능 직접 호출, 전달 파일 생성까지 성공했다는 보고가 있음. beta.4에서 실제 동작 확인 필요. |
| ChatGPT 플러그인 | 적용 대상만 바꾼 beta.2 시험용 ZIP으로 스킬 등록, 지침 파일 읽기, 핸드오프 단축 기능 직접 호출에 성공했다는 보고가 있음. 말로 요청했을 때 생긴 내부 읽기 오류는 아직 원인을 찾지 못함. beta.4에서 실제 확인 필요. |
| 데스크톱·모바일 | 실제로 어디까지 쓸 수 있는지 확인 필요. |
| 로그인한 AI의 수행, 기획·개발·검사·테스트·이관 | 실제 사용자 여정 검증 대상. 자동 빌드 결과만으로 보장하지 않습니다. |

새 경로를 처음 시험할 때는 중요한 데이터와 분리한 환경을 권장합니다. [Issues](https://github.com/404autumn/epodo/issues)에 사용한 버전, AI 환경, 운영체제, 요청과 실제 결과를 알려 주세요. 인증정보·개인정보·비공개 원문은 공개 제보에 포함하지 마세요.

## 6. 문의하기

일반 문의와 제안, 협업은 [404autumn.dev@gmail.com](mailto:404autumn.dev@gmail.com)이나 [홈페이지의 문의 안내](https://404autumn.github.io/epodo/#ko/docs/beta/contact)를 이용하세요. 공개해도 되는 오류 제보와 개선 의견은 [Issues](https://github.com/404autumn/epodo/issues)에, 보안 문제는 [비공개 보안 제보](https://github.com/404autumn/epodo/blob/main/SECURITY.md)로 보내 주세요. 비밀번호나 토큰, 개인정보, 비공개 프로젝트 자료는 보내지 마세요. 이메일 주소와 내용은 문의에 답하는 데만 씁니다.

epodo 자체는 이용 정보를 수집하지 않습니다. 홈페이지는 고른 AI를 브라우저(localStorage)에 저장하고, 글꼴을 Google Fonts에서 불러옵니다.
