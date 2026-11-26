# 냠냠캔버스 (nyamnyam-canvas)

아이가 밥을 먹으면 식판 아래 무게센서(로드셀)가 줄어든 무게를 재고, 먹은 만큼 화면 속 그림이 자라나는 식습관 도우미입니다. 캐릭터가 움직이고 말하며 응원하고, 부모는 별도 설정 페이지에서 목표와 기기를 관리합니다. 캡스톤디자인 2 과제입니다(팀장 전주현, 팀원 이다빈).

**체험해 보기 (저울 없이): https://nyamnyam-canvas.vercel.app/demo** · 시연장용 자동 반복: [/demo/auto](https://nyamnyam-canvas.vercel.app/demo/auto)

![바람 우체국 테마에서 먹은 만큼 그림이 자란 아이 화면](docs/images/demo-scene.png)

> 발표가 끝나 2026-11-15 에 Supabase 서버(DB · Edge Function)를 정리했습니다. 저울 없이 도는 `/demo` · `/demo/auto` 는 그대로 열리고, 부모 화면(`/parent`)과 실물 저울 연결은 지금은 동작하지 않습니다. 되살리는 SQL 은 저장소 `supabase/` 에 있습니다.

## 기능

- **무게만으로 식사 상태 판단**: 빈 식판 → 음식 담김 → 먹는 중 → 끝남을 상태 머신으로 나누고 추가 배식 · 쏟음 · 배불러요를 처리
- **아이 화면**: 캐릭터 3종 × 테마 3종, 먹은 만큼 그림 조각이 7단계로 생기고 단계마다 음성으로 칭찬. 그림은 줄어들지 않음
- **기기 연동**: ESP32 + HX711 + 5kg 로드셀이 Wi‑Fi 로 무게를 보내면 Edge Function → Realtime 으로 화면에 반영(HTTPS 페이지가 집 안 기기에 직접 붙지 못하는 문제를 피함)
- **시뮬레이터**: 실제 기기와 같은 파이프라인(10Hz → 필터 → 전송 판단)이라 부품 없이 시험, 이걸로 체험 · 자동 시연 모드를 만듦
- **부모 화면**: 로그인 · PIN, 목표 설정, 식사 기록, 저울 등록 · 영점 · 보정 마법사

## 기술 스택

- Next.js 16 (App Router, TypeScript) · React 19 · Tailwind CSS v4 · shadcn/ui (base-nova)
- Supabase (Auth, Postgres + RLS, Realtime, Edge Functions)
- Motion + SVG 애니메이션, Web Audio 효과음
- Vitest (로직 테스트), Playwright (기기별 화면 테스트)
- ESP32 + HX711 + 로드셀 5kg (Arduino)
- 배포: Vercel (`main` = Production, `dev` = Preview)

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
