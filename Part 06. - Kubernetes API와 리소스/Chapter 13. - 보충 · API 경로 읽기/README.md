[Part 06. - Kubernetes API와 리소스](../README.md)

# 06.13 보충 · API 경로 읽기

Job을 조회하는 HTTP 요청에는 클러스터 주소와 리소스 경로가 함께 등장한다. 앞부분은 연결할 서버를 찾고 뒷부분은 API 서버가 다룰 객체를 고른다.

![Job 조회 요청의 주소 해석 / 그룹과 버전 · /apis/batch/v1 · 배치 API의 v1 표현 / 관리 범위 · /namespaces/… · 대상 네임스페이스 / 리소스 집합 · /jobs · GET 목록 · POST 생성 / 개별 객체 · /{name} · GET 단건 · DELETE 삭제](diagram.png)

## 13.1 같은 경로에 여러 동작이 붙는 이유

`/apis/batch/v1/namespaces/{namespace}/jobs`는 한 영역의 Job 집합이다. 이 경로의 GET은 목록 조회, POST는 새 Job 생성이다. 뒤에 `/{name}`이 붙은 경로의 GET은 한 객체 조회이고 DELETE는 해당 객체의 삭제 요청이다. 경로의 중괄호는 호출 시 실제 이름으로 채우는 자리다.

## 13.2 수신자가 정해지는 과정

서비스 DNS와 포트로 요청할 API 서버를 찾은 뒤 서버가 메서드와 경로로 저장 대상과 동작을 선택한다. URL에 등장하는 jobs는 서버의 파일 경로가 아니라 등록된 API 리소스 이름이다.

## 13.3 요청 경로와 권한의 대응

| HTTP 동작 | 경로의 마지막 부분 | 인가 동작 | 응답의 의미 |
|---|---|---|---|
| GET | jobs | list | 범위 내 목록 |
| POST | jobs | create | 새 객체의 생성 결과 |
| GET | jobs/{name} | get | 한 객체의 현재 상태 |
| PATCH | jobs/{name} | patch | 일부 설정의 변경 결과 |
| DELETE | jobs/{name} | delete | 삭제 요청의 처리 결과 |

GET으로 같은 목록을 요청해도 변경 감시를 지정하면 watch 권한이 필요하다. 반환하는 내용도 한 시점의 목록에서 지속적인 변경 스트림으로 바뀐다.

**연관 주제**　[HTTP Method](../../Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2005.%20-%20HTTP%20Method/README.md) · [RBAC](../../Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2004.%20-%20RBAC/README.md)

---

[← Watch와 리소스 변경 감지](../Chapter%2012.%20-%20Watch와%20리소스%20변경%20감지/README.md) · [전체 목차](../../README.md) · [Pod →](../../Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2001.%20-%20Pod/README.md)
