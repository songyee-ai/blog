---
layout: post
category: glossary
title: "이미지 승격"
date: 2026-12-07 +0900
term: "이미지 승격"
term_en: "Image Promotion"
group: "개발환경"
oneliner: "staging에서 확인을 마친 이미지를 다시 만들지 않고 그대로 다음 환경(production)에 배포하는 일. 이미지는 한 번 만들고 여러 곳에 보낸다(Build Once, Deploy Many)"
lesson: 43
tags: [개발환경, 이미지 승격, Build Once Deploy Many, 스테이징, 이미지 다이제스트, Cloud Run, GitHub Actions]
summary: "staging에서 확인을 마친 이미지를 다시 만들지 않고 그대로 다음 환경(production)에 배포하는 일. 이미지는 한 번 만들고 여러 곳에 보낸다(Build Once, Deploy Many)"
related: ["스테이징", "이미지 다이제스트", "시스템 패키지", "환경 변수", "GitHub Actions"]
---

## 한 줄 정의

> staging에서 확인을 마친 이미지를 다시 만들지 않고 그대로 다음 환경(production)에 배포하는 일. 이미지는 한 번 만들고 여러 곳에 보낸다(Build Once, Deploy Many)

---

## 1. 비유로 이해하기

빵집에서 생일 케이크를 주문받았다. 월요일에 한 판을 구워 맛을 보니 괜찮았다. 수요일에 손님이 오자 똑같은 조리법으로 새로 한 판을 구워 내보냈다. 그런데 그사이 밀가루 봉지가 새 것으로 바뀌어 있었다. 조리법이 같아도 수요일 케이크는 아무도 맛보지 않은 케이크다.

다른 방법은 맛을 본 그 케이크를 상자에 담아 그대로 건네는 것이다. 손님이 받는 케이크가 곧 맛을 본 케이크다.

{% include figure.html src="/assets/images/term-image-promotion/build-once-deploy-many.svg" alt="위아래 두 줄 비교. 위 줄은 staging 브랜치에서 이미지를 한 번, main 브랜치에서 또 한 번 만들어 두 환경의 다이제스트가 다르다. 아래 줄은 staging에서만 이미지를 만들고, production은 staging 리비전의 다이제스트를 그대로 받아 두 환경의 다이제스트가 같다" caption="그림 1. 환경마다 다시 만들기와 한 번 만들어 승격하기" %}

실제로는, **이미지 승격은 staging에서 확인한 이미지를 다이제스트로 콕 집어 production에 그대로 배포하는 일**이다. 케이크가 이미지, 조리법이 Dockerfile, 바뀐 밀가루 봉지가 그사이 새로 나온 라이브러리 버전에 해당한다.

---

## 2. 왜 필요한가

### 같은 조리법으로 다시 구우면 속이 달라질 수 있다

43회차 자료가 짚은 예는 `requirements.txt`의 `anthropic>=1.15`처럼 '이 버전 이상'으로 적어 둔 줄이다. 이렇게 적으면 이미지를 만들 때마다 그날의 최신 버전을 받아 온다. 월요일에 {% include term.html name="스테이징" %}에서 확인하고 수요일에 main에 머지했는데 그사이 새 버전이 나왔다면, 수요일에 새로 만든 production 이미지에만 새 버전이 들어갈 수 있다. 자료는 베이스 이미지와 `apt-get install`로 까는 {% include term.html name="시스템 패키지" %}도 같은 위험이 있다고 했다. staging에서 본 결과를 production에서도 믿으려면 이미지를 한 번만 만들어야 한다.

### 태그가 아니라 다이제스트로 보낸다

승격할 때 고르는 주소는 `friend-agent:<커밋 SHA>` 같은 태그가 아니라 `friend-agent@sha256:…` 같은 {% include term.html name="이미지 다이제스트" %} 주소다. 태그는 다른 이미지로 옮겨 갈 수 있으니, staging에서 확인한 이미지 하나만 정확히 가리키는 값을 쓴다.

### 이미지만 바꾸면 기록이 어긋난다

손으로 승격하는 자료의 명령은 이렇다.

```bash
gcloud run deploy friend-agent --region us-central1 \
  --image <staging 리비전의 @sha256: 주소> \
  --update-env-vars COMMIT_SHA=<staging의 커밋 SHA>
```

이미지만 갈아 끼우면 서비스의 {% include term.html name="환경 변수" %}는 그대로 남아서, `/version`은 여전히 main의 머지 커밋을 보여 준다. 그래서 `COMMIT_SHA`도 staging 값으로 함께 바꾼다. 다른 값을 지우지 않도록 `--set-env-vars`가 아니라 `--update-env-vars`를 쓴다.

### 손으로 한 일을 워크플로로 옮긴다

손으로 한 번 승격해도 다음에 main으로 머지하면 워크플로가 production용 이미지를 다시 만들어 덮어쓴다. 그래서 자료는 {% include term.html name="GitHub Actions" %} 배포 워크플로를 고쳤다. staging 브랜치에서만 이미지를 만들고, main 브랜치에서는 이미지를 만들지 않는 대신 staging 서비스에서 요청을 제일 큰 비율로 처리 중인 리비전을 찾아, 그 리비전의 다이제스트와 `COMMIT_SHA`를 그대로 production 배포에 넘긴다.

---

## 3. 어디서 만났나

**43회차**에서 연결표를 채우다 만났다. 처음 연결표에서 staging과 production은 커밋도 다이제스트도 달랐다. main에 머지할 때 생긴 머지 커밋으로 이미지를 한 번 더 만들었기 때문이다. 손으로 승격한 뒤 production의 다이제스트가 staging과 같은 `01af1dd74b23`이 됐고, `/version`의 commit도 staging의 `133f7e7314d2`로 맞춰졌다.

승격 워크플로로 바꾼 뒤 main 실행에서는 이미지 만들기 단계가 건너뛰어졌고, 배포 작업이 44초에 끝났다. 이미지를 다시 만들던 앞의 배포는 1분 41초였다. main의 머지 커밋은 `999ca854cbf7`인데 production `/version`은 이미지를 만든 staging 쪽 커밋 `ee2227d1a3d8`을 보여 준다.

[43회차 — 한 번 만든 이미지로]({{ site.baseurl }}/2026/12/07/image-digest-build-once-promote/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| 이미지 승격 | 같은 커밋으로 다시 빌드 | 다시 빌드하면 조리법은 같아도 결과물이 다를 수 있다. 승격은 결과물 자체를 옮긴다 |
| 이미지 승격 | 코드 머지 (staging → main) | 머지는 코드를 옮기고, 승격은 다 만든 이미지를 옮긴다. 승격 워크플로에서도 머지는 일어나지만, 그 머지 커밋으로 이미지를 만들지는 않는다 |
| 이미지 승격 | 배포 승인 | 승인은 production에 나가도 되는지 사람이 허락하는 단계다. 승격 워크플로에서는 승인의 뜻이 '새로 만들어 내보낸다'에서 'staging에서 본 그 이미지를 내보낸다'로 바뀐다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "커밋이 같으면 다시 만들어도 같은 이미지가 나온다"**

자료는 같은 커밋, 같은 Dockerfile로도 따로 빌드하면 다른 이미지가 나올 수 있다고 했다. '이 버전 이상'처럼 범위로 적은 라이브러리, 베이스 이미지, 시스템 패키지가 빌드하는 날에 따라 다른 것을 받아 올 수 있기 때문이다.

**ㄴ. "승격 워크플로로 바꾸면 production은 언제나 내가 확인한 이미지다"**

main 실행은 그 순간 staging에서 트래픽을 받는 리비전을 집는다. 내가 staging을 살펴보는 사이 누군가 staging에 새 PR을 머지했다면, 내가 보지 않은 그 새 이미지가 production으로 간다. 그래서 승인하기 전에 staging의 `/version`과 리비전 탭을 다시 본다.

**ㄷ. "승격 뒤에 staging과 production의 다이제스트가 다르면 승격이 실패한 것이다"**

승격한 다음에 staging에 다른 변경이 들어가면 staging이 한 발 앞서 나간다. 내 실습에서도 승격 뒤 작업 규칙 PR이 들어가 staging이 다른 커밋이 됐다. 이때는 production의 다이제스트를 '지금 staging'이 아니라 '승격할 때 쓴 staging 리비전'과 맞춰 본다. 어느 리비전을 승격했는지는 main 실행 로그에 남는다. 내 실행에서는 'staging 리비전 friend-agent-staging-00006-47s 의 이미지를 승격한다'는 줄이었다.

---

## 6. 관련 용어

{% include term.html name="스테이징" %} · {% include term.html name="이미지 다이제스트" %} · {% include term.html name="시스템 패키지" %} · {% include term.html name="환경 변수" %} · {% include term.html name="GitHub Actions" %}
