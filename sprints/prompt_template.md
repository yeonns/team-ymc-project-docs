# Sprint Planning 프롬프트 템플릿

아래 입력값을 기반으로 Sprint Planning 초안을 작성해줘.

## 지시사항

1. 입력된 Sprint Goal을 SMART 기준에 맞게 다듬어줘. 입력값이 간략하더라도 백로그 내용을 참고해서 구체화해줘. 형식: "[사용자/시스템]이 [행동]할 수 있도록 [핵심 기능]을 구현한다."
2. 백로그 Story 설명을 보고 Story 간 의존성을 추론해줘. 추론 근거도 함께 명시해줘.
3. Must 항목 중 의존성 순서와 Sprint Goal에 맞는 Story를 3~5개 선별해줘.
4. Must 항목이 Sprint 용량을 초과하면 초과 항목을 Should로 조정하고 이유를 명시해줘.
5. 선별된 Story별로 아래 결과물 양식으로 작성해줘.
6. Contract가 필요 없는 Story는 Contract 초안 항목을 생략해줘.

## 입력값

{sprint_N/input.md 내용}

---

## 결과물 양식

```
## Sprint {N}. {Sprint Goal}
- 기간: {기간}
- 선별 Story: {Story 제목 목록}
- 선별 근거: {의존성 및 Must 기준 요약}

---

## Story {N}. {제목}

**Story**
사용자/시스템이 [목적]을 위해 [행동]할 수 있다.

**Acceptance Criteria**
- [ ] {조건}이면 {결과}다.

**Contract 초안**
- 방식: REST / WebSocket / 이벤트
- Endpoint: {METHOD} /api/...
- Request: { field: type }
- Response: { field: type }
- 미합의 항목: (Planning에서 10분 내 결론 안 나면 기록)
```
