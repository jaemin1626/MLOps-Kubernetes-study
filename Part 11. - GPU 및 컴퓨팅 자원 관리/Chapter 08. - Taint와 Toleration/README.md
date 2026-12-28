[Part 11. - GPU 및 컴퓨팅 자원 관리](../README.md)

# 11.08 Taint와 Toleration

노드의 taint는 특정 작업의 배치를 제한하고 Pod의 toleration은 해당 제한을 감수할 수 있음을 표시한다. 허용 조건을 만족해도 그 노드로 배치된다는 보장은 없다.

| 효과 | 허용 조건이 없는 새 Pod | 기존 Pod |
| --- | --- | --- |
| NoSchedule | 배치 제한 | 이 효과만으로는 유지 |
| PreferNoSchedule | 가능하면 회피 | 유지 |
| NoExecute | 배치 제한 | 허용 여부에 따라 퇴거 |

## 8.1 효과에 따른 차이

NoSchedule은 허용되지 않은 새 배치를 막고 PreferNoSchedule은 가능한 경우 피하도록 한다. NoExecute는 이미 실행 중인 대상의 퇴거에도 관여한다. 전용 풀을 설계할 때는 다른 작업의 진입을 막는 조건과 전용 작업을 그 풀로 유도하는 조건을 구분한다.

## 8.2 권한 정책의 필요성

일반 사용자가 임의의 toleration을 추가할 수 있다면 운영자가 정한 전용 노드 정책을 보장하기 어렵다. 허용할 Pod 명세의 범위와 스케줄링 조건을 함께 관리한다.

---

[← Node Selector와 Affinity](../Chapter%2007.%20-%20Node%20Selector와%20Affinity/README.md) · [전체 목차](../../README.md) · [MIG와 Time-Slicing →](../Chapter%2009.%20-%20MIG와%20Time-Slicing/README.md)
