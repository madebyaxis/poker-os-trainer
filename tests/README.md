# Tests

## 회귀 테스트 (2026-11-13 추가)
- `regression.js`: 순수 함수(`snapshotCanonicalRecommendation`, `p10TurnRule`, `CANON`, `RAKE_CAP`, `runV3SelfTests`)만 호출하는 26개 검사. 기록·세션을 바꾸지 않습니다.
- `run.html`: 앱을 숨은 iframe으로 불러와 `regression.js`를 실행하고 결과를 보여줍니다. GitHub Pages에서 폰으로도 열 수 있습니다.
- 개발 시 시뮬레이션(로컬): 히어로가 추천대로 100핸드를 진행하며 `accountingAudit()` diff 0과 불법 액션 0건을 확인했습니다(v5.2 기준).

## 보존이 필요한 원본 (미확보)
운영 리포트(2026-10-01)에 기록된 아래 자료의 원본이 저장소·Drive(`08_POKER OS`)에서 확인되지 않았습니다.
- v5.0 regression 439건
- 30,000-hand integrity 테스트
- 과거 Astra 170 regression, 97,344 Preflop coverage 원본

원본을 찾으면 이 폴더에 넣고, 실행 방법을 이 문서에 적습니다. 신규 회귀 PASS를 과거 coverage의 대체 증거로 보지 않습니다.

## 30만 프리플랍 정본 검사 (2026-11-27)
- `runP30PreflopCanonRegression`: 40검사. 표 A(림프 팟 포지션 × 림퍼 1~4+)·표 B(레이즈 대응 콜러 0~3) 경계, BB·SB 캡 게이트(P30-PF15), 그리고 10만 경로 불변이 함께 들어 있습니다.

## 클라우드 동기화 검사 (2026-11-24)
- `runPokerOSRegressionV613`: `sync.js`가 로드됐는지, 상단 동기화 배지가 붙었는지, 핸드/원장 병합 키가 앱 가져오기와 같은지, 합집합·중복 제거·정렬·카운터 최대 병합이 맞는지 13개를 검사합니다. 순수 함수만 호출합니다.

## 상대 유형별 익스플로잇 드릴 검사 (2026-12-01, v6.22)
- `runPokerOSRegressionV622(D, doc)`: `DRILL_BANK.exploit`(18문항)의 스키마(s·o·a·r·w)·정답 유효성·중복, 4축(니트·콜링·대구·레귤러) 커버리지, `drillIsCanonical` 채점 문항 수(13), 10만 아이솔 10,000/15,000 룰 표기, 참조 PFX ID 유효성, `trainingProfile.drills.exploit` 노출, `#drillCategory` 옵션과 `nextDrill('exploit')` 실행 후 Decision Lab 렌더까지 19개를 검사합니다.
- `runV3SelfTests`도 드릴 뱅크↔카테고리 1:1, 익스플로잇 문항 수·스키마·축·채점 수를 함께 확인합니다.
