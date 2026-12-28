[전체 목차](../README.md)

# PART 03 · 웹 및 API 통신

같은 서버와 포트에 보낸 두 요청도 조회 대상과 동작에 따라 전혀 다른 함수에 도착한다. HTTP가 이 차이를 표현하며 API는 서버가 받아들이는 요청과 돌려주는 결과의 의미를 정한다.

![HTTP Request와 Response — 요청 구성 → 전송 → 응답 헤더 → 본문 읽기 / HTTP Status Code — 상태 코드 → 오류 상세 → 재시도 조건 → 최종 처리 / Routing과 Endpoint — 경로 등록 → 패턴 대조 → 인자 검증 → 처리기 호출](overview.png)

전송 성공과 업무 처리 성공을 구분하고 요청의 각 부분을 해석한다. 이 구조는 Kubernetes API를 읽을 때 그대로 쓰인다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Client와 Server](chapter-01/README.md) | 동기 응답과 비동기 처리 · 시간 초과의 소유자 |
| 02 | [HTTP와 HTTPS](chapter-02/README.md) | 신뢰할 서버의 식별 · 암호화의 종료 지점 |
| 03 | [URL과 URI](chapter-03/README.md) | 서버에 전달되는 범위 · 상대 경로의 기준 |
| 04 | [HTTP Request와 Response](chapter-04/README.md) | 응답을 읽는 과정 · 본문의 끝 |
| 05 | [HTTP Method](chapter-05/README.md) | 부분 변경의 의미 · 안전성과 멱등성 |
| 06 | [Header와 Body](chapter-06/README.md) | 필드의 방향과 단위 · 표현 협상 |
| 07 | [HTTP Status Code](chapter-07/README.md) | 실패와 재시도 판단 · 응답이 없는 경우 |
| 08 | [JSON과 직렬화](chapter-08/README.md) | 문자열과 바이트의 경계 · 정밀도와 식별자 |
| 09 | [API와 REST API](chapter-09/README.md) | 무상태 요청과 자원 상태 · 계약의 변경 |
| 10 | [Routing과 Endpoint](chapter-10/README.md) | 경로가 정해지는 두 시점 · 프록시와 서버의 두 경로 |
| 11 | [인증과 인가](chapter-11/README.md) | 객체 단위 권한 · 위임된 요청 |
| 12 | [Token과 Session](chapter-12/README.md) | 유효 기간과 회수 · 서명과 기밀성 |

## 참고 자료

- [웹 및 API 통신 관련 문서](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP 개요](https://developer.mozilla.org/ko/docs/Web/HTTP)
