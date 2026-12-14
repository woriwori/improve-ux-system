# Uber — Design System Observability
[목록으로](../README.md) · 조사일 2026-12-14

## 1. 해결하려던 문제

Uber Rider는 수백 화면과 수천 feature flag로 변한다. 사람이 모든 화면을 기억하거나 육안으로 디자인 시스템 준수 여부를 판단하기 어려웠다. 같은 모양을 직접 구현한 UI와 공통 Base 컴포넌트도 겉으로 구분하기 어렵다. [U1]

## 2. 가설

**가설 재구성:** 실행 중인 UI를 동일한 규칙으로 측정하고 화면 담당자에게 결과를 전달하면, 전문가의 수동 감사에 의존하는 품질 관리를 반복 가능한 운영으로 바꿀 수 있다.

이는 모든 실험 조합을 완벽히 재현한다는 가설과 다르다. 관측된 화면의 상태를 검사하는 접근이다.

## 3. 솔루션과 실행 내용

[U1]이 공개한 실행 순서는 다음과 같다.

| 단계 | 구현 내용 | 산출물 |
|---|---|---|
| 트리거 | 내부 화면 내비게이션 프레임워크와 주기적인 화면 갱신으로 측정 시작 | 검사 대상 화면 |
| 화면 식별 | application window에서 최상위 view controller 탐색 | 현재 root view |
| 검사 | root부터 postorder DFS로 view tree 순회, 알려진 컴포넌트 클래스 식별 | Base 사용 통계 |
| 시각화 | decorator protocol 구현으로 노드에 표시 적용 | 공통/개별 구현 색상 구분 |
| 수집 | 실제 사용 통계와 기존 E2E의 정기 캡처 활용 | 화면별 관측 자료 |
| 운영 | 일일 CD 추적과 담당자 Jira 연결, 사람이 readiness 검토 | 수정 작업과 검토 |

이 설명은 주로 네이티브 view/controller 구조를 기준으로 한다. React DOM에 같은 코드를 그대로 적용할 수 있다는 뜻은 아니다.

### 실제 공개 화면

![Uber가 공개한 E2E 기반 캡처 및 디자인 지표 수집 화면](https://tb-static.uber.com/prod/udam-assets/0e0df977-0281-45d9-83d1-3d0544bac58c.png)

출처: [U1] Figure 8. 이미지 저작권은 원저작자에게 있다. 본 조사에서 직접 실행한 화면이 아니다.

원문 Figure 2는 Base와 개별 구현의 색상 구분, Figure 4–5는 순회 방식, Figure 9–10은 개선 사례를 보여준다. [원문에서 보기](https://www.uber.com/kr/en/blog/design-system-at-scale/)

### 구현을 이해할 때 중요한 경계 — 작성자 분석

검사 트리의 노드가 많다고 사용자 경험의 품질을 그대로 의미하지 않는다. 래퍼나 내부 자식까지 모두 독립 컴포넌트로 세면 통계가 왜곡될 수 있다. 회사별로 무엇을 점수의 단위로 삼을지 정의해야 한다. 공개 설명만으로 모든 제외 규칙과 점수 공식을 재현할 수는 없다.

또한 화면 식별과 화면 상태 식별은 다르다. 같은 URL이나 화면 이름이어도 flag·권한·데이터가 다르면 별도 관측값일 수 있다. XPC용으로 응용한다면 캡처 당시 상태를 보존해야 한다. 이것은 본 연구의 적용 제안이며 Uber의 공개 스키마를 인용한 것이 아니다.

### 재현 가능성과 필요한 작업

| 재현 요소 | 공개 여부 | 우리 조직에서 필요한 작업 |
|---|---|---|
| 실제 UI 트리 순회 개념 | 공개 | 플랫폼별 탐색 구현 |
| 공통 컴포넌트 식별 | 클래스 기반 접근 공개 | 사내 컴포넌트 식별 규칙 |
| E2E 캡처 연결 | 공개 | 기존 테스트 범위·실험 설정 확인 |
| 화면 소유자 연결 | 운영 설명 공개 | 화면→담당 팀 매핑 |
| 모든 실험 조합의 생성 | 미확인 | 별도 범위·조합 정책 |
| Figma 원본 복원 | 제공 근거 없음 | 이 시스템의 결과로 간주하면 안 됨 |

## 4. 결과와 지속 운영

2024년 9월 발표는 실제 화면 개선 사례를 제시한다. 다만 일일 검사·자동 티켓 설명에는 운영 방향도 포함되므로 모든 범위에서 완성됐다고 단정하지 않는다. 2026년 현재 동일 파이프라인의 가동률·운영 인력·유지 비용은 미확인이다. 중단 근거도 찾지 못했다. [U1]

원문이 소개한 Base 사용의 개발 속도·코드량 효과는 **Base 컴포넌트 활용 효과**다. Observability 도입의 직접 인과 효과로 바꿔 인용하지 않는다.

## 5. 발표 영상 조사

[Deep Dive into Uber’s Design Systems — Figma](https://www.youtube.com/watch?v=-z9JX8Lz5lI)는 Base의 Figma 관리 배경을 보여주는 관련 영상이다. **Observability 엔진의 구현 발표는 아니다.**

공개 챕터 기준:
- [03:44](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=224s): 컴포넌트별 변수
- [08:04](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=484s): 변수로 화면 밀도 변경
- [14:29](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=869s): 컴포넌트 폐기 관리
- [34:45](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=2085s): 변경 기록

### 공식 영상 자막에서 추가 확인한 실제 관리 절차

YouTube의 공개 스크립트에서 아래 구간을 직접 확인했다. 자동 자막의 오인식 가능성이 있으므로 발언을 그대로 인용하지 않고 절차를 요약했다. 이는 Base 운영 사례이며 Observability 자동화의 기능 목록이 아니다.

| 구간 | 실제 작업과 산출물 |
|---|---|
| [14:36–18:48](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=876s) | 구조 변경 시 기존 인스턴스를 깨뜨리지 않도록 새 컴포넌트 추가 → 구형에 deprecated 표시·설명 게시 → 구형을 라이브러리에서 숨김 → 유예 후 제거. 발표자는 통상 최대 3개월을 주고 필요하면 연장한다고 설명한다. 별도 deprecated 라이브러리로 옮기는 방법도 시도했지만 관리 부담이 컸다. |
| [18:55–20:07](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=1135s) | 시스템 컴포넌트마다 Figma 명세 파일을 둔다. 표지에 상태·담당자, changelog에 변경 내용·시점·작성자를 기록하여 문의할 사람을 찾게 한다. |
| [21:05–26:22](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=1265s) | exploration 페이지에 제품별 사용 사례·원본 링크·과거 자료를 모은다. 제품 담당자에게 detach·override 이유를 물어 공통 컴포넌트에 반영할 요구를 찾는다. 90% 커버리지는 목표이며 달성 측정치가 아니다. |
| [26:30–31:37](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=1590s) | 개요·해부도 → configuration API 예 → 상태별 semantic color token → 바깥 컨테이너부터 padding·최소 높이·divider → 내부 영역 순으로 명세한다. |
| [33:31–35:39](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=2011s) | 엔지니어와 명세만으로 구현 가능한지 리뷰한다. 가장 복잡한 list는 수개월에 걸친 작업, button은 작성 약 3주·리뷰 약 1주라고 회고한다. 평균 생산성 지표는 아니다. |
| [46:45–48:56](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=2805s) | 엔지니어용 명세의 로컬 컴포넌트와 디자이너용 배포 UI kit를 분리한다. 실험·최적화가 배포 인스턴스와 명세를 함께 깨뜨리지 않게 한다. |

**작성자 분석:** 이 영상은 관리 비용이 자동으로 사라지는 사례가 아니다. 공통 컴포넌트의 조사·명세 비용을 담당 조직이 부담하고, 여러 제품이 재사용하는 구조다. 모든 화면의 최신 AS-IS Figma를 자동으로 유지한다는 근거도 없다.

## 6. 원희 팀에 주는 의미

**적용 제안:** 추천 패널 다섯 유형을 기존 QA가 이미 열어본다면, 그 실행 결과에 유형·빌드·실험 조건을 붙여 현재 화면 자료로 재사용할 수 있다. 새로운 Storybook을 전부 만드는 것보다 먼저 기존 테스트 자료의 재사용 가능성을 점검할 가치가 있다.

그러나 캡처로 확인한 화면은 Figma 레이어 JSON diff용 as-is가 아니다. 이 방식은 기준 화면 확인 문제를 줄이며 편집 가능한 디자인 자산 문제는 남긴다.


## 코드로 따라가기: 실행된 UI를 검사한다

> **교육용 재구성 코드이며 Uber 실제 소스가 아니다.** [U1]의 UI 트리 순회와 컴포넌트 식별 개념을 JavaScript로 표현했다. 집계 기준·XPC 메타데이터는 작성자 제안이다. 아래 JS 블록은 Node.js에서 실행할 수 있다.

### 입력과 처리

입력은 소스 파일 목록이 아니라 **현재 열린 패널의 UI 트리**다. 실제로는 플랫폼별 어댑터가 이 데이터를 만들어야 한다.

```js
const context = {
  page: 'campaign-edit', panel: 'budget-shortage',
  build: 'demo-42', experiment: 'reasoning-treatment',
};
const root = {
  id: 'panel', component: 'Panel', children: [
    { id: 'title', component: 'DSText', children: [] },
    { id: 'reason', component: 'CustomReasoningBox', children: [] },
    { id: 'apply', component: 'DSButton', children: [] },
  ],
};
const registry = {
  Panel: 'container', DSText: 'system',
  DSButton: 'system', CustomReasoningBox: 'custom',
};
function inspect(node, rows = []) {
  // 자식을 먼저 방문하는 postorder 순회
  for (const child of node.children) inspect(child, rows);
  const kind = registry[node.component] ?? 'unknown';
  if (kind !== 'container') {
    rows.push({ nodeId: node.id, component: node.component, kind });
  }
  return rows;
}
const rows = inspect(root);
const system = rows.filter(x => x.kind === 'system').length;
const custom = rows.filter(x => x.kind === 'custom').length;
console.log(JSON.stringify({
  ...context, rows,
  systemShare: system + custom ? system / (system + custom) : null,
  unknownCount: rows.filter(x => x.kind === 'unknown').length,
}, null, 2));
```

### 출력과 의미

```json
{
  "page": "campaign-edit",
  "panel": "budget-shortage",
  "build": "demo-42",
  "experiment": "reasoning-treatment",
  "rows": [
    { "nodeId": "title", "component": "DSText", "kind": "system" },
    { "nodeId": "reason", "component": "CustomReasoningBox", "kind": "custom" },
    { "nodeId": "apply", "component": "DSButton", "kind": "system" }
  ],
  "systemShare": 0.6666666666666666,
  "unknownCount": 0
}
```

1. Panel 래퍼는 분모에서 뺀다. 내부 wrapper까지 세면 비율이 왜곡되기 때문이다.
2. 알려진 컴포넌트만 system/custom으로 분류한다. 모르는 것은 unknown으로 남긴다.
3. 2/3은 **이 예시의 집계 기준**이다. Uber의 점수 공식이나 UX 품질 점수가 아니다.
4. custom은 오류 확정이 아니라 검토할 후보다. 의도된 예외일 수 있다.

원희의 스코프 트리가 “어디에서 쓰일 수 있는가”를 알려준다면, 이 결과는 “이 빌드·조건에서 실제로 무엇이 렌더링됐는가”를 기록한다. 두 자료를 연결하려면 식별자를 맞춰야 한다.

### 실제 연결에 필요한 작업

React DOM에는 React 컴포넌트 이름이 자동으로 남지 않는다. 테스트용 식별 속성이나 별도 계측이 필요하다. Portal·iframe·가상화·숨긴 요소·중첩 컴포넌트의 집계 규칙도 정해야 한다. 이 코드는 XPC 조합 생성이나 Figma 복원을 하지 않는다. **이미 실행된 화면을 관측하는 부분**만 보여준다.

## 출처
- U1: [Uber, How to Measure Design System at Scale, 2024-09-24](https://www.uber.com/kr/en/blog/design-system-at-scale/) — 공식 기술 설명·실적·이미지.
- U2: [영상 공개 챕터, 2025-05-16](https://designsystems.media/video/deep-dive-into-ubers-design-systems/) — 영상 탐색용 보조 자료.
