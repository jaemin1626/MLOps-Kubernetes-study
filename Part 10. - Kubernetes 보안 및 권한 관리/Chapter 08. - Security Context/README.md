[Part 10. - Kubernetes 보안 및 권한 관리](../README.md)

# 10.08 Security Context

보안 컨텍스트는 Pod 또는 컨테이너 프로세스가 사용할 운영체제 권한과 실행 조건을 지정한다. API 호출 권한과 파일을 쓸 수 있는 권한은 다른 경계에 속한다.

| 설정 | 통제하는 대상 | 검토할 동작 |
| --- | --- | --- |
| 사용자와 그룹 | 프로세스 신원 | 볼륨 파일 읽기와 쓰기 |
| 권한 상승 제한 | 새 프로세스의 권한 변화 | 자식 실행 파일의 권한 |
| 읽기 전용 루트 | 컨테이너 파일 변경 | 임시 파일과 캐시 경로 |

## 8.1 실행 권한과 저장소

사용자와 그룹의 숫자 식별자, 권한 상승 허용 여부, Linux capability와 루트 파일시스템 쓰기 가능 여부를 설정할 수 있다. 읽기 전용으로 실행할 때도 캐시와 임시 파일이 필요한 프로그램에는 제한된 쓰기 경로를 제공해야 한다.

## 8.2 프로세스 권한과 API 권한

컨테이너 내부의 로컬 관리자 권한과 Kubernetes의 클러스터 관리자 권한은 별개다. 프로세스가 운영체제에서 할 수 있는 동작과 연결된 자격으로 호출할 수 있는 API를 각각 검토한다.

**연관 주제**　[Linux Namespace와 cgroups](../../Part%2004.%20-%20가상화와%20컨테이너/Chapter%2005.%20-%20Linux%20Namespace와%20cgroups/README.md)

---

[← Admission Controller](../Chapter%2007.%20-%20Admission%20Controller/README.md) · [전체 목차](../../README.md) · [Pod Security Standards →](../Chapter%2009.%20-%20Pod%20Security%20Standards/README.md)
