[전체 목차](../README.md)

# Part 11. - GPU 및 컴퓨팅 자원 관리

GPU 사용률은 짧은 시간의 연산 활동을 나타낸다. 예약은 앞으로의 사용 권리이고 할당은 현재 작업과 장치 사이의 연결이다. 이 정보는 측정 단위와 갱신 주기가 다르다.

![NVIDIA Device Plugin — 장치 발견 → kubelet 등록 → 가용량 보고 → 장치 접근 준비 / Kubernetes GPU Scheduling — 장치 요청 → 노드별 여유 → 조건 교집합 → 노드 확정 / GPU 예약과 실제 할당 — 예약 확정 → 실행 전 대조 → 장치 점유 → 해제 확인](overview.png)

하드웨어와 드라이버, 클러스터에 장치를 알리는 방법, 배치와 공유 정책을 살핀 뒤 시간 기반 예약을 실제 실행과 연결한다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [GPU Architecture](Chapter%2001.%20-%20GPU%20Architecture/README.md) | 병렬성이 성능으로 이어지는 조건 · 처리량과 지연 시간 |
| 02 | [CUDA와 NVIDIA Driver](Chapter%2002.%20-%20CUDA와%20NVIDIA%20Driver/README.md) | 버전 표시의 의미 · 실행과 빌드 |
| 03 | [GPU Memory와 연산 자원](Chapter%2003.%20-%20GPU%20Memory와%20연산%20자원/README.md) | 최대 사용량의 결정 요인 · 메모리 절감의 대가 |
| 04 | [NVIDIA Device Plugin](Chapter%2004.%20-%20NVIDIA%20Device%20Plugin/README.md) | 노드 선택 이후 · 건강 상태의 변화 |
| 05 | [GPU Operator](Chapter%2005.%20-%20GPU%20Operator/README.md) | 관리 주체의 경계 · 구성 완료의 판단 |
| 06 | [Kubernetes GPU Scheduling](Chapter%2006.%20-%20Kubernetes%20GPU%20Scheduling/README.md) | 클러스터 총량과 단일 노드의 차이 · 단편화 |
| 07 | [Node Selector와 Affinity](Chapter%2007.%20-%20Node%20Selector와%20Affinity/README.md) | 필수 조건과 선호 조건 · 장치 속성과 노드 속성 |
| 08 | [Taint와 Toleration](Chapter%2008.%20-%20Taint와%20Toleration/README.md) | 효과에 따른 차이 · 권한 정책의 필요성 |
| 09 | [MIG와 Time-Slicing](Chapter%2009.%20-%20MIG와%20Time-Slicing/README.md) | 메모리와 성능의 격리 · 모니터링 해석 |
| 10 | [Dynamic Resource Allocation](Chapter%2010.%20-%20Dynamic%20Resource%20Allocation/README.md) | 요청과 소비의 분리 · 장치 준비의 시점 |
| 11 | [GPU 자원 예약과 할당](Chapter%2011.%20-%20GPU%20자원%20예약과%20할당/README.md) | 적합도보다 먼저 검사할 조건 · 예약과 점유의 불일치 |
| 12 | [GPU 모니터링과 DCGM](Chapter%2012.%20-%20GPU%20모니터링과%20DCGM/README.md) | 순간값과 누적값 · 누락된 관측값 |
| 13 | [보충 · GPU 예약과 실제 할당](Chapter%2013.%20-%20보충%20·%20GPU%20예약과%20실제%20할당/README.md) | 시간대와 실제 점유의 경계 · 번호가 필요한 예약 |

## 참고 자료

- [GPU 및 컴퓨팅 자원 관리 관련 문서](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)
- [NVIDIA GPU 공유](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)
