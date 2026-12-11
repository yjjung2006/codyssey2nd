# Run Log (last) — Make 연결 및 시나리오 수정 요약

작성 기준: 2026-12-10 (시각은 Make 기록 기준 UTC)

---

## 1. 현재 상태 한눈에 보기

| 항목 | 상태 |
|---|---|
| Make 커넥터 | 연결됨, 도구 정상 동작 확인 |
| Make Skills 설치 | **미확인** (조직 카탈로그에서 검색 결과 없음, 직접 설치 필요) |
| 대상 시나리오 | 여행 예약 고객 분류 및 업체 의뢰 자동화 (ID 9010587) |
| 시나리오 상태 | 꺼짐, 스케줄 on-demand |
| AI 모듈 | OpenAI → Gemini 교체 완료 |
| 의뢰서 생성 모델 | `gemini-flash-latest` (12:47 변경) |
| Slack 알림 | **아직 정상 동작 확인 못 함** |
| 미완료 실행 | 6건 쌓여 있음 (삭제 권장) |

---

## 2. 진행 순서

### 2-1. Make 연결 및 온보딩
- 커넥터 디렉터리에서 공식 **Make** 커넥터(`mcp.make.com`)를 찾아 연결 카드를 제시함.
- 이후 Make 도구가 정상 로드되어 연결 확인됨.
- 계정 정보: 조직 `My Organization`(9828165), 팀 `My Team`(3879987), 개인 공간 `정영준's space`(3879988), 존 `eu1.make.com`.
- **Make Skills**: 조직 스킬 카탈로그 검색 결과 0건. GitHub 저장소(`integromat/make-skills`)를 열거나 읽는 것은 설치가 아니므로, 설정에서 직접 추가하고 활성화해야 함. 설치 여부는 끝내 확인되지 않음.

### 2-2. 기존 시나리오 확인
- My Team에 시나리오 2개: `여행 예약 고객 분류 및 업체 의뢰 자동화`(9010587, 실행 0회), `여명추 예약 고객 자동 분류 및 안내`(8995540, 14회 실행).
- 개인 공간에는 시나리오 없음.
- 9010587 흐름: Google Sheets 행 감시 → OpenAI 예약 분류 → AI Tools 의뢰서 본문 생성 → Google Docs 문서 생성 → 라우터 → Slack 알림 4종(패키지/개별/일부예약/미완료).

### 2-3. OpenAI → Gemini 교체 (12:25)
- 계정에 Gemini 연결이 없어 자격 증명 요청 생성을 시도했으나 `teams:read` 권한 부족으로 실패. 사용자가 Make 화면에서 직접 Gemini 연결 생성(ID 13845550).
- 변경 내용:
  - `openai-gpt-3:generateDecision` → `gemini-ai:generateDecision` (모델 `gemini-decision-1`)
  - `ai-tools:Ask` → `gemini-ai:createACompletionGeminiPro` (모델 `gemini-3.8-flash`)
  - 분류 결과 경로 `{{6.answers[1].choice}}` → `{{6.answers.booking_type.choice}}` (Docs, 라우터 조건 4개, Slack 메시지 4개)
  - 의뢰서 본문 참조 `{{7.answer}}` → `{{7.candidates[1].content.parts[1].text}}`
- 모델 선택: 처음 추천한 `gemini-2.5-flash`는 2026-10-16에 종료되어 사용하지 않음.

### 2-4. 첫 실행과 503 오류 (12:27)
- 의뢰서 생성(Gemini)에서 `[503] This model is currently experiencing high demand` 오류로 중단. 설정 오류가 아니라 일시적 수요 급증으로 판단.

### 2-5. 자동 재시도 추가 (12:30)
- 의뢰서 생성 모듈에 `Break` 오류 처리 추가: 5분 간격, 최대 3회 재시도.
- 시나리오 설정 `dlq`(미완료 실행 저장)를 `true`로 변경.

### 2-6. Slack 미도착 문제 조사 (12:36 이후)
- 12:30, 12:36 실행이 "성공"으로 표시되었으나 Slack에 메시지가 오지 않음.
- 조사 결과:
  - Slack 연결(ID 13677843)과 채널(`여행-명화-추억-전체`, C0CPLFCU2P5)은 변경 없이 정상 존재.
  - 라우터 경로는 샘플 데이터(`choice = "일부예약"`)로 정상 확인.
  - 1회 실행 5 operations = 시트 1 + 분류 2 + 의뢰서 생성 2 → **Docs와 Slack은 실행되지 않음.**
  - `dlqCount`가 6: 의뢰서 생성 실패가 Break로 저장됨.
- **원인**: 의뢰서 생성 모듈이 계속 실패했고, Break 설정이 그 실패를 "재시도 대기"로 저장하면서 실행이 "성공"으로 표시됨.
- Slack 노드 삭제 후 재생성은 요청받았으나, 원인과 무관하다고 판단해 먼저 원인 조치를 제안하고 사용자가 동의함.

### 2-6-1. 모델 교체 (12:47)
- 의뢰서 생성 모델을 `gemini-3.8-flash` → `gemini-flash-latest`로 변경. 나머지 설정은 그대로.

---

## 3. 현재 시나리오 구성 (ID 9010587)

| # | 모듈 | 비고 |
|---|---|---|
| 1 | Google Sheets Watch New Rows | 시트 `여명추_예약_고객_분류_데이터_15건` / 탭 `예약고객데이터_15건`, limit 2 |
| 6 | Gemini 예약 분류 (Generate a decision) | 연결 13845550, 패키지/개별/일부예약/미완료 |
| 7 | 의뢰서 내용 생성 (Generate a response) | 모델 `gemini-flash-latest`, 오류 시 Break(5분 × 3회) |
| 11 | Google Docs 문서 생성 | 연결 13677605 |
| 9 | 라우터 | 분류 결과 4개 경로 |
| 10/12/13/14 | Slack 알림 4종 | 연결 13677843, 채널 C0CPLFCU2P5 |

주요 연결: Google 13677605, Gemini 13845550, Slack(bot) 13677843. OpenAI 연결(13703787)은 API 키가 비어 있었고 더 이상 이 시나리오에서 쓰지 않음.

---

## 4. 이번 작업에서 있었던 오류와 정정

- `gemini-2.5-flash`를 추천했으나 이미 종료된 모델이었음 → 모델 목록 조회 후 정정.
- `Ask`를 사용자 확인 없이 Gemini `Generate a response`로 교체함. 이유는 `Ask`의 모델 목록 조회가 두 번 연속 실패했기 때문.
- 실행 기록만 보고 "Slack 단계가 실행된 것으로 보인다"고 잘못 판단함 → operations 계산과 `dlqCount`로 정정.
- Break 재시도가 실패를 "성공"으로 보이게 만들어 문제를 가림.
- 시나리오 업데이트 때 화면 표시용 메타데이터(시트 열 이름 목록, 채널 라벨 등)를 간소화함. 동작에는 영향 없음.

---

## 5. 남은 할 일

1. Make의 **Scenarios → Incomplete executions**에서 6건의 오류 메시지 확인 (503인지 다른 오류인지).
2. 쌓인 미완료 6건 **삭제** (나중에 재시도가 성공하면 Docs/Slack이 중복 생성될 수 있음).
3. **Run once** 실행 후 `의뢰서 내용 생성` 출력에 본문이 나오는지, Docs/Slack 모듈에 실행 횟수가 붙는지, Slack에 메시지가 오는지 확인.
4. 다시 실패하면 Break 설정을 제거해 오류가 바로 보이게 하거나, 오류 내용에 맞춰 모델/프롬프트 수정.
5. Make Skills(`integromat/make-skills`)를 설정에서 직접 설치·활성화하고 확인.

---

## 6. 개선 후보 (미적용)

- 라우터에 조건 없는 **기본 경로** 추가: 어느 분류에도 안 맞는 건도 Slack에 "확인 필요"로 알림.
- 분류 결과(`booking_type`, `missing_items`, `vendor_doc_body`, `customer_message`)를 시트 L~O열에 **다시 기록**.
- **미완료** 건에는 업체 의뢰서 생성을 건너뛰도록 분기 위치 조정.
- 스케줄을 on-demand에서 주기 실행으로 바꿔 자동화 (재시도 동작 검증은 그 후에 가능).
- 화면의 "Ignore all errors"는 누르지 말 것: 빈 본문으로 Docs와 Slack이 나갈 수 있음.

---

## 7. 알아둘 제약

- 현재 Make 연결 권한에 `teams:read` 범위가 없어, 이 채팅에서 자격 증명 요청(연결 생성 링크)을 만들 수 없음. 연결은 Make 화면에서 직접 생성/재인증 필요.
- 실행 기록 API로는 모듈별 입출력 상세를 볼 수 없어, 정확한 확인은 Make의 History 화면에서 해야 함.
