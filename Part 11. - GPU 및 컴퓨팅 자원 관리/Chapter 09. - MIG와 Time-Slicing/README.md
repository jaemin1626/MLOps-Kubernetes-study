[Part 11. - GPU 및 컴퓨팅 자원 관리](../README.md)

# 11.09 MIG와 Time-Slicing

MIG는 지원하는 GPU를 정해진 하드웨어 프로파일에 따라 분할한다. 시간 분할은 같은 물리 GPU를 사용하는 여러 작업의 실행을 번갈아 처리한다.

## 9.1 메모리와 성능의 격리

MIG 인스턴스는 정해진 메모리와 연산 자원 범위를 갖는다. NVIDIA 장치 플러그인의 시간 분할 복제본 수를 늘려도 물리 메모리나 연산 능력은 늘지 않고 복제본마다 같은 처리량도 보장되지 않는다. 서로 영향을 주면 안 되는 작업에는 이 차이가 중요하다.

## 9.2 모니터링 해석

시간 분할에서 여러 논리 요청이 하나의 장치를 공유하면 장치 전체 사용률만으로 사용자별 사용량을 나눌 수 없다. 물리 장치 수와 스케줄러에 보이는 논리 개수도 구분해 보고한다.

## 9.3 분할 자원의 의미

| 항목 | MIG | 장치 플러그인의 시간 분할 |
|---|---|---|
| 장치가 보이는 단위 | 지원되는 인스턴스 프로파일 | 같은 물리 장치의 논리 복제본 |
| 메모리 경계 | 프로파일에 지정된 범위 | 복제본별 전용 용량을 보장하지 않음 |
| 성능 간섭 | 하드웨어 분할로 일부 자원을 격리 | 동시에 실행되는 다른 작업의 영향을 받음 |

[NVIDIA · GPU 공유 방식](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)

---

[← Taint와 Toleration](../Chapter%2008.%20-%20Taint와%20Toleration/README.md) · [전체 목차](../../README.md) · [Dynamic Resource Allocation →](../Chapter%2010.%20-%20Dynamic%20Resource%20Allocation/README.md)
