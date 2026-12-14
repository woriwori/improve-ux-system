# Uber uSpec — 명세 생성에서 검증 가능한 계약으로
[목록으로](../README.md) · 조사일 2026-12-14

## 1. 문제

수백 컴포넌트와 7개 구현 스택의 명세를 수동으로 유지하면 작성 속도가 변경 속도를 따라가지 못한다. 토큰·상태·접근성 설명이 오래되면 개발자가 추정으로 구현하게 된다. [S1]

## 2. 가설

**가설 재구성:** Figma의 실제 구조·변수·variant를 추출하고, 해석은 AI가 담당하며, 검증과 출력은 정해진 구조로 처리하면 명세 작성 부담과 불일치를 줄일 수 있다.

## 3. 먼저 알아야 할 버전 차이

2026년 3월 블로그는 AI가 Figma를 읽고 명세를 캔버스에 직접 작성하는 흐름을 소개한다. 조사 시점 공개 저장소는 **추출 JSON → 해석 → canonical JSON·Markdown → Figma 렌더링**으로 발전했다. 둘을 같은 시점의 설계로 섞으면 안 된다. [S1,S2]

공개 저장소 기본 브랜치에서 확인한 최신 커밋:
[1e25e9b8, 2026-09-03](https://github.com/redongreen/uSpec/commit/1e25e9b8bc2e694689ba0489594f38807a341f14)

이 커밋은 공개·조직용 플러그인 빌드 분리를 다룬다. 공개 개발의 후속 활동 근거이며, Uber 내부 모든 팀의 배포를 증명하지 않는다.

## 4. 실행 내용 — 현재 공개 구현

아래는 README, implementation.md, create-component-md 스킬을 직접 읽어 정리했다. 스킬을 실행한 결과는 아니다. [S2–S4]

### 4.1 설치와 설정

```bash
npx uspec-skills init
```

CLI가 사용하는 에이전트 환경에 맞는 스킬·참조 파일을 설치하고 설정 파일을 만든다. firstrun으로 템플릿 키를 설정한다. 공개 버전은 Figma 컴포넌트 링크가 필요하다.

플랫폼별 스킬을 각각 수동 수정하지 않고 중립적인 skills 원본에서 호스트별 파일을 생성한다. 이것은 문서 생성 로직 자체의 중복 유지도 줄이려는 구조다.

### 4.2 추출: uSpec Extract

Figma 플러그인이 선택한 컴포넌트를 읽어 `_base.json`을 만든다. API·구조·색·접근성 해석이 같은 입력을 공유한다. 원본 컴포넌트를 변경하는 대신 임시 인스턴스를 사용하고 제거하는 규칙이 있다.

“이미지에서 컴포넌트 구조 추측”과 달리 실제 노드·변수·속성 정보를 출발점으로 사용한다. 그래도 Figma에 기록되지 않은 비즈니스 의도를 얻는 것은 아니다.

### 4.3 해석: 분야별 분리

| 해석 단계 | 책임 |
|---|---|
| extract-api | 속성·하위 컴포넌트·표준 용어 사전 |
| extract-structure | 크기·간격·variant·구조 |
| extract-color | 요소별 토큰·상태·색상 구조 |
| extract-voice | 초점 순서·VoiceOver·TalkBack·ARIA |

API 단계가 먼저 사전을 만들고 나머지 분야가 그 용어를 공유한다. 분야별 결과는 별도 캐시에 남는다. 출력이 잘못됐을 때 최종 문장만 고치지 않고 입력 추출과 분야별 결과를 추적할 수 있다.

### 4.4 결과 충돌을 네 종류로 처리

공개 스킬은 분야별 결과가 다를 때 자유롭게 타협하지 않도록 분류한다.

| 종류 | 처리 |
|---|---|
| 용어 차이 | 이름을 맞추고 변경 기록 |
| 커버리지 누락 | 해당 분야를 제한적으로 재실행 |
| 증거가 있는 추가 값 | 정상 추가로 기록 |
| 의미 충돌 | 높은 중요도의 미해결 항목으로 노출 |

재실행은 분야별 최대 1회이며 순차 처리한다. 유형에 맞지 않는 불일치도 미해결로 남긴다. “AI끼리 합의했으니 정답”이라는 처리가 아니다.

### 4.5 무결성 검사

공개 스킬에는 다음 검사가 포함된다.

- 분야 간 variant 축이 일치하는가?
- 누락된 근거가 Known gaps에 실제로 표시되는가?
- API 사전과 실제 관측값의 불일치가 과도하지 않은가?
- 요소 수와 색상 확장 배열 길이가 일치하는가?
- 구조의 앵커 nodeId가 해결됐는가?
- 필요한 캐시 파일이 존재하는가?

실패하면 렌더링을 중단하도록 규정한다. 단, 스킬의 지시문에 검사가 적혀 있다는 것과 모든 경로에서 자동 테스트로 보장된다는 것은 다르다. 본 조사에서는 실행 검증을 하지 않았다.

### 4.6 산출물과 Figma 출력

```mermaid
flowchart TD
    A["Figma 컴포넌트"] --> B["Extract 플러그인"]
    B --> C["_base.json"]
    C --> D["API 사전과 분야별 해석"]
    D --> E["충돌 정리·무결성 검사"]
    E --> F["정규 JSON 계약"]
    F --> G["Markdown 가이드"]
    G --> H["Figma 명세 프레임"]
```

JSON은 기계용 기준이며 Markdown은 구현자가 읽는 가이드다. Figma 출력 스킬은 Markdown과 렌더 메타데이터를 사용한다. 일부 제한된 live read를 제외하고 전체 Figma 트리를 다시 추출하지 않도록 되어 있다.

Motion은 별도 After Effects 데이터 경로이므로 위 컴포넌트 경로에 포함되지 않는다.

### 4.7 하위 컴포넌트 폭증 방지

상위 컴포넌트 안에 있는 모든 하위 요소에 대해 자동으로 문서를 재귀 생성하지 않는다. 구성 요소와 참조 요소를 구분하고 선택적 후속 실행 목록을 만든다. 문서 생성 범위를 무한 확장하지 않는 장치다.

### 4.8 복구·유지

중간 결과를 보존해 실패한 해석 단계만 다시 실행할 수 있다. 최종 계약·가이드는 버전 관리 대상으로 두고 일시 캐시는 커밋하지 않는다. 원본 스킬과 설치용 생성 파일도 구분한다. [S3,S4]

**작성자 분석:** 원희의 full spec 문제와 연결되는 부분은 JSON의 존재가 아니라, 원자료·해석·충돌·출력을 구분한 점이다. 단, 이렇게 정교한 파이프라인은 운영 비용도 크므로 현재 단순 스킬에 전부 이식할 이유는 없다.

## 5. 영상으로 찾아볼 실행 지점

[Deep Dive into Uber’s Design Systems](https://www.youtube.com/watch?v=-z9JX8Lz5lI)는 2025년 Base 명세 작성 배경 자료다. 공개 챕터:
- [18:52 명세 작성](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=1132s)
- [26:32 엔지니어용 문서](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=1592s)
- [34:45 변경 기록](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=2085s)
- [44:53 Dev Mode 주석](https://www.youtube.com/watch?v=-z9JX8Lz5lI&t=2693s)

영상 전체를 직접 검증하지 못했으므로 위 항목은 공개 챕터 안내다. **2026년 uSpec 파이프라인 시연으로 오인하면 안 된다.** [S5]

## 6. 결과·지속 운영·주의점

3월 공식 글은 세 플랫폼 접근성 명세를 2분 이내 생성하는 사례와 수동 문서 작성 기간 단축을 보고한다. 독립 재현 결과나 정확도 표본은 아니다. [S1]

9월 공개 코드의 계약·검증·렌더링 분리와 유지 지침은 일회성 발표 이후 후속 개발 근거다. 하지만 장기 내부 사용량·오류율·비용은 미확인이다.

**이전 조사 보완:** 3월 글만 보면 “후속 개발 미확인”이었으나 공개 저장소를 확인한 결과 9월까지의 변경이 확인됐다.

3월 글의 “로컬 실행이므로 데이터가 나가지 않는다”는 설명은 일반화할 수 없다. MCP 브리지가 로컬이어도 선택한 모델·에이전트의 추론 경로에 따라 데이터 전송 여부가 달라진다. 도입 때 별도로 확인해야 한다.


## 코드로 따라가기: 관측값·해석·충돌을 분리한다

> **교육용 재구성 코드이며 uSpec 실제 JSON 스키마/함수가 아니다.** [S2–S4]의 개념을 축소했다. 실제 공개 코드 경로는 출처에 있다. AI 해석 결과는 fixture로 넣었으며 Figma·LLM을 호출하지 않는다.

### 1. 원자료와 분야별 해석을 따로 둔다

```js
const base = {
  component: 'ReasoningNudge', nodeId: '120:45',
  variants: [
    { nodeId: '120:46', state: 'rest', token: 'text.primary' },
    { nodeId: '120:47', state: 'disabled', token: 'text.disabled' },
  ],
};
// API 단계에서 만들었다고 가정한 공통 어휘
const api = { states: ['rest', 'disabled'] };
// 분야별 AI 해석 결과를 미리 적어 둔 fixture
const structure = { states: ['rest', 'disabled'], gap: 8 };
const colors = { default: 'text.primary', disabled: 'text.secondary' };
// 사람이 승인한 동의어 규칙이라는 가정
const aliases = { default: 'rest' };

function reconcile(base, api, structure, colors) {
  const changes = [], gaps = [];
  const normalized = Object.fromEntries(Object.entries(colors).map(([s, v]) => {
    const name = aliases[s] ?? s;
    if (name !== s) changes.push({ from: s, to: name });
    return [name, v];
  }));
  for (const variant of base.variants) {
    const state = variant.state;
    if (!api.states.includes(state) || !structure.states.includes(state)) {
      gaps.push({ kind: 'coverage', state, nodeId: variant.nodeId });
    }
    if (normalized[state] === undefined) {
      gaps.push({ kind: 'coverage', field: 'color', state });
    } else if (normalized[state] !== variant.token) {
      gaps.push({ kind: 'semantic-conflict', state, nodeId: variant.nodeId,
        observed: variant.token, interpreted: normalized[state] });
    }
  }
  return { component: base.component, changes, knownGaps: gaps,
    status: gaps.length ? 'needs-review' : 'ready' };
}
const contract = reconcile(base, api, structure, colors);
console.log(JSON.stringify(contract, null, 2));
if (contract.status !== 'ready') console.log('명세 출력 중단: 미해결 항목 확인');
```

### 2. Node.js 실행 결과

```json
{
  "component": "ReasoningNudge",
  "changes": [{ "from": "default", "to": "rest" }],
  "knownGaps": [{
    "kind": "semantic-conflict",
    "state": "disabled",
    "nodeId": "120:47",
    "observed": "text.disabled",
    "interpreted": "text.secondary"
  }],
  "status": "needs-review"
}
```

- default/rest는 승인한 동의어 규칙으로 이름을 맞추고 기록한다.
- disabled의 두 토큰은 의미가 다르므로 다수결로 하나를 고르지 않는다. nodeId로 돌아가 확인한다.
- 이 데모는 gap 하나라도 있으면 중단하는 단순 정책이다. 실제 uSpec의 분류·임계값·재시도 전체를 재현한 것이 아니다.
- 접근성·캐시·리트라이·추가 variant 탐지·렌더링은 생략했다. 이 작은 검사만으로 완전성을 보장하지 않는다.

### 3. 검토 후 만들어질 가이드 예

원자료가 맞고 색상 해석이 틀렸다고 확인한 뒤 수정하면 다음 가이드를 만들 수 있다. 이것은 실제 uSpec 출력이 아닌 설명용이다.

```md
# ReasoningNudge
- 상태: rest / disabled
- 간격: 8
- rest 텍스트: text.primary
- disabled 텍스트: text.disabled
- 근거: Figma node 120:46, 120:47
- 미확인: 어떤 추천 유형에서 보여야 하는가?
```

마지막 줄이 핵심이다. Figma variant를 정확히 읽어도 **다섯 추천 유형 모두에 적용할지, 특정 XPC에서는 제외할지**는 알 수 없다. PRD·호출 코드·실험 설정 등 다른 근거가 필요하다.

원희의 full spec에 적용한다면 거대한 JSON 자체보다 각 값의 **관측 / 해석 / 미해결**을 구분하는 데 의미가 있다. 현재 단순 스킬에는 근거 링크와 미해결 표시만 먼저 가져올 수도 있다.

## 출처
- S1: [Uber 공식 글, 2026-03-11](https://www.uber.com/us/en/blog/automate-design-specs/)
- S2: [README — 조사 기준 커밋](https://github.com/redongreen/uSpec/blob/1e25e9b8bc2e694689ba0489594f38807a341f14/README.md)
- S3: [implementation.md](https://github.com/redongreen/uSpec/blob/1e25e9b8bc2e694689ba0489594f38807a341f14/implementation.md)
- S4: [create-component-md/SKILL.md](https://github.com/redongreen/uSpec/blob/1e25e9b8bc2e694689ba0489594f38807a341f14/skills/create-component-md/SKILL.md)
- S5: [공개 영상 챕터](https://designsystems.media/video/deep-dive-into-ubers-design-systems/)
- [공개 유지 지침](https://github.com/redongreen/uSpec/blob/1e25e9b8bc2e694689ba0489594f38807a341f14/maintaining.md)
