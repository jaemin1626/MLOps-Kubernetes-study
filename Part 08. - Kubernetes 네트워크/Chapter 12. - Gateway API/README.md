[Part 08. - Kubernetes 네트워크](../README.md)

# 08.12 Gateway API

Gateway API는 진입점 인프라와 서비스별 경로를 서로 다른 객체로 분리한다. GatewayClass는 구현을, Gateway는 수신 지점과 프로토콜을, HTTPRoute는 요청 조건과 백엔드를 표현한다.

| 리소스 | 정의하는 경계 | 주요 설정 |
| --- | --- | --- |
| GatewayClass | 제어기와 구현 | 어떤 구현을 사용할지 |
| Gateway | 실제 수신 지점 | 포트와 프로토콜, 허용 경로 |
| HTTPRoute | HTTP 요청 분배 | 호스트와 경로, 백엔드 |
| ReferenceGrant | 영역 간 참조 허용 | 허용할 출발 리소스와 대상 |

## 12.1 관리 권한의 분리

인프라 운영자는 리스너에 어떤 경로를 붙일지 제한하고 서비스 팀은 허용된 범위에서 라우팅을 변경한다. 다른 네임스페이스의 백엔드를 가리킬 때는 대상 영역의 참조 허용도 필요할 수 있다. 지원되는 기능은 설치한 구현에 따라 달라진다.

## 12.2 경로 수락 상태

경로 객체가 저장됐다는 사실과 리스너에 연결되고 백엔드 참조가 정상 해석됐다는 사실을 구분한다. 허용되지 않은 연결 관계는 객체 자체가 존재해도 실제 트래픽에 반영되지 않을 수 있다.

---

[← Ingress와 Ingress Controller](../Chapter%2011.%20-%20Ingress와%20Ingress%20Controller/README.md) · [전체 목차](../../README.md) · [NetworkPolicy →](../Chapter%2013.%20-%20NetworkPolicy/README.md)
