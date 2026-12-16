+++
title = "Golden Kubestronaut 도전기 (2) — KCSA 공부 방법과 후기"
date = 2026-12-13T17:48:10+09:00
draft = true
series = ["Golden Kubestronaut"]
categories = ["자격증"]
tags = ["cncf", "kubernetes", "kcsa", "security", "golden-kubestronaut"]
description = ""   # TODO: 검색·SNS 미리보기용 1~2문장
weight = 2

[params]
  cert_code = "KCSA"
  exam_date = ""        # TODO: 응시일
  exam_version = ""     # TODO: 출제 범위 개정일 — 공식 커리큘럼 PDF에서 확인
  exam_format = "mc"
  prep_weeks = 0        # TODO
  score = ""            # TODO
  attempt = 1
+++

(도입 — KCSA를 KCNA 다음에 둔 이유. CKS의 이론 버전이라 보안 용어를 먼저 정리하는 의도였다는 점을 적으면 시리즈 흐름이 이어집니다.)

<!--more-->

## 시험 정보

<!-- TODO: 공식 페이지에서 확인해 채울 것. 추측하지 말 것.
     https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa/
     문항 수·합격선은 상품 페이지에 없을 수 있음 → Candidate Handbook 확인 -->

| 항목 | 내용 |
|---|---|
| 자격증 | Kubernetes and Cloud Native Security Associate (KCSA) |
| 형식 | 온라인 프록터링, 객관식 |
| 시험 시간 | |
| 문항 수 / 합격선 | |
| 응시료 | |
| 응시 기한 / 재응시 | |
| 선행 조건 | |
| 유효 기간 | |

## 출제 범위

<!-- TODO: 공식 커리큘럼 PDF가 기준. 도메인 수와 비중이 개정되는 일이 있으므로
     확인한 날짜를 함께 적을 것. KCNA도 5개 → 4개로 바뀌었다.
     https://github.com/cncf/curriculum -->

| 도메인 | 비중 | 세부 영역 |
|---|---|---|
| | | |

(비중이 큰 도메인에 시간을 몰아주는 전략을 쓸 경우, 그 판단 근거를 여기서 밝힙니다.)

## 공부 방법

### 사용한 자료

| 자료 | 비용 | 메모 |
|---|---|---|
| | | |

<!-- TODO: 공식 강의(LFS-xxx)가 있는지 확인.
     KCNA의 LFS250처럼 번들 할인이 있으면 가격 비교를 적어두면 유용합니다. -->

### 실습 환경

객관식 시험이라 실습이 필수는 아닙니다. 다만 RBAC·NetworkPolicy·Pod Security Standards는 직접 적용해 보지 않으면 개념만으로는 헷갈리기 쉽습니다.

```bash
```

### 준비 기간

<!-- TODO: 사전 지식 수준 + 실제 투입 시간.
     KCNA를 막 끝낸 직후라면 그 영향도 함께 적으면 좋습니다. -->

## 시험 환경 메모

<!-- TODO: 객관식 시험 기준으로 기록할 것.
     - 신분증 확인 절차
     - 문항 UI (북마크·되돌아가기 가능 여부)
     - 전체 시간 중 실제 소요 시간
     - 결과 통보까지 걸린 시간 -->

## 놓쳤던 것

<!-- TODO: 이 섹션이 글의 핵심 가치입니다.
     헷갈렸던 개념, 오해하고 있던 부분, 예상과 달랐던 출제 경향.
     KCNA와 겹치는 범위가 어디까지였는지도 유용한 정보입니다. -->

## 다시 준비한다면

## 다음 시험

다음은 CKA입니다. KCSA까지는 객관식이었지만 CKA부터 실기로 바뀌어서 준비 방식을 바꿀 필요가 있습니다.

전체 진행 현황은 [Golden Kubestronaut 도전 현황]({{< relref "/golden-kubestronaut" >}}) 페이지에 있습니다.
