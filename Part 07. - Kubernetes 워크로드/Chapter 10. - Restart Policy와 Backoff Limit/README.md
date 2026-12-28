[Part 07. - Kubernetes 워크로드](../README.md)

# 07.10 Restart Policy와 Backoff Limit

Pod의 재시작 정책은 노드에서 컨테이너가 종료됐을 때의 동작을 정한다. Job의 재시도 한도는 작업 전체에서 실패를 얼마나 허용할지 정한다.

| 설정 | 판단 단위 | 영향 |
| --- | --- | --- |
| restartPolicy | Pod 내부 컨테이너 | 같은 Pod에서의 재시작 |
| backoffLimit | Job의 실패 누적 | 추가 시도 허용 범위 |
| activeDeadlineSeconds | Job 전체의 활성 시간 | 남은 시도가 있어도 기한 적용 |

## 10.1 같은 Pod와 새로운 시도

Job의 Never 정책에서는 실패한 컨테이너를 같은 Pod 안에서 다시 시작하지 않아도 Job이 새 Pod를 만들 수 있다. OnFailure는 같은 Pod 안에서 재시작할 수 있고 그 횟수도 실패 계산에 반영될 수 있다. 기한을 두면 반복 실패 또는 장시간 대기의 전체 범위를 제한할 수 있다.

## 10.2 실패 원인에 따른 처리

일시적인 네트워크 장애는 재시도로 복구할 수 있지만 입력 형식 오류나 반복적인 메모리 부족은 환경을 바꾸기 전까지 지속될 가능성이 높다. 오류 종류에 따라 다시 시작할 범위를 다르게 잡는다.

**연관 주제**　[Job](../Chapter%2008.%20-%20Job/README.md)

---

[← CronJob](../Chapter%2009.%20-%20CronJob/README.md) · [전체 목차](../../README.md) · [Liveness, Readiness, Startup Probe →](../Chapter%2011.%20-%20Liveness,%20Readiness,%20Startup%20Probe/README.md)
