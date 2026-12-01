---
layout: post
category: glossary
title: "GitHub Actions"
date: 2026-10-28 +0900
term: "GitHub Actions"
term_en: "GitHub Actions"
group: "Git"
oneliner: "저장소에 적어 둔 작업을 GitHub 서버가 대신 실행해 주는 기능. 커밋·버튼·정해진 시각 같은 신호에 맞춰 돈다"
lesson: 31
tags: [Git, GitHubActions, 자동화, cron, Secrets, 워크플로, 예약실행]
summary: "저장소에 적어 둔 작업을 GitHub 서버가 대신 실행해 주는 기능. 커밋·버튼·정해진 시각 같은 신호에 맞춰 돈다"
related: ["GitHub", "Git", "cron", "트리거", "웹훅"]
---

## 한 줄 정의

> 저장소에 적어 둔 작업을 GitHub 서버가 대신 실행해 주는 기능. 커밋·버튼·정해진 시각 같은 신호에 맞춰 돈다

---

## 1. 비유로 이해하기

여름방학에 가족 여행을 간다. 베란다 화분이 걱정이라 옆집 아저씨께 쪽지를 남긴다. "매일 아침 7시 반에 화분 세 개에 물을 주세요." 현관 열쇠는 쪽지에 적지 않고 봉투에 따로 넣어 드린다. 아저씨는 쪽지대로 매일 물을 준다. 다만 아저씨도 바쁜 날이 있어서, 어떤 날은 10시가 넘어서야 오신다. 물은 빠짐없이 주지만 시각은 쪽지와 다를 수 있다.

{% include figure.html src="/assets/images/term-github-actions/daily-run.svg" alt="하루 시간 막대 위에 세 가지 시각을 표시한 그림. cron에 적은 UTC 22:30이 한국 시각 07:30에 해당하고, 과제의 실제 예약 실행은 10:45와 11:07에 시작했다. 아래에는 한 번 실행될 때의 순서 — 빈 실행 환경 준비, 저장소 내려받기, Secrets를 환경변수로 넣고 실행, 끝나면 환경이 지워짐 — 가 있다" caption="그림 1. 적어 둔 시각은 UTC로 계산하고, 실제 시작은 늦어질 수 있다" %}

그래서 실제로는, **GitHub Actions는 저장소 안의 설정 파일(워크플로)에 적힌 작업을 GitHub가 빌려주는 컴퓨터에서 실행해 주는 기능**이다. 쪽지가 워크플로 파일, 봉투 속 열쇠가 Secrets, 옆집 아저씨가 GitHub 서버다. 내 노트북을 켜 두지 않아도 정해진 신호가 오면 작업이 돈다.

---

## 2. 왜 필요한가

### 내 컴퓨터를 켜 두지 않아도 된다

매일 아침 뉴스레터를 보내려면 누군가 매일 아침 프로그램을 실행해야 한다. 서버를 따로 빌려 운영하는 대신, 저장소에 `.github/workflows/` 폴더를 만들고 YAML 파일 하나를 넣으면 GitHub가 그 일을 맡는다. 수업은 노트북 셀을 파이썬 파일(`graph.py`, `run.py`)로 옮긴 뒤 워크플로 파일을 만들었다. 핵심만 줄이면 이런 모양이다.

{% raw %}
```yaml
on:
  schedule:
    - cron: "30 22 * * *"     # UTC 22:30 = 한국 07:30
  workflow_dispatch:           # Actions 탭에서 손으로도 돌린다

jobs:
  publish:
    runs-on: ubuntu-latest
    timeout-minutes: 20        # 멈춰 버린 실행을 20분에서 끊는다
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: python run.py
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```
{% endraw %}

### 시각은 UTC로 적는다

`schedule`의 {% include term.html name="cron" %} 표기는 세계 표준시(UTC) 기준이다. 한국은 UTC보다 9시간 빠르다. 한국 아침 7시 반에 돌리려면 `30 22`를 적어야 하고, UTC로는 **전날** 밤이다. 여기서 헷갈리면 엉뚱한 시각에 돈다.

### 예약은 늦게 시작될 수 있다

예약 실행은 정각을 약속하지 않는다. GitHub 서버가 바쁘면 뒤로 밀린다. 수업 자료는 몇 분에서 한 시간쯤 밀릴 수 있다고 했다. 과제로 만든 브리핑은 더 늦었다. 07:30으로 예약했는데 처음 확인한 이틀 동안 실제 시작이 11:07, 10:45였다(3시간쯤 늦음). 두 번 모두 빠지지는 않고 늦게라도 돌았다. 정확한 시각이 중요한 일이라면 이 점을 감안해야 한다.

### 비밀값은 Secrets로 넘긴다

API 키나 {% include term.html name="웹훅" %} 주소를 코드에 적으면 공개 저장소에서 그대로 노출된다. 저장소 설정의 Secrets에 등록하면 값은 암호화되어 보관되고, 워크플로에서 환경변수로만 꺼내 쓴다. 등록한 값은 다시 볼 수 없고 덮어쓰기만 된다. 로그에 실수로 찍혀도 `***`로 가려진다.

### 실행 환경은 매번 새로 만들어지고 지워진다

한 번 실행할 때마다 빈 컴퓨터가 새로 준비되고, 끝나면 그 안에서 만든 파일과 함께 사라진다. 실행이 남기는 건 Actions 화면의 실행 기록과 밖으로 보낸 결과(메시지 등)뿐이다. 과제에서는 실행 기록 파일을 남기려고, 실행이 끝나면 워크플로가 그 파일들을 저장소에 커밋하게 했다.

---

## 3. 어디서 만났나

**31회차** 뉴스레터 에이전트의 마지막 단계에서 배웠다. 노트북을 켜지 않아도 매일 아침 브리핑이 오게 하려고 워크플로 파일을 만들고, cron 시각·수동 실행 버튼·시간 제한·Secrets 네 군데에 들어간 결정을 하나씩 짚었다.

[31회차 — 골라 놓고 이유를 적는다]({{ site.baseurl }}/2026/10/28/newsletter-agent-five-nodes/)

과제에서는 실제로 저장소를 공개하고 매일 07:30 예약 실행을 걸었다가(나중에 03:47로 앞당김), 늦게 시작한 기록까지 남았다. [31회차 작업물]({{ site.baseurl }}/2026/10/28/ai-shortform-brief/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| GitHub Actions | {% include term.html name="GitHub" %} | GitHub는 저장소를 올려 두고 함께 작업하는 플랫폼이다. Actions는 그 안에 든 **자동 실행 기능**이다 |
| GitHub Actions | {% include term.html name="Git" %} | Git은 내 컴퓨터에서 파일 변경 이력을 관리하는 도구다. Actions는 GitHub 서버에서 도는 실행 기능이라 Git만 설치해서는 쓸 수 없다 |
| Actions의 `schedule` | 리눅스 {% include term.html name="cron" %} | 다섯 칸 표기는 같다. 리눅스 cron은 내 컴퓨터가 켜져 있어야 하고 보통 그 컴퓨터의 시간대를 따른다. Actions 예약은 GitHub 서버에서 UTC 기준으로 돌고, 늦게 시작할 수 있다 |
| Actions의 워크플로 | {% include term.html name="워크플로" %}(n8n·에이전트 설계) | 같은 낱말이다. Actions에서는 `.github/workflows/` 안의 **YAML 파일 하나**를 가리킨다. n8n이나 에이전트 설계에서는 정해진 순서로 이어지는 작업 흐름 전반을 뜻한다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "cron에 `30 7`이라고 적으면 한국 아침 7시 반에 돈다"**

Actions의 예약은 UTC 기준이라 `30 7`은 한국 오후 4시 반이다. 한국 시각에서 9시간을 빼서 적어야 한다. 날짜가 하루 앞으로 넘어가는 것도 함께 챙긴다.

**ㄴ. "예약해 두면 그 시각에 정확히 돈다"**

예약은 "그쯤 시작한다"에 가깝다. 몇 분에서 몇 시간까지 밀릴 수 있다. 또 워크플로 파일이 기본 브랜치에 있어야 예약이 동작하고, 공개 저장소에 60일 동안 활동이 없으면 예약 실행이 꺼질 수 있다.

**ㄷ. "Secrets에 넣었으니 어떤 경우에도 로그에 안 나온다"**

GitHub는 등록한 값과 **똑같은 글자**만 가린다. 앞 10글자만 잘라 찍는 것처럼 값을 바꿔서 출력하면 가려지지 않는다. 비밀값은 출력하지 않는 것이 기본이다.

---

## 6. 관련 용어

{% include term.html name="GitHub" %} · {% include term.html name="Git" %} · {% include term.html name="cron" %} · {% include term.html name="트리거" %} · {% include term.html name="웹훅" %}
