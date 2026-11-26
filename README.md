<p align="center">
  <img src="docs/images/logo.png" width="88" height="88" alt="냠냠캔버스 로고">
</p>

<h1 align="center">냠냠캔버스</h1>

<p align="center">
  <b>먹은 만큼 그림이 자라는 아이 식습관 앱 + ESP32 무게 저울.</b><br>
  졸업작품(캡스톤디자인 2) · 2인 팀의 팀장으로 웹 앱 · 펌웨어 · 저울 제작을 맡았습니다(팀원 이다빈).
</p>

<p align="center">
  <a href="https://nyamnyam-canvas.vercel.app/demo"><img src="https://img.shields.io/badge/%EC%B2%B4%ED%97%98%ED%95%B4%20%EB%B3%B4%EA%B8%B0-DEMO-f59e0b?style=for-the-badge&labelColor=3f3f46" alt="체험해 보기"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-18181b?logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white" alt="TypeScript strict">
  <img src="https://img.shields.io/badge/ESP32-Arduino-00979d?logo=arduino&logoColor=white" alt="ESP32 Arduino">
  <img src="https://img.shields.io/badge/tests-156%20unit%20%C2%B7%2036%20e2e-2da44e" alt="tests 156 unit · 36 e2e">
</p>

<div align="center">

| <h3>팀장</h3><sub>2인 팀</sub> | <h3>53</h3><sub>커밋</sub> | <h3>192</h3><sub>자동 테스트 (단위 + e2e)</sub> | <h3>2026.10 – 11</h3><sub>제작 · 시연</sub> |
| :---: | :---: | :---: | :---: |

<sub>2026-11-26 기준</sub>

</div>

![바람 우체국 테마에서 먹은 만큼 그림이 자란 아이 화면](docs/images/demo-scene.png)

> [!NOTE]
> 발표가 끝나 2026-11-15 에 Supabase 서버(DB · Edge Function)를 정리했습니다. 저울 없이 도는 [`/demo`](https://nyamnyam-canvas.vercel.app/demo) · [`/demo/auto`](https://nyamnyam-canvas.vercel.app/demo/auto)(시연장용 자동 반복)는 그대로 열리고, 부모 화면(`/parent`)과 실물 저울 연결은 지금은 동작하지 않습니다. 되살리는 SQL 은 `supabase/` 에 있습니다.

## 풀어낸 문제

### 1. 흔들리는 무게만으로 식사 상태 판단하기

- **문제** · 로드셀 값은 숟가락이 닿기만 해도 흔들리고 시간이 지나면 흐릅니다. 그대로 쓰면 먹지 않아도 그림이 자라거나 멈춥니다.
- **해결** · 10Hz 로 읽어 필터를 거친 뒤, 값이 일정 시간 안정될 때만 판단합니다. 빈 식판 → 음식 담김 → 먹는 중 → 끝남을 상태 머신으로 나누고, 추가 배식 · 쏟음 · 배불러요는 따로 처리합니다. 같은 파이프라인의 시뮬레이터로 부품 없이 시험하고, 이걸로 체험 · 자동 시연 모드도 만들었습니다.

### 2. HTTPS 페이지와 집 안 기기 연결하기

- **문제** · Vercel(HTTPS) 페이지는 집 안 ESP32 에 직접 접속하면 혼합 콘텐츠로 막힙니다.
- **해결** · ESP32 → Edge Function → DB → Realtime → 화면으로 잇고, 기기는 공개 키 없이 기기 키(DB 에는 SHA-256 만)로 함수만 부릅니다. 영점 · 보정 명령은 무게 전송의 응답에 실어 보내 따로 묻는 요청(polling)을 없앴습니다.

### 3. 저울 오차 잡기

- **문제** · 직접 만든 저울의 윗판이 모서리 멈춤에 닿아, 올려놓는 자리에 따라 −35% ~ +32% 오차가 났습니다.
- **해결** · 접착 대신 M4 볼트로 다시 고정하고, 부모 화면의 영점 · 보정 마법사로 보정해 10분 동안 흐름 0.5g 수준으로 맞췄습니다.

## 기능

| 기능 | 설명 |
| --- | --- |
| **아이 화면** | 캐릭터 3종 × 테마 3종, 먹은 만큼 그림 조각이 7단계로 생기고 단계마다 음성으로 칭찬. 그림은 절대 줄어들지 않음 |
| **식사 판단** | 무게만으로 담김 · 먹는 중 · 끝남, 추가 배식 · 쏟음 · 배불러요 처리 |
| **부모 화면** | 로그인 · PIN, 목표 설정, 식사 기록(도장판 · 14일 막대), 저울 등록 · 영점 · 보정 마법사 |
| **시연 모드** | `/demo` 시연 도구 · 배속, `/demo/auto` 무한 반복 자동 시연 |
| **펌웨어** | ESP32 + HX711 + 로드셀 5kg, 무게를 Wi‑Fi 로 보내고 영점 · 보정 명령에 답함 |

## 기술 구조

| 영역 | 쓴 것 |
| --- | --- |
| **화면** | Next.js 16 App Router · React 19 · TypeScript · Tailwind CSS v4 · shadcn/ui(부모 화면) · Motion + 직접 그린 SVG(아이 화면) |
| **서버 · 데이터** | Supabase Auth · Postgres + RLS · Realtime · Edge Functions(지금은 정리됨) |
| **기기** | ESP32 + HX711 + 로드셀 5kg (Arduino) |
| **테스트** | Vitest 단위 156개 · Playwright e2e 36개(기기 해상도 6종) |
| **배포** | Vercel (`main` = Production, `dev` = Preview) |

## 빠른 시작

```bash
git clone https://github.com/JEONJOOHYUN/nyamnyam-canvas.git
cd nyamnyam-canvas
npm install
cp .env.example .env.local   # 값 채우기 (시뮬레이터만 쓸 땐 비워 둬도 됨)
npm run dev                  # http://localhost:3005
```

| 명령                                              | 용도                                                                |
| ------------------------------------------------- | ------------------------------------------------------------------- |
| `npm run lint` / `npm run typecheck` / `npm test` | push 전 필수 확인                                                   |
| `npm run e2e`                                     | Playwright 기기별 테스트 (처음엔 `npx playwright install chromium`) |
| `npm run format`                                  | Prettier 정리                                                       |

## 하드웨어 배선 요약

HX711 VCC → ESP32 **3V3**, GND → GND, DT → **GPIO16**, SCK → **GPIO4**. HX711을 5V에 연결하지 마세요.
자세한 내용은 [docs/FIRMWARE_NOTES.md](docs/FIRMWARE_NOTES.md).

## 문서

- [.agents/handoff.md](.agents/handoff.md) — 현재 상태와 다음 할 일 (설계 결정 `decisions.md`, 파일 구조 `structure.md`, 지난 기록 `history.md` 도 같은 폴더)
- [docs/SPEC.md](docs/SPEC.md) — 전체 요구사항
- [docs/ASSETS.md](docs/ASSETS.md) — 소리·음성·이미지 출처

## 출처 표기

- 음성: ElevenLabs
- 효과음: Web Audio API로 직접 합성
- 글꼴: Jua (Google Fonts), D2Coding 1.4.0 (NAVER) — 모두 SIL OFL
