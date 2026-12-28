[Part 7. - Kubernetes 워크로드](../README.md)

# 07.12 Resource Requests와 Limits

요청량은 노드 배치 시 계산에 쓰이는 자원 약속이고 한도는 실행 중 소비를 제한하는 기준이다. CPU는 시간에 따라 나눠 쓸 수 있지만 메모리는 이미 할당한 내용을 즉시 회수하기 어렵다.

| 자원 | 배치 판단 | 실행 중 한도의 영향 |
| --- | --- | --- |
| CPU | 요청한 연산 자원 | 사용 시간 제한 |
| 메모리 | 요청한 메모리 양 | 회수 실패 시 종료 가능 |
| GPU | 장치 플러그인의 가용 개수 | 할당된 장치에 접근 |

## 12.1 배치 실패와 실행 실패

노드의 실시간 CPU 사용률이 낮아도 요청량 합계가 배치 여유를 소진했을 수 있다. 반대로 작은 메모리 요청으로 배치에 성공해도 실행 중 메모리 부족으로 종료될 수 있다. 평균뿐 아니라 초기화와 체크포인트 저장 시의 최고 사용량도 고려한다.

## 12.2 단위의 차이

CPU 요청은 밀리코어처럼 분수로 표시할 수 있다. 메모리는 바이트 단위로 계산하며 십진 기가바이트와 이진 기비바이트는 값이 다르다. 장치 플러그인의 GPU 개수는 일반적으로 정수 단위로 다룬다.

---

[← Liveness, Readiness, Startup Probe](../Chapter%2011.%20-%20Liveness,%20Readiness,%20Startup%20Probe/README.md) · [전체 목차](../../README.md) · [Kubernetes Network Model →](../../Part%208.%20-%20Kubernetes%20네트워크/Chapter%201.%20-%20Kubernetes%20Network%20Model/README.md)
