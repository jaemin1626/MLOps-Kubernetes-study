[Part 10. - Kubernetes 보안 및 권한 관리](../README.md)

# 10.06 ClusterRole과 ClusterRoleBinding

ClusterRole은 특정 네임스페이스에 소속되지 않는 권한 규칙이다. 노드 같은 전역 자원이나 여러 영역에서 반복해 사용할 동작을 정의한다.

| 규칙 정의 | 연결 방식 | 권한이 적용되는 범위 |
| --- | --- | --- |
| Role | RoleBinding | 같은 네임스페이스 |
| ClusterRole | RoleBinding | 바인딩이 있는 영역의 관련 자원 |
| ClusterRole | ClusterRoleBinding | 규칙에 명시된 클러스터 전역 대상 |

## 6.1 권한을 넓히는 지점

같은 ClusterRole을 RoleBinding으로 연결하면 그 영역의 관련 자원에 적용되고 ClusterRoleBinding으로 연결하면 클러스터 전역에서 적용된다. 특정 영역의 로그 수집기가 다른 모든 영역의 로그까지 볼 필요가 있는지는 바인딩 범위에서 결정한다.

## 6.2 클러스터 범위 자원

Node와 PersistentVolume은 특정 Namespace에 속하지 않는다. 한 네임스페이스의 RoleBinding을 통해 전역 객체 관리 권한을 부여할 수 있다고 가정하면 실제 권한 검사에서 거부된다.

---

[← Role과 RoleBinding](../Chapter%2005.%20-%20Role과%20RoleBinding/README.md) · [전체 목차](../../README.md) · [Admission Controller →](../Chapter%2007.%20-%20Admission%20Controller/README.md)
