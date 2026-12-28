[전체 목차](../README.md)

# Part 05. - Kubernetes 아키텍처

Kubernetes의 여러 프로그램은 API에 기록한 상태를 매개로 협력한다. 명세를 제출한 클라이언트가 실행 노드와 직접 연결되지 않아도 작업이 진행되는 이유다.

![API Server — 신원 확인 → 권한 확인 → 정책과 검증 → 객체 저장 / Scheduler — 미배정 Pod → 후보 필터링 → 점수 계산 → 배정 기록 / kubelet — Pod 확인 → 실행 환경 준비 → 런타임 요청 → 상태 갱신](overview.png)

각 구성 요소가 어떤 객체를 읽고 어떤 결과를 남기는지 살펴본다. 실제 상태를 나중에 다시 관찰하는 조정 루프가 각 단계를 잇는다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Container Orchestration의 필요성](Chapter%2001.%20-%20Container%20Orchestration의%20필요성/README.md) | 복구의 기준 · 배치와 복구의 의존성 |
| 02 | [Kubernetes의 개념](Chapter%2002.%20-%20Kubernetes의%20개념/README.md) | 선언과 실행의 시차 · 객체 사이의 느슨한 결합 |
| 03 | [Kubernetes와 K3s](Chapter%2003.%20-%20Kubernetes와%20K3s/README.md) | Server와 Agent · 배포판에서 달라지는 범위 |
| 04 | [Cluster와 Node](Chapter%2004.%20-%20Cluster와%20Node/README.md) | 등록과 배치 가능성 · 하트비트의 의미 |
| 05 | [Control Plane과 Worker Node](Chapter%2005.%20-%20Control%20Plane과%20Worker%20Node/README.md) | 제어 연결이 끊겼을 때 · 고가용성의 두 축 |
| 06 | [API Server](Chapter%2006.%20-%20API%20Server/README.md) | 요청 처리의 범위 · 동시 변경의 처리 |
| 07 | [etcd와 클러스터 상태 저장](Chapter%2007.%20-%20etcd와%20클러스터%20상태%20저장/README.md) | 정족수와 복구 범위 · 상태 저장소의 부하 |
| 08 | [Scheduler](Chapter%2008.%20-%20Scheduler/README.md) | 필터링과 점수화 · 배정 이후의 변화 |
| 09 | [Controller Manager](Chapter%2009.%20-%20Controller%20Manager/README.md) | 소유 관계 · 서로 다른 조정 속도 |
| 10 | [kubelet](Chapter%2010.%20-%20kubelet/README.md) | 실행 실패의 위치 · 상태 보고의 한계 |
| 11 | [kube-proxy](Chapter%2011.%20-%20kube-proxy/README.md) | 제어와 전달의 분리 · 서비스 이름과의 관계 |
| 12 | [Container Runtime Interface](Chapter%2012.%20-%20Container%20Runtime%20Interface/README.md) | Pod 샌드박스 · CRI와 OCI |
| 13 | [Desired State와 Reconciliation](Chapter%2013.%20-%20Desired%20State와%20Reconciliation/README.md) | 중복 처리의 안전성 · 실패를 다루는 주기 |

## 참고 자료

- [Kubernetes 아키텍처 관련 문서](https://kubernetes.io/docs/concepts/architecture/)
- [K3s](https://docs.k3s.io/architecture)
