---
type: presentation
session: 5
presentation: 1
date: 2026-12-22
title:
  ko: "ASBG UOS 1기 마지막 세션과 수료식"
  en: "ASBG UOS Cohort 1: The Last Session and Closing Ceremony"
description:
  ko: "1기의 마지막 세션이었습니다. AWS 입문 자격증인 CLF-C02의 핵심 개념을 정리하고, 팀을 나눠 AWS 장애 대응 문제를 풀었습니다. 한 학기를 돌아보며 19명이 함께 수료한 날을 남겨 둡니다."
  en: "This was the last session of our first cohort. We went over the key concepts of CLF-C02, the entry-level AWS certification, and split into teams to solve AWS troubleshooting problems. Here's a look back at the semester and the day 19 of us completed it together."
keywords: [CLF-C02, Troubleshooting, Graduation]
speakers: [hwang-sujin, son-subin]
thumbnail: img/thumbnail.svg
---

> 1기 19명이 함께 한 학기를 마무리한 날입니다

12월 22일, ASBG UOS 1기의 마지막 세션을 열었습니다. 이번에는 새로운 서비스를 하나 더 만들어 보는 대신, 한 학기 동안 배운 것을 정리하고 수료를 함께 축하했습니다. 자격증 발표로 시작해 1기를 돌아봤고, 팀별로 AWS 문제를 푼 뒤 수료식으로 마쳤습니다.

## 01. CLF-C02 정복!

첫 순서는 AWS Certified Cloud Practitioner(CLF-C02) 발표였습니다. AWS를 처음 공부하는 사람이 많이 도전하는 입문 자격증으로, 클라우드 개념, 보안, 기술, 요금의 네 영역을 다룹니다.

발표에서는 문제를 읽고 키워드를 찾은 다음 알맞은 서비스를 고르는 방법을 소개했습니다. 예를 들어 '서버를 관리하고 싶지 않다', '요청이 올 때만 코드를 실행한다'는 말이 나오면 AWS Lambda를 떠올리는 식입니다. 리전과 가용 영역, 공동 책임 모델, 이름이 비슷해서 헷갈리는 서비스까지 살펴본 뒤 키워드 20개로 정리했습니다. 배운 내용을 바로 써 볼 수 있도록 공식 연습문제 20문항을 푸는 시간도 마련했습니다.

## 02. 1기를 돌아보며

이어서 킥오프부터 수료식까지 1기가 걸어온 길을 돌아봤습니다. 세션 02에서는 EC2와 VPC로 첫 아키텍처를 그렸고, 세션 03에서는 Lambda로 서버리스 서비스를 만들었습니다. 세션 04 EC2 Night에서는 다른 캠퍼스의 SBG 리더들을 만났습니다.

2기에서 어떻게 달라질지도 소개했습니다. 관심 있는 커리어에 맞춰 스터디를 꾸리고, 거기서 배운 내용을 세션에서 직접 발표하는 방식입니다. 1기가 발표를 들으며 함께 배웠다면, 2기에서는 모두가 한 번씩 발표해 보게 됩니다.

## 03. 팀으로 푼 AWS 장애 대응 문제

다음은 네 팀으로 나눠 AWS 문제를 푸는 '애쓴스플랜'이었습니다. ASBG 홈페이지에 문제가 생겼다고 가정하고, 팀끼리 상의해 가장 알맞은 해결 방법을 고르는 방식입니다. 답에 얼마나 자신 있는지에 따라 칩을 걸 수 있어서 다들 진지하게 고민했습니다.

- **해외에서 이미지가 늦게 뜬다면?** CloudFront를 연결해 사용자와 가까운 엣지에서 이미지를 제공합니다.
- **접속자가 갑자기 10배로 늘었다면?** EC2 Auto Scaling으로 접속량에 따라 서버 수를 조절합니다.
- **Lambda의 동시 실행 한도를 높였는데 오류가 더 늘었다면?** 데이터베이스 연결이 부족한 상황이라 RDS Proxy로 연결을 모아 재사용합니다.
- **실수로 데이터를 지웠다면?** 복제본에도 삭제가 반영되므로, 특정 시점 복구(PITR)로 지우기 직전의 데이터를 새 DB에 복원합니다.

네 문제 모두 이번 학기에 다룬 웹 서버와 서버리스, 데이터베이스에서 이어지는 상황이었습니다. 한 문제가 끝날 때마다 왜 그 방법이 알맞은지도 함께 확인했습니다.

## 04. 1기 수료식

마지막으로 수료증을 나누고 단체 사진을 찍었습니다. 1기는 모두 19명이 수료했습니다.

![1기 수료식 단체 사진](img/photo-group.webp)

처음 여는 기수라 부족한 점도 있었지만, 끝까지 함께해 준 덕분에 한 학기를 잘 마칠 수 있었습니다. 1기 여러분 모두 고생 많으셨습니다. 2기에서 또 만나요!
