[Part 10. - Kubernetes 보안 및 권한 관리](../README.md)

# 10.07 Admission Controller

승인 제어는 인증과 인가를 통과한 객체 변경 요청을 저장하기 전에 검사한다. 일반적인 읽기 요청에는 적용되지 않는다.

![객체 생성 요청이 저장되기 전 거치는 검사 / 요청자 → API 서버 · 객체 생성 요청 / API 서버 → API 서버 · 인증과 인가 / API 서버 → 승인 제어 · 변경 단계 호출 / 승인 제어 → API 서버 · 기본값과 변경 사항 / API 서버 → 승인 제어 · 최종 객체 검증 / 승인 제어 → API 서버 · 승인 결과 / API 서버 → API 서버 · 승인된 경우 저장 / API 서버 → 요청자 · 처리 결과 반환](diagram.png)

## 7.1 변경과 검증의 순서

변경 단계는 생략된 기본값이나 필요한 항목을 보완할 수 있다. 검증 단계는 최종 형태가 정책에 맞는지 판단한다. 외부 웹훅에 의존하면 그 서비스의 지연이나 장애도 생성 요청에 영향을 주므로 실패 시 정책과 시간 제한을 함께 고려한다.

## 7.2 생성과 갱신

승인 정책을 새로 추가해도 과거에 저장된 모든 객체를 즉시 다시 검사하지는 않는다. 교체와 업데이트 시점에 정책이 적용되면서 이전에는 실행되던 구성이 재생성되지 않을 수 있다.

---

[← ClusterRole과 ClusterRoleBinding](../Chapter%2006.%20-%20ClusterRole과%20ClusterRoleBinding/README.md) · [전체 목차](../../README.md) · [Security Context →](../Chapter%2008.%20-%20Security%20Context/README.md)
