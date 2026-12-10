---
layout: post
category: glossary
title: "Dockerfile"
date: 2026-12-04 +0900
term: "Dockerfile"
term_en: "Dockerfile"
group: "개발환경"
oneliner: "이미지를 만드는 순서를 위에서부터 한 줄씩 적은 글자 파일. 어느 베이스 이미지에서 출발해 무엇을 설치하고, 코드를 어디에 두고, 무엇을 실행할지 적는다"
lesson: 42
tags: [개발환경, Dockerfile, 베이스 이미지, dockerignore, Docker, 이미지, Cloud Run]
summary: "이미지를 만드는 순서를 위에서부터 한 줄씩 적은 글자 파일. 어느 베이스 이미지에서 출발해 무엇을 설치하고, 코드를 어디에 두고, 무엇을 실행할지 적는다"
related: ["Docker", "레이어 캐시", "빌드팩", "시스템 패키지", "환경 변수"]
---

## 한 줄 정의

> 이미지를 만드는 순서를 위에서부터 한 줄씩 적은 글자 파일. 어느 베이스 이미지에서 출발해 무엇을 설치하고, 코드를 어디에 두고, 무엇을 실행할지 적는다

---

## 1. 비유로 이해하기

할머니 댁 떡볶이를 친구네 집에서도 똑같이 만들고 싶다. 그래서 요리 카드를 한 장 쓴다.

1. 마트에서 파는 떡볶이 떡 한 봉지로 시작한다.
2. 할머니가 쓰는 고추장을 따로 사 온다. 친구네 냉장고에는 없을 수 있다.
3. 양념을 먼저 끓이고, 삶은 달걀과 파 같은 고명은 맨 마지막에 올린다.

장 본 것을 가방에 챙길 때를 위해, 카드와 따로 쪽지 한 장을 붙여 둔다. **"냉장고 위 비상금 봉투는 가방에 같이 넣지 말 것."** 엉뚱한 것이 딸려 가지 않게 하는 쪽지다.

이 카드만 있으면 누가 어느 부엌에서 만들어도 같은 떡볶이가 나온다. 할머니가 "고추장은 우리 집에 원래 있으니까"라고 말로만 넘어가면, 친구네서는 그 맛이 안 난다.

그래서 실제로는 이렇게 대응한다.

- 요리 카드는 **Dockerfile**, 카드대로 만든 떡볶이는 **이미지**다.
- 1번의 시판 떡은 **베이스 이미지**(출발점으로 삼는 이미지)다.
- 2번의 고추장은 따로 설치하는 {% include term.html name="시스템 패키지" %}다.
- 3번의 순서는 Dockerfile의 줄 순서다. 오래 걸리고 잘 안 바뀌는 설치를 위에, 자주 바뀌는 코드 복사를 아래에 둔다.
- 카드와 따로 붙인 쪽지는 Dockerfile 옆에 별도 파일로 두는 **`.dockerignore`**다.

이미지와 컨테이너가 무엇인지는 {% include term.html name="Docker" %} 글에 정리해 두었고, 이 글은 그 이미지를 **어떻게 만들지 적는 파일** 쪽만 다룬다.

---

## 2. 왜 필요한가

### 서버가 내 컴퓨터를 따라 하게 하려면 적어 둬야 한다

42회차 자료의 사례는 이랬다. 사진 속 글자를 읽는 {% include term.html name="OCR" %} 기능이 로컬 환경에서는 되는데 staging 서버에서는 실패한다. 자료의 사례에서는 로컬 환경에 글자 읽는 프로그램 tesseract를 직접 설치했지만, 그 설치 기록은 저장소 어디에도 없었다. 소스 코드만 보고 이미지를 만드는 {% include term.html name="빌드팩" %}은 저장소에 적힌 Python 버전과 라이브러리만 챙겼고, tesseract는 몰랐다.

말로만 아는 준비물은 서버에 전해지지 않는다. Dockerfile은 실행 환경을 처음부터 끝까지 **파일로 적어 저장소에 넣는** 방법이다. Cloud Run의 소스 배포는 올라온 코드에 Dockerfile이 있으면 빌드팩 대신 그 파일로 이미지를 만든다고 자료는 설명했다.

### 줄마다 하는 일

자료의 템플릿 예시에서 뼈대만 추리면 이렇다.

```dockerfile
FROM python:3.13-slim-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-kor \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

RUN useradd --create-home appuser
USER appuser

CMD ["sh", "-c", "exec uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```

| 명령 | 내 말로 풀면 |
| --- | --- |
| `FROM` | 어느 이미지 위에서 시작할지 고른다. 이게 베이스 이미지다 |
| `RUN` | 이미지를 만드는 도중에 명령을 실행한다. 여기서는 운영체제에 tesseract와 한국어 데이터를 깔고, 라이브러리를 설치한다 |
| `WORKDIR` | 이후 명령을 실행하고 파일을 둘 폴더를 정한다 |
| `COPY` | 내 폴더의 파일을 이미지 안으로 옮긴다 |
| `USER` | 이후부터 어떤 사용자 권한으로 실행할지 정한다. 모든 걸 바꿀 수 있는 root가 아닌 일반 사용자를 쓴다 |
| `CMD` | 컨테이너가 켜질 때 실행할 명령이다. `${PORT:-8080}`은 {% include term.html name="환경 변수" %} `PORT`가 있으면 그 값, 없으면 8080이라는 뜻이다 |

`requirements.txt`만 먼저 복사하고 나머지 코드를 나중에 복사하는 순서에는 이유가 있다. 그 이야기는 {% include term.html name="레이어 캐시" %} 글에 따로 적었다.

### 베이스 이미지: 맨 첫 줄이 출발점을 정한다

`FROM python:3.13-slim-bookworm`에서 콜론 뒤는 태그다. 같은 이름의 이미지 가운데 어느 것인지 가리킨다. 자료는 이 태그를 Debian bookworm 바탕의 작은 Python 3.13 이미지라고 설명했다. (수업 밖 보충) 조각별로 보면 `3.13`은 Python 버전, `slim`은 군더더기를 뺀 작은 판, `bookworm`은 리눅스 배포판 Debian의 판 이름이다.

자료의 검토 기준 첫 번째가 **버전을 고정했는가**였다. `python:latest`처럼 쓰면 새 Python이 나오는 날부터 다른 이미지가 들어와 결과가 달라질 수 있다. 다만 버전을 적은 태그도 보안 패치가 나오면 같은 이름으로 새 이미지가 올라온다고 한다. 확인한 이미지를 그대로 내보내는 방법은 다음 회차 자료로 넘어갔다.

공식 Python 이미지라고 웬만한 프로그램이 다 들어 있는 건 아니다. 자료는 이 이미지 안에 tesseract가 없다는 것을 먼저 확인하게 했고, 그래서 `RUN apt-get install` 줄이 필요했다.

### .dockerignore: 이미지에 넣지 않을 파일 목록

`COPY . .`은 폴더 안의 파일을 몽땅 이미지로 옮긴다. 그대로 두면 API 키가 적힌 `.env`까지 들어간다. 이미지는 저장소에 올라가 여러 곳에서 내려받아 실행되는 파일이라서, 안에 든 값은 이미지를 받은 사람 누구나 꺼내 볼 수 있다. 그래서 `.dockerignore`에 `.env`, `.venv`, `.git`, 테스트·문서 폴더처럼 실행에 필요 없는 것을 적어 뺀다. 키는 이미지에 넣지 않고 컨테이너를 실행할 때 건넨다.

자료에 적힌 함정이 하나 있다. `.dockerignore`는 `.gitignore`와 달리 **하위 폴더까지 저절로 보지 않는다.** 모든 폴더에서 `__pycache__`를 빼려면 `**/__pycache__/`처럼 앞에 `**/`를 붙여야 한다.

소스 배포에서는 파일이 두 번 걸러진다. 코드를 올릴 때 `.gcloudignore`가 한 번 빼고, 빌드할 때 `COPY . .`이 `.dockerignore`로 다시 뺀다. 자료는 두 파일 모두 `.env`를 빼는지 커밋 전에 보라고 했다.

### 다섯 가지로 검토한다

누가 썼든 Dockerfile을 받으면 다섯 군데를 짚어 본다. 자료의 검토표를 내 말로 줄이면 이렇다.

1. **출발점**: `FROM` 줄에 버전이 박혀 있나. `latest`면 언젠가 다른 Python이 들어온다.
2. **빠진 프로그램**: 서버에 없던 tesseract와 한국어 데이터를 까는 `RUN` 줄이 있나.
3. **키 새는 길**: `.dockerignore`가 `.env`를 막고 있나.
4. **문 번호**: 시작 명령이 `PORT` 환경 변수를 읽나. Cloud Run은 자기가 정한 포트로만 요청을 보낸다.
5. **권한**: `USER` 줄로 root 아닌 사용자로 바꿨나. 앱에 문제가 생겨도 컨테이너 안에서 저지를 수 있는 일이 줄어든다. (수업 밖 보충) {% include term.html name="최소 권한" %}과 같은 생각이다.

---

## 3. 어디서 만났나

**42회차**의 중심이 이 파일이었다. 로컬에서 되던 OCR 기능이 staging에서만 실패한 원인을 로그에서 찾고, Dockerfile을 써서 검토한 뒤 로컬 컨테이너와 staging·production에 다시 올리는 흐름이었다. 이 글은 그 흐름을 자료 기준으로 정리한 것이다.

[42회차 — 내 컴퓨터에서는 되는데]({{ site.baseurl }}/2026/12/04/dockerfile-runtime-environment/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| Dockerfile | 이미지 | Dockerfile은 **만드는 방법**을 적은 글자 파일이고, 이미지는 그 방법대로 `docker build`해서 나온 **결과물**이다 |
| Dockerfile | `requirements.txt` | `requirements.txt`는 **파이썬 라이브러리 목록**만 적는다. Dockerfile은 출발할 운영체제·Python 버전, 시스템 패키지, 코드 위치, 실행 사용자와 시작 명령까지 적는다 |
| `.dockerignore` | `.gitignore` | `.gitignore`는 Git 저장소에 들어가지 않게, `.dockerignore`는 이미지에 들어가지 않게 막는다. `.dockerignore`는 하위 폴더까지 저절로 적용되지 않아 `**/`를 붙여야 한다 |
| Dockerfile의 `FROM`·`CMD` | `.python-version`·`Procfile` | 뒤의 두 파일은 빌드팩이 Python 버전과 시작 명령을 정할 때 쓰던 것이다. Dockerfile이 생기면 버전은 `FROM` 줄이, 시작 명령은 `CMD` 줄이 정한다. 자료는 둘의 값이 다르면 헷갈리니 맞춰 두라고 했다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "Dockerfile이 같으면 언제 빌드해도 똑같은 이미지가 나온다"**

자료의 과제 2가 바로 이걸 확인한다. 캐시 없이 같은 Dockerfile로 두 번 빌드하면 이미지 ID가 다르게 나온다고 자료는 적었다. 빌드 중에 생기는 파일과 시각이 다르고, 며칠 간격을 두면 `apt-get install`이나 `pip install`이 그사이 새로 나온 버전을 받아 올 수 있다. 그래서 staging과 production을 따로 빌드하면, 같은 Dockerfile로 만든 **서로 다른 이미지**가 돈다.

**ㄴ. "`.gitignore`에 `.env`가 있으니 이미지에도 안 들어간다"**

두 파일은 서로 모른다. `.gitignore`는 Git만 막는다. `.dockerignore`에 `.env`가 없으면 `COPY . .`이 키가 든 파일을 이미지에 넣는다. 자료는 빌드한 이미지 안 파일 목록에서 `.env`가 보이면 고쳐서 다시 빌드하고, 그 이미지는 다른 곳에 올리지 말고 지우라고 했다.

**ㄷ. "코딩 에이전트에게 맡기면 알아서 잘 정해 준다"**

에이전트는 시킨 내용을 파일로 옮겨 줄 뿐이다. 버전을 박아 둘지, 누구 권한으로 돌릴지는 내가 정해서 요청문에 써 넣어야 한다고 자료는 강조했다. 받은 파일을 위의 다섯 군데로 다시 짚어 보는 일도 내 몫이다.

---

## 6. 관련 용어

{% include term.html name="Docker" %} · {% include term.html name="레이어 캐시" %} · {% include term.html name="빌드팩" %} · {% include term.html name="시스템 패키지" %} · {% include term.html name="환경 변수" %}
