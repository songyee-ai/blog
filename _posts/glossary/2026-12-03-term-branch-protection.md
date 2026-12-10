---
layout: post
category: glossary
title: "브랜치 보호"
date: 2026-12-03 +0900
term: "브랜치 보호"
term_en: "Branch Protection"
group: "Git"
oneliner: "중요한 브랜치에 거는 GitHub 규칙. PR을 거치지 않은 직접 push와, 상태 체크가 실패한 PR의 머지를 막는다"
lesson: 41
tags: [Git, 브랜치 보호, GitHub, 상태 체크, 풀 리퀘스트, 배포 승인]
summary: "중요한 브랜치에 거는 GitHub 규칙. PR을 거치지 않은 직접 push와, 상태 체크가 실패한 PR의 머지를 막는다"
related: ["풀 리퀘스트", "CI/CD", "GitHub Actions", "스테이징", "게이트"]
---

## 한 줄 정의

> 중요한 브랜치에 거는 GitHub 규칙. PR을 거치지 않은 직접 push와, 상태 체크가 실패한 PR의 머지를 막는다

---

## 1. 비유로 이해하기

학급 문집을 만든다. 완성본 원고철은 교탁 서랍에 있고, 규칙이 두 가지 있다. 첫째, 아무도 원고철에 직접 글을 끼워 넣지 못한다. 고칠 글은 먼저 제출함에 내야 한다. 둘째, 제출한 글은 맞춤법 검사기를 통과해야 원고철에 들어간다. 검사기가 빨간 줄을 그으면 선생님도 그 글을 원고철에 넣지 않는다.

규칙이 없으면 바쁜 날 누군가 제출함을 건너뛰고 원고철에 바로 끼워 넣을 수 있고, 빨간 줄이 그어진 글도 "괜찮겠지" 하고 들어갈 수 있다.

실제로는, **브랜치 보호는 `main` 같은 브랜치에 거는 GitHub 설정**이다. 원고철이 브랜치, 제출함이 {% include term.html name="풀 리퀘스트" %}, 맞춤법 검사기가 CI의 상태 체크다.

---

## 2. 왜 필요한가

### 보호가 없으면 품질 게이트에 빈틈이 두 군데 생긴다

41회차 자료는 브랜치 보호를 걸기 전의 빈틈을 두 가지로 짚었다.

1. **빨간 X를 봐도 머지할 수 있다.** 상태 체크(status check)는 PR 화면에 CI 결과를 띄워 줄 뿐이다. 실패가 떠도 머지 버튼은 그대로 살아 있어서, 결국 사람이 알아서 손을 멈춰야 한다.
2. **PR을 아예 건너뛸 수 있다.** 내 컴퓨터에서 `main`으로 곧장 `git push`하면, 바뀐 줄을 PR 화면에서 훑어보는 일도 staging에서 써 보는 일도 일어나지 않는다.

배포 직전에 테스트가 한 번 더 돌기는 한다. 하지만 거기서 실패해 배포가 멈추더라도, 문제의 코드는 그 시점에 벌써 `main` 안에 있다. 자료가 짚은 것은 이 순서의 문제다.

### 규칙 몇 개로 두 길을 막는다

41회차 실습은 `main`과 `staging` 두 브랜치에 같은 규칙을 걸었다. 자료의 설정을 줄여 보면 이렇다.

```json
{
  "required_status_checks": {"strict": false, "checks": [{"context": "test"}]},
  "enforce_admins": true,
  "required_pull_request_reviews": {"required_approving_review_count": 0},
  "restrictions": null
}
```

- `required_pull_request_reviews`: PR로만 바꿀 수 있다. 혼자 하는 실습이라 리뷰 승인 수는 0이다. 자료는 화면에서 Require approvals를 켜 두면 내 PR을 승인할 다른 사람이 없어 머지할 수 없다고 주의를 줬다.
- `required_status_checks`: `test` 상태 체크가 통과해야 머지할 수 있다.
- `enforce_admins`: 저장소 주인인 나에게도 규칙을 적용한다.

규칙을 건 뒤 `main`에 직접 `git push`를 하면 `GH006: Protected branch update failed`처럼 보호된 브랜치라는 메시지와 함께 거절되는 것이 정상이라고 자료는 설명했다.

### 상태 체크 필수와 배포 승인은 막는 자리가 다르다

41회차에는 막는 장치가 둘 나온다. 브랜치 보호의 상태 체크 필수와, GitHub Environments의 production 배포 승인(Required reviewers)이다.

| | 상태 체크 필수 (브랜치 보호) | 배포 승인 (Environments) |
| --- | --- | --- |
| 무엇을 막나 | 실패한 PR이 **브랜치에 들어오는 일**, PR 없는 직접 push | 브랜치에 들어온 변경이 **production 서버로 바로 나가는 일** |
| 언제 걸리나 | 머지하기 전 | 머지한 뒤, 배포 작업이 시작되기 전 |
| 누가 판단하나 | CI 테스트 결과(기계) | 승인자(사람)가 Review deployments 버튼으로 |

자료의 객관식 퀴즈는 브랜치 보호가 아니라 배포 승인이 막는 일을 묻는데, 위 표대로라면 보기 가운데 '`main`에 들어온 변경이 바로 `friend-agent`에 배포되는 일'이 맞는 것으로 보인다. 한쪽은 코드의 입구를, 다른 쪽은 서버의 입구를 지킨다.

---

## 3. 어디서 만났나

**41회차**의 품질 게이트 마지막 단계로 만났다. 자료는 섹션 3에서 시간대 버그가 든 PR이 CI에서 빨간 X를 받았는데도 머지 버튼이 눌린다는 점을 먼저 보여 주고, 섹션 5에서 `gh api`로 `main`과 `staging`에 보호 규칙을 거는 흐름으로 이어졌다. 설정 순서에 관한 단서도 있었다. 필수로 고를 상태 체크 목록은 최근에 성공한 CI 기록에서 채워지므로, `test`가 목록에 안 보이면 PR 하나로 CI를 먼저 통과시킨 뒤 다시 설정하라는 것이다.

[41회차 — 어디에서 막을까]({{ site.baseurl }}/2026/12/03/ci-tests-and-staging/)

---

## 4. 헷갈리는 개념

| 이 용어 | 비슷하지만 다른 것 | 차이 |
| --- | --- | --- |
| 브랜치 보호 | 배포 승인 (Environments) | 브랜치 보호는 **브랜치에 코드가 들어오는 길**을, 배포 승인은 **서버에 코드가 나가는 길**을 막는다. 위 표 참고 |
| 브랜치 보호 | CI ({% include term.html name="GitHub Actions" %}) | CI는 테스트를 돌려 결과(상태 체크)를 **보여 줄** 뿐이다. 그 결과가 실패일 때 머지를 **못 하게** 만드는 것은 브랜치 보호다 |
| 브랜치 보호 | 리뷰 승인 필수 | 리뷰 승인 필수는 다른 사람이 PR을 승인해야 머지되게 하는, 브랜치 보호 안의 선택 항목 하나다. 41회차 실습은 혼자 하므로 이 수를 0으로 두고 PR 필수와 상태 체크 필수만 썼다 |

---

## 5. 많이들 오해하는 지점

**ㄱ. "저장소 주인은 규칙에 안 걸린다"**

브랜치 보호에서 관리자에게도 규칙을 적용할지는 설정 항목이다. 41회차 실습은 `enforce_admins: true`(화면에서는 Do not allow bypassing the above settings)로 나에게도 적용했다. 반대로 Environments는 처음부터 관리자가 보호 규칙을 건너뛸 수 있게 되어 있어서(Allow administrators to bypass configured protection rules), 자료는 그 칸을 끄라고 안내하고, 승인 화면의 Start all waiting jobs 버튼은 승인 없이 배포를 시작하는 우회 버튼이니 누르지 말라고 했다.

**ㄴ. "브랜치 보호를 걸면 버그가 못 들어온다"**

브랜치 보호는 테스트 결과를 지키게 할 뿐, 테스트가 보지 않는 문제까지 막지는 못한다. 41회차의 보내기 버튼이 사라진 변경은 상태 체크를 통과해서 보호 규칙이 걸려 있어도 머지할 수 있었고, {% include term.html name="스테이징" %}에서 사람이 열어 봐야 보였다.

**ㄷ. "직접 push가 거절되면 보호 규칙이 막은 것이다"**

41회차 자료는 `main`을 최신으로 받지 않은 채 push하면 보호 규칙에 닿기 전에 Git이 `fetch first`나 `non-fast-forward`를 이유로 먼저 거절한다고 짚었다. 보호 규칙이 막은 것인지 보려면 `main`을 최신으로 받은 뒤 시도하고, `GH006` 같은 보호된 브랜치 메시지가 나오는지 확인해야 한다.

---

## 6. 관련 용어

{% include term.html name="풀 리퀘스트" %} · {% include term.html name="CI/CD" %} · {% include term.html name="GitHub Actions" %} · {% include term.html name="스테이징" %} · {% include term.html name="게이트" %}
