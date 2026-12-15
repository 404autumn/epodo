# epodo 0.1.0-beta.2 — 시작 및 베타 안내

[English](BETA-en.md) · [홈페이지](https://404autumn.github.io/epodo/) · [릴리스](https://github.com/404autumn/epodo/releases/tag/v0.1.0-beta.2)

epodo는 MIT 라이선스로 무료 배포합니다. 아래는 beta.2 배포용 안내이며 실제 지원 범위는 해당 릴리스의 확인된 기록을 기준으로 합니다. AI 서비스의 계정·요금제·사용량과 만들려는 제품의 운영 비용은 별개입니다.

## 1. 아이디어부터 시작

[경량 기획 자료](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning-light.txt)를 ChatGPT 또는 Claude의 새 채팅에 첨부하고 만들고 싶은 것을 이야기하세요.

> 첨부한 epodo 자료를 참고해서 내 아이디어를 함께 기획해 줘.

설치, 저장소, 개발 언어를 먼저 정할 필요는 없습니다. 더 많은 원문이 필요하면 같은 릴리스의 [전체 기획 자료](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning.txt) 또는 [원문 ZIP](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/sources.zip)을 제공합니다. 새 채팅이나 개발 환경으로 옮길 때는 필요한 실제 원문, 기획·설계 자료와 Handoff의 첫 요청문을 함께 사용하세요. 상태 확인과 이어서 작업하기는 구분합니다.

Claude 계정의 Plugins 메뉴에서 마켓플레이스 추가 기능을 제공하는 경우 공식 저장소를 통한 채팅용 플러그인도 시험할 수 있습니다. 계정별 제공 여부, 직접 호출, 원문 로딩 및 Claude Code 동기화는 별도 검증 대상입니다. TXT 방식은 계속 사용할 수 있습니다.

## 2. 개발부터 시작

이미 사용하는 Codex 또는 Claude Code를 열어 아래 요청을 붙여 넣으세요. 처음 사용하는 경우 해당 서비스의 공식 설정 안내를 먼저 따릅니다.

```
https://github.com/404autumn/epodo/blob/main/INSTALL-FOR-AI.md 를 읽고, 내 환경에 맞게 epodo를 설치한 뒤 확인까지 해 줘.
```

[AI용 설치 안내](INSTALL-FOR-AI.md)는 실제 환경·기존 설치를 확인하고 적합한 공식 경로를 선택하도록 돕습니다. 권한이나 중요한 설정 변경은 실제 필요한 경우에만 결정하면 됩니다.

### 직접 설치하는 경우

공식 저장소가 제공하는 마켓플레이스를 이용합니다. 아래 명령은 해당 beta.2 릴리스와 설치 목록이 실제 공개된 뒤 사용하는 예시입니다. 새로운 경로의 실제 환경 검증 범위는 §5를 확인하세요.

Claude Code (지원 버전의 입력창):
```
/plugin install epodo --marketplace https://github.com/404autumn/epodo.git
```

Codex (지원 CLI):
```sh
codex plugin marketplace add 404autumn/epodo
```
등록 후 실제 지원되는 `/plugins` 또는 데스크톱 Plugins Directory에서 epodo를 선택합니다.

Git이 없는 Claude Code 환경에서는 [HTTPS 배포 목록](https://404autumn.github.io/epodo/marketplace-no-git.json)을 지원하는 클라이언트로 시험할 수 있습니다. Git 등록과 같은 이름을 사용하므로 두 경로를 동시에 등록하지 않습니다. 기존 ZIP 방식도 대체 경로로 남아 있습니다. 정확한 출처·버전과 권한을 확인하고 [AI용 설치 안내](INSTALL-FOR-AI.md)에 따라 실제 클라이언트가 지원하는 방식을 사용합니다.

## 3. 사용과 이어가기

설치 후 epodo를 명시적으로 선택하고 자신의 요청을 설명하세요. 선택한 클라이언트에 따라 새 세션 또는 플러그인 새로고침이 필요할 수 있습니다.

| 목적 | Codex | Claude Code |
| --- | --- | --- |
| 기본 | `$epodo` | `/epodo:epodo` |
| 전문 검사 | `$epodo-inspect` | `/epodo:inspect` |
| 직접 사용 테스트 | `$epodo-test` | `/epodo:test` |
| 다른 세션으로 전달 | `$epodo-handoff` | `/epodo:handoff` |

설치 자체가 작업을 시작하거나 추가 권한을 부여하지 않습니다. epodo 없이도 사용자 프로젝트를 개발하고 운영할 수 있도록 설계합니다.

## 4. 관리 및 대체 배포 자료

사용 중인 AI에게 “epodo를 확인해 줘”, “적절한 최신 공개 버전으로 업데이트해 줘”, “epodo만 제거해 줘”라고 요청하고 [AI용 설치 안내](INSTALL-FOR-AI.md)를 함께 제공하세요. 이미 진행 중인 작업과 사용자 설정을 보호하고, 등록 이름·출처·범위를 확인한 뒤 처리합니다. 이전 베타의 시험용 등록을 무조건 지우거나 새 등록을 중복 생성하지 않습니다.

| 파일 | 용도 |
| --- | --- |
| [planning-light.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning-light.txt) | 기획 시작 |
| [planning.txt](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/planning.txt) | 전체 기획 원문 |
| [sources.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/sources.zip) | 개별 원문과 고지 |
| [epodo-codex.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/epodo-codex.zip) | Codex 대체 설치 자료 |
| [epodo-claude-code.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/epodo-claude-code.zip) | Claude Code 대체 설치 자료 |
| [manifest.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/manifest.json) · [delivery.json](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.2/delivery.json) | 동일 릴리스 식별 및 SHA-256 확인 |

정확한 원문과 배포 파일의 해시는 해당 공개 릴리스의 기록을 사용하세요. 일치하는 해시만으로 출처의 신뢰가 성립하지는 않습니다. 이전 시험 설치의 버전별 안내는 [beta.1 기록](https://github.com/404autumn/epodo/blob/v0.1.0-beta.1/BETA.md)에 보존됩니다. 버전별 명령과 해시를 섞어 쓰지 마세요.

## 5. 검증 범위

| 범위 | 증거와 한계 |
| --- | --- |
| 이전 beta.1 | Linux·macOS CLI의 시험 설치·4개 Skill 등록·제거 및 3개 OS 패키징 확인. 새 경로의 검증을 대신하지 않습니다. |
| beta.2 원문·배포 생성 | 해당 릴리스 노트의 실제 검증 기록 참조. |
| GitHub 마켓플레이스 설치·업데이트·제거 | 클라이언트·OS별 실제 결과를 확인해야 합니다. |
| Claude 채팅 플러그인·Codex 데스크톱·모바일 | 지원 여부와 실제 사용 여정 별도 확인. |
| 로그인한 AI의 수행, 기획·개발·검사·테스트·이관 | 실제 사용자 여정 검증 대상. 자동 빌드 결과만으로 보장하지 않습니다. |

새 경로를 처음 시험할 때는 중요한 데이터와 분리한 환경을 권장합니다. [Issues](https://github.com/404autumn/epodo/issues)에 사용한 버전, AI 환경, 운영체제, 요청과 실제 결과를 알려 주세요. 인증정보·개인정보·비공개 원문은 공개 제보에 포함하지 마세요.
