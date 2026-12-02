---
layout: post
category: glossary
title: "체크포인터"
date: 2026-11-09 +0900
term: "체크포인터"
term_en: "Checkpointer"
group: "개발환경"
oneliner: "그래프가 단계 하나를 마칠 때마다 그때의 값과 다음에 할 단계를 기록해 두는 부품. 기록은 thread_id라는 이름표별로 따로 쌓인다"
lesson: 36
tags: [개발환경, 체크포인터, LangGraph, thread_id, InMemorySaver, SqliteSaver]
summary: "그래프가 단계 하나를 마칠 때마다 그때의 값과 다음에 할 단계를 기록해 두는 부품. 기록은 thread_id라는 이름표별로 따로 쌓인다"
related: ["interrupt", "State", "LangGraph", "SQLite", "세션", "HITL"]
---

## 한 줄 정의

> 그래프가 단계 하나를 마칠 때마다 그때의 값과 다음에 할 단계를 기록해 두는 부품. 기록은 thread_id라는 이름표별로 따로 쌓인다

---

## 1. 비유로 이해하기

친구들과 보드게임을 하다가 저녁을 먹으러 가야 한다. 판을 치우기 전에 공책에 적어 둔다. "말 위치: 지우 12칸, 민호 9칸. 다음 차례: 민호." 밥을 먹고 와서 공책을 보면 처음부터 다시 하지 않고 민호 차례부터 이어 갈 수 있다.

옆 책상에서 다른 친구들이 다른 판을 하고 있다면 공책 쪽마다 **판 이름**을 적는다. "1번 판", "2번 판". 이름이 다르니 두 판의 기록이 섞이지 않는다.

{% include figure.html src="/assets/images/term-checkpointer/save-per-step.svg" alt="thread_id가 R3-확인인 줄 하나에 시작, review, execute, 끝이 놓여 있다. review에서 멈춘 직후의 기록에는 저장된 값 req, 다음 단계 review, 체크포인트 2개가 적혀 있다. 재개해서 끝난 뒤의 기록에는 저장된 값 req, decision, paid, 다음 단계 빈 값, 체크포인트 4개가 적혀 있다. 아래에는 다른 thread_id인 R4의 기록은 따로 쌓인다는 줄이 있다" caption="그림 1. 단계마다 기록하고, 이름표(thread_id)별로 따로 쌓는다 (값은 36회차 자료의 해석 문단 기준)" %}

그래서 실제로는, **체크포인터는 {% include term.html name="LangGraph" %} 그래프가 단계(노드)를 하나 끝낼 때마다 그 시점의 {% include term.html name="State" %} 값과 다음에 실행할 단계 이름을 저장하는 부품**이다. 저장된 한 건을 **체크포인트**(공책 한 줄)라 하고, 기록 묶음을 가르는 이름표를 **thread_id**(판 이름)라고 한다.

---

## 2. 왜 필요한가

### 멈췄다가 이어 가려면 근거가 남아 있어야 한다

{% include term.html name="interrupt" %}로 그래프를 멈추면 프로그램 입장에서는 실행이 한 번 끝나고 돌아온 것이다. 나중에 사람의 답을 넣어 이어 가려면 "지금까지 어떤 값이 있었고, 다음은 어느 단계인가"를 어딘가에서 꺼내야 한다. 그 어딘가가 체크포인터다. 그래서 체크포인터 없이는 interrupt를 쓸 수 없고, 그래프를 만들 때 함께 붙인다.

```python
from langgraph.checkpoint.memory import InMemorySaver

app = g.compile(checkpointer=InMemorySaver())        # 기록할 곳을 붙인다
config = {"configurable": {"thread_id": "R3"}}       # 이 요청의 이름표
app.invoke({"req": R3}, config)                      # R3의 공책에 기록이 쌓인다
```

### thread_id — 같은 이름표면 이어지고, 새 이름표면 새로 시작한다

thread_id는 기록 묶음을 고르는 열쇠다. 같은 thread_id로 부르면 그 묶음의 가장 최근 체크포인트에서 이어 가고, 처음 보는 thread_id로 부르면 빈 기록에서 시작한다. 환불 요청 R3과 R4가 동시에 사람의 답을 기다려도 이름표가 달라 섞이지 않는다. 32회차 고객 응대 에이전트도 같은 thread_id로 앞 턴을 이어받았다.

### 기록을 어디에 두느냐가 "얼마나 오래 기다릴 수 있나"를 정한다

| 체크포인터 | 기록을 두는 곳 | 프로그램을 껐다 켜면 |
| --- | --- | --- |
| `InMemorySaver` | 메모리 | 사라진다 |
| `SqliteSaver` | {% include term.html name="SQLite" %} 파일 하나 | 남는다 |
| `PostgresSaver` | PostgreSQL 데이터베이스 | 남고, 여러 서버가 같이 쓸 수 있다 |

사람의 승인은 몇 초가 아니라 몇 시간, 하루가 걸릴 수 있다. 그 사이 앱을 다시 켜면 메모리 기록은 날아가고 기다리던 건도 함께 사라진다. 실습은 `InMemorySaver`로 충분했지만, 실제로 사람을 기다리는 서비스라면 파일이나 데이터베이스 쪽을 고른다.

---

## 3. 어디서 만났나

**30회차** State 글에서 "State를 저장해 이어 가는 방법은 이번 수업에서 다루지 않았다"고 적어 두었다. 그 빈칸을 채우는 것이 체크포인터다.

**32회차**에서 처음 스쳤다. 고객 응대 에이전트의 여러 턴 대화를 체크포인터로 이었고, 같은 `thread_id`로 부르면 앞 턴에 물은 상품을 이어받는지 확인하는 셀이었다. 32회차 리뷰에는 이 내용을 한 문단으로만 적었다.

**36회차**에서 정식으로 다뤘다. 31만 원짜리 환불 요청 R3을 새 thread_id(`R3-확인`)로 멈춰 세운 뒤 `get_state`와 `get_state_history`로 기록을 꺼내 보는 셀이 있었다. 셀은 LMS에서 실행했다고 기억하지만 확실하지 않고, 출력은 남아 있지 않다. 자료의 해석 문단에 따르면 멈춘 직후에는 저장된 값이 `req` 하나, 다음 단계는 `('review',)`, 체크포인트는 2개였다. 답을 넣어 끝까지 돈 뒤에는 `decision`과 `paid`가 더해지고, 다음 단계는 빈 값 `()`, 체크포인트는 4개였다. 다음 단계가 비어 있으면 끝난 건이라, 승인 대기 목록은 이 값이 남아 있는 건만 골라 만들면 된다.

36회차 과제에서 `SqliteSaver`로 앱을 다시 켠 뒤 대기 11건을 되살린 기록은 [작업물 글]({{ site.baseurl }}/2026/11/09/smart-product-publisher/)에 있다.

[30회차 — 길은 내가 그린다]({{ site.baseurl }}/2026/10/27/langgraph-five-patterns/) · [32회차 — 모르면 넘기고, 숫자는 출처를 댄다]({{ site.baseurl }}/2026/10/30/route-ground-guard/) · [36회차 — 위험한 건만 사람에게]({{ site.baseurl }}/2026/11/09/pause-for-human-approval/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| 체크포인터 | {% include term.html name="State" %} | State는 그래프가 도는 동안 노드들이 함께 쓰는 **데이터 자체**다. 체크포인터는 그 State를 단계마다 **사진 찍어 보관하는 부품**이다. State만 있으면 실행이 끝날 때 함께 사라진다 |
| 체크포인터 | {% include term.html name="SQLite" %} | SQLite는 파일 하나짜리 **데이터베이스**다. `SqliteSaver`는 체크포인트를 SQLite 파일에 적는 **체크포인터의 한 종류**다. 기록을 담는 그릇과 기록하는 사람의 차이다 |
| thread_id | {% include term.html name="세션" %} ID | 둘 다 "어느 묶음을 이어 갈지" 고르는 이름표다. 세션 ID는 대화 도구의 대화 단위를, thread_id는 LangGraph 체크포인터의 기록 묶음을 가른다 |
| 체크포인트 | 체크포인터 | 체크포인트는 기록 **한 건**(공책 한 줄)이고, 체크포인터는 그 기록을 **쓰고 꺼내는 부품**(공책과 연필)이다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "멈출 때만 저장한다"**

아니다. 단계 하나를 마칠 때마다 저장한다. 그래서 자료의 해석으로는 멈춘 직후에 벌써 체크포인트가 2개였고, review와 execute가 끝나면서 하나씩 늘어 4개가 됐다.

**ㄴ. "함수 몇 번째 줄까지 했는지도 기억한다"**

체크포인트에 적히는 것은 **다음에 실행할 단계의 이름**까지다. 함수 안의 중간 위치는 저장되지 않는다. 그래서 interrupt로 멈춘 단계는 이어 갈 때 그 단계의 첫 줄부터 다시 실행된다. 이 때문에 생기는 함정은 {% include term.html name="interrupt" %} 글에 적었다.

**ㄷ. "체크포인터만 붙이면 앱을 껐다 켜도 기다리던 건이 남는다"**

`InMemorySaver`는 메모리에만 적는다. 실습에서는 충분했지만 프로그램을 다시 켜면 기록이 모두 사라진다. 껐다 켜도 남아야 하면 `SqliteSaver`나 `PostgresSaver`를 쓴다.

---

## 6. 관련 용어

{% include term.html name="interrupt" %} · {% include term.html name="State" %} · {% include term.html name="LangGraph" %} · {% include term.html name="SQLite" %} · {% include term.html name="세션" %} · {% include term.html name="HITL" %}
