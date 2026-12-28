[Part 07. - Kubernetes 워크로드](../README.md)

# 07.07 DaemonSet

DaemonSet은 선택 조건에 맞는 노드에 에이전트 Pod를 배치한다. 노드가 추가되면 관리 대상 집합이 달라져 새 복제본이 필요해진다.

![노드 조건에 따라 달라지는 DaemonSet 배치 / 배치 조건 · GPU 노드 / 노드 A → GPU 있음 → 에이전트 실행 / 노드 B → GPU 있음 → 에이전트 실행 / 노드 C → CPU 전용 → 대상에서 제외](diagram.png)

## 7.1 노드에 종속되는 기능

장치 플러그인이나 로컬 로그 수집기는 관찰할 하드웨어와 파일이 있는 노드에서 실행돼야 한다. 조건에 맞지 않는 노드까지 배포하면 불필요한 자원을 쓰거나 장치 탐색에 실패한다. 노드별 권한과 접근 경로를 최소화한다.

## 7.2 실행량의 증가 단위

Deployment는 목표 개수를 바꿔 복제본을 늘리지만 DaemonSet의 총량은 대상 노드 수에 따라 변한다. 노드별 에이전트가 소비할 메모리와 CPU도 노드 용량 계획에 포함한다.

---

[← StatefulSet](../Chapter%2006.%20-%20StatefulSet/README.md) · [전체 목차](../../README.md) · [Job →](../Chapter%2008.%20-%20Job/README.md)
