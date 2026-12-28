[Part 06. - Kubernetes API와 리소스](../README.md)

# 06.04 API Group과 API Version

API 그룹은 관련 리소스를 묶고 버전은 클라이언트가 주고받을 표현을 정한다. 핵심 그룹의 Pod와 메트릭 그룹의 PodMetrics는 목록에서 같은 복수 이름을 사용할 수 있다.

| 리소스 | API 그룹과 버전 | 관찰할 정보 |
| --- | --- | --- |
| Pod | v1 | 컨테이너 구성과 상태 |
| Job | batch/v1 | 실행과 완료 조건 |
| Deployment | apps/v1 | 배포 버전과 복제본 |
| PodMetrics | metrics.k8s.io/v1beta1 | 측정 구간의 자원 사용량 |

## 4.1 자원과 측정값의 구분

Pod 객체에는 배정된 노드와 컨테이너 요청량 등이 들어간다. 메트릭 API는 일정 구간의 실제 사용량을 제공한다. 그룹을 확인해야 선언한 요구량을 조회한 것인지 최근 사용량을 조회한 것인지 구분할 수 있다.

## 4.2 버전과 객체 수

같은 API 그룹이 여러 버전을 제공할 때 버전마다 독립된 객체 사본이 생기는 것은 아니다. API 서버는 지원하는 표현 사이의 변환을 거쳐 같은 저장 대상을 보여 줄 수 있다.

---

[← apiVersion, kind, metadata, spec, status](../Chapter%2003.%20-%20apiVersion,%20kind,%20metadata,%20spec,%20status/README.md) · [전체 목차](../../README.md) · [Kubernetes API 경로 구성 →](../Chapter%2005.%20-%20Kubernetes%20API%20경로%20구성/README.md)
