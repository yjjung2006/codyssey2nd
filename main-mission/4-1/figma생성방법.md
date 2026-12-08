# Figma 실전 적용 및 화면 생성 가이드 (`피그마생성방법.md`)

앞서 작성한 `화면디자인프롬프트.md`의 설계 명세를 **Figma에 실제로 전달하고 화면·토큰·프로토타입까지 완성하는 단계별 실행 가이드**입니다. 작업 방식(AI 자동 생성 vs 수동 시스템 구축)에 따라 선택하거나 순서대로 병행할 수 있습니다.

---

## 전체 진행 순서 요약

1. **Step 1. Figma 파일 생성 및 페이지 구조 세팅**
2. **Step 2. 디자인 토큰(Variables) 및 텍스트 스타일 일괄 등록**
3. **Step 3. Figma AI(First Draft / Figma Make)로 메인 화면 초안 즉시 생성**
4. **Step 4. Auto Layout 정밀 조정 및 핵심 컴포넌트·Variants화**
5. **Step 5. 모달·드로어·팝오버 오버레이 화면 추가**
6. **Step 6. 프로토타입(Prototype) 인터랙션 연결 및 시연 테스트**

---

## Step 1. Figma 새 파일 생성 및 페이지 구조 세팅

1. Figma([figma.com](https://www.figma.com)) 접속 후 우측 상단 **`+ Design file`**을 클릭해 새 디자인 파일을 생성합니다.
2. 좌측 **Pages** 패널에서 아래와 같이 4개의 작업 페이지를 생성해 역할을 분리합니다.
   * `01_Tokens & Components` : 컬러/간격 변수, 버튼, 뱃지, 카드 마스터 컴포넌트 보관
   * `02_Main_Dashboard` : `1440x900` 메인 대시보드 및 상태별 화면(타임라인 / 동선 지도 / 가상체험 뷰어)
   * `03_Modals & Overlays` : 예약 진행 모달, 대안 비교 드로어, 이동수단 팝오버, 메시지 편집 모달
   * `04_Prototype_Flow` : 시연용 전체 연결 화면 및 QA 예외 상태(빈 상태, 오류 상태)

---

## Step 2. 디자인 토큰(Variables) 및 텍스트 스타일 등록

`화면디자인프롬프트.md` **5번 항목(Figma Variables & 디자인 토큰 체계)**을 Figma에 전달하는 단계입니다.

### 방법 A: 플러그인으로 JSON 한 번에 임포트하기 (가장 빠름)
1. Figma 상단 메뉴 또는 단축키(`Ctrl + /` 또는 `Cmd + /`)로 플러그인 검색창을 엽니다.
2. **`Tokens Studio for Figma`** 또는 **`Variables Import / Export`** 플러그인을 실행합니다.
3. `화면디자인프롬프트.md`의 **5.5절 JSON 코드**를 복사하여 플러그인에 붙여넣고 **`Import / Apply to Figma Variables`**를 클릭합니다.
4. 우측 패널의 **`Local variables`**를 열어 `color`, `spacing`, `borderRadius` 컬렉션이 자동 생성되었는지 확인합니다.

### 방법 B: Figma 기본 Local Variables에서 직접 등록하기
1. 캔버스 빈 곳을 클릭한 뒤 우측 패널 **`Local variables`** 옆 설정 아이콘을 클릭합니다.
2. **`Create collection`**으로 `02_Semantic_Colors`를 만들고, `+` 버튼으로 `Light`와 `Dark_VirtualTour` 두 개의 Mode를 추가합니다.
3. `화면디자인프롬프트.md` **5.2절 테이블**의 변수명(`bg/canvas`, `brand/primary` 등)과 Hex 값을 그대로 입력합니다.
4. 텍스트 스타일(`Local styles` -> `Text`)도 **5.3절 테이블**(`Heading / PageTitle` ~ `Caption / Meta`) 기준으로 6개를 등록합니다.

---

## Step 3. Figma AI(First Draft / Figma Make)로 메인 화면 초안 생성

`화면디자인프롬프트.md` **7번 항목(Figma AI 마스터 프롬프트)**을 Figma에 직접 전달하여 3단 대시보드 레이아웃을 1분 만에 캔버스에 생성하는 방법입니다.

### 3.1 메인 대시보드(일정 타임라인 기본 상태) 생성
1. `02_Main_Dashboard` 페이지로 이동합니다.
2. 하단 툴바에서 **Actions(`Ctrl + K` / `Cmd + K`)** 아이콘을 누르고 **`First Draft`** (또는 **`Figma Make`**)를 선택합니다.
3. 프롬프트 입력창에 `화면디자인프롬프트.md` **7.1절의 마스터 프롬프트 전체**를 복사해 붙여넣고 **`Make it`**을 클릭합니다.
4. 생성된 프레임의 크기를 우측 패널에서 **`W: 1440`, `H: 900`**으로 맞추고 이름을 `Desktop / Dashboard_Main`으로 변경합니다.

### 3.2 화면 변형(가상체험 뷰어 / 동선 지도 상태) 추가 생성
1. 생성된 `Desktop / Dashboard_Main` 프레임을 `Ctrl + D`(또는 `Cmd + D`)로 2개 복제합니다.
2. 첫 번째 복제본을 선택한 상태에서 Figma AI **`Make changes`**를 실행하고 **7.2절의 `가상체험 뷰어 상태 추가 문구`**를 붙여넣어 실행합니다.
3. 두 번째 복제본 역시 **`Make changes`**에 **7.2절의 `동선 지도 뷰 상태 추가 문구`**를 붙여넣어 실행합니다.

---

## Step 4. Auto Layout 정밀 조정 및 컴포넌트·Variants화

AI가 생성한 초안을 실제 기획·개발 핸드오프가 가능한 구조로 다듬는 단계입니다(`화면디자인프롬프트.md` **1~4번 스펙** 기준).

1. **3단 패널 너비 및 간격 고정 (`Shift + A`):**
   * 최상위 `Body Workspace` 프레임이 `Horizontal Auto Layout`, `Gap: 16px`, `Padding: 16px`인지 확인합니다.
   * 좌측 패널(`Panel / Left_Input`): `Fixed width 340px`, 내부 패딩 `20px`
   * 중앙 스테이지(`Stage / Center_Itinerary`): `Fill container`, 내부 패딩 `20px`
   * 우측 패널(`Panel / Right_BookingDispatch`): `Fixed width 380px`, 내부 패딩 `20px`
2. **반복 UI 요소 컴포넌트화 (`Ctrl + Alt + K` / `Cmd + Option + K`):**
   * `Btn / Primary`, `Card / LocationSpot`, `Connector / TransitLeg`, `Card / BookingItem`, `Badge / BookingStatus`를 각각 메인 컴포넌트로 변환해 `01_Tokens & Components` 페이지로 이동시킵니다.
3. **상태별 Variants 추가 (`+ Add variant`):**
   * `Badge / BookingStatus`: `Unbooked`(회색), `Pending`(노랑), `Confirmed`(초록), `ActionRequired`(빨강) 4가지 상태를 만듭니다.
   * `Card / LocationSpot`: `AddedToBooking` Boolean 속성을 추가해 `[예약 담기]`와 `[예약 목록 포함됨 ✓]` 상태를 전환할 수 있게 설정합니다.

---

## Step 5. 모달 · 드로어 · 팝오버 오버레이 화면 추가

`03_Modals & Overlays` 페이지로 이동해 `화면디자인프롬프트.md` **6번 스펙**대로 4개의 서브 프레임을 생성합니다.

1. **`Modal / BookingDetailCheckout` (`520 x 680px`):**
   * `[예약 진행]` 클릭 시 뜨는 팝업. 예약 요약 박스, `[즉시 온라인 결제] / [업체 예약 요청서 전송]` 탭, 예약자 정보 폼, `[예약 확정하기]` 버튼 배치.
2. **`Drawer / AlternativeOptions` (`440 x 900px`):**
   * `[대안 비교]` 클릭 시 우측에서 슬라이드되는 패널. 현재 선택 숙소/항공 기준선 카드 + 대안 후보 카드 2~3개(`[이 옵션으로 교체]` 버튼 포함).
3. **`Popover / TransportSelector` (`280 x 180px`):**
   * `[이동수단 변경]` 클릭 시 열리는 작은 팝오버. `도보(14분)` / `대중교통(9분)` / `택시(5분)` 선택 행 배치.
4. **`Modal / MessageEditor` (`640 x 520px`):**
   * `[초안 편집]` 클릭 시 열리는 모달. 언어 전환 토글(`[한국어] [영어] [일본어]`), 변수 삽입 칩(`[+ 일시 삽입]`, `[+ 인원 삽입]`), 메시지 에디터 본문, `[저장 후 미리보기에 반영]` 버튼 배치.

---

## Step 6. 프로토타입(Prototype) 인터랙션 연결 및 시연

우측 상단 패널 탭을 **`Design` → `Prototype`**으로 전환한 뒤, `화면디자인프롬프트.md` **8.2절 인터랙션 연결 매트릭스**대로 파란색 노드 선을 연결합니다.

1. **일정 생성 플로우 (`F-02`):**
   * 좌측 `[AI 일정·동선 생성]` 버튼 → 메인 대시보드 결과 화면 연결 (`On Click`, `Smart Animate`, `300ms`)
2. **가상체험 뷰어 전환 (`F-03`):**
   * 중앙 카드의 `[장면 가상체험]` 버튼 → 가상체험 뷰어 상태 프레임으로 연결 (`On Click`, `Dissolve`, `200ms`)
3. **모달 & 드로어 오버레이 연결 (`F-04`, `F-06`, `F-07`, `F-08`):**
   * `[이동수단 변경]` → `Popover / TransportSelector` (`Open Overlay`, `Manual` 위치 지정)
   * `[대안 비교]` → `Drawer / AlternativeOptions` (`Open Overlay`, `Top Right`, `Move In` 좌측 방향)
   * `[예약 진행]` → `Modal / BookingDetailCheckout` (`Open Overlay`, `Centered`, `Add background behind overlay` 체크)
   * `[초안 편집]` → `Modal / MessageEditor` (`Open Overlay`, `Centered`)
4. **시연 실행 (`Present`):**
   * 우측 상단 재생(`▶`) 아이콘을 눌러 전체 시나리오(조건 입력 → 일정/동선 확인 → 가상체험 → 예약 진행 → 업체 메시지 발송)가 끊김 없이 작동하는지 검증합니다.

---

## 요약: Figma에 무엇을 어떻게 복붙할까?

| Figma 단계 | 사용할 도구/메뉴 | `화면디자인프롬프트.md`에서 가져올 위치 |
| :--- | :--- | :--- |
| **1. 색상·간격 변수 세팅** | `Tokens Studio` 플러그인 | **5.5절 JSON 코드** 그대로 복사·붙여넣기 |
| **2. 메인 화면 자동 생성** | Figma AI (`First Draft` / `Figma Make`) | **7.1절 마스터 프롬프트** 그대로 복사·붙여넣기 |
| **3. 가상체험·지도 화면 추가** | Figma AI (`Make changes`) | **7.2절 추가 변형 프롬프트** 복사·붙여넣기 |
| **4. 수치·여백·컴포넌트 다듬기** | 우측 패널 `Auto Layout` & `Variants` | **1~4번 & 6번 상세 스펙** 수치 참고 |
| **5. 화면 전환 연결** | 우측 패널 `Prototype` 탭 | **8.2절 인터랙션 연결 매트릭스** 표대로 연결 |