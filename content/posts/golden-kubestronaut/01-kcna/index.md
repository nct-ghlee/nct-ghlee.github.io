+++
title = "Golden Kubestronaut 도전기 (1) — KCNA 공부 방법과 후기"
date = 2026-12-17T00:11:36+09:00
draft = false
series = ["Golden Kubestronaut"]
categories = ["자격증"]
tags = ["cncf", "kubernetes", "kcna", "golden-kubestronaut"]
description = "KCNA 첫 시험 준비 과정과 후기. 2026년 개정된 4개 도메인 기준 출제 범위와 실제 공부 방법을 정리했습니다."
weight = 1

[cover]
  image = "kcna-score.png"
  alt = "KCNA 시험 결과 화면 — Pass, 93%"
  caption = "합격선 75%, 취득 점수 93%"
  relative = true
  hiddenInSingle = true   # 본문에서 같은 이미지를 다시 쓰므로 글 상단에서는 숨김

[params]
  cert_code = "KCNA"
  exam_date = "2026-12-05"
  exam_version = "출제 범위 2025-11 개정판 (2026-12 확인)"
  exam_format = "mc"
  prep_weeks = 1        # 닷새 남짓
  prep_hours = 10       # 실제 투입 시간 (하루 평균 2시간)
  score = "93% (합격선 75%)"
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
| 합격선 | **75%** (제 결과 화면 기준) |
| 응시료 | $250 (단독) / $299 (LFS250 강의 포함) / $495 (THRIVE-ONE 구독 포함) |
| 응시 기한 | 구매 후 12개월 |
| 재응시 | 1회 포함 (총 2번 응시 가능) |
| 선행 조건 | 없음 |
| 유효 기간 | 2년 |

문항 수와 합격선은 공식 상품 페이지에 나와 있지 않습니다. 다만 **합격선은 시험 직후 결과 화면에 `Score Needed: 75%`로 표시됩니다.** 여러 요약 사이트가 적어둔 75%가 맞았습니다. 문항 수는 결과 화면에도 나오지 않아 확인하지 못했습니다.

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

### KodeKloud 강의 하나로 준비했습니다

공식 강의(LFS250) 대신 [KodeKloud](https://kodekloud.com/)의 KCNA 과정으로 공부했습니다. 공식 번들($299)은 단독 응시료 $250에 $49만 더하면 되니 가격만 보면 나쁘지 않지만, 저는 이미 구독 중인 플랫폼이 있어 그쪽을 택했습니다.

**모든 세션을 다 듣지는 않았습니다.** 실무에서 이미 쓰고 있는 내용이 상당수라, 목차를 훑으면서 아는 것은 건너뛰고 모르는 것만 골라 들었습니다.

의외의 수확은 **CNCF 생태계와 DevOps 영역**이었습니다. 쿠버네티스 자체는 익숙했지만, 프로젝트가 어떤 기준으로 Graduated와 Incubating으로 나뉘는지, "클라우드 네이티브"라는 말이 실제로 무엇을 묶어 부르는 것인지는 이번에 처음 제대로 정리했습니다. 업무에서 당장 쓰지 않는 영역이라 그냥 지나쳐온 부분인데, 이번 공부로 메워졌습니다.

### 합격 신호는 모의고사였습니다

KodeKloud가 제공하는 모의 시험을 **5회** 풀었습니다. 회차마다 **1~2개 틀리는 수준**으로 안정되는 것을 확인하고, 더 끌지 않고 바로 응시를 신청했습니다.

강의를 몇 %까지 들었는지보다 이 지표가 훨씬 정확했습니다. 오답 수가 더 이상 줄지 않는 지점이 "이제 봐도 된다"는 신호였습니다.

### 실습 환경 — 노트북에 가상 머신으로

객관식 시험이라 실습이 필수는 아닙니다. 그래도 노트북에 가상 머신을 올려 클러스터를 직접 구성해 보고 들어갔습니다.

Pod·Deployment·Service가 실제로 어떻게 연결되는지 손으로 한 번 만들어 보면 비중 44%짜리 Kubernetes Fundamentals의 체감 난이도가 확실히 떨어집니다. 문제에서 묻는 것이 추상적인 개념이 아니라 **직접 본 적 있는 화면**이 되기 때문입니다.

VM을 올리는 것이 부담스럽다면 kind가 가장 가볍습니다. 컨테이너 하나로 단일 노드 클러스터가 뜹니다.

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

### 준비 기간 — 10시간

주말을 포함해 **총 10시간 정도** 공부했습니다. 하루 평균 2시간씩, 닷새 남짓입니다.

다만 이 숫자만 떼어내서 "KCNA는 10시간이면 된다"고 읽으면 곤란합니다. 전제가 붙습니다. 실무에서 이미 쿠버네티스를 다루고 있었고, 강의도 모르는 세션만 골라 들었습니다. 새로 들여다봐야 할 양이 그만큼 적었던 것뿐입니다.

쿠버네티스를 처음 접하는 상태라면 비중 44%인 Kubernetes Fundamentals부터 쌓아야 하니 이야기가 완전히 달라집니다. 제 10시간은 **"이미 아는 사람이 빈칸만 메우는 데 걸린 시간"** 으로 읽는 편이 정확합니다.

## 시험 환경 — 1번 문제부터 흔들렸습니다

랩탑에서 **Ubuntu 26.04**로 응시했습니다. 리눅스 데스크톱이라 프록터링 환경이 문제를 일으키지 않을까 걱정했는데, 그쪽은 아무 일도 없었습니다.

흔들린 건 환경이 아니라 1번 문제였습니다. 첫 문제부터 예상 밖으로 어려운 게 나와서 **2분**을 썼습니다. 모의고사에서 1~2개 틀리던 감각으로 들어갔다가, 그 자리에서 "이 시험 만만하지 않겠는데" 하는 생각이 바로 들었습니다.

결과적으로 **90분 중 80분**을 썼습니다. 객관식이라 시간이 남을 줄 알았는데 그렇지 않았습니다. 1번에서 받은 인상 때문에 이후 문제를 평소보다 꼼꼼히 읽은 영향도 있었다고 생각합니다.

## 떨어진 줄 알았는데 93%였습니다

제출 버튼을 누를 때의 체감은 이랬습니다.

- 확신이 서지 않은 문제: **10문제 정도**
- 틀렸다고 생각한 문제: **3~4개**

솔직히 떨어질 수도 있겠다는 생각까지 했습니다. 그런데 결과는 제출 직후 바로 나왔고, **93%** 였습니다. 합격선 75%를 꽤 여유 있게 넘겼습니다.

![KCNA 시험 결과 화면 — Pass, 93% (합격선 75%)](kcna-score.png)

확신이 없다고 느낀 문제들이 실제로는 상당수 맞았던 셈입니다. **시험 중의 불안감은 점수의 지표가 되지 못한다**는 것을 숫자로 확인했습니다. 체감이 나쁘다고 중간에 흔들릴 필요는 없었습니다.

## 영어 — 고등학교 수준이면 충분합니다

고등학교, 대학교 이후로 영어를 손에서 놓은 지 오래라 적응에 어려움이 있었습니다. 초반에는 문장을 두 번씩 읽었습니다.

다만 적응하고 나니 **고등학교 과정을 무리 없이 마친 수준이면 해석에 문제가 없는** 정도였습니다. 문장 구조가 복잡하지 않고, 핵심 단어는 어차피 쿠버네티스 용어라 따로 영어로 느껴지지도 않았습니다.

영어 때문에 KCNA를 망설이고 있다면, 그건 미룰 이유가 되지 못합니다.

## 받은 자격증

![KCNA 자격증 — Kubernetes and Cloud Native Associate](kcna-certificate.png)

인증서는 결과 화면의 `View Certificate` 버튼에서 바로 받을 수 있습니다. Certificate ID로 [Linux Foundation 검증 페이지](https://training.linuxfoundation.org/certification/verify/)에서 진위를 확인할 수 있습니다.

유효 기간은 **2년**, 2028년 12월까지입니다. Golden Kubestronaut는 모든 자격증이 **동시에 유효한 상태**여야 유지되는 칭호라, 16개를 모으는 동안 먼저 딴 것이 만료되지 않도록 일정을 관리해야 합니다. 첫 번째 만료 시한이 이제 생긴 셈입니다.

## 다음 시험

다음은 **CKA**입니다.

순서를 이렇게 잡은 이유는 두 가지입니다. CKAD와 다루는 리소스 범위가 크게 겹쳐 이어서 보기 좋고, 애초에 제가 목표로 삼은 CKS가 **CKA 보유를 선행 조건**으로 요구하기 때문입니다. 보안 쪽을 제대로 보려면 어차피 거쳐야 하는 관문입니다.

준비 방식은 KCNA와 완전히 달라질 것 같습니다. **첫 실기 시험**이라 "알면 맞히는" 문제가 아니라 제한 시간 안에 실제로 손이 움직여야 합니다. 모의고사 다섯 번 돌리고 끝낼 수 있었던 이번과 같은 접근은 통하지 않을 겁니다.

전체 진행 현황은 [Golden Kubestronaut 도전 현황]({{< relref "/golden-kubestronaut" >}}) 페이지에 있습니다.
