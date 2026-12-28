[전체 목차](../README.md)

# Part 15. - ML 파이프라인과 분산 학습

여러 GPU를 한 모델에 쓰는 작업과 서로 다른 후보 설정을 동시에 시험하는 작업은 장치 사이의 통신과 실패 영향이 다르다. 두 경우 모두 작업을 어디에서 나누고 어떤 상태를 다시 합칠지 정해야 한다.

![Workflow와 DAG — 공통 입력 → 분기 → 독립 실행 → 합류 / Data Parallelism — 표본 분할 → 개별 기울기 → 집단 통신 → 동기 갱신 / Katib — Experiment → 후보 제안 → Trial 실행 → 지표 수집](overview.png)

단계별 병렬 실행, 단일 학습의 분산, 여러 독립 실험의 탐색 순으로 병렬화 단위를 구분한다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Machine Learning Pipeline](Chapter%2001.%20-%20Machine%20Learning%20Pipeline/README.md) | 단계를 나누는 기준 · 단계별 자원 차이 |
| 02 | [Workflow와 DAG](Chapter%2002.%20-%20Workflow와%20DAG/README.md) | 의존성과 병렬성 · 반복과 그래프 |
| 03 | [Kubeflow Architecture](Chapter%2003.%20-%20Kubeflow%20Architecture/README.md) | 제어 객체와 데이터의 경로 · 설치 조합의 영향 |
| 04 | [Kubeflow Pipelines](Chapter%2004.%20-%20Kubeflow%20Pipelines/README.md) | 캐시를 재사용하는 조건 · 입력과 출력의 종류 |
| 05 | [Kubeflow Trainer](Chapter%2005.%20-%20Kubeflow%20Trainer/README.md) | 분산 실행의 책임 · 부분 실패 |
| 06 | [분산 학습의 기본 개념](Chapter%2006.%20-%20분산%20학습의%20기본%20개념/README.md) | 동기화 비용 · 확장 효율 |
| 07 | [Data Parallelism](Chapter%2007.%20-%20Data%20Parallelism/README.md) | 전역 배치 크기 · 표본 수가 다른 작업자 |
| 08 | [Model Parallelism](Chapter%2008.%20-%20Model%20Parallelism/README.md) | 나누는 위치의 비용 · 메모리 분산과 연산 분할 |
| 09 | [Ray와 KubeRay](Chapter%2009.%20-%20Ray와%20KubeRay/README.md) | 두 스케줄러의 관계 · 논리 요청과 실제 사용 |
| 10 | [Hyperparameter Optimization](Chapter%2010.%20-%20Hyperparameter%20Optimization/README.md) | 비교 기준의 안정성 · 여러 목표의 비교 |
| 11 | [Optuna](Chapter%2011.%20-%20Optuna/README.md) | Sampler와 Pruner · 탐색 이력의 저장 |
| 12 | [Katib](Chapter%2012.%20-%20Katib/README.md) | 탐색 실패와 실행 실패 · 대기 시간과 예산 |
| 13 | [Ray Tune](Chapter%2013.%20-%20Ray%20Tune/README.md) | 시도별 자원 예산 · 조기 중단의 비용 |

## 참고 자료

- [ML 파이프라인과 분산 학습 관련 문서](https://www.kubeflow.org/docs/components/)
- [Ray](https://docs.ray.io/en/latest/)
