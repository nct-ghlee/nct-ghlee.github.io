+++
title = "Golden Kubestronaut 도전기 (1) — KCNA 공부 방법과 후기"
date = 2026-12-13T17:27:51+09:00
draft = true
series = ["Golden Kubestronaut"]
categories = ["자격증"]
tags = ["cncf", "kubernetes", "kcna", "golden-kubestronaut"]
description = "KCNA 첫 시험 준비 과정과 후기. 2026년 개정된 4개 도메인 기준 출제 범위와 실제 공부 방법을 정리했습니다."
weight = 1

[params]
  cert_code = "KCNA"
  exam_date = ""        # TODO: 응시일
  exam_version = "출제 범위 2025-11 개정판 (2026-12 확인)"
  exam_format = "mc"
  prep_weeks = 0        # TODO: 실제 준비 기간
  score = ""            # TODO: 점수
  attempt = 1
+++

Golden Kubestronaut 도전의 첫 시험으로 KCNA를 골랐습니다. 16개 중 가장 진입 장벽이 낮고, 이후 모든 시험에서 반복되는 용어와 생태계 지형을 여기서 한 번에 정리할 수 있다고 판단했습니다.

<!--more-->

## 시험 정보

공식 페이지([Linux Foundation](https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/)) 2026년 12월 확인 기준입니다.

| 항목 | 내용 |
|---|---|
| 자격증 | Kubernetes and Cloud Native Associate (KCNA) |
| 형식 | 온라인 프록터링, 객관식 |
| 시험 시간 | 90분 |
| 응시료 | $250 (단독) / $299 (LFS250 강의 포함) / $495 (THRIVE-ONE 구독 포함) |
| 응시 기한 | 구매 후 12개월 |
| 재응시 | 1회 포함 (총 2번 응시 가능) |
| 선행 조건 | 없음 |
| 유효 기간 | 2년 |

문항 수와 합격선은 공식 상품 페이지에 명시되어 있지 않습니다. 여러 요약 사이트가 **60문항 / 75%**로 적고 있지만, 공식 수치는 [Candidate Handbook](https://docs.linuxfoundation.org/tc-docs/certification/lf-handbook2)에서 확인하는 것이 정확합니다.

$299 번들이 사실상 가장 합리적입니다. 단독 응시료에 $49만 더하면 공식 강의 LFS250이 붙습니다.

## 출제 범위 — 4개 도메인으로 개정되었습니다

**검색해서 나오는 후기 대부분이 구 기준입니다.** 예전에는 5개 도메인이었고 Cloud Native Observability가 8%로 따로 있었습니다. 현재는 4개로 통합되었고 비중도 달라졌습니다.

| 도메인 | 비중 | 세부 영역 |
|---|---|---|
| Kubernetes Fundamentals | **44%** | Core Concepts, Administration, Scheduling, Containerization |
| Container Orchestration | **28%** | Networking, Security, Troubleshooting, Storage |
| Cloud Native Application Delivery | **16%** | Application Delivery, Debugging |
| Cloud Native Architecture | **12%** | Observability, 생태계 및 원칙, 커뮤니티와 협업 |

앞의 두 도메인이 **72%**입니다. 쿠버네티스 자체에 공부 시간을 몰아주는 것이 점수 효율이 가장 높습니다. CNCF 프로젝트 목록 암기는 12% 안에 일부로만 들어가므로 비중을 과하게 둘 필요가 없습니다.

최신 범위는 [CNCF 공식 커리큘럼 PDF](https://github.com/cncf/curriculum/blob/master/KCNA_Curriculum.pdf)가 기준입니다. 준비 시작 전에 이 파일을 먼저 받아서 목차를 체크리스트로 만드는 것을 권합니다.

## 공부 방법

### 사용한 자료

| 자료 | 비용 | 메모 |
|---|---|---|
| [LFS250 — Kubernetes and Cloud Native Essentials](https://training.linuxfoundation.org/training/kubernetes-and-cloud-native-essentials-lfs250/) | 번들 $299 | 공식 강의. 출제 범위와 1:1로 대응 |
| [Introduction to Kubernetes (LFS158)](https://training.linuxfoundation.org/training/introduction-to-kubernetes/) | 무료 | 입문용. LFS250과 내용 중복 있음 |
| [CNCF 커리큘럼 PDF](https://github.com/cncf/curriculum/blob/master/KCNA_Curriculum.pdf) | 무료 | 범위 확인의 기준 문서 |
| [쿠버네티스 공식 문서 — Concepts](https://kubernetes.io/ko/docs/concepts/) | 무료 | 한국어 번역 제공. 44% 도메인 대비에 가장 유용 |
| [CNCF Landscape](https://landscape.cncf.io/) | 무료 | 프로젝트 성숙도(Graduated/Incubating/Sandbox) 구분용 |

<!-- TODO: 실제로 쓴 자료만 남기고 나머지는 지우기.
     유료 강의(KodeKloud 등)를 썼다면 추가하고, 가격 대비 평가를 한 줄 적으면 좋습니다. -->

### 실습 환경

객관식 시험이라 실습이 필수는 아닙니다. 다만 Pod·Deployment·Service가 실제로 어떻게 연결되는지 한 번 만들어 보면 44% 도메인의 체감 난이도가 크게 떨어집니다.

로컬에 가볍게 띄우려면 kind가 가장 빠릅니다.

```bash
# kind 설치 (Linux amd64)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# 단일 노드 클러스터 생성
kind create cluster --name kcna

# 확인
kubectl cluster-info --context kind-kcna
kubectl get nodes
```

최소한 아래 흐름은 직접 해보는 것을 권합니다.

```bash
kubectl create deployment web --image=nginx --replicas=3
kubectl expose deployment web --port=80 --type=ClusterIP
kubectl get pods,svc,endpoints
kubectl scale deployment web --replicas=5
kubectl describe pod <pod-name>     # 이벤트 읽는 법에 익숙해지기
kubectl logs <pod-name>
```

### 준비 기간

<!-- TODO: 실제 소요 시간을 적습니다.
     사전 지식 수준을 함께 밝히는 편이 읽는 사람에게 훨씬 유용합니다.
     예: "쿠버네티스 운영 경험 없음 / 리눅스·컨테이너 경험 3년 → 주말 포함 3주, 하루 1~2시간" -->

## 시험 환경 메모

<!-- TODO: 실제 응시 후 작성.
     기록할 것:
     - 신분증 확인 절차 (영문 이름 표기 일치 여부 — 한국 여권/운전면허증 중 무엇을 썼는지)
     - 책상 정리 요구 수준, 프록터와의 소통 방식
     - 문항 UI (북마크·되돌아가기 가능 여부)
     - 90분 중 실제 소요 시간, 재검토 여유
     - 결과 통보까지 걸린 시간 -->

## 놓쳤던 것

<!-- TODO: 이 섹션이 글의 핵심 가치입니다.
     "합격했다"는 결과는 검색하는 사람에게 도움이 되지 않습니다.
     헷갈렸던 개념, 오해하고 있었던 부분, 예상과 달랐던 출제 경향을 적습니다. -->

## 다시 준비한다면

<!-- TODO: 자료 선택이나 시간 배분에서 바꿀 점 -->

## 다음 시험

다음은 KCSA입니다. CKS의 이론 버전에 해당해서, 이어서 보면 CKS 준비 기간을 줄일 수 있다고 판단했습니다.

전체 진행 현황은 [Golden Kubestronaut 도전 현황]({{< relref "/golden-kubestronaut" >}}) 페이지에 있습니다.
