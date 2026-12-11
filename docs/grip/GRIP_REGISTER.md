# Grip Register — 브랜드 사이트 프로토타이핑 핵심 결정

- 참조 범위: worksheet.md(1.3~1.8) · resume.md · evidence/(화면 캡처 · 현장 사진) · class-notes/ · 대표 사례 GrainBridge 색 · 글꼴(globals.css · layout.tsx)
- 관심 방향: ① 첫 화면(히어로) 앵커와 시각화 ② 1.8 표 4번 「UX의 에이전틱한 변화 패러다임」 섹션의 시각화와 최종 인상
- 완료 조건: 아래 토픽 전부 RESOLVED (질문은 3개씩 묶어 진행)
- OUTPUT: 근거 문서 worksheet.md(1.8 표 · 룩앤필 설정) / 규범 문서 DESIGN.md(사이트 규칙)

재료 점검 — 2026-12-11
- [x] R1 목적·성공기준 — worksheet.md 1.7 바라는 관계("…든든하다") · 1.8 인상 열
- [x] R2 범위·산출물 — worksheet.md 1.8 순서와 시각화 전략표 6개 섹션
- [x] R3 대상 — worksheet.md 1.7 주된 청자(런칭 총괄을 찾는 임원 · 헤드헌터 · 채용팀)
- [x] R4 제약 — 생성 이미지 표기 · 동작 줄이기 대응 · 신체 수치 비공개(resume.md §10) · 사진 본인 촬영 아님(evidence/README.md)
- [x] R5 기결정 — 1.8 표 초안(커밋 7fe0993) · 대표 슬로건 · 세 가지 움직임 자리

RESOLVED: 14 / DROPPED: 0 / TOTAL: 14
- [x] T1  | CORE  | 히어로 앵커 요소 1~2개                         | depends:-      | status:RESOLVED | decision:나의 두 요소 — "처음과 끝을 걸어 온 사람" + "첫 지표를 설계하는 사람" | applied:worksheet.md 1.8 표 1번 · DESIGN.md 첫 화면
- [x] T2  | CORE  | 대표 사례 이미지를 히어로에 옮기는 방식        | depends:T1     | status:RESOLVED | decision:현장 사진+딥블루 — 항구·창고 사진 위 딥블루 오버레이, 슬로건과 지표 칩 | applied:worksheet.md 1.8 표 1번 · 룩앤필 설정 사진 · DESIGN.md 첫 화면
- [x] T3  | CORE  | 딥블루 중심 팔레트의 강조색                    | depends:T2     | status:RESOLVED | decision:앰버 (GrainBridge와 같은 짝, #F59E0B 계열) | applied:worksheet.md 룩앤필 설정 색 · DESIGN.md 색
- [x] T4  | MINOR | 히어로 헤드라인 글꼴                           | depends:T2     | status:RESOLVED | decision:세리프+산세리프 (Noto Serif KR 헤드라인 + Noto Sans KR 본문) | applied:worksheet.md 룩앤필 설정 글자 · DESIGN.md 글자
- [x] T5  | MINOR | 히어로 [미디어 재생] 루프의 형식               | depends:T2     | status:RESOLVED | decision:SVG 고리 애니메이션 | applied:worksheet.md 1.8 표 1번 · 룩앤필 설정 움직임 · DESIGN.md 첫 화면
- [x] T6  | MINOR | 히어로 숫자 카드 · 연락 버튼 배치              | depends:T1     | status:RESOLVED | decision:숫자 카드+사례 링크 (연락 버튼은 마지막 섹션에만) | applied:worksheet.md 1.8 표 1번 · DESIGN.md 첫 화면
- [x] T7  | CORE  | 4번 섹션이 청자에게 남길 최종 인상             | depends:-      | status:RESOLVED | decision:AI를 신뢰·지표로 잇는 리더 ("AI를 사용자 신뢰와 사업 지표로 연결해 설계하는 리더") | applied:worksheet.md 1.8 표 4번 인상 · DESIGN.md 4번 섹션
- [x] T8  | CORE  | 4번 섹션의 서사 틀                             | depends:T7     | status:RESOLVED | decision:전후 비교+원칙 3개 (맥락은 따라오고, 저장은 확인받고, 권한은 사용자가 쥔다) | applied:worksheet.md 1.8 표 4번 보여 줄 것 · DESIGN.md 4번 섹션
- [x] T9  | CORE  | 4번 섹션의 메인 시각물 형식                    | depends:T8     | status:RESOLVED | decision:A로 하되, 화면 녹화가 아니라 스크롤에 따라서 화면 전환과 텍스트 주석 캐처가 부드럽게 순차적으로 보이며 반응하는 스토리텔링형 CSS 애니메이션 섹션으로 구성 (벤치마크: apple.com/kr/mac-studio 전면→후면 포트 회전과 아래 설명 교체) | applied:worksheet.md 1.8 표 4번 미디어·연출 · DESIGN.md 4번 섹션
- [x] T10 | MINOR | 4번 섹션 화면 속 신체 수치 처리                | depends:T9     | status:RESOLVED | decision:실제 화면을 레퍼런스로 하고 그에 가깝게 하되, 모든 서비스 소개 데모 화면을 새로 컨셉이미지 생성해서 화면을 구성. 생성된 화면에서 신체 데이터 수치는 흐리게 처리. → 수정(2026-12-11): 수치를 흐리게 할 필요가 없었네. 그냥 흐림 처리 안된 이미지로 다시 생성 | applied:prototype/index.html · worksheet.md 1.6 근거자료 연결표 · 1.8 표 3·4번 · DESIGN.md 서비스 데모 화면
- [x] T11 | MINOR | "에이전틱" 용어를 제목에 드러내는 방식         | depends:T7     | status:RESOLVED | decision:"에이전틱 AI 시대의 통합적 UX 변화 패러다임"이라고 표현 고정 | applied:worksheet.md 1.5 부수 슬로건 · 1.8 표 4번 섹션 · DESIGN.md 4번 섹션
- [x] T12 | MINOR | 4번 섹션과 3번 지표 사례를 잇는 장치           | depends:T7     | status:RESOLVED | decision:"고정된 UI에 의존하지 않는 UX로 사용성 지표 전방위 개선 효과 도출" 이라고 더 강하게 전개 | applied:worksheet.md 1.8 표 4번 · DESIGN.md 4번 섹션
- [x] T13 | MINOR | T12 연결 문장을 받칠 "사용성 지표 전방위" 지표 묶음(무엇을 · 몇 개 · 실제/재구성) | depends:T12    | status:RESOLVED | decision:운동 계획 수립 완료율, 운동 수행에 대한 당일 기록율, 운동기록 캘린더 기반 회고 수행율의 3가지 지표가 모두 30% 이상 개선되었다고 표현 / 전후 비교 숫자 카드 / 카드마다 재구성+정의 | applied:worksheet.md 1.6 표 · 1.8 표 4번 · evidence/data/key-numbers.md · DESIGN.md 4번 섹션
- [x] T14 | MINOR | 고객 활동 지표 3종의 카툰형 데이터 시각화 전략 | depends:T13    | status:RESOLVED | decision:권장 조합으로 (본문 메인 = 습관 고리 미끄럼틀 · 지표 카드 = 100명 픽토그램 광장 · 임팩트와의 다리 = 4주 캘린더 도장판 · 사이트 밖 = 물병 수위 · 나란히 걷는 두 사람) | applied:docs/metric-visualization-strategies.md · DESIGN.md 4번 섹션 · prototype/index.html
