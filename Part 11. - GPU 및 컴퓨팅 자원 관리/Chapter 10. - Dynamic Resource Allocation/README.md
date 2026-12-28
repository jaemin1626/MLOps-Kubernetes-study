[Part 11. - GPU 및 컴퓨팅 자원 관리](../README.md)

# 11.10 Dynamic Resource Allocation

DRA는 장치의 속성과 요구 조건, 할당 결과를 API 객체로 표현한다. 드라이버가 ResourceSlice로 장치 정보를 게시하고 DeviceClass는 선택 가능한 장치의 범주를 정한다.

| 객체 | 표현하는 정보 | 사용 시점 |
| --- | --- | --- |
| ResourceSlice | 실제 장치와 속성 | 자원 게시 |
| DeviceClass | 장치 선택 범주 | 요청 조건 정의 |
| ResourceClaim | 개별 요청과 할당 상태 | 소비자와 장치 연결 |
| ResourceClaimTemplate | 요청의 공통 형식 | 작업별 요청 생성 |

## 10.1 요청과 소비의 분리

ResourceClaim은 필요한 장치를 기술하고 Pod는 해당 요청을 참조한다. 작업마다 독립 요청을 만들 때는 ResourceClaimTemplate을 사용할 수 있다. 설치된 API와 드라이버가 게시한 속성, 실제 장치 준비 기능을 각각 확인해야 한다.

## 10.2 장치 준비의 시점

요구 조건에 맞는 장치를 선택한 다음에도 노드에서 실제 접근을 준비하는 과정이 남는다. 장치 목록, Claim의 할당 결과, 소비 Pod의 준비 상태를 연결해 봐야 어느 단계가 대기 중인지 알 수 있다.

**연관 주제**　[보충 · GPU 예약과 실제 할당](../Chapter%2013.%20-%20보충%20·%20GPU%20예약과%20실제%20할당/README.md)

---

[← MIG와 Time-Slicing](../Chapter%2009.%20-%20MIG와%20Time-Slicing/README.md) · [전체 목차](../../README.md) · [GPU 자원 예약과 할당 →](../Chapter%2011.%20-%20GPU%20자원%20예약과%20할당/README.md)
