[Part 05. - Kubernetes 아키텍처](../README.md)

# 05.09 Controller Manager

컨트롤러 매니저는 여러 리소스의 조정 루프를 실행한다. 각 루프가 담당하는 객체와 만들어 내는 객체는 다르다. 이 분업 덕분에 한 컨트롤러가 모든 하위 실행 과정을 직접 호출할 필요가 없다.

| 제어기 | 관찰할 대상 | 주요 변경 |
| --- | --- | --- |
| Deployment | 배포 명세와 버전 | ReplicaSet 구성 |
| ReplicaSet | 목표 수와 활성 Pod | Pod 생성과 삭제 |
| Job | 성공 횟수와 실패 상태 | 추가 시도와 완료 판정 |

## 9.1 소유 관계

Deployment 컨트롤러가 ReplicaSet을 만들고 ReplicaSet 컨트롤러가 Pod 수를 맞춘다. 하위 객체의 소유자 참조는 상위 객체와의 관계를 기록한다. 삭제 시 전파 정책에 따라 하위 객체를 정리하거나 남길 수 있다.

## 9.2 서로 다른 조정 속도

상위 객체가 변경된 직후에는 하위 객체 수와 준비된 복제본 수가 다를 수 있다. 하나의 시점에서 본 숫자보다 상태가 어느 방향으로 변하고 있는지를 보면 정상적인 배포와 정체를 구분하기 쉽다.

**연관 주제**　[Job](../../Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2008.%20-%20Job/README.md)

---

[← Scheduler](../Chapter%2008.%20-%20Scheduler/README.md) · [전체 목차](../../README.md) · [kubelet →](../Chapter%2010.%20-%20kubelet/README.md)
