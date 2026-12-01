---
layout: post
category: glossary
title: "State"
date: 2026-10-27 +0900
term: "State"
term_en: "State"
group: "개발환경"
oneliner: "그래프가 도는 동안 노드들이 함께 읽고 쓰는 공용 데이터. 노드는 바꾼 칸만 돌려주고 나머지는 그대로 남는다"
lesson: 30
tags: [개발환경, State, 상태, LangGraph, 부분업데이트, TypedDict]
summary: "그래프가 도는 동안 노드들이 함께 읽고 쓰는 공용 데이터. 노드는 바꾼 칸만 돌려주고 나머지는 그대로 남는다"
related: ["LangGraph", "리듀서", "세션", "스키마"]
---

## 한 줄 정의

> 그래프가 도는 동안 노드들이 함께 읽고 쓰는 공용 데이터. 노드는 바꾼 칸만 돌려주고 나머지는 그대로 남는다

---

## 1. 비유로 이해하기

교실 뒤 게시판에 '오늘의 당번표'가 붙어 있다. 칸은 네 개다. 날씨, 출석 인원, 급식 메뉴, 특이 사항. 아침 당번은 날씨와 출석 칸을 채운다. 점심 당번은 급식 칸만 채운다. 점심 당번이 날씨 칸을 지우지 않는 한, 아침에 쓴 날씨는 하루 종일 남아 있다. 누가 오든 게시판 하나를 보고, 자기 칸만 고친다.

{% include figure.html src="/assets/images/term-state/state-board.svg" alt="State 칸 네 개(raw, cleaned, length, log)가 노드 세 개를 지나며 바뀌는 표. 노드가 돌려준 칸만 색이 바뀌고, 돌려주지 않은 칸은 앞 값을 그대로 유지한다" caption="그림 1. 노드는 자기 칸만 고쳐 쓰고, 돌려주지 않은 칸은 그대로 남는다" %}

그래서 실제로는, **State는 이 게시판이고 노드는 당번이다.** LangGraph에서는 파이썬 `TypedDict`로 칸 이름과 종류를 선언한다.

```python
class NoteState(TypedDict):
    raw: str       # 받은 원본
    cleaned: str   # 정리한 글
    length: int    # 글자 수
    log: str       # 한 일 기록
```

---

## 2. 왜 필요한가

### 노드끼리 직접 주고받지 않아도 된다

노드 A의 결과를 노드 B에 넘기려고 함수 인자를 줄줄이 잇지 않는다. A는 게시판에 쓰고, B는 게시판에서 읽는다. 노드끼리 인자를 주고받지 않으니 노드마다 따로 만들고 따로 시험하기 쉽다. 단, 읽으려는 칸은 앞 노드가 먼저 채워 두어야 한다(아래 오해 ㄴ).

### 바꾼 칸만 돌려준다 — 부분 업데이트

```python
def clean_text(state: NoteState):
    return {"cleaned": " ".join(state["raw"].split()),
            "log": state["log"] + " → clean"}
```

이 노드는 `raw`와 `length`를 돌려주지 않는다. 그래도 `raw`는 사라지지 않는다. LangGraph가 돌려받은 딕셔너리를 **기존 State에 병합**하기 때문이다. 칸이 스무 개여도 노드는 자기 칸만 다루면 되니 따로 만들고 따로 시험하기 쉽다.

### 실행이 끝나면 State가 곧 결과다

`invoke()`에 넘긴 딕셔너리가 처음 State가 되고, `END`에 닿는 순간의 State 전체가 반환된다. 중간 단계의 산출물도 칸에 남아 있으니, 결과가 이상하면 `result["note"]`처럼 칸을 하나씩 꺼내 **어느 단계까지 멀쩡했는지** 볼 수 있다.

---

## 3. 어디서 만났나

**30회차**에서 {% include term.html name="LangGraph" %}의 세 재료(State·노드·엣지) 가운데 첫째로 배웠다. 첫 그래프에서 `measure` 노드가 `log`를 돌려주지 않게 바꾸면 기록이 `start → clean`에서 멈춘다는 실험으로 병합 규칙을 확인하는 내용이었다. 도구 루프에서는 대화 이력용으로 미리 만들어 둔 `MessagesState`를 썼다.

[30회차 — 길은 내가 그린다]({{ site.baseurl }}/2026/10/27/langgraph-five-patterns/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| State | {% include term.html name="세션" %} | 세션은 **대화나 작업을 이어 가기 위해 저장해 두는 단위**다. State는 **그래프 한 번 실행 안에서** 노드들이 공유하는 데이터다. 둘은 층이 다르다(State를 저장해 이어 가는 방법은 이번 수업에서 다루지 않았다) |
| State | 노드의 반환값 | 반환값은 **바꿀 칸만 담은 조각**이다. State는 그 조각들이 병합된 **전체**다 |
| State | 라우터 함수의 반환값 | 라우터는 State를 읽기만 하고 **다음에 갈 노드 이름**을 돌려준다. 그 값은 State에 병합되지 않는다 |
| State 선언 (`TypedDict`) | 실제 값 | 선언은 "이런 칸이 있다"는 **약속**일 뿐이다. 칸에 값이 들어 있다는 보장은 아니다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "돌려주지 않은 칸은 지워진다"**

반대다. 돌려주지 않은 칸은 **앞 값을 그대로 유지**한다. 그래서 칸을 비우고 싶으면 빈 값을 명시적으로 돌려줘야 한다. 수업 퀴즈에서 "None으로 초기화된다", "삭제된다"는 보기가 모두 오답이었다.

**ㄴ. "`TypedDict`에 선언했으니 그 칸은 언제든 읽을 수 있다"**

선언만으로는 값이 생기지 않는다. 글자 수를 세는 노드를 정리하는 노드보다 먼저 세우면, 아직 채워지지 않은 `cleaned` 칸을 읽으려다 `KeyError`가 난다. 칸을 읽는 노드는 그 칸을 채우는 노드 **뒤에** 와야 한다.

**ㄷ. "같은 칸에 두 노드가 동시에 써도 하나가 덮어쓰고 끝난다"**

LangGraph는 이때 하나를 마음대로 고르지 않고 `InvalidUpdateError`를 낸다. 같은 스텝에 여러 값이 올 칸에는 {% include term.html name="리듀서" %}로 합치는 규칙을 붙여야 한다.

---

## 6. 관련 용어

{% include term.html name="LangGraph" %} · {% include term.html name="리듀서" %} · {% include term.html name="세션" %} · {% include term.html name="스키마" %}
