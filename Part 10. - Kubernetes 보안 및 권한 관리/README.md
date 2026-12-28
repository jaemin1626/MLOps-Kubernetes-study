[전체 목차](../README.md)

# Part 10. - Kubernetes 보안 및 권한 관리

API에 요청한 주체, 실제로 실행될 프로그램의 신원, 컨테이너 안에서 파일을 여는 운영체제 사용자는 서로 다를 수 있다. 권한 문제를 조사할 때는 거부가 발생한 경계부터 확인한다.

![Authentication — 자격 제시 → 유효성 검증 → 신원 확인 → 그룹 정보 / Authorization — 신원 → 요청 속성 → 규칙 평가 → 허용 판단 / Admission Controller — 인가 통과 → 변경 처리 → 검증 처리 → 저장](overview.png)

요청의 신원 확인과 권한 검사에서 출발해 승인 정책과 프로세스 실행 권한으로 범위를 넓힌다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Authentication](Chapter%2001.%20-%20Authentication/README.md) | 신뢰 범위 · 인증 실패의 경계 |
| 02 | [Authorization](Chapter%2002.%20-%20Authorization/README.md) | 조회 동작의 차이 · 요청 동작과 내부 효과 |
| 03 | [ServiceAccount](Chapter%2003.%20-%20ServiceAccount/README.md) | 자격의 전달과 만료 · 사람과 프로그램의 분리 |
| 04 | [RBAC](Chapter%2004.%20-%20RBAC/README.md) | 권한 회수의 범위 · 새 리소스가 추가될 때 |
| 05 | [Role과 RoleBinding](Chapter%2005.%20-%20Role과%20RoleBinding/README.md) | 계정의 소속과 권한의 위치 · 역할 변경의 영향 |
| 06 | [ClusterRole과 ClusterRoleBinding](Chapter%2006.%20-%20ClusterRole과%20ClusterRoleBinding/README.md) | 권한을 넓히는 지점 · 클러스터 범위 자원 |
| 07 | [Admission Controller](Chapter%2007.%20-%20Admission%20Controller/README.md) | 변경과 검증의 순서 · 생성과 갱신 |
| 08 | [Security Context](Chapter%2008.%20-%20Security%20Context/README.md) | 실행 권한과 저장소 · 프로세스 권한과 API 권한 |
| 09 | [Pod Security Standards](Chapter%2009.%20-%20Pod%20Security%20Standards/README.md) | 경고와 강제의 차이 · 표준의 범위 |
| 10 | [멀티테넌시와 사용자 격리](Chapter%2010.%20-%20멀티테넌시와%20사용자%20격리/README.md) | 신뢰 수준과 장애 전파 · 공정성과 한도 |

## 참고 자료

- [Kubernetes 보안 및 권한 관리 관련 문서](https://kubernetes.io/docs/reference/access-authn-authz/overview/)
- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
