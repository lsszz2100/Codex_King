# 104. 공식 프롬프팅 가이드 — Goal · Context · Output · Boundaries

> **OpenAI가 공식 문서에서 제시하는 프롬프트의 네 칸을 Codex 작업에 맞게 옮깁니다.**

---

## 네 칸

| 칸 | 질문 | 예 |
| --- | --- | --- |
| Goal | 무엇을 해야 하는가 | "세션 만료 버그를 고쳐라" |
| Context | 어떤 정보가 도움이 되는가 | "관련 파일, 에러 로그, 재현 절차" |
| Output | 어떤 형식·길이인가 | "변경 요약 3줄 + 테스트 결과" |
| Boundaries | 무엇을 바꾸면 안 되는가 | "마이그레이션 파일은 건드리지 마" |

공식 문서는 "도움이 되는 칸만 쓰라"고 말합니다. 짧은 요청은 짧게, 중요한 작업은 네 칸을 채워서.

## 왜 이 구조가 Codex에 잘 맞나

Codex는 스스로 계획을 세우고 도구를 고릅니다. 그래서 "어떻게 할지"를 길게 적는 것보다 **결과와 경계**를 정하는 편이 효과적입니다. 절차가 중요할 때만 절차를 적습니다.

## 예시 — 버그 수정

```
Goal
세션 만료 후 재로그인하면 이전 사용자 데이터가 남는 버그를 고쳐라.

Context
- 재현: 로그아웃 → 다른 계정 로그인 → 대시보드에 이전 이름이 보임
- 관련 파일: src/auth/*, src/store/session.ts
- 이미 시도한 것: 캐시 삭제는 효과 없음

Output
- 원인 한 단락
- 변경한 파일과 이유
- 테스트 결과(pass/fail)

Boundaries
- DB 마이그레이션은 만들지 마
- 인증 라이브러리는 교체하지 마
- 커밋은 하지 말고 변경만 남겨
```

## 예시 — 새 기능

```
Goal
TaskFlow에 '마감 임박' 필터를 추가해라.

Context
- 기존 필터 구현: src/components/Filters.tsx
- 디자인 토큰: src/styles/tokens.css
- 기존 테스트: __tests__/filters.test.tsx

Output
- 구현 + 테스트 2개
- 스크린샷 대신 변경 요약

Boundaries
- 기존 필터 동작은 바꾸지 마
- 새 의존성 추가 금지
- 승인 없이 커밋하지 마
```

## 경계(Boundaries)를 쓰는 법

공식 문서는 "잘못 바뀌면 결과를 못 쓰게 되는 것"과 "다른 사람에게 영향을 주는 행동"을 경계로 적으라고 합니다.

| 상황 | 경계 문장 |
| --- | --- |
| 승인된 수치·날짜가 있음 | `승인된 예산과 일정은 바꾸지 마` |
| 출처가 정해져 있음 | `제공한 자료만 사용하고, 없는 내용은 표시해` |
| 발송·게시가 위험 | `초안만 만들고 보내지 마` |
| 마이그레이션 위험 | `스키마 변경 금지` |

한두 개면 충분합니다. 모든 단계를 통제하려 하면 프롬프트가 무거워집니다.

## 마무리 점검 요청

공식 문서는 중요한 작업에서 **마지막 점검**을 요청하라고 권합니다.

```
마무리 전에 스스로 점검해:
1. 모든 실행 항목에 담당과 기한이 있는가
2. 확인하지 못한 정보를 표시했는가
3. 요청하지 않은 파일을 수정하지 않았는가
점검 결과를 3줄로 먼저 보여 줘.
```

## Codex 특유의 기능 — 스티어와 큐

Codex가 이미 작업 중일 때 메시지를 보낼 수 있습니다.

- **Steer** — 현재 실행에 메시지를 더해 방향을 바꿉니다. 빠진 정보를 보충할 때.
- **Queue** — 현재 작업이 끝난 뒤 처리할 후속 지시를 쌓아 둡니다.

긴 작업에서 "일단 멈추고 다시" 대신 방향만 고칠 수 있어 왕복이 줄어듭니다.

## 흔한 실패와 수정

| 증상 | 원인 | 수정 |
| --- | --- | --- |
| 범위를 넘어 여러 파일 수정 | Boundaries 없음 | 파일·디렉터리 범위 명시 |
| 결과가 장황함 | Output 미지정 | 형식·길이 지정 |
| 엉뚱한 자료를 참조 | Context 과다 | 필요한 파일만 지정 |
| 확인 없이 커밋 | 경계 문장 없음 | `커밋하지 마` 추가 |

---

### 참고한 공식 문서

- ChatGPT Learn — Prompting (Goal·Context·Output·Boundaries, Steering·Queuing): https://learn.chatgpt.com/docs/prompting
- OpenAI API — Prompt engineering: https://developers.openai.com/api/docs/guides/prompt-engineering
- OpenAI API — Prompting: https://developers.openai.com/api/docs/guides/prompting
- OpenAI Cookbook — ChatGPT prompt guide: https://developers.openai.com/cookbook/examples/chatgpt/chatgpt_prompt_guide/chatgpt_prompt_guide
- ChatGPT Learn — Codex Manual: https://learn.chatgpt.com/docs/codex-manual
