# Atlassian — 디자인 지식·AI 프로토타이핑 운영
[목록으로](../README.md) · 조사일 2026-12-14

## 1. 해결하려던 문제

디자인 문서·Figma·코드 패키지에 지식이 흩어져 AI가 잘못된 import·토큰·아이콘을 생성했다. 단순히 프롬프트를 더 길게 주는 것으로 해결되지 않았다. [T1,T2]

## 2. 가설

**가설 재구성:** 기존 UI 기반을 코드 템플릿으로 제공하고, 디자인 지식은 코드와 함께 구조화하여 필요한 만큼 검색하게 하면 자유 생성의 오류와 중복 유지 비용을 줄일 수 있다.

## 3. 실행 내용: 2025년 프로토타이핑 기반

2025-11-26 공식 글은 실제 시행착오를 공개한다. [T1]

| 문제 | 대응 |
|---|---|
| 패키지와 AI 도구의 호환성 | 컴포넌트 패키지 수정 |
| 전용 스타일 컴파일러 지원 부족 | 프로토타입에 컴포넌트 CSS 포함 |
| 잘못된 import 생성 | 미리 작성한 코드 템플릿과 지침 결합 |
| 여러 지침 파일을 제대로 읽지 않음 | 단일 guidelines 문서 사용 |
| 로고 변경 요청이 내비게이션 재작성으로 번짐 | 선택값을 JSON 설정으로 분리 |

Fast·Full 템플릿에 내비게이션·관련 flag·테마 전환을 묶었다. 복잡한 컴포넌트는 템플릿에서 처리하거나 범위에서 제외했다. 핵심은 “AI가 무엇이든 알아서 만든다”가 아니라 **실수하기 쉬운 공통 구현을 먼저 제공했다**는 것이다.

### 원희 사례와의 연결 — 작성자 분석

추천 패널 다섯 유형이 이미 공통 구조를 갖고 있다면 대표 디자인의 변경을 적용할 위치를 공통 API로 제공할 수 있다. 그러나 구조가 다르면 먼저 정리 비용이 든다. Atlassian 사례도 템플릿 기반이 없는 조직에 무료로 이식할 수 있는 방법은 아니다.

특히 “로고만 바꿔달랬는데 관련 없는 코드를 다시 작성한다”는 문제는 to-be 전체를 보고 페이지를 재작성하는 문제와 닮았다. JSON 설정의 장점은 작성 의도를 실행 코드에 전달하는 통로를 제한한다는 데 있다. 이를 모든 자유로운 디자인 변경에 적용할 수 있는지는 별도 검증이 필요하다.

## 4. 실행 내용: 구조화 지식으로 전환

2026년 공개 구조는 컴포넌트·토큰·접근성·예제 등을 TypeScript 스키마로 코드 옆에 둔다. AI 스킬이 변경된 내용을 갱신하고 평가·코드 상태 검사를 실행한다. 같은 원본에서 MCP·스킬·문서 형태를 제공한다. [T2]

```mermaid
flowchart TD
    A["코드 옆 구조화 지식"] --> B["공유 검색·조회 로직"]
    B --> C["MCP"]
    B --> D["CLI"]
    A --> E["스킬·문서 생성"]
```

이 도식은 공개 설명을 바탕으로 재구성한 것이다. 비공개 내부 아키텍처 도면이 아니다.

### 2026년 CLI 구현에서 확인한 구체적 선택

같은 검색 handler를 MCP와 CLI가 공유한다. 초기 CLI를 만든 뒤 실제 작업으로 약 한 달 더 개선했다. 매 호출 npx 기동 비용을 줄이기 위해 사내 atlas CLI에 넣고, batch 조회와 더 풍부한 검색어를 추가했다. 스킬도 도구 선택 경로에 맞춰 변경했다. [T3]

공개 사용 예:

```bash
npx @atlaskit/ads-cli search button --json
```

사내 명령과 공개 명령은 배포 환경이 다르므로 동일한 성능을 기대하면 안 된다.

### 평가 설계

동일 에이전트·모델·문제에서 지식 조회 경로만 바꾸고 성공률·시간·토큰·호출 수·전체 실행 기록을 비교했다. 결과 숫자뿐 아니라 실제로 의도한 도구를 사용했는지도 살폈다. [T3]

**작성자 분석:** 이는 “같은 프롬프트를 여러 번 실행해 비슷한 결과가 나왔다”와 다른 검증이다. 재현성 외에 별도 기준으로 정확도·비용을 비교한다. 원희가 스코프 트리와 자유 탐색을 비교할 때 참고할 수 있다.

## 5. 결과·지속 운영

2020년 문서 통합부터 2025년 AI 템플릿, 2026년 구조화·CLI 후속 개선까지 연결된 공개 기록이 있다. [T0–T4]

2026년 자체 평가에서 MCP+구조화 지식은 도입 전 대비 작업 시간 34% 감소, 코드 정확도 4.9% 개선을 보고했다. 특정 질의 최대 52% 개선과 전체 코드 정확도는 다른 지표다. 독립 재현·표본 상세가 충분하지 않아 우리 조직의 예상 효과로 대입하지 않는다. [T2]

**이전 조사 보완:** AI 운영 시작을 2026년으로만 설명하면 부족하다. 2025년 11월에 템플릿·AI 활용 실행 기록이 이미 있다. 다만 템플릿 배포, 지식 구조화, AI 자동 갱신 각각의 시작 시점과 효과는 별도로 봐야 한다.

## 6. 영상·시각 자료

[T1] 본문에 템플릿 walkthrough와 내비게이션 설정 예시가 있다. YouTube 검색에서 직접적인 ADS 구조화 파이프라인의 구현 시연을 확보하지 못했다. 다른 회사 시스템을 분석하는 Farid Sabitov 영상은 ADS 내부 구현의 근거로 사용하지 않았다.

[공식 글의 템플릿·JSON 설정·계층도 보기](https://www.atlassian.com/blog/how-we-build/turning-handoffs-into-handshakes-integrating-design-systems-for-ai-prototyping-at-scale)

원문 도표를 읽을 때 볼 항목:
- 공통 템플릿과 제품별 템플릿의 경계
- AI가 수정하는 설정과 고정된 구현의 경계
- 디자인 지식 원본과 배포 결과물의 관계

## 7. 남은 불확실성

- 내부 전체 스키마와 배포 파이프라인은 완전히 공개되지 않았다.
- 실험별 배포 화면과 원본 Figma를 자동 연결하는 시스템이라는 근거는 없다.
- AI 문서 갱신의 승인 정책·오류율·유지 인력은 확인되지 않았다.
- 구조화 지식이 코드와 함께 있다는 사실만으로 실제 제품 정책까지 항상 최신이라고 보장되지는 않는다.

## 출처

- T0: [ADS 문서 통합, 2020-08-11](https://community.developer.atlassian.com/t/our-new-home-for-atlassian-design-system/40698)
- T1: [Turning Handoffs into Handshakes, 2025-11-26](https://www.atlassian.com/blog/how-we-build/turning-handoffs-into-handshakes-integrating-design-systems-for-ai-prototyping-at-scale)
- T2: [Teaching AI to speak our design language, 2026-06-02](https://www.atlassian.com/blog/ai-at-work/teaching-ai-to-speak-our-design-language)
- T3: [Giving AI agents design system context from the terminal, 2026-09-16](https://www.atlassian.com/blog/ai-at-work/giving-ai-agents-design-system-context-from-the-terminal-what-we-learned-building-a-cli)
- T4: [현재 AI 사용 지침](https://atlassian.design/get-started/with-ai)
