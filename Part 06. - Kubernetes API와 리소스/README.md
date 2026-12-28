[전체 목차](../README.md)

# Part 06. - Kubernetes API와 리소스

API 리소스 목록은 서버가 지원하는 종류와 동작을 나타낸다. 실행 중인 프로그램의 목록, 현재 사용자에게 허용된 작업의 목록과 구분해 읽어야 한다.

![API Discovery와 OpenAPI — 제공 API 확인 → 리소스 탐색 → 명세 확인 → 권한 판단 / API 경로 읽기 — batch 그룹 → v1 버전 → 영역 지정 → Job 집합 / Watch와 리소스 변경 감지 — 초기 목록 → 버전 보관 → 변경 수신 → 캐시 갱신](overview.png)

객체의 표현, 경로 결정, 설정 반영, 상태 변경 관찰 순으로 살펴본다. 마지막 보충 장에서는 실제 Job 경로의 각 요소를 해석한다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Kubernetes Object와 Resource](Chapter%2001.%20-%20Kubernetes%20Object와%20Resource/README.md) | 이름과 식별자의 수명 · 목록 조회와 실제 객체 |
| 02 | [YAML과 Manifest](Chapter%2002.%20-%20YAML과%20Manifest/README.md) | 파싱과 스키마 검증 · 기본값과 저장 결과 |
| 03 | [apiVersion, kind, metadata, spec, status](Chapter%2003.%20-%20apiVersion,%20kind,%20metadata,%20spec,%20status/README.md) | 선언과 관찰 결과 · 중첩된 명세 |
| 04 | [API Group과 API Version](Chapter%2004.%20-%20API%20Group과%20API%20Version/README.md) | 자원과 측정값의 구분 · 버전과 객체 수 |
| 05 | [Kubernetes API 경로 구성](Chapter%2005.%20-%20Kubernetes%20API%20경로%20구성/README.md) | 목록과 개별 대상 · 하위 리소스 |
| 06 | [API Discovery와 OpenAPI](Chapter%2006.%20-%20API%20Discovery와%20OpenAPI/README.md) | 목록에서 보이지 않는 정보 · 클러스터마다 다른 결과 |
| 07 | [kubectl의 동작 원리](Chapter%2007.%20-%20kubectl의%20동작%20원리/README.md) | 하나의 명령과 여러 요청 · 출력과 원본의 차이 |
| 08 | [Create, Apply, Patch, Delete](Chapter%2008.%20-%20Create,%20Apply,%20Patch,%20Delete/README.md) | 필드 소유권과 삭제 지연 · 클라이언트 측 적용과 서버 측 적용 |
| 09 | [Namespace](Chapter%2009.%20-%20Namespace/README.md) | 적용 범위의 경계 · 삭제 범위 |
| 10 | [Label과 Selector](Chapter%2010.%20-%20Label과%20Selector/README.md) | 대상 집합의 변화 · 선택과 소유의 구분 |
| 11 | [Annotation](Chapter%2011.%20-%20Annotation/README.md) | 부가 정보의 해석 주체 · 라벨과의 선택 기준 |
| 12 | [Watch와 리소스 변경 감지](Chapter%2012.%20-%20Watch와%20리소스%20변경%20감지/README.md) | 연결 복구와 상태 동기화 · 과거 기록과의 차이 |
| 13 | [보충 · API 경로 읽기](Chapter%2013.%20-%20보충%20·%20API%20경로%20읽기/README.md) | 같은 경로에 여러 동작이 붙는 이유 · 수신자가 정해지는 과정 |

## 참고 자료

- [Kubernetes API와 리소스 관련 문서](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [API 탐색](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)
