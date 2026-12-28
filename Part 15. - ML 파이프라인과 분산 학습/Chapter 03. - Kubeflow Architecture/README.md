[Part 15. - ML 파이프라인과 분산 학습](../README.md)

# 15.03 Kubeflow Architecture

Kubeflow는 Kubernetes 기반의 개발 환경, 파이프라인, 학습과 최적화 등을 다루는 프로젝트의 모음이다. 필요한 구성 요소를 선택하면 각 기능의 API와 관리 주체도 달라진다.

| 구성 요소 | 관리 대상 | 다음 단계와 연결되는 정보 |
| --- | --- | --- |
| 개발 환경 | 노트북과 파일 | 실행 가능한 소스 |
| Pipelines | 단계와 의존 관계 | 실행 식별자와 출력 |
| Trainer | 학습 런타임과 작업자 | 학습 결과 |
| Katib | 탐색 설정과 후보 | 후보별 목적 지표 |

## 3.1 제어 객체와 데이터의 경로

작업 명세와 상태는 API와 관리 구성 요소가 다루고 학습 데이터와 가중치는 실행 Pod가 저장소를 통해 읽고 쓴다. 대시보드 접속 권한과 개별 작업이 저장소를 읽을 권한은 별도로 해결해야 한다.

## 3.2 설치 조합의 영향

노트북 환경을 사용한다고 파이프라인과 분산 학습 기능도 준비됐다고 볼 수 없다. 설치된 구성 요소별 API와 스토리지, 네임스페이스 정책이 맞물려야 한 사용자의 작업 흐름이 이어진다.

**연관 주제**　[Custom Resource Definition](../../Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2003.%20-%20Custom%20Resource%20Definition/README.md)

---

[← Workflow와 DAG](../Chapter%2002.%20-%20Workflow와%20DAG/README.md) · [전체 목차](../../README.md) · [Kubeflow Pipelines →](../Chapter%2004.%20-%20Kubeflow%20Pipelines/README.md)
