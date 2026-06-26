# Sprint 01 Planning 초안

## Sprint 01. 사용자가 논문(PDF)을 서재에 등록하면 시스템이 파싱 및 LLM wiki 변환을 자동으로 수행하고, 사용자는 분석 상태와 논문 목록을 서재에서 확인할 수 있도록 논문 등록·분석 파이프라인과 서재 조회 기능을 구현한다.

- 기간: 2026.06.29 - 2026.07.05
- 선별 Story: 논문 등록 / 논문 분석 / 논문 조회 / 논문 분석 상태 조회
- 선별 근거 (의존성 분석):

  ```
  논문 등록
  ├── 논문 분석 (등록 후 자동 트리거)
  │   ├── [파싱] 텍스트/그림/표/수식 추출 + 섹션 구조화
  │   ├── [변환] 파싱 결과 → LLM wiki 저장 (공유 wiki DB)
  │   ├── [생성] structure map 생성 (섹션 흐름, 개념 인덱스, Figure/Table 연결)
  │   └── 논문 분석 상태 조회 (분석 상태가 있어야 조회 가능)
  └── 논문 조회 (등록된 논문이 있어야 조회 가능)
  ```

  **학습 페이지 조회 → Should 조정**: 논문 조회 + 분석 완료가 선행되어야 하며, 학습 페이지 UI 구현까지 포함하면 1주 용량 초과 가능성이 높아 Sprint 02로 이동.

  **백로그 누락 항목 (Planning 시 논의 필요)**:
  - 회원가입/로그인이 기획서 Step 1에 포함되어 있으나 현재 백로그에 없음. 이번 Sprint에 포함할지 별도 Sprint로 분리할지 결정 필요.
  - LLM wiki 변환 및 structure map 생성이 논문 분석 Story 안에 포함되는지, 별도 Story로 분리하는지 결정 필요.

---

## Story 1. 논문 등록

**Story**
사용자가 서재에서 PDF 파일을 업로드하여 논문을 등록할 수 있다.

**Acceptance Criteria**
- [ ] PDF 파일을 선택하고 업로드하면 서재에 논문이 등록된다.
- [ ] 업로드 완료 후 분석 상태가 "분석 중"으로 표시된다.
- [ ] PDF가 아닌 파일을 업로드하면 오류 메시지가 표시된다.
- [ ] 이미 등록된 논문(중복)을 업로드하면 기존 wiki DB를 재사용하고 내 서재에만 추가된다.

**Contract 초안**
- 방식: REST (multipart/form-data)
- Endpoint: `POST /api/papers`
- Request:
  ```
  Content-Type: multipart/form-data
  { file: PDF Binary }
  ```
- Response:
  ```json
  {
    "paperId": "string",
    "title": "string",
    "status": "PENDING",
    "isSharedWiki": false,
    "createdAt": "ISO8601"
  }
  ```
- 미합의 항목:
  - 논문 title을 사용자가 직접 입력하는지, 파싱 후 자동 추출하는지
  - 중복 판단 기준: 파일 해시(빠르지만 동일 논문 다른 버전 놓침) vs 논문 DOI(정확하지만 추출 필요)
  - `isSharedWiki`: 중복 논문일 때 FE에 "기존 분석 결과를 사용합니다" 안내 표시 여부

---

## Story 2. 논문 분석

**Story**
시스템이 업로드된 논문을 파싱하여 구조화하고, LLM이 활용할 수 있는 wiki와 structure map을 생성하여 저장할 수 있다.

> 기획서 기준 이 Story는 세 단계로 구성됩니다.
> 1. **파싱**: 텍스트/그림/표/수식 추출 + 섹션·문단 구조화 (파싱 서버)
> 2. **변환**: 파싱 결과 → LLM wiki 저장 (AI 서버, 공유 wiki DB)
> 3. **생성**: structure map 생성 — 섹션별 핵심 역할, 전체 주장 흐름, 주요 개념 인덱스, Figure/Table 연결 인덱스 (AI 서버)
>
> 중복 논문인 경우 1~3단계를 건너뛰고 기존 wiki DB를 재사용합니다.

**Acceptance Criteria**
- [ ] 논문 등록 완료 시 자동으로 파싱이 시작된다.
- [ ] 파싱 결과(섹션, 문단, 그림, 표, 수식)가 구조화되어 저장된다.
- [ ] 파싱 결과를 바탕으로 LLM wiki가 생성되어 공유 wiki DB에 저장된다.
- [ ] 논문 전체의 structure map(섹션 흐름, 개념 인덱스, Figure/Table 연결)이 생성된다.
- [ ] 중복 논문인 경우 파싱·변환 없이 기존 wiki DB를 재사용한다.
- [ ] 분석 성공 시 상태가 "완료"로 업데이트된다.
- [ ] 분석 실패 시 상태가 "실패"로 업데이트된다.

**Contract 초안**

**(1) BE → 파싱 서버**
- 방식: REST (내부 호출)
- Endpoint: `POST /internal/parse`
- Request:
  ```json
  { "paperId": "string", "fileUrl": "string" }
  ```
- Response:
  ```json
  {
    "paperId": "string",
    "sections": [
      { "sectionId": "string", "title": "string", "paragraphs": ["string"] }
    ],
    "figures": [{ "figureId": "string", "caption": "string", "url": "string" }],
    "tables": [{ "tableId": "string", "caption": "string", "data": "string" }],
    "formulas": [{ "formulaId": "string", "latex": "string" }]
  }
  ```

**(2) BE → AI 서버 (LLM wiki 변환 + structure map 생성)**
- 방식: REST (내부 호출)
- Endpoint: `POST /internal/build-knowledge`
- Request:
  ```json
  { "paperId": "string", "parsedData": { "sections": [], "figures": [], "tables": [], "formulas": [] } }
  ```
- Response:
  ```json
  {
    "paperId": "string",
    "wikiId": "string",
    "structureMapId": "string"
  }
  ```

- 미합의 항목:
  - BE → 파싱 서버 호출 방식: 동기(REST) vs 비동기(Queue/Event)
  - 파싱 서버 → AI 서버 순서 보장 방법 (파싱 완료 후 AI 서버 호출 트리거 주체: BE vs 파싱 서버)
  - 파일 전달 방식: S3 presigned URL vs 파일 바이너리 직접 전달
  - LLM wiki와 structure map을 같은 AI 서버 호출로 생성할지 분리할지

---

## Story 3. 논문 조회

**Story**
사용자가 서재에서 자신이 등록한 논문 목록을 조회할 수 있다.

**Acceptance Criteria**
- [ ] 서재에 접속하면 내가 등록한 논문 목록만 표시된다.
- [ ] 논문이 없는 경우 빈 상태 안내 메시지가 표시된다.
- [ ] 각 논문 카드에 제목과 분석 상태가 표시된다.

**Contract 초안**
- 방식: REST
- Endpoint: `GET /api/papers`
- Request: (없음, 인증 토큰으로 사용자 식별)
- Response:
  ```json
  {
    "papers": [
      {
        "paperId": "string",
        "title": "string",
        "status": "PENDING | PROCESSING | COMPLETED | FAILED",
        "createdAt": "ISO8601"
      }
    ]
  }
  ```
- 미합의 항목:
  - 페이지네이션 필요 여부 (MVP 단계에서는 전체 조회로 우선 진행 권장)
  - 썸네일 이미지 포함 여부

---

## Story 4. 논문 분석 상태 조회

**Story**
사용자가 서재에서 논문의 분석 진행 / 완료 / 실패 상태를 확인할 수 있다.

**Acceptance Criteria**
- [ ] 분석 중인 논문은 진행 중 상태가 표시된다.
- [ ] 분석 완료 시 상태가 완료로 변경된다.
- [ ] 분석 실패 시 상태가 실패로 표시되고 재시도 안내가 제공된다.
- [ ] 페이지를 새로고침하지 않아도 상태가 업데이트된다.

**Contract 초안**
- 방식: REST (폴링) — 실시간 반영 방식은 미합의 항목 참고
- Endpoint: `GET /api/papers/{paperId}/status`
- Request: (없음)
- Response:
  ```json
  {
    "paperId": "string",
    "status": "PENDING | PROCESSING | COMPLETED | FAILED",
    "updatedAt": "ISO8601"
  }
  ```
- 미합의 항목:
  - 상태 업데이트 방식: FE 폴링 vs SSE(Server-Sent Events) vs WebSocket
  - 폴링 선택 시 적정 인터벌 (5초 권장)
  - 논문 조회(Story 3) 응답에 status 포함 시 별도 API 불필요할 수 있음
