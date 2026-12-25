> **Codex CLI가 12월 11일 0.177.0에서 12월 23일 0.180.0까지 다섯 번 올라갔습니다. 0.172 이후 바뀐 것 중 실무에 쓰이는 것만 모았습니다.**

---

## 버전별 타임라인

| 버전 | 날짜 | 핵심 |
| --- | --- | --- |
| 0.177.0 ~ 0.177.3 | 2026년 12월 11일 | 번들 카탈로그 기본 모델이 GPT-6.3 Astra로 변경. Amazon Bedrock·Google Vertex AI 지원 |
| 0.177.4 | 2026년 12월 12일 | 소규모 수정 |
| 0.178.0 | 2026년 12월 15일 | 새 대화 기본 GPT-6.3 Astra, `/goal`·`/persistent`, Tab으로 진행 중인 턴 조정 |
| 0.179.0 | 2026년 12월 17일 | TUI 편의 기능, Vim 동작, Cloud 작업 고정 |
| 0.180.0 | 2026년 12월 23일 | `codex exec`·`codex review`의 `--effort` 등, `workspace-write` 자동 승인 검토 기본값 |

## 0.178.0 — Persistent 모드와 /goal

- 모델을 따로 정하지 않은 조건의 계정에서 새 대화의 기본 모델이 GPT-6.3 Astra가 됐습니다. 이 대화에서만 시험해 보려면 "Try in this thread"를 고릅니다.
- `/goal`만 먼저 보내 목표를 정하고 이어서 작업을 보냅니다. `/persistent`로 Persistent 모드를 켜고 끕니다. `Tab`을 누르면 잠자는 중인 턴에도 지시를 넣을 수 있습니다.
- Windows에서 실험적 `/agents` 기능으로 Cloud 대화를 열 수 있습니다. Cloud 대화에서 `$`를 치면 업로드한 스킬, 기본 제공 스킬, 설치한 플러그인의 스킬을 고릅니다.
- `/statusline`에서 로컬 대화의 MCP 글머리표를 고칩니다.
- `/status`가 지원 제공자와 게이트웨이의 월 지출을 보여 줍니다. 지출 한도의 70%와 85%에서 경고합니다.
- `codex exec --json`이 그동안 빠져 있던 도구 호출, 훅 프롬프트, 서브에이전트 활동을 함께 보고합니다. 스크립트가 경고와 오류를 구분할 수 있게 표시도 붙습니다.

## 0.179.0 — TUI 편의 기능

- `Ctrl+X` 다음 `o`를 누르면 양쪽 사이드바를 숨기고 대화에 집중합니다. 쓰고 있던 초안은 그대로 남습니다.
- 선택 모드에서 Vim 동작으로 대화록을 복사하고 `Enter`로 링크를 엽니다.
- 에이전트 개요에서 Cloud 작업을 고정합니다.
- macOS와 Linux의 TUI 사이드바에서 파일을 열거나 파일 관리자에서 위치를 보여 줍니다.
- 묶여 표시된 대화록 항목 안에서 개별 명령을 펼칩니다.
- `/mcp login`에서 MCP 서버 이름을 자동 완성합니다.

## 0.180.0 — codex exec와 review의 추론 강도 제어

| 명령 | 새로 생긴 것 |
| --- | --- |
| `codex exec` | `--effort`로 추론 강도 지정. 로컬 실행은 `--verbosity`, `--reasoning-summary`도 지원 |
| `codex exec` | `--service-tier`, `--approvals-reviewer`, `--web-search`, 메모리 읽기 여부를 명령마다 지정 |
| `codex review` | `--effort`로 리뷰 추론 강도 지정 |

```bash
codex exec --effort high "테스트가 느린 원인을 찾아 고쳐 줘"
codex review --effort medium
```

- 조건을 채운 `workspace-write` 세션은 자동 승인 검토를 기본으로 씁니다. 사용자가 정한 검토자나 관리 정책이 있으면 그쪽을 따릅니다.
- 오래 도는 MCP 작업을 끝까지 따라가고 TUI와 `codex exec`에 진행 상황을 실시간으로 보여 줍니다.
- 턴이 도는 중에도 새 세션을 열거나 스레드 이름·ID로 이어 가거나 설정을 엽니다.
- 분할 보기의 어느 대화에서든 파일 링크를 열고, 로컬 문서와 미디어는 데스크톱 앱에서 엽니다.
- 자동 컨텍스트 압축이 대기 중인 입력을 고려해 먼저 돌아, 컨텍스트 초과가 줄었습니다.
- Linux 샌드박스의 심볼릭 링크·바인드 마운트 권한 문제, Windows 외부 편집기 입력 문제를 고쳤습니다.

## 지금 해야 할 일

1. `npm install -g @openai/codex@0.180.0` 또는 기존 설치라면 `codex --version`으로 확인 후 업데이트합니다.
2. `config.toml`에 GPT-5.6 Sol·Terra가 남아 있으면 GPT-6.2 Sol과 GPT-6.1 Terra로 바꿉니다.
3. 자동화 스크립트라면 `codex exec --effort`로 추론 강도를 명시해 결과를 일정하게 만듭니다.

---

### 참고한 공식 문서

- ChatGPT & Codex Changelog: https://learn.chatgpt.com/docs/changelog
- Codex CLI 0.180.0 릴리스: https://github.com/openai/codex/releases/tag/rust-v0.180.0
- Codex CLI 0.179.0 릴리스: https://github.com/openai/codex/releases/tag/rust-v0.179.0
- Codex CLI 0.178.0 릴리스: https://github.com/openai/codex/releases/tag/rust-v0.178.0
- Codex CLI 0.177.3 릴리스: https://github.com/openai/codex/releases/tag/rust-v0.177.3
- ChatGPT Learn — Models: https://learn.chatgpt.com/docs/models
