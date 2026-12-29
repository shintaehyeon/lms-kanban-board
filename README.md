# 📚 LMS 과제 칸반 보드 (Canvas LMS Kanban Board)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite 5](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Tests](https://img.shields.io/badge/Tests-39%20passing-22C55E)](#개발-및-테스트-명령어)

> **여러 과목에 흩어진 Canvas LMS 과제를 한 화면에서 관리하는 무료 오픈소스 웹 앱입니다.**  
> 마감일(D-Day) 알림 · 캘린더 일정 · 공식 성적 요약 · 제출 실수 방지 잠금 · 라이트/다크 모드를 모두 지원합니다.

👉 **[지금 바로 체험해 보기 (Live Demo · 설치 불필요)](https://original-react-kanban-board.vercel.app/)**  
*(공개 데모는 개인 토큰 없이 안전한 예시 과제로 모든 기능을 바로 체험할 수 있습니다.)*

---

## ✨ 왜 만들었나요?

대학생이 여러 과목을 수강하면 과제 마감일, 제출 여부, 채점 점수를 확인하기 위해 LMS에서 매번 과목마다 일일이 들어가야 합니다.  
**LMS 과제 칸반 보드**는 모든 과목의 과제를 **`시작 전` · `진행 중` · `제출 완료`** 3개 열과 **월간/주간/목록 캘린더**로 한눈에 정리해 주어, 마감 임박 과제를 놓치지 않도록 도와줍니다.

- **Canvas LMS를 사용하는 모든 대학**에서 학교 URL과 개인 토큰만 설정하면 무료로 바로 사용할 수 있습니다.
- **MIT 무료 오픈소스 라이선스**로 누구나 자유롭게 사용, 수정, 배포할 수 있습니다.

---

## 🚀 주요 기능

| 기능 | 설명 |
| --- | --- |
| **📋 3컬럼 칸반 보드 & 통합 검색** | `시작 전` · `진행 중` · `제출 완료` 드래그 앤 드롭, **과제명·과목명 통합 검색**, 과목 필터, 동적 D-Day 필터, 개인 할 일 수동 추가/수정/삭제(`localStorage` 자동 저장) |
| **🔄 재동기화 위치 보존** | LMS에서 과제를 다시 불러와도 내가 `진행 중`으로 옮겨 둔 미제출 카드 위치와 직접 추가한 개인 카드가 그대로 유지되며, 실제 제출이 확인되면 자동으로 `제출 완료` 열로 이동 |
| **🔒 제출 무결성 2중 잠금** | 아직 LMS에 제출하지 않은 과제를 실수로 `제출 완료`로 옮기지 못하도록 차단하고 **LMS에서 제출하기** 바로가기 안내 제공 (이미 제출 완료된 카드의 역이동·상태 변조도 방지) |
| **🔔 D-Day 자동 알림 & 2단계 배너** | `D-1 · D-2 · D-3 · D-7` 맞춤 기준, **24시간 이내(`D-1 긴급`) · 72시간 이내(`D-3 임박`) 상단 배너**(`바로 보기` 클릭 시 숨겨진 필터 자동 해제 후 이동), 앱 내 알림 센터 및 OS 데스크톱 알림 |
| **📅 FullCalendar 캘린더 뷰** | 월간 · 주간 · 목록 보기로 마감일이 몰린 날짜를 미리 파악하고, 일정 클릭 시 상세 패널 확인 및 **보드에서 보기** 즉시 이동 (모바일에서는 자동으로 읽기 편한 목록 보기 적용) |
| **🏆 공식 성적 요약 & 제출 도장 UI** | 추가 API 호출 없이 Canvas 과목 공식 성적(`total_scores`) 표시, 최종 성적 미반영(`omit_from_final_grade`)·0점 무배점 과제 자동 보정, 완료 카드 **`제출완!` · `✓ 지각!`** 도장 및 점수 배지 |
| **☀️ 라이트(기본) / 🌙 다크 테마 & 반응형** | 상단 버튼으로 라이트/다크 모드 즉시 전환, 데스크톱·태블릿 3열 및 모바일 1열 상태 탭 + **빠른 상태 이동 버튼**과 자동 탭 전환·포커스 지원 |

---

## 🛠️ 3분 만에 시작하기 (설치 및 실행)

### 사전 준비
- [Node.js 18 이상](https://nodejs.org/) (설치 확인: 터미널에서 `node -v`)

### 1단계: 프로젝트 다운로드 및 설치
```bash
git clone https://github.com/shintaehyeon/lms-kanban-board.git
cd lms-kanban-board
npm install
```

### 2단계: 예시 과제로 바로 실행해 보기 (설정 없이 30초)
```bash
npm run dev
```
1. 브라우저에서 **`http://localhost:5173`** 열기
2. 상단 **`예시 과제 불러오기`**(또는 `⋯ → 예시 과제 불러오기`) 클릭
3. 카드 이동, 과목/과제명 검색, 캘린더 보기, 라이트/다크 테마 전환을 바로 체험할 수 있습니다!

---

## 🎓 내 Canvas LMS 계정과 안전하게 연동하기 (로컬 전용)

본인 학교가 **Canvas LMS**를 사용한다면 아래 3단계로 실제 수강 과목과 과제를 불러올 수 있습니다.

### 1) Canvas 개인 액세스 토큰 발급
1. 본인 학교 Canvas LMS에 로그인
2. 좌측 메뉴 **`계정(Account)` → `설정(Settings)`** 이동
3. 하단 **`승인된 통합(Approved Integrations)` → `+ 새 액세스 토큰(New Access Token)`** 클릭
4. 용도(예: `내 과제 칸반 보드`) 입력 후 토큰 생성 및 복사 *(화면을 닫으면 다시 볼 수 없으니 바로 아래 2번에 붙여 넣으세요)*

### 2) `.env.local` 파일 만들기
프로젝트 폴더에서 예시 파일을 복사해 `.env.local`을 생성합니다.

```bash
cp .env.example .env.local
```

생성된 `.env.local` 파일을 열어 본인 학교 주소와 토큰을 입력합니다.

```env
CANVAS_BASE_URL=https://lms.handong.edu
CANVAS_API_TOKEN=여기에_발급받은_본인_토큰_붙여넣기
```
*(다른 대학의 경우 `CANVAS_BASE_URL`에 본인 학교 Canvas 주소를 끝 `/` 없이 입력하세요. 예: `https://canvas.example.edu`)*

### 3) 실행 및 동기화
```bash
npm run dev
```
브라우저에서 `http://localhost:5173`을 열고 상단 **`LMS 동기화`** 버튼을 누르면 내 수강 과목, 과제 마감일, 제출 상태, 공식 성적이 한 번에 정리됩니다!

> **연동 테스트만 먼저 해보고 싶다면?**
> ```bash
> npm run api:test
> ```
> 민감정보(토큰·과목명·과제명·URL)를 자동으로 마스킹하면서 Canvas API 연결이 정상인지 안전하게 점검할 수 있습니다.

---

## 🔐 보안 설계 (API 키가 안전한 이유)

이 프로젝트는 **개인 Canvas 액세스 토큰 유출을 원천 차단**하도록 설계되었습니다.

1. **Git 업로드 원천 차단:** `.env.local`은 `.gitignore`에 포함되어 있어 저장소에 절대 커밋되지 않습니다. *(이 공개 저장소에도 작성자의 개인 API 키나 학번·수강 정보는 전혀 포함되어 있지 않습니다.)*
2. **프론트엔드 번들 미포함:** Vite에서 브라우저로 노출되는 `VITE_` 접두사를 사용하지 않고, 서버 전용 환경변수(`CANVAS_BASE_URL`, `CANVAS_API_TOKEN`)만 사용합니다.
3. **로컬 프록시 통신:** `vite.config.js`의 `/canvas-api` 로컬 프록시가 내 컴퓨터 안에서만 Canvas 서버로 인증 헤더를 전달하며, 외부 중계 서버로 토큰을 전송하지 않습니다.
4. **공개 배포 Demo Mode 분리:** 공개 Vercel 배포 환경에서는 토큰을 입력받지 않고 예시 과제 모드로만 동작합니다.

> **주의:** 본인이 만든 `.env.local` 파일이나 Canvas 토큰은 절대 타인과 공유하거나 공개 저장소에 올리지 마세요. 사용이 끝난 토큰은 Canvas `설정 → 승인된 통합`에서 언제든 삭제할 수 있습니다.

---

## 🧪 개발 및 테스트 명령어

| 명령어 | 설명 |
| --- | --- |
| `npm run dev` | 로컬 Vite 개발 서버 실행 (`http://localhost:5173`) |
| `npm test` | 이동 제어·동기화·알림·캘린더·성적·페이지네이션·필터·카드 상세 자동화 단위 테스트 실행 (**39건**) |
| `npm run build` | 프로덕션 빌드 생성 (`dist/`) |
| `npm run preview` | 빌드된 프로덕션 결과 로컬 미리보기 |
| `npm run api:test` | Canvas REST API 연결 점검 (민감정보 자동 마스킹, `.env.local` 필요) |

---

## ❓ 자주 묻는 질문 (FAQ)

- **Q. `401 Unauthorized` 오류가 떠요.**  
  `.env.local`의 `CANVAS_API_TOKEN`이 만료되었거나 앞뒤 공백이 들어갔는지 확인해 주세요. 수정 후에는 `npm run dev`를 한 번 재시작해야 반영됩니다.
- **Q. `LMS 동기화`를 눌렀는데 일부 과목이 안 보여요.**  
  Canvas에서 `active(수강 중)` 상태이면서 공개(`published`)된 과목·과제만 가져오며, 50개가 넘는 과목·과제도 `Link` 헤더 다중 페이지네이션으로 누락 없이 모두 조회합니다.
- **Q. 미제출 LMS 과제를 `제출 완료`로 드래그했는데 이동이 안 돼요.**  
  의도된 안전 기능입니다! 카드만 옮기고 실제 제출을 깜빡하는 실수를 막기 위해, 카드의 **LMS에서 열기**로 실제 제출한 뒤 **LMS 동기화**를 누르면 자동으로 `제출 완료` 열로 이동합니다. 직접 추가한 개인 할 일 카드는 모든 열로 자유롭게 이동할 수 있습니다.

---

## 🧰 기술 스택 및 프로젝트 구조

- **Frontend:** React 18, Vite 5
- **Styling & UI:** Tailwind CSS v4, CSS Variables (라이트/다크 이중 테마), `lucide-react`
- **Calendar:** FullCalendar v6 (`@fullcalendar/react`, `daygrid`, `list`, MIT License)
- **API:** Canvas LMS REST API v1 (로컬 Vite Proxy), Web Notification API
- **Test:** Node.js 내장 테스트 러너 (`node:test`, 39개 테스트 케이스)

```text
├── .env.example                 # 로컬 Canvas 연동 환경변수 예시 (실제 키 없음)
├── LICENSE                      # MIT License (무료 오픈소스)
├── docs/OPEN_API_TEST.md        # Canvas REST API 선정 및 마스킹 검증 기록
├── scripts/test-canvas-api.mjs  # 민감정보 자동 마스킹 API 연결 점검 스크립트
├── tests/                       # 6개 테스트 파일, 총 39건 단위 테스트
├── src/
│   ├── components/              # Board, Column, Card, CalendarView, FilterBar, ScoreSummary 등
│   ├── hooks/                   # useLocalStorage, useDragAndDrop, useDeadlineAlerts
│   ├── utils/                   # lmsSync, cardRules, scoreUtils, deadlineAlerts, calendarView, taskFilters
│   ├── canvasApi.js             # Canvas REST API v1 다중 페이지네이션 클라이언트
│   └── App.jsx                  # 메인 상태 및 테마/뷰 오케스트레이션
└── vite.config.js               # Vite + Tailwind v4 + 로컬 Canvas 프록시 설정
```

---

## 📄 무료 오픈소스 라이선스 (MIT License)

이 프로젝트는 **[MIT License](LICENSE)** 하에 완전 무료 오픈소스로 공개됩니다.  
저작권 및 라이선스 고지만 유지하면 **개인 학습, 수정, 재배포, 프로젝트 확장 등 누구나 자유롭게 무료로 사용**할 수 있습니다.

- **원본 오픈소스 기반:** [`leriuz/react-kanban-board`](https://github.com/leriuz/react-kanban-board) (MIT License)
- **팀 개발 원본 저장소:** [`OSSTeam2/-original-react-kanban-board`](https://github.com/OSSTeam2/-original-react-kanban-board) (2026 오픈소스 스튜디오 2조 · 신태현, 차원준)
