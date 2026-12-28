[Part 10. - Kubernetes 보안 및 권한 관리](../README.md)

# 10.05 Role과 RoleBinding

Role은 특정 영역에서 허용할 API 그룹과 리소스, 동작을 묶는다. RoleBinding은 같은 영역의 Role 또는 공용 ClusterRole을 참조해 대상 신원에 권한을 부여한다.

![다른 영역의 서비스 계정에 읽기 권한을 부여할 때 / 요청자 · 영역 A의 계정 · 원래 계정의 소속 유지 / 대상 연결 · 영역 B의 RoleBinding · A의 계정을 대상으로 지정 / 권한 규칙 · 영역 B의 Role · Pod 조회 동작 허용 / 적용 범위 · 영역 B · 해당 바인딩이 허용한 자원](diagram.png)

## 5.1 계정의 소속과 권한의 위치

다른 영역에 있는 ServiceAccount도 바인딩의 대상으로 지정할 수 있다. 계정의 신원은 원래 영역에 속하지만 해당 바인딩의 권한은 바인딩이 존재하는 영역에 적용된다. 여러 영역에서 같은 규칙을 재사용하려면 공용 역할과 영역별 바인딩을 조합한다.

## 5.2 역할 변경의 영향

Role의 규칙을 수정하면 그 역할을 참조하는 여러 바인딩에 영향을 준다. 한 사용자만 조정하려면 역할 정의 전체를 바꾸는 경우와 바인딩 대상을 바꾸는 경우의 차이를 살핀다.

---

[← RBAC](../Chapter%2004.%20-%20RBAC/README.md) · [전체 목차](../../README.md) · [ClusterRole과 ClusterRoleBinding →](../Chapter%2006.%20-%20ClusterRole과%20ClusterRoleBinding/README.md)
