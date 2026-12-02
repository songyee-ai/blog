---
layout: post
category: glossary
title: "interrupt"
date: 2026-11-09 +0900
term: "interrupt"
term_en: "Interrupt"
group: "개발환경"
oneliner: "LangGraph 노드 안에서 부르면 그 자리에서 실행을 멈추고 사람에게 보일 내용을 내보내는 함수. 답은 Command(resume=…)로 넣어 이어 간다"
lesson: 36
tags: [개발환경, interrupt, resume, LangGraph, HITL, 체크포인터]
summary: "LangGraph 노드 안에서 부르면 그 자리에서 실행을 멈추고 사람에게 보일 내용을 내보내는 함수. 답은 Command(resume=…)로 넣어 이어 간다"
related: ["HITL", "체크포인터", "게이트", "이관", "LangGraph", "개입률"]
---

## 한 줄 정의

> LangGraph 노드 안에서 부르면 그 자리에서 실행을 멈추고 사람에게 보일 내용을 내보내는 함수. 답은 Command(resume=…)로 넣어 이어 간다

---

## 1. 비유로 이해하기

수학 숙제를 하다가 7번에서 막혔다. 쪽지에 "7번, 이 식이 맞나요?"라고 적어 선생님 책상에 올려 두고 공책을 덮는다. 다음 날 선생님의 답 쪽지가 돌아오면 공책을 펴고 **7번 문제를 처음부터 다시 읽은 다음** 답을 보며 마저 푼다. 1번부터 6번까지는 다시 하지 않는다. 어제 7번을 반쯤 풀어 둔 줄은 기억나지 않으니, 7번만큼은 문제를 다시 읽는 데서 시작한다.

{% include figure.html src="/assets/images/term-interrupt/side-effect-split.svg" alt="두 가지 짜임을 비교한다. 왼쪽 나쁜 짜임에서는 review 단계 하나 안에 검토 중 알림 보내기와 interrupt가 함께 있다. 재개하면 review가 첫 줄부터 다시 돌아 알림이 두 번 나간다. 오른쪽 좋은 짜임에서는 notify 단계가 알림을 보내고 끝나며, 다음 review 단계에는 interrupt만 있다. 재개하면 review만 다시 돌아 알림은 한 번만 나간다" caption="그림 1. 멈춘 단계는 처음부터 다시 돈다 — 바깥으로 나가는 동작은 앞 단계로 뺀다" %}

그래서 실제로는, **`interrupt`는 {% include term.html name="LangGraph" %} 노드 안에서 부르면 그래프 실행을 그 자리에서 멈추고, 넘긴 내용(쪽지)을 호출한 쪽에 돌려주는 함수**다. 사람이 답하면 `Command(resume=답)`으로 같은 thread_id에 넣는다. 그러면 멈췄던 노드가 첫 줄부터 다시 실행되고, 이번에는 `interrupt(...)`가 멈추지 않고 그 답을 돌려준다.

---

## 2. 왜 필요한가

### 프로그램을 붙잡지 않고 몇 시간이라도 기다린다

파이썬의 `input()`도 사람의 답을 기다리지만, 답이 올 때까지 프로그램이 그 줄에 붙잡혀 있다. `interrupt`는 실행을 **끝내고 돌아온다.** 지금까지의 상태는 {% include term.html name="체크포인터" %}에 남겨 두니, 담당자가 회의를 마치고 와서 답해도 그때 이어 가면 된다. 그래서 체크포인터 없이는 쓸 수 없다.

```python
from langgraph.types import interrupt, Command

def review(state):
    answer = interrupt({                                   # ← 여기서 멈추고 이 내용을 내보낸다
        "요청": state["req"]["text"],
        "통과시키면": f'{state["req"]["amount"]:,}원이 계좌로 나갑니다',
    })
    return {"decision": answer}                            # 재개하면 answer에 사람의 답이 들어온다

result = app.invoke({"req": R3}, config)                   # ① 멈춤. result["__interrupt__"]에 위 내용
result = app.invoke(Command(resume="approve"), config)     # ② 같은 config로 답을 넣어 이어 간다
```

### interrupt에 담은 것이 곧 승인 화면이다

멈출 때 내보낸 내용이 담당자가 보는 전부다. 36회차 자료는 "승인하시겠습니까?"만 있는 화면과, 요청 원문·금액·판정 근거·멈춘 이유·통과시키면 일어날 일을 다 보여 주는 화면을 견줬다. 무엇을 담을지가 사람이 10초 안에 판단할 수 있느냐를 가른다.

### 멈춘 노드는 처음부터 다시 돈다 — 알림이 두 번 나가는 함정

체크포인트에는 노드 안의 몇 번째 줄인지가 아니라 다음에 실행할 **노드 이름**만 적힌다. 그래서 이어 갈 때 `interrupt`가 있던 노드를 첫 줄부터 다시 실행한다. 만약 `interrupt` 앞에 "고객님 요청을 검토 중입니다" 문자 보내기를 넣어 두었다면, 멈출 때 한 번, 이어 갈 때 또 한 번 나가서 고객이 같은 문자를 두 번 받는다.

해결은 **바깥으로 나가는 동작(문자, 메일, 기록 쓰기)을 멈추는 노드 앞의 별도 노드로 빼는 것**이다. 아래는 이 원칙을 코드로 옮겨 본 예다(자료의 코드가 아니다).

```python
def notify(state):                  # 알림만 보내고 끝나는 단계 → 끝나면 체크포인트가 남는다
    send_sms("요청을 검토 중입니다")
    return {}

def review(state):                  # 묻기만 하는 단계 → 재개 때 이 단계만 다시 돈다
    answer = interrupt({...})
    return {"decision": answer}

# START → notify → review → (execute 또는 drop)
```

`notify`는 이미 끝나서 체크포인트가 남았으니, 재개할 때 다시 도는 것은 `review`뿐이다.

---

## 3. 어디서 만났나

**36회차**에서 환불 집행을 예로 만났다. 31만 원짜리 요청 R3을 넣으면 `review` 노드의 `interrupt`에서 멈추고, 담당자의 답을 `Command(resume=...)`로 넣어 이어 가는 셀이었다. 자료 코드는 답이 `"approve"`이면 `execute`(환불 집행)로, 그 밖의 답이면 `drop`(반려)으로 갈랐다. 자료에 실린 코드의 `ANSWER` 값은 `"approve"`인데, 바로 아래 해석 문단은 reject를 넣어 반려로 간 경우를 설명한다. 코드대로라면 집행으로 간다. 셀은 LMS에서 실행했다고 기억하지만 확실하지 않고 출력은 남아 있지 않아서, 어느 쪽으로 돌렸는지는 적지 않는다.

같은 날 자료는 응답을 승인·반려 둘이 아니라 **승인, 수정 후 승인, 반려, 다시 판정** 네 가지로 두라고 했다. 네 가지 답을 `resume`으로 어떻게 넘길지는 자료에 나오지 않는다. 36회차 과제에서는 응답 종류를 담은 값으로 갈랐다.

[36회차 — 위험한 건만 사람에게]({{ site.baseurl }}/2026/11/09/pause-for-human-approval/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| interrupt | {% include term.html name="HITL" %} | HITL은 "되돌리기 어려운 일 앞에 사람의 허락을 둔다"는 **설계 생각**이다. interrupt는 그 생각을 LangGraph에서 **코드로 구현하는 함수**다. 층이 다르다 |
| interrupt | {% include term.html name="게이트" %} | 게이트는 통과시켜도 되는지 **판단하는 검사**다(예: 3만 원 초과인가). interrupt는 판단 결과 멈추기로 했을 때 **실제로 멈추는 동작**이다. 게이트가 "멈춰야 해"를 정하고 interrupt가 멈춘다 |
| interrupt | {% include term.html name="이관" %} | 이관은 건을 **사람에게 넘기고** 에이전트는 손을 뗀다. interrupt는 사람의 답을 **받아 와서** 에이전트가 멈춘 자리부터 **이어서 처리한다** |
| interrupt | 파이썬 `input()` | `input()`은 프로그램이 그 줄에서 **붙잡힌 채** 기다린다. interrupt는 실행을 **끝내고** 상태를 체크포인터에 남겨, 나중에 다른 실행에서 이어 간다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "재개하면 interrupt 다음 줄부터 이어진다"**

아니다. 멈췄던 노드를 첫 줄부터 다시 실행한다. 다만 이번에는 `interrupt(...)`가 멈추지 않고 사람의 답을 돌려준다. 그래서 `interrupt` 앞에 둔 코드는 두 번 실행된다고 생각하고 짜야 한다.

**ㄴ. "알림은 묻는 노드 안에서, 묻기 직전에 보내면 자연스럽다"**

흐름으로는 자연스러워 보이지만 위 재실행 때문에 알림이 두 번 나간다. 사람에게 묻는 노드 안에는 묻기 전에 바깥으로 나가는 동작을 두지 않고, 알림은 앞 노드로 뺀다.

**ㄷ. "interrupt만 부르면 멈춘다"**

그래프를 체크포인터와 함께 만들어야 한다. 멈춘 상태를 남길 곳이 없으면 이어 갈 근거가 없다. 그리고 이어 갈 때는 멈출 때와 **같은 thread_id**를 넣어야 그 건이 이어진다. 새 thread_id를 넣으면 빈 기록에서 새로 시작한다.

---

## 6. 관련 용어

{% include term.html name="HITL" %} · {% include term.html name="체크포인터" %} · {% include term.html name="게이트" %} · {% include term.html name="이관" %} · {% include term.html name="LangGraph" %} · {% include term.html name="개입률" %}
