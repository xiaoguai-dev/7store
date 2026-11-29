<p align="center">
  <img src="assets/hero.jpg" alt="편의점 안: 클립보드를 든 사장이 서 있고, 시바견 점원이 카운터 뒤에 있다" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">편의점 하나로 AI 도구의 말을 알아듣기.</p>

<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <b>한국어</b> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.zh-Hans.md">简体中文</a></p>

> AI 도구 때문에 머리가 아프다면, 경영 시뮬레이션 게임이라고 생각해 보세요. 당신은 편의점을 열었습니다. 당신은 사장, AI는 점원입니다.

7store는 서랍에 넣어 두는 매뉴얼(skill)입니다. AI에게 딱 한 가지만 가르칩니다. 당신이 모르는 것을 만나면, 이 편의점에 빗대어 설명해 주라는 것. 매번 먼저 답을 말하고, 가게 안의 물건으로 이유를 설명한 뒤, 마지막에 진짜 이름을 돌려줍니다. 다음에 화면에서 보면 알아볼 수 있도록요.

## 한눈에 보는 가게

| AI 도구에서 보이는 것 | 가게에서는 |
|---|---|
| 당신(사용자) | 사장 |
| 모델(Claude, GPT, Gemini) | 점원 |
| 대화 하나 | 근무 한 타임. 새 대화는 교대이고, 다음 점원은 이전 타임의 일을 전혀 기억하지 못함 |
| context | 점원이 이번 타임에 머릿속에 담고 있는 모든 것. 많을수록 야근 수당이 올라감 |
| 상시 지침(예: `CLAUDE.md`) | 벽에 붙은 공지. 모든 점원이 근무를 시작하면 가장 먼저 읽음 |
| skill | 서랍 속 업무 매뉴얼. 필요할 때만 꺼냄 |

전체 대응표(플러그인, 마켓플레이스, 서브에이전트, MCP 등)는 [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md)에 있습니다(영어).

## 설치

도구별 자세한 설치 안내(영어): [INSTALL.md](INSTALL.md)

**필요한 것**: 이미 설치된 [Claude Code](https://docs.claude.com/en/docs/claude-code/setup).

1. Claude Code의 **대화창**에 한 줄씩 붙여 넣으세요:

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. 범위를 물으면 **Install for you**(내 모든 프로젝트에서 사용)를 고르세요.
3. 새 대화를 열고 "7store는 어떻게 써?"라고 입력하세요. 두세 줄로 답하면 설치된 것입니다.

이 플러그인은 설명 글뿐이며, 컴퓨터에서 어떤 프로그램도 실행하지 않습니다.

<details>
<summary>Claude Code를 쓰지 않나요?</summary>

skill 폴더를 읽는 AI 도구(예: Codex)라면 `skills/7store` 폴더 전체를 그 도구의 skills 폴더에 복사하세요. 도구마다 공지와 매뉴얼을 뭐라고 부르는지는 [`tool-names.md`](skills/7store/references/tool-names.md)에 있습니다.

</details>

## 부르는 법

외울 명령어는 없습니다. 평소처럼 말하면 됩니다:

- "초보인데요, token이 뭐예요?"
- "무슨 말인지 모르겠어요. 비유로 설명해 주세요."
- "7store 방식으로 설명해 줘."
- "7store는 어떻게 써?"

기술 용어로 묻거나 정확한 기술 설명을 원할 때는 억지로 비유를 쓰지 않습니다.

## 업데이트와 삭제

- **업데이트**: 대화창에 `/plugin`을 입력하고 Marketplaces → 7store → Update marketplace를 고르세요.
- **삭제**: 대화창에 `/plugin`을 입력하고 Installed에서 7store를 삭제하세요. 또는 컴퓨터의 **터미널**(대화창이 아님)에서:

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>자주 묻는 질문</summary>

- **붙여 넣어도 반응이 없어요**: 터미널이 아니라 Claude Code의 대화창에, 한 줄씩 붙여 넣었는지 확인하세요.
- **설치했는데 비유를 안 써요**: "7store 방식으로 설명해 줘"나 "초보예요"라고 말해 보세요.
- **영상 속 비유와 조금 달라요**: 여기 표가 기준입니다. 영상은 이전 버전입니다.

</details>

## 라이선스

[MIT](LICENSE)
