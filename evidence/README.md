# 근거자료 모음

> `resume.md`의 백유림은 **수업용 가상 인물**입니다. 아래 자료도 가상 인물의 이력을 뒷받침하도록 쓰는 교육용 자료이며, "실제 / 재구성"은 자료가 실제로 존재하는지(화면·사진·통계)를 가리킵니다. 인물 자체가 실존한다는 뜻이 아닙니다.

`resume.md`의 경력·대표 프로젝트를 뒷받침하는 자료를 **종류별**로 모았습니다. 워크시트 「근거자료 연결표(1.6절)」와 「미디어 제작 목록(2.4~2.5절)」을 채울 때 여기서 고릅니다.

> 이 폴더는 작업용 원본입니다. 사이트에 쓸 파일은 골라서 줄이고, 이름을 바꿔 `images/`로 옮깁니다. 이 폴더 자체는 공개 폴더에 넣지 않습니다.

## 폴더 구성

| 폴더 | 종류 (워크시트 형태) | 들어 있는 것 | 개수 |
|---|---|---|---|
| [`screenshots/apex-my-life/`](screenshots/apex-my-life/) | ④ 화면 캡처 | APEX MY LIFE 프로토타입 화면 (데스크톱 1440px · 모바일 390px) | 20 × 2 |
| [`screenshots/grain-bridge/`](screenshots/grain-bridge/) | ④ 화면 캡처 | GrainBridge 공개 사이트 섹션별 화면 (데스크톱 · 모바일) | 10 × 2 |
| [`photos/grain-bridge/`](photos/grain-bridge/) | ⑤ 현장 실사 | 곡물·창고·하역·운송 현장 사진 (퍼블릭 도메인 · CC0), 출처 기록 `CREDITS.md` | 14 |
| [`generated-images/grain-bridge/`](generated-images/grain-bridge/) | 생성 이미지 | 매칭 단계 일러스트 (AI 생성, 실제 장소 아님) | 1 |
| [`data/`](data/) | ① 숫자 카드 · ② 수치 그래프 | 핵심 수치 정리 [`key-numbers.md`](data/key-numbers.md), GrainBridge 원천 데이터 `mock-data.ts` | 2 |
| [`documents/`](documents/) | 기획 문서 | 각 프로젝트 README, APEX 기초 PRD(`precision_health_performance_os_prd.md`), GrainBridge 초기 기획서(`blueprint.md`) | 4 |
| [`testimonials/`](testimonials/) | ③ 인물 증언 | 아직 없음 — 채울 것 | 0 |

## 이력서 주장 → 근거자료

| 이력서 주장 | 근거자료 | 형태 | 실제 / 재구성 |
|---|---|---|---|
| APEX MY LIFE 대시보드·기록 입력·AI 대화 화면을 만들었다 | `screenshots/apex-my-life/*/main-dashboard.png`, `input-*.png`, `input-chat.png` | ④ 화면 캡처 | 실제 프로토타입 화면 |
| 서비스 컨셉과 화면 흐름을 기획했다 | `documents/apex-my-life/precision_health_performance_os_prd.md` (5대 핵심 기능 구조) | 기획 문서 | 실제 기획서 |
| 기록 입력에서 대시보드까지 화면 흐름 | `input-training.png` → `main-dashboard.png` → `main-performance.png` | ④ 화면 캡처 | 실제 프로토타입 화면 |
| 활성 사용자 평균 리텐션 기간 4주 달성 (이력서 원문: 파일럿 참여자 40명 중 29명이 4주 기록을 이어감) | (자료 없음) | ① 숫자 카드 | 가상 수치 |
| GrainBridge 공개 개념 프로토타입 | `screenshots/grain-bridge/*` 전체 | ④ 화면 캡처 | 실제 공개 사이트 |
| 지역별 물량·수요·운송 조건 비교 화면 | `06-dashboard.png`, `07-match-and-donate.png`, `09-donation-modal.png` | ④ 화면 캡처 | 화면은 실제, 운송 건 값은 예시 |
| 막는 것은 곡물이 아니라 운송비 (문제정의) | `05-need.png`, `data/key-numbers.md`의 IPC 3+ 추이 | ② 수치 그래프 | GRFC 공개 통계 (실제) |
| 황금빛 창고 → 운송 경로 (보여 줄 인상) | `photos/grain-bridge/` 의 창고·하역·선적 사진 | ⑤ 현장 실사 | 실제 사진, 본인 촬영 아님 |
| 후원 의향 인터뷰 12건 | (자료 없음 → `testimonials/`) | ③ 인물 증언 | 가상 수치 |
| 2025 소셜벤처 경진대회 장려상 | (자료 없음) | ⑤ 현장 실사 | 가상 |

## 출처와 수집일

- **APEX 기초 PRD**: 비공개 저장소 `wild-mental/apex-my-life`의 `precision_health_performance_os_prd.md`. 저장소 README 기준으로 요구사항 확정과 근거 검증 전 상태의 초안입니다.
- **APEX MY LIFE 화면**: 비공개 저장소 `wild-mental/apex-my-life`의 `playboard/captures/` (2026-11-06 생성). 파일 이름은 `화면구역-화면이름.png`입니다(`main` 주요 화면, `input` 입력 화면, `states` 상태 화면).
- **GrainBridge 화면**: https://grain-bridge.vercel.app 를 2026-12-09에 직접 캡처. 번호는 사이트 위에서 아래 순서입니다. `09`는 [기부하기] 모달, `10`은 `/principles` 페이지입니다.
- **사진·데이터·문서**: 공개 저장소 `wild-mental/grain-bridge`의 `public/images/`, `src/data/`, `README.md`, `docs/`.

## 공개 전에 확인할 것

- **APEX MY LIFE 화면에는 신체·운동 기록 수치**(체중, 골격근량, 혈압, 중량 등)가 보입니다. 가상 인물 설정상 이력서 10절 공개 범위 메모에서 "운동·식사 기록의 실제 수치"를 비공개로 정해 두었으므로, 설정을 지키려면 수치를 가린 화면을 쓰거나 '예시 값' 표기를 붙입니다. 설정을 바꾸면 그대로 써도 됩니다.
- **GrainBridge 사진**은 출처 표기가 필요 없는 퍼블릭 도메인·CC0 사진이지만, 본인이 찍은 현장 사진은 아닙니다. 사이트에서 "현장 실사"로 쓸 때 본인 사진처럼 보이지 않게 설명을 붙입니다. 사진 속 기관 로고는 제휴를 뜻하지 않습니다(`CREDITS.md` 참고).
- **생성 이미지**에는 사이트에서 '생성 이미지' 표기를 붙입니다.
- 사람이 나오는 사진(하역 현장 등)은 얼굴이 앞에 나오지 않는 것을 고릅니다.
