[Part 06. - Kubernetes API와 리소스](../README.md)

# 06.09 Namespace

Namespace는 클러스터 안에서 이름과 권한, 사용량 정책을 구분하는 논리적 범위다. 같은 이름의 Service를 여러 영역에서 독립적으로 사용할 수 있다.

| 범위 | 대표 객체 | 이름이 겹칠 수 있는 범위 |
| --- | --- | --- |
| 네임스페이스 | Pod · Job · PVC | 서로 다른 영역에서 같은 종류와 이름 허용 |
| 클러스터 | Node · PV | 클러스터 안에서 같은 종류의 이름은 고유 |

## 9.1 적용 범위의 경계

Pod가 보통 직접 참조하는 ConfigMap과 PVC는 같은 영역에 있어야 한다. 반면 물리 저장소를 표현하는 PV는 클러스터 전체 범위다. 팀마다 영역을 나눠도 노드와 네트워크 자원은 공유할 수 있어 별도 격리 정책을 고려한다.

## 9.2 삭제 범위

영역 전체를 삭제하는 요청은 그 안의 여러 종류에 영향을 준다. 하위 객체의 정리 단계가 완료되지 않으면 Namespace도 종료 중 상태로 남을 수 있다. 외부 저장소는 별도 회수 정책에 따른다.

---

[← Create, Apply, Patch, Delete](../Chapter%2008.%20-%20Create,%20Apply,%20Patch,%20Delete/README.md) · [전체 목차](../../README.md) · [Label과 Selector →](../Chapter%2010.%20-%20Label과%20Selector/README.md)
