# Airbnb — Airshots
[목록으로](../README.md) · 조사일 2026-12-14

## 1. 문제

디자이너·지원 담당자는 실제 앱의 화면이 기기·언어·버전마다 어떻게 보이는지 쉽게 확인하기 어려웠다. Airshots는 실제 제품의 현재 모습을 탐색하는 내부 도구로 소개됐다. 2016년 Airbnb 공식 글은 수많은 화면 조합을 조회하는 기능을 설명한다. [A1]

## 2. 가설

**가설 재구성:** 주요 사용자 흐름을 반복 실행해 이미지와 실행 정보를 축적하면, 매번 앱을 설치하고 조건을 맞추는 일을 화면 검색으로 대체할 수 있다.

모든 가능한 상태를 즉시 생성한다는 가설은 확인되지 않았다. 축적된 화면을 검색하는 것과 요청 시 임의 상태를 렌더링하는 것은 별개다.

## 3. 솔루션과 상세 실행

구축자 Tim Sullivan의 회고에서 확인되는 파이프라인은 다음과 같다. [A2]

| 순서 | 실제 공개 내용 | 의미 |
|---|---|---|
| 1 | 결제 등 업무상 중요한 흐름의 단계 스크립트 작성 | 수집 범위를 먼저 정함 |
| 2 | 주간 내부 빌드에서 여러 iOS 기기·방향·26개 언어 실행 | 제품 변경에 맞춰 재수집 |
| 3 | 이미지와 메타데이터 생성 | 화면과 실행 맥락 결합 |
| 4 | 백엔드 저장 및 API 제공 | 검색 가능한 자료 축적 |
| 5 | 내부 웹 애플리케이션에서 조회 | 디자인·CX에 제공 |

설명에 등장하는 자연어 형태의 스크립트를 오늘날 LLM 브라우저 에이전트라고 해석하면 안 된다. 구체적인 테스트 프레임워크·실행 문법은 공개 근거가 부족하다.

### 운영자·이용자의 업무를 구분한 해석

**작성자 분석:** 이 구조에는 두 업무가 있다. 수집 담당자는 플로와 실행 환경을 유지한다. 이용자는 이미 수집된 화면을 조회한다. 이용자의 편의가 높아져도 수집 파이프라인의 유지 비용이 사라지지는 않는다.

원희의 아이디어와 가장 가까운 부분은 “다른 사람이 과거 작업을 기억하지 않아도 UI를 찾을 수 있다”는 점이다. 차이는 모든 컴포넌트를 격리해서 조합하는 대신 제품 플로 실행 결과를 모았다는 것이다.

### 공개 화면·데모 자료

- [구축자 포트폴리오의 Airshots 화면](https://timsully.design/work/air-shots)
- [Luke Carter의 Airshots 데모 페이지](https://chezluc.com/3-productivity/370-tools/370.-lc-3-airshots/)

Luke Carter는 해당 프로젝트에 약 2년 관여했다고 적었다. 이는 **개발자의 관여 기간**이며 현재까지 시스템이 운영됐다는 증거가 아니다. [A3]

YouTube에서도 Airshots·Airbnb·Luke Carter 조합으로 검색했으나, 이 시스템의 실행 과정을 검증할 수 있는 직접적인 YouTube 발표는 확보하지 못했다. 구축자 사이트에 영상 미리보기가 있지만 본 조사에서 프레임·음성을 직접 검증하지 못했으므로 화면 동작을 임의로 설명하지 않는다.

### 공개되지 않은 부분

| 항목 | 왜 필요한가 |
|---|---|
| 테스트 계정·데이터 초기화 | 캡처마다 같은 상태에 도달하는지 판단 |
| 실험 할당·override | 원하는 XPC 화면을 재현하는지 판단 |
| 네트워크·애니메이션 대기 | 불완전한 화면 수집 방지 |
| 실패 재시도·캡처 성공률 | 운영 신뢰성 평가 |
| 수집되지 않은 화면의 표시 | 조회 결과가 전체 제품이라는 오해 방지 |
| 데이터 보관·삭제 정책 | 개인정보가 포함된 캡처 운영 |
| 현재 유지 인력·비용 | 도입 가능성 판단 |

이 항목들은 **검토 질문**이며 Airbnb가 구현하지 않았다는 뜻이 아니다.

## 4. 결과

구축자는 내부에서 수천 명이 활용했고 디자인 검토와 고객 지원에 도움이 됐다고 회고한다. 정확한 계측 자료는 본인이 보유하지 않는다고 명시한다. 따라서 검증된 MAU나 절감 시간으로 바꿔 인용할 수 없다. [A2]

2016년 공식 소개와 2022년 회고는 존재한다. 그러나 2022년 게시 날짜가 그때의 운영을 뜻하지 않는다. 현재 가동·중단·중단 사유는 모두 미확인이다. “유지보수가 어려워 중단됐다”는 결론을 뒷받침할 근거는 없다.

## 5. 최소 적용 실험 — 작성자 제안

1. 가장 자주 변경되는 패널 한 종류와 실제 지원할 변형 목록을 고른다.
2. 이미 존재하는 QA 절차에서 캡처를 확보한다.
3. 화면마다 빌드·캡처일·유형·조건·출처를 기록한다.
4. UX가 찾던 화면을 식별하는 데 걸린 시간을 측정한다.
5. 화면 수집·실패 복구 시간을 포함해 전체 비용을 비교한다.

첫 실험의 성공 기준은 캡처 수가 아니라 **올바른 현재 화면을 식별하는 시간이 감소했는가**다. 편집 가능한 Figma 원본 확보와 JSON diff 자동화는 별도의 성공 기준으로 남겨야 한다.


## 코드로 따라가기: 캡처를 수집해 조건으로 찾는다

> **교육용 재구성 코드이며 Airbnb 실제 소스가 아니다.** [A2]의 흐름 실행 → 이미지·메타데이터 → 검색을 축소했다. Airbnb의 비공개 테스트 문법이나 API를 복원한 것이 아니다.

### 입력: 수집할 상태 목록

모든 가능한 조합 대신 지원할 상태를 정한다. 아래는 설명용 세 유형이며 실제 다섯 유형·실험 값은 제품 기준으로 채워야 한다.

```js
const scenarios = [
  { panel: 'lower-troas', experiment: 'control', locale: 'ko' },
  { panel: 'seasonal-demand', experiment: 'control', locale: 'ko' },
  { panel: 'budget-shortage', experiment: 'treatment', locale: 'ko' },
];
async function collect(scenarios, driver, build) {
  const records = [];
  for (const scenario of scenarios) {
    try {
      await driver.prepare(scenario);
      await driver.openRecommendation(scenario.panel);
      await driver.waitUntilReady();
      const imagePath = await driver.capture(scenario);
      records.push({ ...scenario, build, imagePath,
        status: 'captured', capturedAt: new Date().toISOString() });
    } catch (error) {
      records.push({ ...scenario, build, status: 'failed', error: String(error) });
    }
  }
  return records;
}
// 실행 순서를 확인하는 가짜 어댑터. 실제 PNG를 생성하지 않는다.
const demoDriver = {
  prepare: async s => console.log('상태 초기화:', s),
  openRecommendation: async panel => console.log('패널 열기:', panel),
  waitUntilReady: async () => {},
  capture: async s => `/captures/${s.panel}-${s.experiment}.png`,
};
function findScreens(records, query) {
  return records.filter(row =>
    Object.entries(query).every(([key, value]) => row[key] === value));
}
(async () => {
  const records = await collect(scenarios, demoDriver, 'demo-42');
  console.log(JSON.stringify(findScreens(records, {
    panel: 'budget-shortage', experiment: 'treatment',
    build: 'demo-42', status: 'captured',
  }), null, 2));
})();
```

Node.js로 실행하면 마지막 출력에 아래 레코드 하나가 나온다. capturedAt은 실행 시각이고 imagePath는 가짜 어댑터가 만든 문자열이다.

```json
{
  "panel": "budget-shortage",
  "experiment": "treatment",
  "locale": "ko",
  "build": "demo-42",
  "imagePath": "/captures/budget-shortage-treatment.png",
  "status": "captured",
  "capturedAt": "<실행 시각>"
}
```

### 진짜 구현 비용은 driver에 있다

| 메서드 | 제품에 연결할 작업 | 없을 때 생기는 문제 |
|---|---|---|
| prepare | 계정·데이터·실험 상태 초기화 | 앞선 시나리오의 상태가 섞임 |
| openRecommendation | 해당 넛지를 찾아 패널 열기 | 다른 유형의 화면을 수집 |
| waitUntilReady | API 완료·로딩 종료·이미지 표시 확인 | 로딩 화면을 정상 캡처로 저장 |
| capture | 스크린샷 생성·저장소 업로드 | 검색 결과에 실제 이미지가 없음 |

이 샘플은 수집기를 이해하기 위한 것이므로 Node.js만으로 실행되지만, 실제 연결에는 기존 E2E 도구·QA 환경 등이 필요하다. **검색 함수보다 상태에 안정적으로 진입하는 작업이 더 어렵다.**

### 디자이너가 사용하는 방식

“예산 부족 / treatment / 현재 배포 빌드”로 검색하면 이미 수집된 화면을 본다. 결과가 0이면 “이 UI는 없다”가 아니라 “이 조건의 성공한 캡처가 없다”로 표시해야 한다. 실패 기록을 보존하는 이유다.

이 방식은 모든 컴포넌트의 Storybook을 전제로 하지 않는다. 대신 지원할 실제 상태로 진입할 수 있어야 한다. 수집 담당자의 유지 비용과 디자이너의 탐색 시간 절감을 함께 계산해야 한다. 캡처는 Figma 레이어 JSON의 대체물이 아니다.

## 출처

- A1: [Airbnb Design, The Way We Build, 2016-06-29](https://medium.com/airbnb-design/the-way-we-build-511b713c2c7b)
- A2: [Tim Sullivan, Air/shots, 2022-12-11 회고](https://timsully.design/work/air-shots)
- A3: [Luke Carter, Airshots 프로젝트·데모](https://chezluc.com/3-productivity/370-tools/370.-lc-3-airshots/)
