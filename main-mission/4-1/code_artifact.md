## 목적

영화 로케이션 장소를 기반으로 한 여행지 추천 및 가상체험 서비스 제공

## UI/UX 도구

Figma

## 목표

여행지 추천부터 관련 장소 예약까지 one-stop 서비스 제공하는 프로토타입

## 핵심 기능

* 입력 : 사용자 직접 입력(일반 텍스트 문장)/ 장소 이미지

* 출력 : 여행 일정/동선/관련 예약/메시지 발송

  > 일정 : 사용자 요구에 맞는 여행지 추천
  > 동선 : 장소간 이동 시간, 경로, 방법
  > 예약 : 교통편, 호텔, 항공기, 예약 필수 장소
  > 문서/메시지 발송 : 예약 상태, 관련 업체에 예약 요청

## 최종 결과물

대시보드 형태의 웹서비스

---

# 누적 설계 명세: 영화 로케이션 원스톱 여행 대시보드 (Figma Spec)

## 1. 전체 대시보드 레이아웃 구조 (1440x900 Desktop)

### 1.1 Frame & Auto Layout 계층

* **Root Frame:** `Desktop / Dashboard_Main` (Width: `1440px`, Height: `900px`, Fill: `#F9FAFB`, Auto Layout: Vertical, Gap: `0`)

  * **Topbar (`Header / GlobalNav`):** Height `64px`, Auto Layout Horizontal, Space Between, Padding `0 24px`, Fill `#FFFFFF`, Border Bottom `#E5E7EB`

    * 서비스 로고 & 타이틀

    * 일정 기간 탭 버튼: `[3박4일]` `[1주일]` `[2주일]` `[직접 설정]`

    * 상단 글로벌 액션: `[가상체험 모드]` `[공유/내보내기]` `[예약 현황 뱃지]`

  * **Body Workspace (`Container / MainWorkspace`):** Fill Container, Auto Layout Horizontal, Gap `16px`, Padding `16px`

    * `Panel / Left_Input` (Width: `340px`, Fixed)

    * `Stage / Center_Itinerary` (Width: `Fill Container`, \~`688px`)

    * `Panel / Right_BookingDispatch` (Width: `380px`, Fixed)

### 1.2 공통 코어 컴포넌트 & Variants

* `Btn / Primary`: Variants = `[Default, Hover, Pressed, Disabled, Loading]` | Auto Layout Horizontal, Center, Padding `10px 16px`, Radius `8px`

* `Btn / Secondary`: Variants = `[Default, Hover, Active/Selected]` | Auto Layout Horizontal, Center, Padding `8px 14px`, Radius `8px`

* `Btn / Ghost`: Variants = `[Default, Hover]` | Text + Optional Icon

* `Chip / StatusBadge`: Variants = `[Info, Success, Warning, Danger, Neutral]`

## 2. 좌측 패널 상세 스펙 (`Panel / Left_Input`)

### 2.1 UI 구성 요소

* **패널 헤더:** 제목(`입력 조건 설정`) + `[조건 초기화]` 버튼 + 현재 여행 기간 요약 칩

* **텍스트 입력 모듈 (`Section / TextPrompt`):**

  * 멀티라인 입력창(Placeholder: `"예: 비 오는 날 교토 골목 감성의 조용한 영화 촬영지 위주로 조용히 걷고 싶어요"`)

  * 빠른 키워드 추천 칩(`#영화촬영지`, `#감성숙소`, `#도보위주`, `#예약필수`)

* **이미지 업로드 모듈 (`Section / ImageMatcher`):**

  * 드래그 앤 드롭 존 + `[이미지 업로드]` 버튼

  * 업로드 썸네일 리스트(`Item / UploadedImageRow`): 파일명, `[매칭]` 버튼, 삭제(`×`) 버튼

  * 유사 로케이션 매칭 후보 카드(`Card / ImageMatchCandidate`): 추천 영화 촬영지명, 일치도(%), `[일정에 반영]` 버튼

* **세부 필터 & 하단 CTA (`Footer / PrimaryCTA`):**

  * 동행 인원, 선호 이동수단, 예약 필수 항목 포함 토글

  * `[AI 일정·동선 생성]` Primary CTA 버튼

### 2.2 Figma Auto Layout & Component Properties

* `Panel / Left_Input`: Width `340px`, Height: `Fill Container`, Auto Layout Vertical, Gap `16px`, Padding `20px`, Fill `#FFFFFF`, Stroke `#E5E7EB 1px`, Radius `12px`

* `Chip / FilterTag`: `State` (`Default` | `Hover` | `Selected`), `ShowIcon` (`Boolean`)

* `Item / UploadedImageRow`: `MatchStatus` (`Idle` | `Scanning` | `Matched`)

* `Btn / Primary`: `State` (`Disabled` | `Ready` | `Loading`), `Label` (Text Property)

### 2.3 프로토타이핑 인터랙션

1. `Chip / FilterTag` 클릭 → `Selected` 토글 및 입력창 텍스트 키워드 자동 추가

2. `Dropzone / ImageUpload` 클릭 → 파일 선택 후 `Scanning` → `Matched` 전환 및 `Card / ImageMatchCandidate` 노출

3. `[일정에 반영]` 클릭 → 중앙 일정 패널 배지 및 후보 반영

4. `[AI 일정·동선 생성]` 클릭 → `Loading` (`1200ms`) 후 중앙 일정·동선 생성 상태 전환

## 3. 중앙 패널 상세 스펙 (`Stage / Center_Itinerary`)

### 3.1 UI 구성 요소

* **상단 컨트롤 바 (`Header / StageControl`):**

  * 뷰 전환 세그먼트 탭: `[일정 타임라인]` `[동선 지도/경로]` `[가상체험 뷰어]`

  * 일자 필터 탭(`Row / DayFilterBar`): `[전체]` `[Day 1]` `[Day 2]` `[Day 3]` `[Day 4]`

  * 보조 액션: `[동선 자동 최적화]` `[+ 장소 추가]`

* **State A — `[일정 타임라인]` 뷰:**

  * **로케이션 카드 (`Card / LocationSpot`):** 영화 스틸컷 썸네일, 씬 매칭률 뱃지, 방문 시간대, 장소명, 영화 장면 설명, `예약필수` 태그

    * 카드 내 버튼: `[장면 가상체험]` `[예약 담기]` `[순서 변경]` `[제외]`

  * **구간별 동선 커넥터 (`Connector / TransitLeg`):** 이동 수단 아이콘(도보·지하철·택시·항공), 소요 시간 및 거리(예: `도보 14분 · 1.1km`), `[이동수단 변경]` 버튼

* **State B — `[동선 지도/경로]` 뷰:**

  * 인터랙티브 맵 캔버스 위 Day별 핀 및 경로 라인 + 하단 총 이동 시간/거리/교통비 요약 바 + `[경로 재계산]` 버튼

* **State C — `[가상체험 뷰어]` 뷰:**

  * 360° 파노라마 가상 투어 뷰어 + `[영화 장면 겹쳐보기(AR 슬라이더)]` 토글

  * 하단 스팟 썸네일 스트립 + 우측 상단 `[예약 항목으로 전송]` 버튼

### 3.2 Figma Auto Layout & Component Properties

* `Stage / Center_Itinerary`: Width `Fill Container`, Height `Fill Container`, Auto Layout Vertical, Gap `16px`, Padding `20px`, Fill `#FFFFFF`, Stroke `#E5E7EB 1px`, Radius `12px`

* `SegmentedControl / ViewMode`: `ActiveTab` (`Timeline` | `RouteMap` | `VirtualTour`)

* `Card / LocationSpot`: `NeedsReservation` (`Boolean`), `AddedToBooking` (`Boolean`)

* `Connector / TransitLeg`: `TransportMode` (`Walk` | `Subway` | `Taxi` | `Flight`)

### 3.3 프로토타이핑 인터랙션

1. `SegmentedControl / ViewMode` 클릭 → 중앙 캔버스 뷰 즉시 전환 (`Timeline` / `RouteMap` / `VirtualTour`)

2. `[장면 가상체험]` 클릭 → 해당 장소가 로드된 `VirtualTour` 뷰어로 전환

3. `[예약 담기]` 클릭 → 카드 상태 `AddedToBooking=True` 변경 및 우측 예약 패널에 `Unbooked` 카드 자동 추가

4. `[이동수단 변경]` 클릭 → 이동수단 선택 팝오버 오픈 및 소요 시간 업데이트

## 4. 우측 패널 상세 스펙 (`Panel / Right_BookingDispatch`)

### 4.1 UI 구성 요소

* **패널 헤더 & 카테고리 필터:**

  * 제목(`통합 예약 · 메시지 발송`) + 진행률 뱃지(예: `총 5건 · 완료 2 / 대기 2 / 미예약 1`)

  * 카테고리 탭: `[전체]` `[항공]` `[교통]` `[호텔]` `[예약필수 장소]`

* **통합 예약 리스트 (`List / BookingItems`):**

  * **예약 카드 (`Card / BookingItem`):** 카테고리 아이콘, 업체/장소명, 일시·인원, 예상 금액, 상태 뱃지(`미예약` / `요청중` / `예약확정` / `확인필요`), 발송 대상 선택 체크박스

  * 카드 내 버튼: `[예약 진행]` `[대안 비교]` `[예약서 보기]`

* **문서 & 업체 메시지 발송 모듈 (`Section / MessageDispatch`):**

  * 발송 채널 선택: `[이메일]` `[메시지]` `[문서첨부]`

  * 자동 생성된 업체 예약 요청 메시지/문서 미리보기 박스 + `[초안 편집]` 버튼

* **하단 액션 푸터 (`Footer / DispatchCTA`):**

  * `[초안 일괄 생성]` (Secondary) + `[예약 요청 발송]` (Primary)

### 4.2 Figma Auto Layout & Component Properties

* `Panel / Right_BookingDispatch`: Width `380px`, Height: `Fill Container`, Auto Layout Vertical, Gap `16px`, Padding `20px`, Fill `#FFFFFF`, Stroke `#E5E7EB 1px`, Radius `12px`

* `Card / BookingItem`:

  * `Category`: `Flight` | `Transit` | `Hotel` | `MustReserveSpot`

  * `Status`: `Unbooked` | `Pending` | `Confirmed` | `ActionRequired`

  * `IsSelectedForDispatch`: `Boolean`

* `Badge / BookingStatus`: `Unbooked` (`#F3F4F6`), `Pending` (`#FEF3C7`), `Confirmed` (`#DCFCE7`), `ActionRequired` (`#FEE2E2`)

### 4.3 프로토타이핑 인터랙션

1. `Chip / CategoryTab` 클릭 → 카테고리별 예약 항목 필터링

2. `[예약 진행]` 클릭 → 예약 상세/체크아웃 모달 오픈 → 완료 시 카드 상태를 `Pending` 또는 `Confirmed`로 변경

3. `[대안 비교]` 클릭 → 동일 시간대 대체 항공/호텔 비교 드로어 오픈 및 `[교체 적용]`

4. `[예약 요청 발송]` 클릭 → 발송 완료 토스트 알림 출력 및 선택된 카드 상태를 `Pending(요청중)`으로 일괄 업데이트

## 5. Figma Variables & 디자인 토큰 체계

### 5.1 컬렉션 구조 (Figma Variables Collections)

* **`01_Primitives`**: 원시 색상(Hex), 수치(px), 폰트 패밀리 정의 (직접 컴포넌트에 바인딩하지 않고 Semantic 토큰에서 참조)

* **`02_Semantic_Colors`**: 용도별 시맨틱 컬러 토큰 (Modes: `Light` / `Dark_VirtualTour`)

* **`03_Spacing_Radius`**: 여백(Padding/Gap) 및 모서리 곡률(Corner Radius) 넘버 변수

### 5.2 컬러 토큰 매핑 테이블 (`02_Semantic_Colors`)

| Token Group | Variable Name | Light Mode | Dark Mode (가상체험 뷰어용) | 주요 적용 위치 |
| :--- | :--- | :--- | :--- | :--- |
| **Background** | `bg/canvas` | `#F9FAFB` | `#0B0F19` | 대시보드 전체 배경 |
| | `bg/surface` | `#FFFFFF` | `#111827` | 3단 패널 카드 배경 (`Left`, `Center`, `Right`) |
| | `bg/subtle` | `#F3F4F6` | `#1F2937` | 동선 커넥터, 메시지 미리보기 박스 |
| **Border** | `border/default` | `#E5E7EB` | `#374151` | 패널·카드 외곽선 (`1px`) |
| | `border/input` | `#D1D5DB` | `#4B5563` | 텍스트 입력창, 드롭존 테두리 |
| **Text** | `text/primary` | `#111827` | `#F9FAFB` | 패널 제목, 장소명, 주요 본문 |
| | `text/secondary` | `#4B5563` | `#D1D5DB` | 영화 장면 설명, 일정 부가 정보 |
| | `text/muted` | `#6B7280` | `#9CA3AF` | 플레이스홀더, 시간/인원 보조 텍스트 |
| **Brand** | `brand/primary` | `#2563EB` | `#3B82F6` | Primary CTA 버튼 (`AI 일정·동선 생성`, `예약 요청 발송`) |
| | `brand/primary-hover` | `#1D4ED8` | `#60A5FA` | Primary CTA 호버 상태 |
| | `brand/tint` | `#EFF6FF` | `#1E3A8A` | 선택된 탭, 진행률 요약 뱃지 배경 |
| **Status** | `status/confirmed-bg` | `#DCFCE7` | `#064E3B` | `예약확정` 뱃지 배경 |
| | `status/confirmed-fg` | `#15803D` | `#6EE7B7` | `예약확정` 뱃지 텍스트 |
| | `status/pending-bg` | `#FEF3C7` | `#78350F` | `요청중` 뱃지 배경 |
| | `status/pending-fg` | `#B45309` | `#FCD34D` | `요청중` 뱃지 텍스트 |
| | `status/danger-bg` | `#FEE2E2` | `#7F1D1D` | `확인필요` / `예약필수` 강조 뱃지 배경 |
| | `status/danger-fg` | `#B91C1C` | `#FCA5A5` | `확인필요` / `예약필수` 강조 뱃지 텍스트 |

### 5.3 타이포그래피 스타일 스케일 (Figma Text Styles)

| Text Style Name | Font Family | Size / Line Height | Weight | Letter Spacing | 적용 요소 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Heading / PageTitle` | Pretendard / Inter | `20px` / `28px` | Bold (`700`) | `-0.02em` | 상단 글로벌 헤더 서비스 타이틀 |
| `Heading / PanelTitle` | Pretendard / Inter | `16px` / `24px` | SemiBold (`600`) | `-0.01em` | 좌·중·우 패널 섹션 헤더 |
| `Heading / CardTitle` | Pretendard / Inter | `14px` / `20px` | SemiBold (`600`) | `-0.01em` | 로케이션 장소명, 예약 업체명 |
| `Body / Default` | Pretendard / Inter | `14px` / `20px` | Regular (`400`) | `0em` | 텍스트 프롬프트 입력, 메시지 초안 본문 |
| `Body / Small` | Pretendard / Inter | `13px` / `18px` | Medium (`500`) | `0em` | 버튼 라벨, 세그먼트 탭, 필터 라벨 |
| `Caption / Meta` | Pretendard / Inter | `12px` / `16px` | Regular (`400`) | `0em` | 이동 소요시간, 일시/인원, 매칭률 뱃지 |

### 5.4 간격 및 곡률 변수 (`03_Spacing_Radius`)

| Group | Variable Name | Value (`px`) | 적용 위치 |
| :--- | :--- | :--- | :--- |
| **Spacing** | `space/xs` | `6px` | 필터 칩 간격, 아이콘-텍스트 간격 |
| | `space/sm` | `8px` | 카드 내부 요소 간격, 버튼 그룹 Gap |
| | `space/md` | `12px` | 카드 내부 패딩(`Card / BookingItem`), 입력창 패딩 |
| | `space/lg` | `16px` | 3단 대시보드 패널 간 Gap, 섹션 간 수직 간격 |
| | `space/xl` | `20px` | 메인 패널(`Left`, `Center`, `Right`) 내부 패딩 |
| **Radius** | `radius/sm` | `6px` | 상태 뱃지(`Badge`), 미니 썸네일 |
| | `radius/md` | `8px` | 버튼(`Btn`), 입력창(`Input`), 세그먼트 탭 |
| | `radius/lg` | `10px` | 리스트 아이템 카드(`Card / LocationSpot`, `Card / BookingItem`) |
| | `radius/xl` | `12px` | 최상위 대시보드 3단 패널 컨테이너 |
| | `radius/full` | `9999px` | 카테고리 필터 칩(`Chip / FilterTag`) |

### 5.5 Figma Variables 플러그인 임포트용 JSON (Tokens Studio / Variables Import 호환)

```json
{
  "color": {
    "bg": {
      "canvas": { "$value": "#F9FAFB", "$type": "color" },
      "surface": { "$value": "#FFFFFF", "$type": "color" },
      "subtle": { "$value": "#F3F4F6", "$type": "color" }
    },
    "border": {
      "default": { "$value": "#E5E7EB", "$type": "color" },
      "input": { "$value": "#D1D5DB", "$type": "color" }
    },
    "text": {
      "primary": { "$value": "#111827", "$type": "color" },
      "secondary": { "$value": "#4B5563", "$type": "color" },
      "muted": { "$value": "#6B7280", "$type": "color" }
    },
    "brand": {
      "primary": { "$value": "#2563EB", "$type": "color" },
      "primaryHover": { "$value": "#1D4ED8", "$type": "color" },
      "tint": { "$value": "#EFF6FF", "$type": "color" }
    },
    "status": {
      "confirmedBg": { "$value": "#DCFCE7", "$type": "color" },
      "confirmedFg": { "$value": "#15803D", "$type": "color" },
      "pendingBg": { "$value": "#FEF3C7", "$type": "color" },
      "pendingFg": { "$value": "#B45309", "$type": "color" },
      "dangerBg": { "$value": "#FEE2E2", "$type": "color" },
      "dangerFg": { "$value": "#B91C1C", "$type": "color" }
    }
  },
  "spacing": {
    "xs": { "$value": "6px", "$type": "dimension" },
    "sm": { "$value": "8px", "$type": "dimension" },
    "md": { "$value": "12px", "$type": "dimension" },
    "lg": { "$value": "16px", "$type": "dimension" },
    "xl": { "$value": "20px", "$type": "dimension" }
  },
  "borderRadius": {
    "sm": { "$value": "6px", "$type": "dimension" },
    "md": { "$value": "8px", "$type": "dimension" },
    "lg": { "$value": "10px", "$type": "dimension" },
    "xl": { "$value": "12px", "$type": "dimension" },
    "full": { "$value": "9999px", "$type": "dimension" }
  }
}
```

## 6. 모달 · 드로어 · 팝오버 서브 화면 상세 스펙

### 6.1 예약 상세 및 원스톱 진행 모달 (`Modal / BookingDetailCheckout`)

* **트리거:** 우측 패널 `Card / BookingItem`의 `[예약 진행]` 클릭

* **레이아웃 규격:** Center Overlay Modal, Width `520px`, Max Height `760px`, Padding `24px`, Radius `12px` (`radius/xl`), Fill `bg/surface` (`#FFFFFF`), Backdrop `rgba(17, 24, 39, 0.5)`

* **구성 요소 (Auto Layout Vertical, Gap `16px`):**

  * **헤더:** 카테고리 아이콘 + 업체/장소명 + 닫기(`×`) 버튼

  * **예약 요약 카드 (`bg/subtle`, Padding `12px`, Radius `8px`):** 방문 일시, 인원수, 선택한 옵션(예: 2인 조식 포함 / 도슨트 투어 14:00 타임슬롯)

  * **예약 방식 전환 탭 (`SegmentedControl / BookingMethod`):** `[즉시 온라인 결제]` | `[업체 예약 요청서 전송]`

  * **예약자 정보 입력 폼:** 대표 예약자명, 연락처, 이메일, 특별 요청사항(예: "영화 촬영 스팟 창가 좌석 요청")

  * **결제/예상 금액 요약 및 푸터:** 총 금액 + `[취소]` (`Btn / Secondary`) + `[예약 확정하기]` / `[요청서 발송하기]` (`Btn / Primary`)

* **인터랙션:** 완료 CTA 클릭 → 모달 닫힘 → 해당 `Card / BookingItem` 상태가 `Confirmed` 또는 `Pending`으로 전환되고 상단 진행률 뱃지 카운트 업데이트

### 6.2 대안 비교 드로어 (`Drawer / AlternativeOptions`)

* **트리거:** 우측 패널 `Card / BookingItem`의 `[대안 비교]` 클릭

* **레이아웃 규격:** Right Slide-in Drawer, Width `440px`, Height `100%` (`900px`), Padding `20px`, Fill `bg/surface` (`#FFFFFF`), Left Shadow `-8px 0 24px rgba(0,0,0,0.08)`

* **구성 요소 (Auto Layout Vertical, Gap `16px`):**

  * **헤더:** `대안 비교` 타이틀 + 정렬 필터 칩(`[추천순]` `[최저가순]` `[동선 최단거리순]`) + 닫기(`×`)

  * **현재 선택 항목 고정 카드 (`Current Selection`):** 상단에 현재 담긴 항목의 가격·거리·평점 기준선 표시

  * **대안 후보 리스트 (2\~3개 카드):** 각 대안별 가격 차액 뱃지(예: `-32,000원` 또는 `+15분 도보`), 영화 로케이션과의 거리, 평점, `[이 옵션으로 교체]` 버튼

* **인터랙션:** `[이 옵션으로 교체]` 클릭 → 우측 예약 카드 정보와 중앙 패널의 이동 동선 소요 시간이 동시에 갱신되며 드로어 닫힘

### 6.3 구간 이동수단 변경 팝오버 (`Popover / TransportSelector`)

* **트리거:** 중앙 패널 `Connector / TransitLeg`의 `[이동수단 변경]` 클릭

* **레이아웃 규격:** Anchor Popover, Width `280px`, Padding `12px`, Radius `10px` (`radius/lg`), Fill `bg/surface` (`#FFFFFF`), Border `border/default`, Shadow `0 10px 15px -3px rgba(0,0,0,0.1)`

* **구성 요소 (Auto Layout Vertical, Gap `8px`):**

  * **이동수단 옵션 행 (`Option / TransportModeRow`):** 아이콘 + 수단명 + 예상 소요 시간 + 예상 비용

    * `도보` (`14분 · 1.1km · 무료`)

    * `대중교통(지하철/버스)` (`9분 · 1,400원`)

    * `택시/차량` (`5분 · 약 6,800원`)

  * **하단 액션:** `[적용]` 버튼 (선택 즉시 반영 구조일 경우 생략 가능)

* **인터랙션:** 옵션 행 클릭 → `Connector / TransitLeg`의 `TransportMode` Variant와 소요 시간이 즉시 변경되고, 해당 일자(Day) 전체 이동 시간 요약치 재계산

### 6.4 업체 예약 요청 메시지 & 문서 편집 모달 (`Modal / MessageEditor`)

* **트리거:** 우측 패널 `Box / MessagePreview` 내 `[초안 편집]` 또는 `[초안 일괄 생성]` 클릭

* **레이아웃 규격:** Center Overlay Modal, Width `640px`, Padding `24px`, Radius `12px` (`radius/xl`), Fill `bg/surface` (`#FFFFFF`)

* **구성 요소 (Auto Layout Vertical, Gap `16px`):**

  * **헤더:** `업체 예약 요청 메시지 · 문서 편집` + 언어 자동 변환 토글(`[한국어]` `[영어]` `[일본어]` — 해외 로케이션 업체 발송 대응)

  * **수신 업체 탭 바:** 선택된 다중 예약 업체를 탭으로 전환하며 개별 메시지 확인/수정

  * **템플릿 변수 삽입 칩:** `[+ 일시 삽입]` `[+ 인원 삽입]` `[+ 영화 작품명 삽입]` `[+ 일정표 PDF 첨부]`

  * **메시지 에디터 본문 (`TextArea / RichMessage`):** Min Height `200px`, 자동 생성된 정중한 예약 문의 문구 편집 영역

  * **푸터:** `[초기 템플릿으로 되돌리기]` (`Btn / Ghost`) + `[저장 후 미리보기에 반영]` (`Btn / Primary`)

* **인터랙션:** `[저장 후 미리보기에 반영]` 클릭 → 모달 닫히며 우측 패널의 `Box / MessagePreview` 텍스트가 수정본으로 업데이트됨

## 7. Figma AI / 플러그인용 마스터 프롬프트

아래 프롬프트를 **Figma Make**, **Figma First Draft**, 또는 코드 기반 UI 변환 플러그인(**html.to.design** 등)에 그대로 붙여넣어 1440×900 데스크톱 대시보드 초안을 즉시 생성할 수 있습니다.

### 7.1 Figma Make / First Draft 바로 붙여넣기용 프롬프트

```text
Design a clean, modern 1440x900 desktop web dashboard UI for a "Movie Location Travel Recommendation & Virtual Experience One-Stop Booking Service" (영화 로케이션 기반 여행 추천 및 가상체험 원스톱 예약 대시보드).

Use a crisp light-mode SaaS aesthetic:
- Canvas background: #F9FAFB, Card surfaces: #FFFFFF with 1px solid #E5E7EB borders and 12px border radius, Primary brand accent: #2563EB, Font: Pretendard / Inter.
- Strict Auto Layout structure with 16px gaps and 20px panel padding.

1. Top Navigation Bar (64px height, full width, #FFFFFF):
- Left: Brand logo "CineTrip Studio" with a film-clapper & map-pin icon.
- Center: Trip duration pill tabs: [3박4일] (active), [1주일], [2주일], [직접 설정].
- Right: Action buttons [가상체험 모드], [공유/내보내기], and a status badge [예약 현황 2/5].

2. Main 3-Column Workspace (16px padding, 16px gap):

[Left Panel - 340px fixed width: "입력 조건 설정"]
- Header with title "입력 조건 설정" and ghost button [조건 초기화].
- Text prompt textarea with placeholder "예: 비 오는 날 교토 골목 감성의 조용한 영화 촬영지 위주로 걷고 싶어요" and quick filter chips (#영화촬영지, #감성숙소, #도보위주, #예약필수).
- Image upload dropzone with dashed border, [이미지 업로드] button, an uploaded thumbnail row showing "kyoto_alley_still.jpg" with a "94% 일치" badge, and a matched location mini-card [일정에 반영].
- Compact dropdowns for Travelers (2명) and Preferred Transport (도보 + 대중교통).
- Bottom full-width primary CTA button (#2563EB): [AI 일정·동선 생성].

[Center Stage - Fill remaining width: "추천 일정 · 동선 · 가상체험"]
- Top control bar: Segmented view switcher [일정 타임라인] (active), [동선 지도/경로], [가상체험 뷰어], and right-aligned buttons [동선 자동 최적화], [+ 장소 추가].
- Day filter chips: [전체], [Day 1] (active), [Day 2], [Day 3], [Day 4].
- Vertical itinerary timeline containing:
  - Spot Card 1: Movie still thumbnail, "씬 매칭 94%" badge, "10:00 - 11:30", title "아라시야마 대나무 숲길", movie subtitle "영화 <게이샤의 추억> 촬영 로케이션", red "예약필수" tag, and buttons [장면 가상체험], [예약 담기].
  - Transit Leg Connector between cards (#F3F4F6 subtle pill): Walking icon, "도보 14분 · 1.1km", and link button [이동수단 변경].
  - Spot Card 2: Thumbnail, "씬 매칭 89%" badge, "12:00 - 13:30", title "기온 시라카와 강변 골목", movie subtitle "영화 <내일의 기억> 회상 씬 배경", buttons [장면 가상체험], [예약 목록 포함됨 ✓].

[Right Panel - 380px fixed width: "통합 예약 · 메시지 발송"]
- Header with title "통합 예약 · 메시지 발송" and blue pill badge "완료 2 / 대기 2 / 미예약 1".
- Category filter tabs: [전체] (active), [항공], [교통], [호텔], [예약필수 장소].
- Scrollable list of booking cards with selection checkboxes:
  - Card 1 (Flight): "인천 ↔ 간사이 왕복 항공편", "10/12 09:30 · 성인 2명", "₩640,000", green badge "예약확정", button [예약서 보기].
  - Card 2 (Hotel): "교토 마치야 부티크 료칸", "10/12 - 10/15 (3박)", "₩820,000", amber badge "요청중", buttons [대안 비교], [예약서 보기].
  - Card 3 (Must-Reserve Spot): "아라시야마 프라이빗 다도 체험", "10/12 11:00 · 2명", "₩90,000", gray badge "미예약", buttons [예약 진행] (primary small), [대안 비교].
- Bottom Message & Document Dispatch Box (#F9FAFB background):
  - Channel selector tabs: [이메일] (active), [메시지], [문서첨부].
  - Editable preview box showing an auto-generated reservation request message to the vendor with a [초안 편집] button.
- Bottom footer action row: [초안 일괄 생성] (secondary) + [예약 요청 발송] (primary #2563EB).
```

### 7.2 화면 상태별 추가 변형 프롬프트 (Variant 생성용)

* **가상체험 뷰어 상태 생성 시 추가 문구:**

  > `"Switch the Center Stage view to the 360° Virtual Tour Viewer state: display a cinematic wide panoramic view of the movie location with an interactive '영화 장면 겹쳐보기 (AR 오버레이 슬라이더)' bar at the top, a horizontal thumbnail strip of other movie spots at the bottom, and a primary CTA button [이 장소 예약 항목으로 전송]."`

* **동선 지도 뷰 상태 생성 시 추가 문구:**

  > `"Switch the Center Stage view to the Interactive Route Map state: display a clean stylized city map with numbered Day 1 pins (1 -> 2 -> 3) connected by a #2563EB route polyline, and a floating summary bar at the bottom showing '총 이동 시간 42분 · 총 거리 4.8km · 예상 교통비 ₩12,400' with a [경로 재계산] button."`

## 8. 전체 화면 사용자 플로우 & 인터랙션 테스트 시나리오

기획·디자인·개발 핸드오프 및 Figma 프로토타입 시연을 위한 **엔드투엔드(E2E) 사용자 여정과 예외 케이스 동작 명세**입니다.

### 8.1 엔드투엔드(E2E) 핵심 사용자 플로우 (Happy Path)

```text
[Step 1. 조건 입력 & 이미지 매칭 (Left Panel)]
  └─ 자연어 문장 입력 또는 영화 스틸컷 이미지 업로드
  └─ 이미지 유사 로케이션 매칭 확인 ("94% 일치") -> [일정에 반영] 클릭
  └─ 하단 [AI 일정·동선 생성] 버튼 활성화(Ready) -> 클릭 시 Loading(1.2s) 전환

[Step 2. 추천 일정·동선 확인 & 가상체험 (Center Stage)]
  └─ 중앙 스테이지에 Day별 로케이션 일정 카드 & 구간별 이동 시간/경로 렌더링
  └─ 특정 카드의 [장면 가상체험] 클릭 -> 360° 가상체험 뷰어 전환 및 영화 씬 오버레이 확인
  └─ 뷰어 내 [예약 항목으로 전송] 또는 타임라인 카드의 [예약 담기] 클릭

[Step 3. 동선 미세 조정 (Center Stage <-> Popover)]
  └─ 구간 커넥터의 [이동수단 변경] 클릭 -> 팝오버에서 '도보' -> '택시/차량' 변경
  └─ 이동 소요 시간 재계산 및 [동선 지도/경로] 탭에서 업데이트된 경로 확인

[Step 4. 통합 예약 진행 & 대안 비교 (Right Panel <-> Modal/Drawer)]
  └─ 우측 패널에 자동 집계된 항공·교통·호텔·예약필수 장소 리스트 확인
  └─ 숙소 카드의 [대안 비교] 클릭 -> 드로어에서 동선 최단거리 숙소로 [교체 적용]
  └─ 예약필수 장소 카드의 [예약 진행] 클릭 -> 결제/요청 모달 완료 시 '예약확정' 뱃지 전환

[Step 5. 업체 예약 요청 메시지 편집 & 발송 (Right Panel <-> Modal)]
  └─ 발송 대상 업체 체크박스 다중 선택 -> [초안 편집] 모달에서 다국어(한국어/영어/일본어) 초안 확인 및 저장
  └─ 하단 [예약 요청 발송] 클릭 -> 발송 완료 토스트 출력 & 대상 항목 상태 '요청중(Pending)' 일괄 변경
```

### 8.2 Figma 프로토타입 시연용 인터랙션 연결 매트릭스 (Handoff Spec)

| Flow ID | 시작 프레임 / 컴포넌트 | 트리거 (Trigger) | 액션 (Action) | 대상 프레임 / 상태 | 애니메이션 & 타이밍 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **F-01** | `Left_Input` / `Dropzone` | `On Click` | `Open Overlay` -> `After Delay (1000ms)` | `Item / UploadedImageRow` (`Matched`) + `Card / ImageMatchCandidate` | `Dissolve`, `200ms` |
| **F-02** | `Left_Input` / `Btn / Primary` | `On Click` | `Change To` (`Loading`) -> `After Delay (1200ms)` | `Dashboard_Main` (`Populated State`) | `Smart Animate`, `300ms` |
| **F-03** | `Center_Itinerary` / `[장면 가상체험]` | `On Click` | `Change To` (`Canvas / StageContent`) | `State C (VirtualTour)` + `Dark_VirtualTour` Mode | `Dissolve`, `200ms` |
| **F-04** | `Center_Itinerary` / `[이동수단 변경]` | `On Click` | `Open Overlay` (Manual Position) | `Popover / TransportSelector` | `Dissolve`, `150ms` |
| **F-05** | `Center_Itinerary` / `[예약 담기]` | `On Click` | `Change To` (`AddedToBooking=True`) | `Right_BookingDispatch` 리스트 최하단 신규 카드 추가 | `Smart Animate`, `250ms` |
| **F-06** | `Right_Booking` / `[대안 비교]` | `On Click` | `Open Overlay` (Slide-in Right) | `Drawer / AlternativeOptions` | `Move In` (Left), `250ms` |
| **F-07** | `Right_Booking` / `[예약 진행]` | `On Click` | `Open Overlay` (Center, Close when clicking outside) | `Modal / BookingDetailCheckout` | `Dissolve`, `200ms` |
| **F-08** | `Right_Booking` / `[초안 편집]` | `On Click` | `Open Overlay` (Center) | `Modal / MessageEditor` | `Dissolve`, `200ms` |
| **F-09** | `Right_Booking` / `[예약 요청 발송]` | `On Click` | `Change To` (`Status=Pending`) + `Show Toast` | `Toast / DispatchSuccess` (3초 후 자동 사라짐) | `Smart Animate`, `250ms` |

### 8.3 예외 상태(Edge Cases) 및 QA 테스트 체크리스트

개발 핸드오프 및 QA 단계에서 반드시 검증해야 할 상태 분기 명세입니다.

* **① 초기 빈 상태 (Empty State):**
  * **조건:** 최초 진입 직후 텍스트 및 이미지 입력이 없는 상태
  * **동작:** 좌측 `[AI 일정·동선 생성]` 버튼은 `Disabled` 유지, 중앙 스테이지는 인기 영화 로케이션 샘플 프리뷰 및 입력 유도 가이드 배너 표시, 우측 패널은 `"일정을 생성하면 필요한 예약 항목이 자동으로 정리됩니다"` 안내 표시
* **② 이미지 매칭 실패 / 저신뢰도 상태 (Low Match Confidence < 60%):**
  * **조건:** 업로드한 사진에서 특정 영화 촬영지를 특정하기 어려운 경우
  * **동작:** `Item / UploadedImageRow` 상태를 `ActionRequired`로 표시하고 `"정확한 촬영지를 찾지 못했어요. 분위기 기반 유사 여행지로 추천할까요?"` 인라인 알림과 `[분위기 기반 추천 적용]` 버튼 제공
* **③ 예약 필수 장소 마감 / 시간 충돌 경고 (Schedule & Slot Conflict):**
  * **조건:** 선택한 로케이션의 예약 가능 시간대와 이전 장소에서의 이동 도착 시간이 겹치는 경우
  * **동작:** 우측 `Card / BookingItem` 상태를 `ActionRequired(확인필요)` 빨간 뱃지로 전환하고, 카드 하단에 `"이전 일정 이동 시간 고려 시 30분 뒤 타임슬롯 권장"` 경고 문구 및 `[시간 자동 조정]` 원클릭 버튼 노출
* **④ 업체 메시지 발송 실패 및 재시도 (Dispatch Error Handling):**
  * **조건:** 외부 업체 이메일/메시지 API 응답 지연 또는 발송 실패 시
  * **동작:** 실패한 항목만 `ActionRequired`로 유지하고 상단 에러 토스트(`"1건의 업체 요청 발송에 실패했습니다"`)와 `[실패 항목만 재발송]` 버튼 활성화