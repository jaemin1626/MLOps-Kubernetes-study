[Part 09. - Kubernetes 설정 및 스토리지](../README.md)

# 09.07 StorageClass

StorageClass는 저장소 제공자와 생성 옵션, 바인딩 시점 등 운영자가 제공할 저장소 정책을 이름으로 묶는다. PVC는 이 이름을 선택해 원하는 제공 방식을 요청한다.

| 구분 | Immediate | WaitForFirstConsumer |
| --- | --- | --- |
| 결정 시점 | PVC 생성 시점부터 | 사용할 Pod가 만들어진 뒤 |
| 위치 고려 | 소비 Pod 정보가 없을 수 있음 | 배치 조건과 함께 판단 |
| 대기 해석 | 제공자와 용량 확인 | 실제 소비자가 있는지 확인 |

## 7.1 즉시 생성과 지연 생성

즉시 바인딩하면 Pod의 배치 조건을 알기 전에 저장소의 위치가 정해질 수 있다. WaitForFirstConsumer는 볼륨을 사용할 Pod가 나타날 때까지 결정을 미뤄 노드 조건과 저장소 토폴로지를 함께 고려한다.

## 7.2 기본 클래스

명시적으로 클래스를 지정하지 않은 요청에는 기본 클래스가 선택될 수 있다. 같은 명세를 다른 클러스터로 옮길 때 저장 성능과 회수 정책이 달라질 수 있는 지점이다.

---

[← PersistentVolumeClaim](../Chapter%2006.%20-%20PersistentVolumeClaim/README.md) · [전체 목차](../../README.md) · [CSI →](../Chapter%2008.%20-%20CSI/README.md)
