+++
title = "Golden Kubestronaut 도전기 (0) — 16개 시험 로드맵"
date = 2026-12-13T16:00:00+09:00
draft = false
series = ["Golden Kubestronaut"]
categories = ["자격증"]
tags = ["cncf", "kubernetes", "golden-kubestronaut"]
description = "CNCF 전체 자격증과 LFCS를 취득하는 Golden Kubestronaut에 도전합니다. 16개 시험의 순서와 묶음 전략을 먼저 정리했습니다."
weight = 0
+++

CNCF 자격증을 전부 모으는 [Golden Kubestronaut](https://www.cncf.io/training/kubestronaut/)에 도전합니다. 이 글은 시작 전에 순서를 정리한 계획이고, 실제 결과는 각 시험 후기에서 다룹니다.

<!--more-->

## 요건

취득 시점에 CNCF가 제공하는 **모든 활성 자격증**과 Linux Foundation의 **LFCS**를 동시에 보유해야 합니다. 2026년 12월 기준 16개입니다.

{{< cert-progress compact="true" >}}

전체 목록과 현황은 [도전 현황]({{< relref "/golden-kubestronaut" >}}) 페이지에 있습니다.

## 주의할 점 두 가지

**요건이 늘어납니다.** CNCF는 새 분야가 생기면 자격증을 추가합니다. 제가 시작한 시점의 16개가 완주 시점에는 더 많을 수 있습니다. "16개를 다 따면 끝"이 아니라 "완주하는 순간의 전체 목록을 보유"해야 합니다.

**동시에 유효해야 합니다.** 각 자격증에는 유효 기간이 있습니다. 앞에서 딴 것이 만료되면 칭호를 받지 못합니다. 그래서 순서 못지않게 **속도**가 중요합니다. 2년 넘게 늘어지면 초반 자격증 갱신 비용이 추가로 듭니다.

## 순서 전략

범위가 겹치는 시험을 묶어서 연달아 보는 방식으로 잡았습니다.

| 단계 | 묶음 | 근거 |
|---|---|---|
| 1 | KCNA → CKA → CKAD | KCNA로 전체 지형을 익히고, CKA/CKAD는 리소스 범위가 크게 겹침 |
| 2 | KCSA → CKS | KCSA가 CKS의 이론 버전. CKS는 CKA 보유가 선행 조건 |
| 3 | LFCS | 실기 리눅스. CKS 준비 중 쌓인 셸 숙련도를 그대로 활용 |
| 4 | PCA → OTCA | 관측성 묶음 |
| 5 | CAPA → CGOA | Argo와 GitOps는 내용이 상당히 겹침 |
| 6 | ICA → CCA | 네트워킹 묶음 (서비스 메시 / eBPF) |
| 7 | KCA | 정책 관리. CKS에서 다룬 내용과 연결 |
| 8 | CBA → CNPA → CNPE | 플랫폼 엔지니어링. CNPE는 실기이자 최신 시험 |

1단계를 끝내면 중간 목표인 **Kubestronaut**(코어 5종) 칭호를 먼저 받을 수 있습니다. 16개를 한 번에 보는 것보다 동기 유지에 낫다고 판단했습니다.

## 기록 방식

각 후기는 같은 형식을 씁니다 — 시험 정보, 실제 준비 기간, 실습 환경, 출제 범위별 정리, **놓쳤던 것**, 다시 준비한다면.

자격증 후기는 결과보다 과정이 남을 때 쓸모가 있습니다. 특히 응시 **시점의 시험 버전**을 반드시 적습니다. 쿠버네티스는 버전이 빠르게 올라가서 1년 전 후기는 세부 내용이 맞지 않는 경우가 많습니다.

## 다음 글

첫 시험인 KCNA부터 시작했습니다 — [도전기 (1) — KCNA 공부 방법과 후기]({{< relref "/posts/golden-kubestronaut/01-kcna" >}})
