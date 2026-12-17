# epodo

**어떤 작업이든, 한 줄기로.**

AI는 마음껏 뻗고, epodo는 방향을 잡아 줘요.

epodo는 기획부터 설계, 개발, 기존 프로젝트 개선까지, AI와 함께 일하는 과정에 개발 전문성을 더하는 도구입니다.

AI가 사용자의 목적과 결정을 기준으로 삼되, 그 안에서는 전문 지식과 판단력을 마음껏 쓰도록 돕습니다. 만든 제품은 epodo 없이도 계속 쓰고 고쳐 나갈 수 있도록 설계합니다.

[홈페이지 및 사용 안내](https://404autumn.github.io/epodo/) · [English](https://404autumn.github.io/epodo/#en/home) · [beta.3 안내](BETA.md) · [English beta guide](BETA-en.md)

## 설치

쓰는 AI를 고르세요. 화면을 보며 따라 하려면 [홈페이지 설치 안내](https://404autumn.github.io/epodo/#ko/docs/install)를 보세요.

코딩 에이전트를 쓰고 있다면 아래 요청을 입력해 설치를 맡겨 보세요. 가장 간단한 방법입니다.

```
https://github.com/404autumn/epodo/blob/main/INSTALL-FOR-AI.md 를 읽고, 내 환경에 맞게 epodo를 설치한 뒤 확인까지 해 줘.
```

| AI | 설치 | 고르는 법 |
| --- | --- | --- |
| ChatGPT | 플러그인 압축 파일 업로드를 지원하는 계정에서 [epodo-codex.zip](https://github.com/404autumn/epodo/releases/download/v0.1.0-beta.3/epodo-codex.zip)을 올립니다. | `@epodo` → epodo |
| Claude | 플러그인 → 추가 → 마켓플레이스 추가: `https://github.com/404autumn/epodo` | `+` → 플러그인 → Epodo → epodo |
| Codex | `codex plugin marketplace add 404autumn/epodo` 후 지원하는 CLI에서 `codex plugin add epodo@epodo` 또는 플러그인 목록에서 설치 | `$epodo` |
| Claude Code | `/plugin install epodo --marketplace https://github.com/404autumn/epodo.git` | `/epodo:epodo` |

ChatGPT와 Claude 플러그인은 PC 웹브라우저에서 설치하세요. 설치 메뉴는 계정, 요금제, 조직 설정에 따라 다를 수 있습니다. 플러그인을 쓸 수 없는 환경이라면 [베타 안내](BETA.md#4-관리-및-대체-배포-자료)의 대체 자료를 쓰세요.

## 무엇을 도와주나요?

| 필요한 일 | 요청 예시 |
| --- | --- |
| 기획·설계 | “가족끼리 사진을 공유하는 서비스를 만들고 싶어.” |
| 개발·문제 해결 | “기획한 기능을 실제로 사용할 수 있게 만들어 줘.” |
| 전문 검사·테스트 | “놓친 문제를 찾아주고 내가 직접 써 볼 수 있게 안내해 줘.” |
| 이어가기 | “새 채팅에서 이어서 작업할 수 있게 자료를 정리해 줘.” |

epodo를 고르고 평소처럼 요청하면 됩니다. 따로 배울 명령어나 정해진 순서는 없고, 필요할 때는 기획(Plan), 검사, 테스트, 핸드오프를 직접 고를 수 있습니다. AI가 할 수 있는 일은 좁히지 않되, 사용자의 의도와 권한, 데이터를 지키고 결과를 실제로 확인하도록 돕습니다.

## 배포 및 베타

[공식 릴리스 v0.1.0-beta.3](https://github.com/404autumn/epodo/releases/tag/v0.1.0-beta.3) · [검증 범위](BETA.md#5-검증-범위) · [문제 제보](https://github.com/404autumn/epodo/issues) · [문의하기 / Contact](https://404autumn.github.io/epodo/#ko/docs/beta/contact) · [보안 제보 / Security](SECURITY.md)

epodo 자체는 [MIT 라이선스](LICENSE)로 무료이며 상시 서버, 별도 API 키 또는 사용자 계정을 운영하지 않습니다. 쓰는 AI의 요금제와 실제 제품 운영 비용은 별개입니다. 베타는 모든 환경에서의 정식 지원을 뜻하지 않습니다. 실제 설치 및 AI 수행의 확인 범위는 릴리스 기록과 베타 안내를 확인하세요.

**Every task, one vine.**

AI grows freely. epodo keeps it on course.

epodo brings development expertise to work you do with AI and helps it keep your goals and decisions as the reference point. Install the epodo plugin in ChatGPT, Claude, Codex or Claude Code by following the [installation guide](https://404autumn.github.io/epodo/#en/docs/install) (or ask a coding agent to follow [INSTALL-FOR-AI.md](INSTALL-FOR-AI.md)), then select epodo and ask as usual. Install the ChatGPT and Claude plugins in a desktop web browser. Where plugins are unavailable, see the [alternative files](BETA-en.md). The result is intended to remain yours and maintainable without epodo. [English guide](BETA-en.md) · [Website](https://404autumn.github.io/epodo/#en/home).
