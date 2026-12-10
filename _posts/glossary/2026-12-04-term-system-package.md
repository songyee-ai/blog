---
layout: post
category: glossary
title: "시스템 패키지"
date: 2026-12-04 +0900
term: "시스템 패키지"
term_en: "System Package"
group: "개발환경"
oneliner: "pip가 아니라 운영체제 쪽 설치 도구(apt-get, Homebrew, 설치 파일)로 까는 프로그램. 파이썬 라이브러리가 뒤에서 불러 쓰는 진짜 프로그램인 경우가 많다"
lesson: 42
tags: [개발환경, 시스템 패키지, apt-get, tesseract, pytesseract, OCR, Dockerfile]
summary: "pip가 아니라 운영체제 쪽 설치 도구(apt-get, Homebrew, 설치 파일)로 까는 프로그램. 파이썬 라이브러리가 뒤에서 불러 쓰는 진짜 프로그램인 경우가 많다"
related: ["OCR", "Dockerfile", "빌드팩", "PATH", "가상환경"]
---

## 한 줄 정의

> pip가 아니라 운영체제 쪽 설치 도구(apt-get, Homebrew, 설치 파일)로 까는 프로그램. 파이썬 라이브러리가 뒤에서 불러 쓰는 진짜 프로그램인 경우가 많다

---

## 1. 비유로 이해하기

친구 집에 놀러 가면서 우리 집 TV 리모컨을 챙겨 갔다. 친구 방에서 버튼을 아무리 눌러도 아무 일도 안 일어난다. 친구 방에는 TV가 없기 때문이다.

리모컨은 버튼을 누르면 TV에 "채널 바꿔", "소리 키워" 하고 신호를 보낼 뿐이다. 화면을 띄우는 건 TV다. 리모컨이 아무리 좋아도 TV가 없으면 소용없다.

그래서 실제로는, 리모컨이 파이썬 라이브러리 **pytesseract**이고, TV가 운영체제에 설치하는 프로그램 **tesseract**다. pytesseract는 사진을 받아 tesseract에게 "이 글자 읽어 줘"라고 넘기는 다리(래퍼 라이브러리) 역할만 한다. 실제로 글자를 읽는 건 tesseract다. 이렇게 pip가 아니라 운영체제 쪽 도구로 따로 깔아야 하는 프로그램을 **시스템 패키지**라고 부른다.

---

## 2. 왜 필요한가

### pip install만으로 끝나지 않는 기능이 있다

42회차 자료의 사진 글자 읽기({% include term.html name="OCR" %}) 기능이 그런 경우였다. `requirements.txt`에 pytesseract를 적으면 pip가 라이브러리는 깔아 준다. 하지만 pip는 파이썬 라이브러리만 다루고, tesseract 같은 프로그램은 깔지 않는다. 한국어를 읽으려면 한국어 데이터도 따로 깔아야 한다. 언어 데이터도 시스템 패키지로 따로 설치하는 것이다.

### 설치 방법이 운영체제마다 다르다

pip는 어디서나 `pip install`이지만, 시스템 패키지는 운영체제마다 쓰는 도구가 다르다. 자료에 나온 세 가지를 나란히 놓으면 이렇다.

```bash
# macOS: Homebrew로 프로그램과 언어 데이터를 함께
brew install tesseract tesseract-lang

# Windows: UB Mannheim 설치 파일을 실행하고, 추가 언어에서 Korean 체크
#          설치 폴더(C:\Program Files\Tesseract-OCR)를 Path에 추가

# Debian 리눅스(Dockerfile 안): apt-get으로
apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-kor
```

Windows는 설치만으로 끝나지 않는다. 컴퓨터가 프로그램을 찾아다니는 폴더 목록인 {% include term.html name="PATH" %}에 설치 폴더를 넣어 줘야 터미널에서 `tesseract`라고 불렀을 때 응답한다. 제대로 깔렸는지는 `tesseract --list-langs`로 설치된 언어를 띄워 `kor`가 끼어 있는지 보면 된다. 한국어 데이터를 빠뜨려도 기능이 멈추지는 않는다. 다만 영어만 읽게 되고, 로그에 한국어 데이터가 없다는 경고가 찍힌다고 자료는 설명했다.

### 내 컴퓨터에 깐 것은 서버로 따라가지 않는다

pip 라이브러리는 `requirements.txt`라는 목록이 저장소에 있어서 서버도 그걸 보고 똑같이 깐다. 시스템 패키지는 내 컴퓨터에서 설치 명령을 한 번 실행한 것으로 끝나서, 그 기록이 저장소에 남지 않는다. 그래서 소스 코드만 보고 이미지를 만드는 {% include term.html name="빌드팩" %}은 tesseract가 필요하다는 걸 알 수 없었다. 서버에도 깔리게 하려면 {% include term.html name="Dockerfile" %}에 설치 줄을 적어야 한다.

### 빠진 걸 늦게 알게 된다

자료의 staging 서버는 배포에 성공했고, 다른 대화 기능도 멀쩡했다. 앱이 켜질 때는 tesseract를 찾지 않고, 사진 요청이 들어온 순간에야 불러 쓰다 실패했기 때문이다. 화면에는 사진을 읽지 못했다는 안내가 떴고, 로그에는 tesseract 프로그램을 찾을 수 없다는 오류 줄과 `POST /api/ocr` 요청의 500 응답이 남았다.

### 비슷한 기능이 꽤 많다

자료의 과제 3은 시스템 패키지가 필요한 기능을 하나 골라 직접 붙여 보는 것이었다. 예로 든 것은 PDF에서 글자 읽기(poppler), 아이폰 사진 형식 HEIC 받기(libheif), 소리 파일 변환(ffmpeg), 사진 속 QR 코드 읽기(zbar)다. 무엇이 필요한지 모르겠으면 코딩 에이전트에게 "이 기능에 파이썬 라이브러리 말고 운영체제에 따로 설치해야 하는 프로그램이 있는지" 물어보라고 자료는 권했다.

---

## 3. 어디서 만났나

**42회차** 학습 목표에 처음부터 들어 있던 말이다. 로컬에 깐 tesseract로는 되던 OCR 기능이 staging에서 실패한 원인을 로그로 찾고, Dockerfile에 `apt-get install` 줄을 넣어 해결하는 흐름이었다. 이 글은 그 흐름을 자료 기준으로 정리한 것이다.

[42회차 — 내 컴퓨터에서는 되는데]({{ site.baseurl }}/2026/12/04/dockerfile-runtime-environment/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| tesseract (시스템 패키지) | pytesseract (파이썬 라이브러리) | tesseract는 실제로 글자를 읽는 **프로그램**이다. pytesseract는 파이썬 코드에서 그 프로그램을 불러 쓰게 해 주는 **다리**다. 둘 다 있어야 기능이 돈다 |
| 시스템 패키지 | 파이썬 라이브러리 | 라이브러리는 pip로 깔고 `requirements.txt`에 적는다. 시스템 패키지는 apt-get·Homebrew·설치 파일로 깔고, 서버에 전하려면 Dockerfile에 적어야 한다 |
| `apt-get` | `pip` | 둘 다 설치 도구지만 다루는 대상이 다르다. `apt-get`은 Debian 계열 리눅스의 **운영체제 프로그램**을, `pip`는 **파이썬 라이브러리**를 깐다 |
| 시스템 패키지 | {% include term.html name="가상환경" %} | 가상환경은 프로젝트마다 **파이썬 라이브러리**를 나눠 담는다. 시스템 패키지는 그 바깥, 운영체제에 깔리므로 가상환경을 새로 만들어도 따라 들어오지 않는다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "`requirements.txt`에 적었으니 설치까지 끝났다"**

`requirements.txt`에 들어가는 건 pytesseract라는 리모컨뿐이다. TV인 tesseract는 이 파일에 적을 수 없다. 라이브러리는 설치돼도, 그 라이브러리가 부르는 프로그램이 없으면 기능은 실패한다.

**ㄴ. "내 컴퓨터에서 되니까 서버에서도 된다"**

42회차의 출발점이 이 오해다. 자료의 사례에서는 로컬 환경에 직접 설치한 tesseract가 있어서 됐다. 그 설치는 저장소에 기록되지 않았고, 서버 이미지에는 없었다. 같은 코드가 다르게 동작한 이유는 코드가 아니라 실행 환경에 있었다.

**ㄷ. "공식 Python 이미지면 웬만한 프로그램은 다 들어 있다"**

자료는 공식 Python 이미지로 컨테이너를 띄워 tesseract가 있는지 찾아보게 했고, 그러면 tesseract가 없다는 문구가 출력된다고 설명했다. 베이스 이미지는 출발점일 뿐이라서, 기능에 필요한 시스템 패키지는 그 위에 설치하는 줄을 Dockerfile에 직접 넣어야 한다.

---

## 6. 관련 용어

{% include term.html name="OCR" %} · {% include term.html name="Dockerfile" %} · {% include term.html name="빌드팩" %} · {% include term.html name="PATH" %} · {% include term.html name="가상환경" %}
