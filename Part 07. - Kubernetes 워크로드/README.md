[전체 목차](../README.md)

# Part 07. - Kubernetes 워크로드

컨테이너를 다시 시작할지, 대체 Pod를 만들지, 작업을 성공으로 끝낼지는 서로 다른 정책이 결정한다. 실행 방식은 프로그램이 종료된 다음 시스템이 취할 행동을 기준으로 고를 수 있다.

![Deployment — 템플릿 변경 → 새 ReplicaSet → 준비 확인 → 구 버전 축소 / Job — Job 생성 → Pod 생성 → 프로그램 종료 → 성공 조건 판정 / Liveness, Readiness, Startup Probe — 초기화 → 시작 성공 → 준비 확인 → 트래픽 수신](overview.png)

Pod의 수명부터 복제본을 유지하는 워크로드와 완료 횟수를 관리하는 Job까지 다룬다. 마지막 세 장에서는 실패 관찰과 자원 조건을 구분한다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Pod](Chapter%2001.%20-%20Pod/README.md) | 공유되는 것과 분리되는 것 · 수명과 주소 |
| 02 | [Pod Lifecycle](Chapter%2002.%20-%20Pod%20Lifecycle/README.md) | 단계와 준비 조건 · 종료 유예 시간 |
| 03 | [Init Container와 Sidecar](Chapter%2003.%20-%20Init%20Container와%20Sidecar/README.md) | 종료 순서가 중요한 이유 · 재사용 가능한 준비 단계 |
| 04 | [ReplicaSet](Chapter%2004.%20-%20ReplicaSet/README.md) | 개별 Pod 삭제의 결과 · 일치하는 기존 객체 |
| 05 | [Deployment](Chapter%2005.%20-%20Deployment/README.md) | 전환 중 자원 수요 · 롤백의 기준 |
| 06 | [StatefulSet](Chapter%2006.%20-%20StatefulSet/README.md) | 정체성과 데이터 복제 · 순차 처리와 가용성 |
| 07 | [DaemonSet](Chapter%2007.%20-%20DaemonSet/README.md) | 노드에 종속되는 기능 · 실행량의 증가 단위 |
| 08 | [Job](Chapter%2008.%20-%20Job/README.md) | Job과 Deployment의 종료 해석 · 완료 수와 동시 실행 수 |
| 09 | [CronJob](Chapter%2009.%20-%20CronJob/README.md) | 실행 구간의 중첩 · 일시 정지와 이미 시작된 작업 |
| 10 | [Restart Policy와 Backoff Limit](Chapter%2010.%20-%20Restart%20Policy와%20Backoff%20Limit/README.md) | 같은 Pod와 새로운 시도 · 실패 원인에 따른 처리 |
| 11 | [Liveness, Readiness, Startup Probe](Chapter%2011.%20-%20Liveness,%20Readiness,%20Startup%20Probe/README.md) | 실패 후 조치 · 검사 간격과 판정 지연 |
| 12 | [Resource Requests와 Limits](Chapter%2012.%20-%20Resource%20Requests와%20Limits/README.md) | 배치 실패와 실행 실패 · 단위의 차이 |

## 참고 자료

- [Kubernetes 워크로드 관련 문서](https://kubernetes.io/docs/concepts/workloads/)
- [Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
