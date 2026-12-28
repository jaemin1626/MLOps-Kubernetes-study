[전체 목차](../README.md)

# Part 03. - 웹 및 API 통신

같은 서버와 포트에 보낸 두 요청도 조회 대상과 동작에 따라 전혀 다른 함수에 도착한다. HTTP가 이 차이를 표현하며 API는 서버가 받아들이는 요청과 돌려주는 결과의 의미를 정한다.

![HTTP Request와 Response — 요청 구성 → 전송 → 응답 헤더 → 본문 읽기 / HTTP Status Code — 상태 코드 → 오류 상세 → 재시도 조건 → 최종 처리 / Routing과 Endpoint — 경로 등록 → 패턴 대조 → 인자 검증 → 처리기 호출](overview.png)

전송 성공과 업무 처리 성공을 구분하고 요청의 각 부분을 해석한다. 이 구조는 Kubernetes API를 읽을 때 그대로 쓰인다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Client와 Server](Chapter%2001.%20-%20Client와%20Server/README.md) | 동기 응답과 비동기 처리 · 시간 초과의 소유자 |
| 02 | [HTTP와 HTTPS](Chapter%2002.%20-%20HTTP와%20HTTPS/README.md) | 신뢰할 서버의 식별 · 암호화의 종료 지점 |
| 03 | [URL과 URI](Chapter%2003.%20-%20URL과%20URI/README.md) | 서버에 전달되는 범위 · 상대 경로의 기준 |
| 04 | [HTTP Request와 Response](Chapter%2004.%20-%20HTTP%20Request와%20Response/README.md) | 응답을 읽는 과정 · 본문의 끝 |
| 05 | [HTTP Method](Chapter%2005.%20-%20HTTP%20Method/README.md) | 부분 변경의 의미 · 안전성과 멱등성 |
| 06 | [Header와 Body](Chapter%2006.%20-%20Header와%20Body/README.md) | 필드의 방향과 단위 · 표현 협상 |
| 07 | [HTTP Status Code](Chapter%2007.%20-%20HTTP%20Status%20Code/README.md) | 실패와 재시도 판단 · 응답이 없는 경우 |
| 08 | [JSON과 직렬화](Chapter%2008.%20-%20JSON과%20직렬화/README.md) | 문자열과 바이트의 경계 · 정밀도와 식별자 |
| 09 | [API와 REST API](Chapter%2009.%20-%20API와%20REST%20API/README.md) | 무상태 요청과 자원 상태 · 계약의 변경 |
| 10 | [Routing과 Endpoint](Chapter%2010.%20-%20Routing과%20Endpoint/README.md) | 경로가 정해지는 두 시점 · 프록시와 서버의 두 경로 |
| 11 | [인증과 인가](Chapter%2011.%20-%20인증과%20인가/README.md) | 객체 단위 권한 · 위임된 요청 |
| 12 | [Token과 Session](Chapter%2012.%20-%20Token과%20Session/README.md) | 유효 기간과 회수 · 서명과 기밀성 |

## 참고 자료

- [웹 및 API 통신 관련 문서](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP 개요](https://developer.mozilla.org/ko/docs/Web/HTTP)
