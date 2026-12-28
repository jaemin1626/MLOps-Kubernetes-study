[Part 05. - Kubernetes 아키텍처](../README.md)

# 05.04 Cluster와 Node

클러스터는 하나의 제어 체계에서 관리되는 노드 집합이다. Node 객체는 서버의 주소, 자원, 상태 조건과 라벨 등을 API에 표현한다. 물리 장비와 가상 머신 모두 노드가 될 수 있다.

| 자원 정보 | 나타내는 값 | 해석 |
| --- | --- | --- |
| Capacity | 노드가 보고한 총량 | 물리적 기반 |
| Allocatable | Pod에 배치 가능한 총량 | 시스템 예약분 반영 |
| 기존 요청량 | 이미 배정한 Pod의 요청 합 | 새 배치의 여유 계산 |
| 관측 사용량 | 측정 구간의 소비량 | 부하와 병목 분석 |

## 4.1 등록과 배치 가능성

등록된 노드라도 준비 상태, 신규 배치 금지 설정, 장치 상태에 따라 작업을 받지 못한다. 총량인 Capacity와 시스템 사용분 등을 반영한 Allocatable을 구분한다. 배치 시에는 이미 약속한 요청량도 차감해 판단한다.

## 4.2 HeartBeat의 의미

kubelet은 Node 상태 보고와 Lease 갱신 등으로 생존 정보를 전달한다. 주기적인 갱신이 멈추면 중앙에서 상태를 확신할 수 없게 된다. 실제 전원 장애와 네트워크 단절 모두 가능한 원인이다.

---

[← Kubernetes와 K3s](../Chapter%2003.%20-%20Kubernetes와%20K3s/README.md) · [전체 목차](../../README.md) · [Control Plane과 Worker Node →](../Chapter%2005.%20-%20Control%20Plane과%20Worker%20Node/README.md)
