[전체 목차](../README.md)

# Part 8. - Kubernetes 네트워크

서비스 이름은 유지되지만 그 뒤에서 요청을 처리하는 Pod는 계속 바뀐다. 이 변화는 DNS 조회 결과에 반영될 수도 있고 기존 서비스 주소의 전달 규칙에만 반영될 수도 있다.

![CoreDNS — 서비스 이름 → 검색 도메인 → DNS 질의 → 주소 응답 / kube-proxy와 패킷 전달 — 가상 주소 → 대상 선택 → 목적지 변환 → 연결 추적 / Ingress와 Ingress Controller — 호스트와 경로 → Ingress 규칙 → Service → Pod](overview.png)

Pod 연결, 내부 서비스, 외부 진입점과 접근 정책 순으로 읽으면 실제 트래픽 전달과 규칙을 설정하는 과정을 구분하기 쉽다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Kubernetes Network Model](chapter-01/README.md) | 주소 공간의 구분 · 같은 Pod 안의 통신 |
| 02 | [Pod IP와 Node IP](chapter-02/README.md) | 교체 이후의 주소 · 주소의 관측 위치 |
| 03 | [CNI](chapter-03/README.md) | 노드를 가로지르는 전달 · 데이터 경로와 정책 |
| 04 | [Service](chapter-04/README.md) | 서비스가 필요한 통신 방향 · 선택 조건이 없는 구성 |
| 05 | [ClusterIP](chapter-05/README.md) | 일반 서비스와 헤드리스 서비스 · 가상 주소의 수명 |
| 06 | [NodePort](chapter-06/README.md) | 노드 포트와 대상 포트 · 연결 경로의 차이 |
| 07 | [LoadBalancer](chapter-07/README.md) | 주소 할당과 도달 가능성 · 관리되는 외부 자원 |
| 08 | [EndpointSlice](chapter-08/README.md) | 대상이 사라지는 시점 · 분산된 목록 읽기 |
| 09 | [CoreDNS](chapter-09/README.md) | DNS 성공과 접속 성공 · 캐시와 변경 지연 |
| 10 | [kube-proxy와 패킷 전달](chapter-10/README.md) | 분배 단위 · 주소 변환과 원래 클라이언트 |
| 11 | [Ingress와 Ingress Controller](chapter-11/README.md) | 규칙과 처리기의 관계 · 기본 경로의 처리 |
| 12 | [Gateway API](chapter-12/README.md) | 관리 권한의 분리 · 경로 수락 상태 |
| 13 | [NetworkPolicy](chapter-13/README.md) | 양쪽 방향의 허용 조건 · 정책이 보는 대상 |

## 참고 자료

- [Kubernetes 네트워크 관련 문서](https://kubernetes.io/docs/concepts/services-networking/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)
