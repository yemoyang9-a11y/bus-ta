# BUS-TA: AI·BLE 기반 시각장애인 버스 탑승·하차 보조 시스템

시각장애인이 버스를 탈 때 겪는 네 가지 어려움을 줄이는 한이음 드림업 프로젝트입니다.

- 어떤 버스를 타야 하는지 고르기
- 다가오는 버스가 내 버스인지 알아보기
- 지금 어디쯤 왔는지 알기
- 언제 내려야 하는지 판단하기

사용자는 앱에 목적지를 말하고, 스마트지팡이 진동으로 버스 접근을 안내받습니다. 내릴 정류장이 가까워지면 음성 안내를 듣고, 하차벨은 자동으로 눌립니다.

## 주요 기능

- **음성 대화 안내:** OpenAI Realtime API(`gpt-realtime-mini`)로 목적지를 묻고 경로를 안내합니다. AI는 정해진 함수만 호출하고, 경로 계산과 운행 상태 판단은 서버 코드가 맡습니다.
- **경로 검색:** 카카오 로컬 API로 목적지를 좌표로 바꾸고, ODsay로 대중교통 경로 후보를 찾습니다. 서버가 후보를 최대 5개까지 정렬하고, 상위 후보부터 안내합니다.
- **실시간 도착 정보:** 경로를 고르면 GBIS 도착정보로 운행을 만듭니다.
- **버스 접근 안내:** 서버가 선택한 노선의 버스 비콘 ID를 알려 주면, 스마트지팡이(ESP32)가 BLE 신호 세기로 버스 접근을 판단해 진동으로 알립니다.
- **이동 추적과 하차 판단:** GPS(또는 시연용 mock GPS) 좌표로 현재·다음·남은 정류장을 계산합니다. 2정거장 전에 미리 안내하고, 1정거장 전에 하차벨 신호를 보냅니다.
- **자동 하차벨:** BLE로 버스 쪽 ESP32에 `STOP_REQUEST`를 보내 LED와 부저를 울립니다.
- **환승 여정:** `ROUTE_SEARCH_SCOPE=MULTIMODAL`이면 버스 환승과 버스·지하철 혼합 경로도 구간별로 안내합니다. 지하철 단독 경로와 지하철 실시간 추적은 지원하지 않습니다.

## 시연 영상

[![시연 영상](https://img.youtube.com/vi/QaDnDuMfQUE/maxresdefault.jpg)](https://www.youtube.com/watch?v=QaDnDuMfQUE)

## 전체 흐름

```text
사용자 음성 입력
-> 앱(React Native) -> 서버(Node.js)
-> 카카오 로컬 API로 좌표 변환 -> ODsay로 경로 후보 조회
-> 서버가 후보 정렬, AI가 안내 문장 생성
-> 사용자가 경로 선택 -> GBIS 도착정보 조회 -> 운행 생성
-> 서버가 선택 노선의 비콘 ID 전달 -> 앱이 스마트지팡이에 전달
-> 스마트지팡이가 비콘 신호 세기로 접근 판단, 진동 안내
-> 탑승 확인 -> GPS로 이동 추적
-> 하차 2정거장 전 음성 안내 -> 1정거장 전 하차벨 작동
```

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 앱 | React Native (Expo) |
| 서버 | Node.js, Express |
| 데이터베이스 | Supabase PostgreSQL |
| AI | OpenAI Realtime API (`gpt-realtime-mini`), OpenAI API |
| 외부 API | 카카오 로컬, ODsay `searchPubTransPathT`, GBIS `getBusArrivalListv2` |
| 하드웨어 | ESP32, BLE (스마트지팡이, 버스 비콘, 하차벨) |
| 배포 | Render |

## 폴더 구조

pnpm 워크스페이스 모노레포입니다.

```text
.
├── apps/
│   ├── mobile/      # React Native(Expo) 앱
│   └── server/      # Node.js/Express API 서버
├── packages/
│   └── shared/      # 공통 타입, 상수, Zod 스키마, 시연 데이터
├── hardware/
│   ├── smart-cane/  # 스마트지팡이 ESP32 펌웨어
│   ├── bus-beacon/  # 버스 비콘
│   └── smart-bell/  # 하차벨
├── supabase/        # DB 마이그레이션
├── scripts/         # 품질 검사·보조 스크립트
└── docs/            # 설계·API·DB 문서
```

## 실행 방법

```bash
pnpm install
cp .env.example .env   # 실제 키는 .env에만 적고, GitHub에 올리지 않습니다

cd apps/server && pnpm dev     # 서버
cd apps/mobile && pnpm start   # 앱
```

필요한 환경변수 이름은 `.env.example`에 있습니다.

- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`: 서버에서만 씁니다. 앱이나 `EXPO_PUBLIC_*` 변수에 넣지 않습니다.
- `KAKAO_REST_API_KEY`, `ODSAY_API_KEY`, `GBIS_SERVICE_KEY`, `OPENAI_API_KEY`, `REALTIME_SHARED_SECRET`

`ROUTE_SEARCH_MODE=MOCK`이면 외부 경로 API 대신 시연용 노선 데이터를 씁니다.

## 품질 검사

저장소 루트에서 실행합니다.

```bash
pnpm lint
pnpm typecheck
pnpm test:scripts
```

자세한 검사 범위는 [scripts 안내](scripts/README.md)에 있습니다.

## 배포

저장소 루트의 `render.yaml`이 Render 배포 설정이며, `main` 브랜치를 배포합니다. 이 파일에는 비밀 값 없이 이름만 있고, 실제 값은 Render 환경변수 화면에서 넣습니다.

배포가 끝나면 `GET /api/health`가 HTTP 200과 함께 `serverStatus: UP`, `dbStatus: UP`을 돌려줘야 합니다.

## 문서

- [프로젝트 개요](docs/PROJECT_OVERVIEW.md)
- [API 및 Function Calling 명세](docs/API_SPEC.md)
- [데이터 모델 및 상태 명세](docs/DB_SCHEMA.md)
- [모듈 계약과 책임 경계](docs/MODULE_CONTRACTS.md)
- [아키텍처](docs/ARCHITECTURE.md)
- [프론트엔드 개발 지침](docs/FRONTEND_GUIDE.md)
- [GPT-Realtime mini 개발 가이드](docs/REALTIME_GUIDE.md)
- [개발 규칙](docs/DEVELOPMENT_RULES.md)
- [시연 시나리오](docs/DEMO_SCENARIO.md)
- [오류 해결 기록](docs/TROUBLESHOOTING.md)
- [기여 가이드](CONTRIBUTING.md)

## 수상

2026 한이음 드림업 장려상
