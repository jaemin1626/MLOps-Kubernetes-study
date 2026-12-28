[Part 06. - Kubernetes API와 리소스](../README.md)

# 06.06 API Discovery와 OpenAPI

Discovery는 클러스터가 현재 제공하는 리소스 종류와 버전, 범위, 지원 동작을 알려 준다. OpenAPI는 경로, 메서드, 매개변수와 객체 스키마를 자세히 기술한다.

## 6.1 목록에서 보이지 않는 정보

리소스 목록의 한 행은 여러 HTTP 동작에 대응할 수 있다. 로그처럼 하위 경로로 제공되는 기능도 있다. 지원 목록에 생성 동작이 있어도 현재 사용자에게 그 권한이 부여됐다는 뜻은 아니다.

## 6.2 클러스터마다 다른 결과

배포판 확장이나 추가 컨트롤러가 리소스를 등록하면 탐색 결과도 변한다. 설치한 클라이언트 버전만 보고 현재 서버에서 사용할 수 있는 모든 종류를 추측하기 어렵다.

## 6.3 HTTP 메서드와 API 동작

| HTTP | Kubernetes 동작 | 대상 |
|---|---|---|
| GET | list, get | 목록 또는 이름이 지정된 한 객체 |
| GET | watch | 일정 시점 이후의 변경 스트림 |
| POST | create | 목록에 새 객체 생성 |
| PUT, PATCH | update, patch | 기존 객체의 교체 또는 부분 변경 |
| DELETE | delete, deletecollection | 한 객체 또는 선택한 집합 삭제 |

Discovery는 지원 동작을 알려 주고 OpenAPI는 경로와 데이터 구조를 설명한다. 실제 요청 가능 여부는 호출자의 권한과 정책에 달려 있다.

**연관 주제**　[Routing과 Endpoint](../../Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2010.%20-%20Routing과%20Endpoint/README.md)

---

[← Kubernetes API 경로 구성](../Chapter%2005.%20-%20Kubernetes%20API%20경로%20구성/README.md) · [전체 목차](../../README.md) · [kubectl의 동작 원리 →](../Chapter%2007.%20-%20kubectl의%20동작%20원리/README.md)
