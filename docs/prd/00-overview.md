# 00. 제품 개요

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| FlagPilot | 0.2 | 2026-12-12 | 전체 |

> 기본 가정: 1인 개발자, 월 예산 $0(무료 도구 및 로컬 환경·GitHub Actions 활용), 기간 8주(2주 × 4개 마일스톤), 초기 동료 및 테스트 그룹 대상

## 1. 한 줄 정의

**1인·소규모 개발자**가 **경량 기능 플래그와 A/B 실험을 빠르게 적용하고 2주 단위 지표를 추적할 때** **FlagPilot**을 통해 **일관된 variant 배정과 일별 전환·로그 검증 결과**를 얻는다.

## 2. 비전과 현재 단계

- 비전 (3년): 복잡한 인프라 없이도 누구나 가설 중심으로 기능을 배포하고 실험 결과를 바탕으로 제품을 개선하는 개발 워크플로우 표준
- 현재 단계: MS0 진행 중 (E1 14일 시뮬레이션 및 M2 집계 완료, E3 H1 검증 계획)
- 이번 PRD의 범위: MS0~MS3 (8주, 2026-12-01 ~ 2027-01-25)

## 3. Lean Canvas 요약

| 칸 | 내용 (2줄 이내) | 상세 |
|---|---|---|
| 문제 | 상용 SaaS 설정 부담, variant 할당 및 로그 분산, 14일 지표 연결의 번거로움 | [01](01-problem-and-hypotheses.md) |
| 고객 세그먼트 | 1인·소규모 프로젝트 개발자 (수업·사이드 프로젝트·오픈소스) | [02](02-target-customer.md) |
| 고유 가치 제안 | 경량 플래그 3개와 A/B 2개 variant의 일관된 할당 및 14일 지표 집계 제공 | [03](03-solution-and-mvp.md) |
| 솔루션 | 플래그 제어, 해시 기반 variant 배정, 노출·전환 이벤트 기록, 14일 집계 | [03](03-solution-and-mvp.md) |
| 채널 | 첫 10명 동료·테스트 그룹 확보 → GitHub·커뮤니티 공유를 통한 100명 유입 목표 | [02](02-target-customer.md) |
| 수익 흐름 | 초기 검증 단계 (M4 측정만 진행, 추후 유료 플랜 검토) | [05](05-metrics.md) |
| 비용 구조 | 예상 월 $0 (로컬 Python, JSON/CSV 및 GitHub Actions 기반) | [08](08-tech-stack.md) |
| 핵심 지표 | NSM 주간 실험 완료 건수, M1 ≥ 80%, M2 ≥ 25%, M3 ≥ 90%, M5 ≥ 10% | [05](05-metrics.md) |
| 경쟁 우위 | 가설 ID(`H#`), 측정 임계값 및 로그가 연결된 검증 중심 경량 워크플로우 | [10](10-risks-and-pivot.md) |

## 4. 문서 맵

| 파일 | 답하는 질문 | 변경 빈도 |
|---|---|---|
| [01-problem-and-hypotheses](01-problem-and-hypotheses.md) | 무엇이 틀리면 제품이 실패하는가? | 사이클마다 |
| [02-target-customer](02-target-customer.md) | 첫 10명은 누구인가? | 세그먼트 Pivot 시 |
| [03-solution-and-mvp](03-solution-and-mvp.md) | 가장 적은 비용으로 검증할 제품은 무엇인가? | 사이클마다 |
| [04-requirements](04-requirements.md) | 개발자는 무엇을 만드는가? | MVP 범위 변경 시 |
| [05-metrics](05-metrics.md) | 어떤 숫자로 판단하는가? | 목표치 보정 시 |
| [06-experiment-plan](06-experiment-plan.md) | 어떻게 검증하는가? | 사이클마다 |
| [07-team](07-team.md) | 누가 수행하는가? | 마일스톤 통과 시 |
| [08-tech-stack](08-tech-stack.md) | 무엇으로 만들고, 왜 선택했는가? | 기술 변경 시 |
| [09-milestones](09-milestones.md) | 언제 무엇을 확인하고 다음 단계로 넘어가는가? | 사이클마다 |
| [10-risks-and-pivot](10-risks-and-pivot.md) | 어떤 조건에서 방향을 바꾸는가? | Pivot 시 |
| [11-bml-log](11-bml-log.md) | 무엇을 만들고, 측정하고, 배웠는가? | 사이클마다 추가 |# 00. 제품 개요

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| FlagPilot | 0.2 | 2026-12-12 | 전체 |

> 기본 가정: 1인 개발자, 월 예산 $0(무료 도구 및 로컬 환경·GitHub Actions 활용), 기간 8주(2주 × 4개 마일스톤), 초기 동료 및 테스트 그룹 대상

## 1. 한 줄 정의

**1인·소규모 개발자**가 **경량 기능 플래그와 A/B 실험을 빠르게 적용하고 2주 단위 지표를 추적할 때** **FlagPilot**을 통해 **일관된 variant 배정과 일별 전환·로그 검증 결과**를 얻는다.

## 2. 비전과 현재 단계

- 비전 (3년): 복잡한 인프라 없이도 누구나 가설 중심으로 기능을 배포하고 실험 결과를 바탕으로 제품을 개선하는 개발 워크플로우 표준
- 현재 단계: MS0 진행 중 (E1 14일 시뮬레이션 및 M2 집계 완료, E3 H1 검증 계획)
- 이번 PRD의 범위: MS0~MS3 (8주, 2026-12-01 ~ 2027-01-25)

## 3. Lean Canvas 요약

| 칸 | 내용 (2줄 이내) | 상세 |
|---|---|---|
| 문제 | 상용 SaaS 설정 부담, variant 할당 및 로그 분산, 14일 지표 연결의 번거로움 | [01](01-problem-and-hypotheses.md) |
| 고객 세그먼트 | 1인·소규모 프로젝트 개발자 (수업·사이드 프로젝트·오픈소스) | [02](02-target-customer.md) |
| 고유 가치 제안 | 경량 플래그 3개와 A/B 2개 variant의 일관된 할당 및 14일 지표 집계 제공 | [03](03-solution-and-mvp.md) |
| 솔루션 | 플래그 제어, 해시 기반 variant 배정, 노출·전환 이벤트 기록, 14일 집계 | [03](03-solution-and-mvp.md) |
| 채널 | 첫 10명 동료·테스트 그룹 확보 → GitHub·커뮤니티 공유를 통한 100명 유입 목표 | [02](02-target-customer.md) |
| 수익 흐름 | 초기 검증 단계 (M4 측정만 진행, 추후 유료 플랜 검토) | [05](05-metrics.md) |
| 비용 구조 | 예상 월 $0 (로컬 Python, JSON/CSV 및 GitHub Actions 기반) | [08](08-tech-stack.md) |
| 핵심 지표 | NSM 주간 실험 완료 건수, M1 ≥ 80%, M2 ≥ 25%, M3 ≥ 90%, M5 ≥ 10% | [05](05-metrics.md) |
| 경쟁 우위 | 가설 ID(`H#`), 측정 임계값 및 로그가 연결된 검증 중심 경량 워크플로우 | [10](10-risks-and-pivot.md) |

## 4. 문서 맵

| 파일 | 답하는 질문 | 변경 빈도 |
|---|---|---|
| [01-problem-and-hypotheses](01-problem-and-hypotheses.md) | 무엇이 틀리면 제품이 실패하는가? | 사이클마다 |
| [02-target-customer](02-target-customer.md) | 첫 10명은 누구인가? | 세그먼트 Pivot 시 |
| [03-solution-and-mvp](03-solution-and-mvp.md) | 가장 적은 비용으로 검증할 제품은 무엇인가? | 사이클마다 |
| [04-requirements](04-requirements.md) | 개발자는 무엇을 만드는가? | MVP 범위 변경 시 |
| [05-metrics](05-metrics.md) | 어떤 숫자로 판단하는가? | 목표치 보정 시 |
| [06-experiment-plan](06-experiment-plan.md) | 어떻게 검증하는가? | 사이클마다 |
| [07-team](07-team.md) | 누가 수행하는가? | 마일스톤 통과 시 |
| [08-tech-stack](08-tech-stack.md) | 무엇으로 만들고, 왜 선택했는가? | 기술 변경 시 |
| [09-milestones](09-milestones.md) | 언제 무엇을 확인하고 다음 단계로 넘어가는가? | 사이클마다 |
| [10-risks-and-pivot](10-risks-and-pivot.md) | 어떤 조건에서 방향을 바꾸는가? | Pivot 시 |
| [11-bml-log](11-bml-log.md) | 무엇을 만들고, 측정하고, 배웠는가? | 사이클마다 추가 |