---
type: presentation
session: 5
presentation: 1
date: 2026-12-22
title:
  ko: "ASBG UOS 1기 마지막 세션과 수료식"
  en: "ASBG UOS Cohort 1: The Last Session and Closing Ceremony"
description:
  ko: "세션 05는 1기의 마지막 세션이자 수료식이었습니다. 클라우드 자격증 CLF-C02를 함께 공부하고, 팀을 나눠 AWS 문제로 승부를 겨루고, 다 같이 수료를 축하한 날을 남겨 둡니다."
  en: "Session 05 was both the last session of our first cohort and our closing ceremony. Here's a look back at the day we studied for the CLF-C02 cloud certification, faced off in teams over AWS problems, and celebrated finishing together."
keywords: [CLF-C02, Troubleshooting, Graduation]
speakers: [hwang-sujin, lee-chaewoo, son-subin]
thumbnail: img/thumbnail.svg
---

> 함께 배운 한 학기를 웃으며 마무리한 날입니다

9월 킥오프가 엊그제 같은데 벌써 12월이 됐습니다. 그냥 인사만 하고 헤어지기는 아쉬워서, 앞으로의 공부에 도움이 될 자격증 발표와 그동안 배운 걸 마음껏 써 볼 수 있는 팀 대결을 준비했습니다.

## 01. CLF-C02 정복!

첫 순서는 AWS 입문 자격증인 CLF-C02(AWS Certified Cloud Practitioner) 발표였습니다. 클라우드 개념부터 보안, 기술, 요금까지 시험 범위가 꽤 넓은데, 꼭 알아야 할 것만 골라 키워드 20개로 정리해 주셨습니다.

요령은 문제에서 키워드를 찾아 서비스와 연결하는 것입니다. '서버를 관리하고 싶지 않다'는 말이 보이면 AWS Lambda를, '전 세계 사용자에게 빠르게'라는 말이 보이면 CloudFront를 떠올리는 식입니다. 설명을 들은 다음에는 공식 연습문제 20문항으로 바로 실력을 확인해 볼 수 있게 했습니다.

## 02. 2기는 이렇게 달라집니다

2기에서 새로 해 보려는 것들도 살짝 공개했습니다. 클라우드 엔지니어, 개발자, 자격증처럼 각자 목표에 맞는 스터디를 꾸리고, 거기서 공부한 내용을 세션에서 직접 발표해 보려고 합니다. 듣는 데서 그치지 않고 모두가 한 번씩 발표자가 되어 보는 동아리를 만들고 싶습니다.

## 03. 애쓴스플랜, 아는 만큼 걸어라

이날의 하이라이트는 네 팀이 맞붙은 '애쓴스플랜'이었습니다. ASBG 홈페이지에 문제가 터졌다는 설정으로, 팀끼리 머리를 맞대고 가장 좋은 해결 방법을 고르는 게임입니다. 자신 있는 만큼 칩을 걸 수 있어서 한 문제 한 문제 모두 진심이었습니다. 어떤 문제가 나왔는지 함께 풀어 보세요.

- **해외에서 이미지가 너무 늦게 뜬다면?** CloudFront로 사용자와 가까운 곳에서 이미지를 보내 줍니다.
- **접속자가 갑자기 10배로 늘었다면?** EC2 Auto Scaling이 접속량에 맞춰 서버 수를 조절합니다.
- **Lambda를 더 많이 실행했는데 오류가 늘었다면?** 데이터베이스 연결이 꽉 찬 상황이라, RDS Proxy로 연결을 모아 다시 씁니다.
- **실수로 데이터를 지웠다면?** 복제본에서도 함께 지워지기 때문에, 특정 시점 복구(PITR)로 지우기 직전의 데이터를 되살립니다.

9월에는 이름도 낯설었던 서비스들로 이런 문제를 풀고 있으니, 한 학기 동안 많이 배웠다는 게 실감 났습니다.

## 04. 수료를 축하합니다!

마지막으로 수료증을 나누고 다 같이 단체 사진을 찍었습니다. 바쁜 학기 중에도 끝까지 함께해 준 19명 모두 정말 고생 많으셨습니다.

![1기 수료식 단체 사진](img/photo-group.webp)

여러분 덕분에 ASBG UOS의 첫 기수를 즐겁게 마칠 수 있었습니다. 2기에서 또 만나요!
