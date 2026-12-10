---
layout: post
title: "내 컴퓨터에서는 되는데 — 실행 환경을 Dockerfile 한 장에 적는다"
date: 2026-12-04 +0900
lesson: 42
category: review
tags: ["Docker", "Dockerfile", "이미지", "컨테이너", "빌드팩", "시스템 패키지", "레이어 캐시", "포트", "OCR", "스테이징"]
summary: "코드가 같아도 실행 환경이 다르면 결과가 다르다. 손으로 설치한 프로그램은 저장소에 남지 않으니, 베이스 이미지부터 시스템 패키지·실행 사용자까지 Dockerfile에 적어 두고, 키는 이미지 밖에서 실행할 때 건넨다."
---

## 한 줄 요약

> 코드가 같아도 실행 환경이 다르면 결과가 다르다. 손으로 설치한 프로그램은 저장소에 남지 않으니, 베이스 이미지부터 시스템 패키지·실행 사용자까지 Dockerfile에 적어 두고, 키는 이미지 밖에서 실행할 때 건넨다.

---

## 1. 오늘 배운 것

[41회차 — 어디에서 막을까]({{ site.baseurl }}/2026/12/03/ci-tests-and-staging/)에서는 테스트와 {% include term.html name="스테이징" %}(staging), 승인으로 품질 게이트를 세웠다. 변경은 테스트를 통과해야 staging에 가고, 사람이 확인해야 production에 간다. 오늘은 그 게이트를 다 통과했는데도 staging에서만 망가지는 기능에서 출발한다. 코드는 한 글자도 다르지 않은데 내 컴퓨터에서는 되고 서버에서는 안 된다.

새 기능은 사진 속 글자를 읽는 {% include term.html name="OCR" %}이다. 동아리 공지나 일정표 사진을 보내면 글자를 읽어 입력창에 넣어 주고, 거기 적힌 일정을 약속으로 저장하게 한다. 원인은 코드가 아니라 실행 환경에 있었고, 해결책은 실행 환경을 직접 적은 파일인 {% include term.html name="Dockerfile" %}이었다. 노드는 여덟 개였다. 이날 실습은 하지 못했고, 아래는 자료 기준으로 정리했다.

> **오늘의 핵심 한 문장**
> 내 컴퓨터에 손으로 설치한 것은 **저장소에 남지 않는다.** 실행 환경을 서버에서도 똑같이 쓰려면 그 환경을 만드는 방법을 Dockerfile에 적어 저장소에 넣는다.

| 순서 | 무엇에 답하는가 |
| --- | --- |
| 코드는 같은데 staging에서만 실패 | 같은 코드가 왜 다른 곳에서 다르게 도나, 원인은 어디서 찾나 |
| 래퍼 라이브러리와 시스템 패키지 | 빌드팩이 만든 이미지에는 무엇이 들어가고 무엇이 빠지나 |
| 이미지와 컨테이너, 그리고 포트 | Docker가 다루는 두 가지는 어떻게 다르고, 바깥에서 어떻게 들어가나 |
| Dockerfile 한 줄씩 읽기와 레이어 캐시 | 각 줄은 무엇을 하고, 줄 순서는 왜 그렇게 놓나 |
| 다섯 가지 체크리스트 | 에이전트가 쓴 Dockerfile을 무엇으로 검토하나 |
| 키는 실행할 때 건네고, 다시 배포 | 키는 어디에 두고, 배포 워크플로는 어디를 고치나 |
| 왜 필요한가 | 아직 남은 문제는 무엇인가 |

### 1-1. 코드는 같은데 staging에서만 실패, 원인은 로그에 — 전자 키보드는 켜지는데 녹음 버튼만 안 된다

(비유 속 이야기다.) 전자 키보드를 학교 학예회에 가져갔다. 전원도 들어오고 건반을 누르면 소리도 난다. 그런데 연주를 남기려고 녹음 버튼을 누르자 저장할 곳이 없다는 표시가 뜬다. 집에서는 키보드 뒤에 USB 메모리를 늘 꽂아 두었는데, 학교에는 본체만 들고 왔다. 키보드가 고장 난 게 아니라 **집에만 있던 부품**이 빠졌고, 그 부품이 필요한 버튼을 누를 때만 문제가 드러났다.

그래서 실제로는, 집에만 있던 USB 메모리가 tesseract 프로그램이고 녹음 버튼이 사진 보내기다. 상황은 이렇다. 사진 속 글자를 읽는 코드는 {% include term.html name="풀 리퀘스트" %}로 합쳐질 때 {% include term.html name="테스트" %}를 거쳤고, 두 환경 모두에 이미 자동 배포된 상태다. 스위치 역할을 하는 {% include term.html name="환경 변수" %} `OCR_ENABLED`가 기본으로 꺼져 있어 화면에 드러나지 않았을 뿐이다. 자료에 따르면 내 컴퓨터에서 스위치를 켜고 일정표 사진을 넣으면 일정 세 줄이 입력창에 채워진다. 같은 스위치를 staging에서 켜고 똑같은 사진을 보내면, 글자를 읽을 프로그램이 서버에 없다는 안내가 나온다.

스위치를 켤 때 주의할 점도 하나 있다. 이름이 비슷한 두 옵션 중 `--update-env-vars`는 기존 값 위에 하나를 보태고, `--set-env-vars`는 목록 전체를 새로 써서 원래 있던 다른 값을 날린다. 그래서 앞의 것을 쓰고, production 서비스는 이 단계에서 손대지 않는다.

안내 문구는 무엇이 실패했는지만 알려 준다. 왜 실패했는지는 39회차처럼 로그에서 찾는다. 자료의 순서로는 staging 서비스 로그를 심각도 '오류'로 좁혀 사진을 보낸 시각 언저리를 보면 두 줄이 나란히 있다.

| 로그 줄 | 뜻 |
| --- | --- |
| tesseract 프로그램을 찾을 수 없다는 오류 | 사진을 읽으려고 프로그램을 불렀는데 실행 환경에 없다 |
| `POST /api/ocr` 요청이 상태 코드 500 | 같은 시각 사진 요청이 실패로 끝났다 |

여기서 짚을 점은 **앱은 정상으로 켜졌고 배포 결과도 성공이었다**는 것이다. tesseract는 앱이 시작할 때가 아니라 사진 요청을 처리할 때 처음 불린다. 그러니 대화 같은 다른 기능은 그대로 쓰이고, 사진을 보낸 순간에만 오류가 난다. 배포 성공 표시가 모든 기능이 서버에서 동작한다는 보증은 아니다.

CI 단계에서 이걸 놓친 까닭은 두 가지다. 템플릿에 든 OCR 테스트는 스위치가 꺼진 상태에서 요청이 거절되는지만 검사한다. 또 테스트를 돌리는 {% include term.html name="GitHub Actions" %} {% include term.html name="러너" %}는 staging 이미지와 별개의 환경이라, 러너에서 통과했다고 staging 이미지 안에 tesseract가 있다는 뜻이 되지 않는다.

### 1-2. 래퍼 라이브러리와 시스템 패키지, 빌드팩이 모르는 것 — 리모컨만 챙기고 TV는 안 가져간 것

할머니 댁에 가면서 만화를 보려고 리모컨만 챙겼다. 그런데 그 집에는 TV가 없었다. 버튼을 아무리 눌러도 화면은 나오지 않는다. 리모컨은 스스로 화면을 띄우는 물건이 아니라 TV에 신호를 보내는 물건이기 때문이다.

그래서 실제로는 `pytesseract`가 리모컨이고 tesseract 프로그램이 TV다. 앱 코드가 가져다 쓰는 이 Python 라이브러리는 글자 인식을 스스로 하지 않고, 운영체제에 깔린 tesseract에게 일을 넘기는 **래퍼(wrapper) 라이브러리**다. 따라서 `requirements.txt`의 라이브러리를 깔았다고 끝나지 않는다. tesseract 본체와 한국어 데이터를 운영체제 쪽에 {% include term.html name="시스템 패키지" %}로 따로 깔아야 한다.

| | 무엇을 설치하나 | 어디에 적혀 있나 |
| --- | --- | --- |
| Python 라이브러리 | `pytesseract` (리모컨) | `requirements.txt` |
| 시스템 패키지 | tesseract + 한국어 데이터 (TV) | 처음엔 저장소 어디에도 없었다 |

내 컴퓨터라면 사람이 직접 깔면 된다. 자료의 Windows 안내로는 설치 파일을 실행하면서 언어 데이터 목록에서 Korean을 고르고, 설치 폴더를 {% include term.html name="PATH" %}에 더해야 터미널에서 프로그램이 잡힌다. `tesseract --list-langs` 결과에 `kor`가 빠져 있으면 영어만 읽는다고 한다. 서버 쪽은 다르다. 지금은 소스 배포라서, 코드를 올리면 Cloud Run이 {% include term.html name="빌드팩" %}(buildpacks)을 써서 이미지를 대신 만든다. 빌드팩이 참고하는 것은 저장소 안의 파일뿐이다.

{% include figure.html src="/assets/images/dockerfile-runtime-environment/local-vs-buildpacks.svg" alt="왼쪽은 내 컴퓨터, 오른쪽은 빌드팩이 만든 staging 이미지다. 두 쪽 모두 앱 코드, 라이브러리, Python이 들어 있고, 오른쪽에는 라이브러리는 requirements.txt를 보고, Python은 .python-version을 보고 준비했다고 적혀 있다. 맨 아래 칸이 다르다. 왼쪽에는 손으로 설치한 tesseract와 한국어 데이터가 있지만 오른쪽은 점선 빨간 칸에 tesseract 없음, 저장소 어디에도 적혀 있지 않았다고 적혀 있다. 아래 노란 상자는 앱이 정상으로 켜지고 배포도 성공하지만 사진 요청이 오는 순간에만 실패하고 로그에 tesseract를 찾지 못했다는 오류와 POST /api/ocr 500이 남는다는 정리다" caption="그림 1. 로컬 환경과 빌드팩 이미지, 맨 아래 한 칸이 다르다" %}

자료의 설명으로는 빌드팩이 `.python-version`에서 Python 버전을, `requirements.txt`에서 라이브러리 목록을 읽어 준비한다. tesseract 이야기는 저장소 어디에도 없으니 건너뛴다. **내 컴퓨터에서 한 설치는 그 컴퓨터에만 흔적이 있고 저장소로 따라오지 않는다.** 자료는 Google Cloud의 Python 빌드팩 문서에 시스템 패키지를 추가하는 방법이 나와 있지 않다는 점도 적었다. 결국 서버의 실행 환경을 내 뜻대로 하려면, 이미지를 어떻게 만들지 적은 파일을 저장소에 넣어야 한다. 그 파일이 Dockerfile이다.

### 1-3. 이미지와 컨테이너, 그리고 포트(-p) — 붕어빵 틀과 붕어빵, 아파트 동·호수

붕어빵 틀 하나로 붕어빵을 여러 개 굽는다. 틀은 그대로이고, 구워진 붕어빵은 하나하나 따로다. 한 붕어빵을 베어 먹어도 옆 붕어빵은 멀쩡하고, 틀도 바뀌지 않는다.

그래서 실제로는 틀이 **이미지**, 붕어빵이 **컨테이너**다. {% include term.html name="Docker" %}에서 이미지는 프로그램이 돌아가는 데 드는 것, 곧 운영체제의 기본 파일부터 프로그램·라이브러리·코드·첫 실행 명령까지를 하나로 싸 둔 묶음이고, 만든 뒤에는 고칠 수 없다. 컨테이너는 그 묶음을 실제로 켠 것이다. 한 이미지에서 컨테이너를 여럿 켤 수 있고, 각 컨테이너의 메모리와 파일 변화는 서로 섞이지 않는다.

자료의 확인 순서가 이 차이를 보여 준다. 공식 Python 이미지 `python:3.13-slim-bookworm`으로 컨테이너 `note-a`를 켜고 그 안에 `/tmp/note.txt`를 만든 다음, 같은 이미지로 새 컨테이너를 켜서 그 파일을 찾아본다. 자료에 따르면 새 컨테이너에서는 '파일 없음'이 나온다. 같은 틀에서 나왔어도 한 붕어빵에 생긴 일을 다른 붕어빵은 모른다. 이미지 이름의 콜론 뒤 `3.13-slim-bookworm`은 **태그**라고 부르며, 같은 이름 아래 여러 판 중 하나를 고르는 표시다. 이 공식 이미지 안에도 tesseract는 없다고 하니, Dockerfile에 설치하는 줄이 따로 필요하다.

Docker를 로컬에서 쓰려면 Docker Desktop이 필요하다. Windows에서는 {% include term.html name="WSL" %} 2를 켠 채 설치한다. `docker info`가 연결할 수 없다는 오류를 내면, 실제로 이미지를 만들고 컨테이너를 돌리는 {% include term.html name="데몬" %}이 꺼져 있다는 뜻이니 Docker Desktop을 켠다. 자료는 회사 컴퓨터라면 직원이 250명을 넘거나 연 매출이 1천만 달러를 넘는 회사와 정부 기관에서는 유료 구독이 필요하다는 점도 짚었다. 개인 용도와 교육 목적은 무료다.

**바깥에서 컨테이너로 들어가려면 포트를 이어 줘야 한다.** 아파트로 편지를 보낸다고 해 보자. 주소만 쓰면 어느 단지인지만 알고, 동·호수까지 써야 어느 집에 닿는지 정해진다. 한 호수에는 한 집만 산다. 그런데 컨테이너는 각자 작은 아파트 단지를 하나씩 따로 갖고 있다. 그래서 컨테이너 단지의 801호와 내 컴퓨터 단지의 801호는 이름만 같지 다른 집이다.

그래서 실제로는 {% include term.html name="localhost" %}가 단지 주소, 포트 번호가 호수다. 네트워크로 들어온 연결을 한 컴퓨터 안의 어느 프로그램에 넘길지 정하는 번호가 **포트**이고, 번호 하나를 프로그램 둘이 같이 쓸 수는 없다. 컨테이너는 네트워크까지 자기 것을 따로 쓰므로, 안에서 8000번을 열어 두어도 내 컴퓨터의 8000번으로 들어온 요청은 거기 닿지 않는다. 이 둘 사이에 다리를 놓는 옵션이 `docker run -p 9000:8000`이고, **콜론 앞은 내 컴퓨터 쪽 번호, 뒤는 컨테이너 쪽 번호**다.

{% include figure.html src="/assets/images/dockerfile-runtime-environment/image-container-port.svg" alt="왼쪽에 python:3.13-slim-bookworm 이미지 상자가 있고, 한 번 만들면 안이 바뀌지 않는 틀이라고 적혀 있다. 이 이미지에서 run 화살표 두 개가 컨테이너 web-a와 web-b로 간다. 두 컨테이너 모두 안쪽 포트 8000에서 기다리고, 자기 메모리·파일·네트워크를 가지며 번호가 같아도 괜찮다고 적혀 있다. 오른쪽의 localhost:9000은 -p 9000:8000으로 web-a에, localhost:9001은 -p 9001:8000으로 web-b에 이어진다. 아래 점선 빨간 상자는 web-c를 -p 9000:8000으로 또 띄우면 port is already allocated가 난다는 설명이다. 맨 아래 회색 상자는 리비전이 이미지에 환경 변수와 요청 타임아웃 같은 설정을 더한 것이고 인스턴스는 그 리비전으로 실행 중인 컨테이너이며, 포트 잇기는 Cloud Run이 대신 해 주고 안쪽 포트 번호는 PORT 환경 변수(기본 8080)로 알려 준다는 정리다" caption="그림 2. 같은 이미지로 띄운 컨테이너 둘, 바깥 포트만 다르게 잇는다" %}

자료의 예는 이렇다. 한 이미지로 `web-a`는 `-p 9000:8000`, `web-b`는 `-p 9001:8000`을 붙여 켠다. 자료에 따르면 브라우저에서 9000번과 9001번은 열리지만 8000번은 열리지 않고, 9000번을 또 쓰려는 `web-c`는 `port is already allocated`로 켜지지 못한다. 정리하면 **안쪽 번호는 이미지에서 한 번 정해 두고, 여러 개를 켤 때는 바깥 번호만 다르게 준다.**

그림의 아래 칸은 앞 회차들과 이어진다. Cloud Run에서 {% include term.html name="리비전" %}은 이미지 위에 환경 변수나 요청 타임아웃 같은 설정을 얹은 단위이고, 인스턴스는 그 리비전을 켜 놓은 컨테이너 하나하나다. 39회차에 새로 배포하면 대화가 없어지던 까닭도 여기서 풀린다. 대화는 옛 컨테이너의 메모리에 있었는데, 새 리비전은 새 컨테이너에서 출발했다. 키를 이미지 안에 두면 안 되는 까닭도 같다. 이미지는 저장소에 올려 여러 곳에서 받아 쓰는 파일이라, 이미지를 손에 넣은 사람은 그 안의 값을 얼마든지 꺼내 볼 수 있다.

### 1-4. Dockerfile 한 줄씩 읽기와 레이어 캐시 — 요리 순서표: 오래 끓이는 육수는 먼저, 고명은 마지막

국수 가게의 요리 순서표가 있다. 1번 육수 끓이기(두 시간), 2번 면 삶기, 3번 그릇에 담기, 4번 고명 얹기. 이 가게의 규칙은 하나다. 순서표의 어느 단계를 바꾸면 **그 단계부터 끝까지는 처음부터 다시 하고**, 그 위 단계는 어제 만들어 둔 것을 그대로 쓴다. 고명만 바꾸면 4번만 다시 하면 된다. 하지만 고명 얹기를 1번 자리에 적어 두었다면, 고명을 바꿀 때마다 육수부터 두 시간을 다시 끓여야 한다.

그래서 실제로는 Dockerfile이 이 순서표이고, 한 줄이 한 단계다. 자료의 예시 파일을 위에서부터 읽으면 다음과 같다.

| 줄 | 하는 일 |
| --- | --- |
| `FROM python:3.13-slim-bookworm` | 어디서 출발할지 정한다. Debian(리눅스 배포판 이름) bookworm 위에 Python 3.13을 얹은 공식 이미지의 가벼운 판이다. 이런 출발점을 베이스 이미지라 한다 |
| `RUN apt-get update && apt-get install ... tesseract-ocr tesseract-ocr-kor && rm -rf ...` | Debian의 설치 도구 apt-get으로 tesseract 본체와 한국어 데이터를 깔고, 설치에 쓴 목록 파일은 바로 지워 이미지를 가볍게 한다 |
| `WORKDIR /app` | 여기부터 파일을 놓고 명령을 돌릴 작업 폴더를 정한다 |
| `COPY requirements.txt .` 다음 `RUN pip install ...` | 코드 전체보다 앞서 라이브러리 목록 한 장만 들여와 설치를 끝낸다 |
| `COPY . .` | 남은 파일을 모두 들여온다. `.dockerignore`에 이름이 오른 파일은 제외된다 |
| `RUN useradd ...` 다음 `USER appuser` | `appuser`라는 평범한 계정을 만들고, 이후 실행은 이 계정 이름으로 한다 |
| `CMD ["sh", "-c", "exec uvicorn ... --port ${PORT:-8080}"]` | 컨테이너를 켤 때 맨 처음 돌릴 명령 |

마지막 줄의 `${PORT:-8080}`은 PORT라는 환경 변수가 있으면 그 번호를, 없으면 8080을 쓰라는 셸 표기다. uvicorn은 이 앱을 띄워 요청을 받는 Python 웹 서버 프로그램이다. 앞의 `exec`는 셸이 uvicorn에게 자리를 통째로 넘겨주게 해서, uvicorn이 컨테이너의 첫 프로세스(컨테이너 안에서 맨 처음 실행되어 종료 신호를 받는 프로그램)가 되게 한다. 자료에 따르면 이게 빠지면 Ctrl+C가 uvicorn까지 닿지 않아 컨테이너가 멈추지 않는다.

이미지는 이 줄 수만큼 층을 쌓아 만들어진다. 한 줄이 실행되며 생긴 파일 변화를 한 덩어리로 묶은 것을 **레이어**라고 부른다. 다시 빌드하면 Docker는 맨 윗줄부터 차례로 비교해서, 달라진 게 없는 줄은 지난번 레이어를 꺼내 쓰고 **처음으로 달라진 줄을 만나면 거기서부터 끝까지 전부 새로 만든다.** 지난 레이어를 꺼내 쓰는 이 동작이 {% include term.html name="레이어 캐시" %}다. 순서표로 치면 어제 끓인 육수를 그대로 쓰는 것이다.

{% include figure.html src="/assets/images/dockerfile-runtime-environment/layer-cache.svg" alt="Dockerfile 줄 여섯 칸을 위에서 아래로 놓은 표 그림. 위 네 칸 FROM, RUN apt-get install tesseract-ocr, WORKDIR /app, COPY requirements.txt와 RUN pip install은 초록색이고 다시 빌드할 때 CACHED로 표시되어 있다. 그 아래 빨간 점선에 여기서 처음 바뀌었다고 적혀 있다. 아래 두 칸 COPY . . 와 RUN useradd, USER appuser, CMD는 주황색이고 다시 만든다로 표시되며, README.md가 바뀌었고 위가 바뀌었으니 아래도 다시 한다고 적혀 있다. 맨 아래에 코드 전체를 맨 위에서 먼저 복사했다면 코드 한 줄만 고쳐도 설치 단계를 매번 다시 했을 것이라는 설명이 있다" caption="그림 3. README.md만 고치고 다시 빌드할 때, 바뀐 줄부터 아래만 새로 만든다" %}

줄 순서를 정하는 기준도 여기서 나온다. 시간이 오래 드는 설치는 위쪽에, 자주 손대는 코드 복사는 아래쪽에 둔다. 라이브러리 목록 파일 하나만 먼저 들여오는 것도 같은 계산이다. 코드 전체를 맨 위에서 들여왔다면 코드 한 글자를 고칠 때마다 그 아래의 라이브러리 설치가 매번 다시 돌았을 것이다. 자료가 보여 준 흐름으로는, 아무것도 고치지 않고 다시 빌드하면 모든 단계에 `CACHED`가 찍혀 금방 끝나고, `README.md`에 빈 줄 하나만 보태면 설치 단계는 `CACHED`로 넘어가고 `COPY . .` 아래만 새로 돈다. 또 자료에 따르면 이미지 용량의 대부분은 베이스 이미지와 tesseract, 라이브러리 몫이고 코드는 1MB에도 못 미친다.

### 1-5. 다섯 가지 체크리스트(버전 고정, tesseract, .env 빼기, PORT, non-root) — 소풍 가방 점검표

소풍 전날 밤, 가방을 점검표대로 하나씩 확인한다. 비 소식이 있다던데 우비는 들어 있나. 집 열쇠가 실수로 딸려 들어가지는 않았나. 점검표의 한 줄에라도 걸리면 그 부분만 다시 싼다. 우비가 tesseract 설치 줄이고, 딸려 들어간 열쇠가 이미지에 들어간 `.env`다.

그래서 실제로는 Dockerfile을 누가 썼든, 코딩 에이전트든 템플릿 예시(`starter/Dockerfile`)를 베낀 것이든 아래 다섯 줄로 점검한다. 자료가 특히 짚은 것은 판단의 몫이다. **에이전트는 요청문에 적힌 대로 파일을 만들 뿐, Python 버전을 못 박을지나 관리자 계정으로 돌릴지를 스스로 정해 주지 않는다.** 그런 결정은 요청을 쓸 때 내가 먼저 적어 넣는다.

| 확인할 것 | 걸리면 생기는 일 |
| --- | --- |
| 베이스 이미지와 Python 버전이 고정되어 있나 (`python:latest`가 아닌가) | `latest`는 그때그때 가장 새것이라, 새 Python이 나오는 날 빌드 결과가 바뀔 수 있다 |
| tesseract와 한국어 데이터를 설치하는 줄이 있나 | 1-1의 실패가 그대로 되풀이된다 |
| `.dockerignore`에 `.env`가 있나 | `COPY . .`이 키가 적힌 파일까지 이미지 안으로 끌고 들어간다 |
| 실행 명령이 PORT 환경 변수를 쓰나 | Cloud Run은 자기가 알려 준 번호로만 요청을 보내므로, 앱이 다른 번호를 열고 있으면 켜지는 단계에서 실패한다 |
| {% include term.html name="루트" %}가 아닌 사용자로 실행하나 | 앱에 구멍이 생겼을 때 컨테이너 안을 마음대로 바꿀 수 있는 권한까지 함께 넘어간다 |

표의 마지막 행(non-root 사용자로 실행)은 {% include term.html name="최소 권한" %}과 같은 생각이다. 첫 행에도 단서가 붙는다. 자료에 따르면 버전 숫자가 적힌 태그라도 보안 패치가 나오면 같은 이름 아래 새 이미지로 바뀌어 올라온다. 그러니 태그를 고정해도 받는 날에 따라 속은 달라질 수 있고, 검증한 이미지를 그대로 내보내는 방법은 다음 회차 몫이 되었다. `.dockerignore`에는 함정이 하나 있다. `.gitignore`는 하위 폴더까지 알아서 적용되지만 `.dockerignore`는 그렇지 않아서, 모든 폴더의 캐시 폴더를 빼려면 `**/__pycache__/`처럼 `**/`를 앞에 붙인다. 끝으로 빌드팩 시절의 두 파일, 시작 명령을 적던 `Procfile`과 Python 버전을 적던 `.python-version`은 Dockerfile이 생기면 쓰이지 않고, 그 역할을 `CMD` 줄과 `FROM` 줄이 넘겨받는다. 남겨 둬도 되지만 버전이 서로 다르면 헷갈리니 맞춰 두는 편이 낫다.

### 1-6. 키는 실행할 때 건넨다, 그리고 --clear-base-image로 다시 배포 — 도시락에 집 열쇠를 넣지 않는다

도시락은 친구와 나눠 먹을 수도 있고, 잃어버려 누가 주워 갈 수도 있다. 그래서 도시락 통 안에 집 열쇠를 넣지 않는다. 열쇠는 집을 나설 때 따로 목에 건다. 그러면 도시락은 누구에게 줘도 괜찮고, 열쇠만 바꾸면 다른 집에도 들어갈 수 있다.

그래서 실제로는 **키를 이미지 안에 두지 않고, 컨테이너를 켜는 순간에 넘긴다.** `docker run`에 `--env-file .env`를 붙이면 내 컴퓨터의 `.env` 내용이 컨테이너의 환경 변수로 들어가고, 파일 자체는 `.dockerignore`에 막혀 이미지에 실리지 않는다. 이렇게 하면 이미지 하나로 키만 갈아 끼워 여러 곳에서 쓸 수 있고, 이미지가 외부로 나가더라도 키는 함께 나가지 않는다. 자료가 덧붙인 함정도 있다. 이 옵션은 값 양쪽의 따옴표를 벗기지 않고 그대로 넘기므로, `.env`에는 따옴표 없이 값을 적는다.

로컬에서 빌드한 이미지를 열어 체크리스트대로 들어갔는지도 본다. 명령 끝에 다른 명령을 붙이면 `CMD` 대신 그 명령이 돈다. `/app` 목록에 `app`, `static`, `requirements.txt`는 있고 `.env`, `tests`, `docs`는 없어야 하며, `whoami`는 `appuser`여야 한다. 자료에 따르면 이미지 크기는 내 컴퓨터에서 차지하는 크기로 400~500MB 안팎, 압축한 크기로 100MB 남짓이다. 목록에 `.env`가 보이면 그 이미지는 어디에도 올리지 말고 지운다. 로컬에서 만든 이미지는 애초에 서버로 보내지 않는다. 내 컴퓨터와 서버의 CPU 아키텍처(amd64, arm64 같은 명령 형식)가 다를 수 있고, 누가 언제 어느 코드로 만들었는지 기록도 남지 않아서다. 서버용 이미지는 배포 과정에서 같은 Dockerfile로 새로 만든다.

**배포 흐름은 거의 손대지 않는다.** Cloud Run 소스 배포는 올라온 코드 속에 Dockerfile이 보이면 빌드팩을 쓰지 않고 그 파일대로 이미지를 만든다. 그러니 Dockerfile과 `.dockerignore`를 커밋해 staging 브랜치로 PR을 올리면 되고, 워크플로 파일은 한 곳만 바꾼다.

| 고칠 곳 | 이유 |
| --- | --- |
| `deploy.yml`의 `flags:` 줄 끝에 `--clear-base-image` | 빌드팩으로 올렸던 서비스 설정에는 Google이 관리하는 베이스 이미지가 기록되어 있다. 이 기록은 그 베이스 이미지에 보안 패치를 알아서 입혀 주는 기능(자동 베이스 이미지 업데이트)이 쓰는데, 이 기능은 Google 빌드팩 이미지에만 해당한다. 자료에 따르면 기록을 둔 채 Dockerfile로 배포하면 `Missing required argument [--clear-base-image]`라며 멈춘다. 옵션을 붙이면 이 기록이 지워진다 |

이 옵션을 붙인 뒤로는 출발점을 `FROM` 줄이 정한다. 보안 패치는 이미지를 새로 빌드해 배포할 때 따라 들어오고, Python이나 Debian 버전을 올리려면 `FROM` 줄을 직접 고친다. 파일 거르기는 두 겹이다. 소스를 업로드할 때는 `.gcloudignore`(gcloud가 업로드에서 뺄 파일 목록)가, 이미지를 빌드할 때는 `.dockerignore`가 각각 걸러 낸다. 커밋하기 전에 두 목록 모두에 `.env`가 있는지 본다.

배포가 끝나면 Cloud Build 기록을 열어 이번 빌드가 Dockerfile을 따랐는지 확인한다. 로그에 `python:3.13-slim-bookworm`을 내려받는 `FROM` 단계와 tesseract 설치 단계가 보이면 된다. 자료에 따르면 그 뒤 staging에서 같은 사진을 보내면 일정 세 줄이 제대로 채워지고, 로그에는 오류 대신 사진 글자 읽기라는 정보 줄이 찍힌다. production은 staging에서 main으로 PR을 올리고 승인을 거쳐 배포하는데, `OCR_ENABLED`는 **배포가 다 끝난 다음에** 켠다. 순서가 바뀌면 tesseract가 없는 옛 이미지에 사진 버튼부터 나타난다.

### 1-7. 왜 필요한가

오늘 배운 건 "코드가 같으면 결과도 같다"가 틀릴 수 있다는 점이었다. 결과는 코드와 실행 환경이 함께 정하고, 실행 환경 중 내 손으로 설치한 부분은 저장소에 흔적이 없다. 빌드팩은 저장소에 적힌 것만 보고, CI 러너는 또 다른 환경이다. 그래서 서버에서만 실패하는 문제를 보면 앞으로는 코드보다 먼저 **이 프로그램이 저 환경에도 있나**를 묻게 된다. 그리고 그 답을 짐작이 아니라 로그 줄로 찾는다.

Dockerfile은 실행 환경을 글로 남기는 방법이다. 베이스 이미지, 시스템 패키지, 라이브러리, 코드 위치, 실행 사용자, 시작 명령이 한 파일에 적히면 로컬 컨테이너와 staging과 production이 같은 방법으로 이미지를 만든다. 키는 그 밖에 둔다. 에이전트에게 Dockerfile을 맡기더라도 다섯 가지 체크리스트는 내 몫이다.

그래도 남은 숙제가 있다. 자료의 파이프라인 그림을 보면 빌드 칸이 아직 두 군데다. staging 브랜치에 머지할 때와 main에 머지할 때, Cloud Build가 각각 Dockerfile을 처음부터 따라 이미지를 새로 굽는다. 두 빌드 사이에 `apt-get`이나 `pip`가 더 새로운 버전을 받아 오면 두 이미지의 속이 달라질 수 있다. 자료는 이 점을 **이미지 다이제스트**, 곧 이미지 내용에서 계산한 고유 값(`sha256:`으로 시작)을 두 칸에 서로 다르게 적는 것으로 나타냈다.

| 남은 문제 | 무엇이 아쉬운가 |
| --- | --- |
| staging과 production이 따로 빌드한 이미지 | 확인한 것과 나간 것이 같은 이미지라고 말할 수 없다 |
| 지금 production 이미지가 어느 커밋인지 | 이름이 자동으로 붙어 이미지 이름만으로는 알기 어렵다 |
| 배포마다 쌓이는 이미지 | 압축 크기로 100MB 남짓씩 저장소에 더해지는데 아직 관리하지 않는다 |

같은 Dockerfile로 만든 두 이미지는 같은 방법으로 만든 **다른 이미지**다. 다음 회차에서 한 번 만든 이미지를 그대로 옮기는 방법을 다룬다.

---

## 2. 실습 / 코드 — Dockerfile로 실행 환경 정하기

이날 실습(OCR 기능 켜기, Docker 실습, Dockerfile 빌드와 배포)은 하지 못했다. 아래는 자료의 흐름과 명령을 정리한 것이고, 표의 오른쪽 칸은 자료가 "이렇게 보이면 된다"고 말한 기대 화면이다.

| 단계 | 자료가 시킨 일 | 자료가 말한 기대 화면 |
| --- | --- | --- |
| 시작 상태 확인 | 서비스 주소, 변수, 워크플로 파일, staging 환경과 브랜치가 있는지만 확인 | staging 주소를 열면 테스트 환경 배너가 보인다 |
| OCR 켜기 | 로컬에 tesseract 설치 → 로컬에서 켜기 → staging에만 켜기 | 로컬은 일정 세 줄이 들어오고, staging은 프로그램이 없다는 안내가 뜬다 |
| 로그에서 원인 찾기 | staging 로그를 오류로 걸러 사진 보낸 시각 보기 | tesseract를 찾지 못했다는 줄과 `POST /api/ocr` 500 |
| 이미지와 컨테이너 | 공식 Python 이미지 실행, 컨테이너 둘 비교, 포트 잇기 | 둘째 컨테이너에서 "파일 없음", 9000·9001은 열리고 8000은 안 열림 |
| Dockerfile 쓰고 검토 | 예시 복사 또는 에이전트에게 요청 → 체크리스트 다섯 가지 | 한 줄이라도 걸리면 그 부분만 고쳐 달라고 다시 요청한다 |
| 로컬 컨테이너 | 빌드 → 실행 → 이미지 안 확인 → 레이어 캐시 확인 | `.env` 없음, `appuser`, 다시 빌드 때 `CACHED` |
| 다시 배포 | `--clear-base-image` 붙여 staging PR → 빌드 기록 확인 → production | 빌드 로그에 `FROM`과 tesseract 설치 단계, 세 곳에서 같은 결과 |

### 2-1. 자료의 명령

명령은 자료 순서대로 줄였다. 프로젝트 ID 같은 값은 넣지 않는다.

```bash
# staging 서비스에만 기능 켜기 (--set-env-vars가 아니라 --update-env-vars)
gcloud run services update friend-agent-staging --region us-central1 --update-env-vars OCR_ENABLED=true
# Docker 확인과 공식 Python 이미지 실행 (--rm: 끝나면 컨테이너 지우기)
docker --version
docker info
docker run --rm python:3.13-slim-bookworm python --version
docker run --rm python:3.13-slim-bookworm sh -c "command -v tesseract || echo 'tesseract 없음'"
# 컨테이너 두 개 비교: 첫 컨테이너는 남기고, 둘째는 같은 파일을 찾아본다
docker run --name note-a python:3.13-slim-bookworm sh -c "echo 메모 > /tmp/note.txt && cat /tmp/note.txt"
docker run --rm python:3.13-slim-bookworm sh -c "cat /tmp/note.txt || echo '파일 없음'"
docker rm note-a
# 포트 잇기: 앞은 내 컴퓨터, 뒤는 컨테이너 안 (-d: 뒤에서 실행)
docker run -d --name web-a -p 9000:8000 python:3.13-slim-bookworm python -m http.server 8000
docker run -d --name web-b -p 9001:8000 python:3.13-slim-bookworm python -m http.server 8000
docker ps
docker run -d --name web-c -p 9000:8000 python:3.13-slim-bookworm python -m http.server 8000   # 실패한다
docker rm -f web-a web-b web-c
# 예시 Dockerfile을 제자리로
git switch -c add-dockerfile
cp starter/Dockerfile Dockerfile
cp starter/dockerignore .dockerignore
# 로컬에서 빌드하고 실행: 키는 --env-file로 실행할 때 건넨다
docker build -t friend-agent:local .
docker run --rm -p 8080:8080 --env-file .env -e OCR_ENABLED=true friend-agent:local
# 이미지 안 확인 (새 터미널에서)
docker run --rm friend-agent:local ls -a /app
docker run --rm friend-agent:local ls -a /app/app
docker run --rm friend-agent:local whoami
docker image ls friend-agent:local
# 레이어 캐시: 그대로 한 번, README.md에 빈 줄 더하고 한 번
docker build -t friend-agent:local .
docker build -t friend-agent:local .
git restore README.md
# deploy.yml의 flags: 줄 끝에 --clear-base-image를 붙인 뒤, 바뀐 곳이 그 한 단어뿐인지 본다
git --no-pager diff .github/workflows/deploy.yml
git add Dockerfile .dockerignore .github/workflows/deploy.yml
git commit -m "Dockerfile로 실행 환경 정하기"
git push -u origin add-dockerfile
gh pr create --base staging --title "Dockerfile 추가" --body "tesseract와 한국어 데이터를 포함한 실행 환경"
gh pr checks --watch && gh pr merge --merge
# production: staging에서 main으로 PR, 승인 후 배포가 끝나면 기능 켜기
gh pr create --base main --head staging --title "Dockerfile로 실행 환경 정하기" --body "staging에서 OCR 확인"
gh pr checks staging --watch && gh pr merge staging --merge
gcloud run services update friend-agent --region us-central1 --update-env-vars OCR_ENABLED=true
```

자료가 덧붙인 주의를 모았다. 로컬에서 띄워 둔 서비스가 8080번을 잡고 있으면 컨테이너가 포트를 못 잡으니 먼저 끈다. Ctrl+C로 컨테이너가 안 멈추면 `CMD` 줄에 `exec`가 빠진 것이고, `docker stop <컨테이너 ID>`로 멈춘다(10초쯤 걸린다고 한다). `gh pr checks`에서 `no checks reported`가 나오면 체크가 아직 만들어지기 전이니 몇 초 뒤 다시 실행한다. 커밋 전에 대상이 세 파일뿐인지 확인한다.

### 2-2. 나중에 할 때 확인할 것

- 로컬 tesseract의 `--list-langs`에 `kor`가 있는지, 로컬에서 일정 세 줄이 들어오는지
- staging에서 실패했을 때 로그 줄 두 개(tesseract 오류, `POST /api/ocr` 500)가 같은 시각에 있는지, 배포 자체는 성공으로 남았는지
- `note-a` 실험에서 둘째 컨테이너가 정말 "파일 없음"을 내는지, Docker Desktop의 이미지 화면과 컨테이너 화면에서 무엇이 각각 보이는지, `docker ps`의 포트 칸이 `9000->8000`처럼 나오는지, `web-c`가 `port is already allocated`로 실패하는지
- 이미지 안 목록에 `.env`와 `__pycache__`가 없는지, `whoami`가 `appuser`인지, 크기가 자료의 400~500MB와 비슷한지, README만 고쳐 다시 빌드할 때 `COPY . .`부터 아래만 새로 도는지
- Cloud Build 로그에서 `FROM`과 tesseract 설치 단계를 찾고, 새 리비전이 트래픽 100%를 받는지
- 로컬 컨테이너, staging, production 세 곳에서 같은 사진이 같은 결과로 읽히는지

**과제 셋(7번 노드).** 자료는 수업 시간에는 기본 과제를 하고 나머지는 골라서 하라고 했다.

| 과제 | 단계 | 하는 일 | 확인하는 것 |
| --- | --- | --- | --- |
| 1. 실행 중인 컨테이너 들여다보기 | 기본 | `docker exec`로 사용자·폴더·파일 목록을 보고, 대화를 나눈 뒤 컨테이너를 지웠다 다시 띄운다 | 다시 띄운 화면에 대화가 없다. 컨테이너는 실행할 때마다 이미지에서 새로 시작한다 |
| 2. 같은 Dockerfile로 두 번 빌드하기 | 중간 | `--no-cache`로 두 번 빌드해 이미지 ID와 `pip freeze` 결과를 비교한다 | ID는 다르게 나온다. 몇 분 사이면 패키지 목록은 같을 가능성이 높지만 이미지 전체는 다르다 |
| 3. 시스템 패키지가 필요한 기능 하나 더 | 도전 | PDF 글자 읽기(poppler), HEIC 사진(libheif), 소리 변환(ffmpeg), QR 읽기(zbar) 같은 기능을 골라 오늘 순서대로 붙인다 | 같은 입력이 로컬, 로컬 컨테이너, staging에서 같은 결과를 내고, Dockerfile에 더한 줄이 왜 필요한지 한 문장으로 말할 수 있다 |

{% raw %}
```bash
# 과제 1
docker run -d --name friend-agent-test -p 8080:8080 --env-file .env friend-agent:local
docker exec friend-agent-test whoami
docker exec friend-agent-test pwd
docker exec friend-agent-test ls
docker rm -f friend-agent-test
docker run -d --name friend-agent-test -p 8080:8080 --env-file .env friend-agent:local
docker rm -f friend-agent-test
# 과제 2 (패키지 목록 비교 줄은 macOS·Linux 터미널용, PowerShell에서는 에이전트에게 비교를 맡긴다)
docker build --no-cache -t friend-agent:try-a .
docker build --no-cache -t friend-agent:try-b .
docker image inspect --format "{{.Id}}" friend-agent:try-a friend-agent:try-b
diff <(docker run --rm --entrypoint pip friend-agent:try-a freeze) <(docker run --rm --entrypoint pip friend-agent:try-b freeze) && echo "패키지 목록 같음"
docker rmi friend-agent:try-a friend-agent:try-b
```
{% endraw %}

과제 3에서 에이전트에게 맡길 때 자료가 권하는 순서가 있다. 먼저 이 기능에 Python 라이브러리 말고 운영체제에 따로 설치할 프로그램이 있는지부터 묻고, Dockerfile은 **무엇을 더할지 내가 정한 뒤에** 고치게 한다.

### 2-3. 이 절에 덧붙일 것

- [ ] OCR 켜기부터 production 배포까지 직접 하고, 위 표의 기대 화면을 내 결과로 바꾸기
- [ ] 체크리스트 다섯 줄로 내 Dockerfile을 검토한 결과 남기기
- [ ] 과제 1, 2를 하고 이미지 ID 두 개와 패키지 목록 비교 결과 적기
- [ ] 과제 3에서 고른 기능과 Dockerfile에 더한 줄, 그 줄이 없었다면 어디서 처음 문제가 드러났을지 적기

---

## 3. 그림 / 스크린샷

- 그림 1: 로컬 환경과 빌드팩 이미지에 들어 있는 것, tesseract 한 칸의 차이 (1-2)
- 그림 2: 이미지 하나로 띄운 컨테이너 둘과 바깥 포트, Cloud Run 말과의 대응 (1-3)
- 그림 3: README만 고쳐 다시 빌드할 때 캐시를 쓰는 줄과 새로 도는 줄 (1-4)

---

## 4. 막혔던 점과 해결

이날 따로 남긴 메모가 없다. 그래서 아래 표는 내가 실제로 막힌 곳이 아니라, **자료를 읽으며 초보자가 막힐 만한 지점**을 골라 정리한 것이다.

| 막힌 지점 | 궁금했던 이유 | 정리한 답 |
| --- | --- | --- |
| CI도 통과하고 배포도 성공했는데 왜 실패하나 | 초록불이 다 켜졌다 | 앱은 켜질 때 tesseract를 찾지 않고 사진 요청 때 부른다. CI 테스트는 기능이 꺼진 경우만 봤고, 러너와 staging 이미지는 다른 실행 환경이다 |
| `pytesseract`를 설치했는데 왜 tesseract가 없다고 하나 | 이름이 같아 보인다 | `pytesseract`는 운영체제의 tesseract 프로그램을 불러 쓰는 래퍼다. 프로그램은 시스템 패키지로 따로 설치해야 한다 |
| `-p 9000:8000`에서 어느 쪽이 내 컴퓨터인가 | 숫자 두 개가 헷갈린다 | 앞이 내 컴퓨터, 뒤가 컨테이너 안이다. 브라우저에는 앞 숫자로 들어간다 |
| `.dockerignore`에 `__pycache__`를 적었는데 왜 이미지에 남나 | `.gitignore`는 그렇게 적으면 됐다 | `.dockerignore`는 하위 폴더까지 저절로 보지 않는다. `**/__pycache__/`처럼 적는다 |
| Dockerfile만 넣었는데 배포가 왜 멈추나 | 코드는 고친 게 없다 | 빌드팩으로 배포한 서비스에 남은 베이스 이미지 기록 때문이다. `flags:` 줄 끝에 `--clear-base-image`를 붙인다 |

---

## 5. 스스로 확인하기

- [ ] 같은 코드가 로컬에서는 되고 staging에서만 실패할 때, 원인을 어디서 어떤 순서로 찾나?
- [ ] staging에서 OCR이 실패했는데도 배포가 성공하고 다른 기능이 멀쩡했던 이유는?
- [ ] 래퍼 라이브러리와 시스템 패키지는 각각 무엇이고, 빌드팩은 왜 tesseract를 설치하지 않았나?
- [ ] 이미지와 컨테이너의 차이를, 컨테이너 두 개의 `/tmp/note.txt` 실험으로 설명할 수 있나?
- [ ] `docker run -p 9000:8080 friend-agent:local`로 띄웠다면 브라우저에서 어느 주소로 들어가나?
- [ ] Cloud Run의 리비전과 인스턴스를 이미지와 컨테이너로 바꿔 말하면?
- [ ] Dockerfile에서 `requirements.txt`를 코드보다 먼저 복사하는 이유를 레이어 캐시로 설명할 수 있나?
- [ ] 체크리스트 다섯 가지는 무엇이고, 각각 빠지면 무슨 일이 생기나?
- [ ] API 키를 `--env-file`로 실행할 때 건네는 방식이 이미지에 넣는 방식보다 나은 이유는?
- [ ] `--clear-base-image`는 왜 붙이고, 같은 Dockerfile로 staging과 production을 따로 빌드하면 무엇이 남는 문제인가?

---

## 6. 더 알아볼 것

- **Dockerfile 실습 직접 하기**: OCR 켜기, 로그로 원인 찾기, 로컬 컨테이너, staging·production 배포까지 해서 2절의 기대 화면을 내 결과로 바꾸기
- **실행 중인 컨테이너 들여다보기**: `docker exec`로 안을 보고, 지웠다 다시 띄워 대화가 사라지는지 보기 (과제 1, 기본)
- **같은 Dockerfile로 두 번 빌드하기**: 캐시 없이 두 번 만들어 이미지 ID와 패키지 목록 비교하기 (과제 2, 중간)
- **시스템 패키지가 필요한 기능 하나 더 붙이기**: poppler, libheif, ffmpeg, zbar 중 하나로 기능을 정해 로컬, 로컬 컨테이너, staging에서 같은 결과 내기 (과제 3, 도전)
- 41회차에서 이어지는 것: **테스트·CI 실습 직접 하기**, **staging과 승인 한 바퀴**, **문제 A~D 원인 기록**, **선택 과제 하나 이상**, **런타임 서비스 계정 나누기**, **빌드를 한 번만 하기**
- 40회차에서 이어지는 것: **자동 배포 실습 직접 하기**, **기능 하나 넣고 자동 배포로 적용하기**, **다른 저장소에서 배포 시도하기**, **누가 배포했는지 감사 로그로 추적하기**, **다른 CD 방법 조사하기**
- 39회차에서 이어지는 것: **운영 실습 다시 하기**, **문구를 바꿔 다시 배포하고 롤백하기**, **부하 테스트로 동시성과 최대 인스턴스 확인하기**, **내가 만든 앱을 Cloud Run에 올리기**, **BYOK 구조로 바꾸기**
- 38회차에서 이어지는 것: **못 한 단계 마저 하기**, **이미 붙어 있던 편집자 역할**, **요청 전체 시간 다시 재기**, **Dockerfile로 이미지 직접 만들기**, **시크릿 버전 고정과 키 교체**
- 37회차에서 이어지는 것: **선비 여행자 첫 3편 기록**, **[가정] 줄이기**, **작업 큐와 워커 직접 만들어 보기**, **폴백 문구 모으기**, **People + AI Guidebook 읽기**
- 36회차에서 이어지는 것: **세 셀 출력 다시 받기**, **SqliteSaver로 바꿔 재시작 견디기**, **놓침을 찾는 방법**, **interrupt를 한 노드에 여러 번**, **3일 넘은 대기 건 규칙**
- 35회차에서 이어지는 것: **반복 수 늘리기**, **두 번째 원고를 합치는 방식**, **들어오는 링크가 없는 문서 다루기**, **인용 대조 일부 자동화**, **Streamlit·Gradio로 데모 다시 만들기**
- 34회차에서 이어지는 것: **덮어쓰지 않는 재위임**, **근거율 세는 법 고치기**, **질문 규모 라우터**, **오귀속 직접 세기**, **LangSmith 평가 문서 읽기**
- 33회차에서 이어지는 것: **로그를 직접 옮기기**, **배정·구역 끄기**, **카드 길이 바꾸기**, **노드 안 루프에 재시도 넣기**, **Anthropic 글 원문 읽기**
- 32회차에서 이어지는 것: **출력 다시 남기기**, **확신도 검증**, **날짜·확답 검사**, **엔티티 링킹**, **멀티턴 채점**
- 31회차에서 이어지는 것: **실행 출력 다시 보기**, **사건 라벨로 중복 막기**, **묶음 운 기록**, **`why` 칸의 위험 줄이기**, **일부러 틀린 요약 넣기**
- 30회차에서 이어지는 것: **키 없이 도는 셀부터 직접 실행**, **라벨 우선순위 규칙 실험**, **워커에게 근거 노트 주기**, **주제 이탈 게이트**, **LangSmith 켜 보기**
- 29회차에서 이어지는 것: **확인 못 한 네 가지 직접 보기**, **agy 자동 생성 붙이기**, **이미 알려 준 것은 다시 묻지 않는지**, **소식 2~3개로 만들어 보기**, **참고 구현과 비교**
- 28회차에서 이어지는 것: **런타임 확인 규칙 자리 옮기기**, **규칙을 건너뛰는 횟수 세기**, **`description` 문장이 고르기에 주는 영향**, **OpenCode에 같은 서버 붙이기**, **새로 깔린 것 정리**
- 27회차에서 이어지는 것: **실습 3~5 다시 기록하기**, **게이트웨이 토큰 옮기기**, **게이트웨이 멈추기**, **기억 색인 만들어 보기**, **바인딩 설정 읽어 보기**
- 26회차에서 이어지는 것: **탐색 범위가 넓은 문제로 다시**, **C에서 실제로 나누게 하기**, **B의 조건 맞추기**, **반복과 판정 흔들림 재기**, **Terminal-Bench 선택 실습**
- 25회차에서 이어지는 것: **불편이 재현되는 길이 찾기**, **한 줄짜리 새기 따로 재기**, **원인 가르기**, **대화 화면에서 승인 신호 다시 보기**
- 24회차에서 이어지는 것: **IF 분기 붙여 보기**, **Gmail 요약 대조**, **판정문 쓰기**, **로컬 n8n**
- 23회차에서 이어지는 것: **BM25 섞기**, **프로그램 쪽 거절**, **브라우저 판으로 옮기기**, **채점자 두 개 비교**, **Reciprocal Rank Fusion**
- 22회차에서 이어지는 것: **실측 랩 직접 돌리기**, **창고 이름 대응을 하네스로**, **과제 테스트 문항 8개 실측**
- 21회차에서 이어지는 것: **실습 2 가설 하나씩 확인**, **selected에 §2 넣어 보기**, **위치만 바꾸는 실험**, **규칙 파일 표식 실험**
- 20회차에서 이어지는 것: **스텝 6을 Ollama 경로로**, **글자 수·금지어 검사 코드**, **강 이름 사실 검사**
- 19회차에서 이어지는 것: **실습 다음 실험**, **챗봇에 `setting_sources=[]`**, **메시지 역할 실험**, **promptfoo로 회귀 검사**
- 18회차에서 이어지는 것: **누끼 PoC 다음 단계**, **SigLIP 2 사진 검색기**
- 17회차에서 이어지는 것: **스무 줄 실험**, **Lean 자연수 게임**, **ColabFold로 유비퀴틴**
- 16회차에서 이어지는 것: **gsplat 학습**, **Scaniverse**, **다른 페이지에 끼워 넣기**
- 15회차에서 이어지는 것: **gemma4:e4b 실행**, **회의록 실습**, **내 목소리로 읽게 하기**
- 14회차 이전: **여섯 칸 실험**, **웹캠 탐지·세그멘테이션**, **OCR → LLM 교정**, **크기 사다리**, **PowerShell 기초**

---

## 참고 자료

자료에 정리된 공식 문서 목록이다. 제목만 옮겼고, 문서를 직접 열어 확인하지는 않았다.

- What is a container? (Docker 문서): 컨테이너가 나뉘어 실행되는 방식과 이미지가 담는 것
- Docker Hub의 python 공식 이미지: `python:3.13-slim-bookworm` 같은 태그 목록과 차이
- Dockerfile reference: `FROM`, `RUN`, `COPY`, `USER`, `CMD`의 동작
- Build context와 .dockerignore: 빌드할 때 무엇이 넘어가고 무엇이 빠지나
- Build cache / How image layers and the build cache work: 바뀐 줄부터 아래만 다시 빌드되는 규칙
- Deploy services from source code (Cloud Run): 소스 배포에서 Dockerfile이 있으면 그 파일로 빌드한다는 내용
- Container runtime contract (Cloud Run): 컨테이너가 PORT 환경 변수의 포트로 요청을 받아야 하는 이유
- Tesseract 설치 안내, UB Mannheim Tesseract 설치 파일: 운영체제별 tesseract 설치
- 앞 회차: [41회차 — 어디에서 막을까]({{ site.baseurl }}/2026/12/03/ci-tests-and-staging/), [40회차 — 머지하면 나간다]({{ site.baseurl }}/2026/12/02/github-actions-auto-deploy/), [39회차 — 계속 잘 돌아가나]({{ site.baseurl }}/2026/12/01/run-ai-service-limits-logs/), [38회차 — 주소가 생긴 날]({{ site.baseurl }}/2026/11/30/first-deploy-cloud-run/)

> 다음 시간에는 한 번 만든 이미지를 staging과 production에 그대로 옮기는 방법을 다룬다.
