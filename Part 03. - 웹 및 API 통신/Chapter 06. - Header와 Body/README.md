[Part 03. - 웹 및 API 통신](../README.md)

# 03.06 Header와 Body

헤더는 본문을 이해할 방법이나 요청의 처리 조건을 필드로 나타낸다. 본문은 전송하려는 표현의 바이트를 담는다. 본문이 없는 응답에도 헤더가 포함될 수 있다.

## 6.1 필드의 방향과 단위

Content-Type은 실제 본문의 유형이고 Accept는 응답으로 받을 수 있는 형식이다. Content-Length는 문자 개수 대신 전송하는 본문의 바이트 수를 센다. 압축 방식은 Content-Encoding으로 표현한다. 같은 이름의 필드가 반복될 때 결합 가능한지는 각 필드의 규칙에 달려 있다.

## 6.2 표현 협상

서버가 JSON과 다른 표현 형식을 모두 제공하면 클라이언트가 보낸 선호 정보로 응답 표현을 고를 수 있다. 실제 수신한 본문의 해석은 응답 쪽 Content-Type을 기준으로 한다.

## 6.3 HTTP 필드의 해석 주체

| 필드 | 주로 읽는 곳 | 사용하는 정보 |
|---|---|---|
| Host | 프록시, 웹 서버 | 대상 호스트와 필요시 포트 |
| Authorization | 인증 계층 | 인증 방식과 자격 정보 |
| Accept | 응답 생성기 | 허용할 표현 형식 |
| Content-Type | 본문 처리기 | 본문의 미디어 유형 |
| Content-Length | HTTP 메시지 처리기 | 바이트 단위 길이 |

HTTP/1.1에서 헤더를 끝내는 빈 줄은 본문이 시작될 수 있는 위치를 표시한다. JSON 내부의 줄바꿈은 HTTP 필드의 구분으로 해석되지 않는다.

---

[← HTTP Method](../Chapter%2005.%20-%20HTTP%20Method/README.md) · [전체 목차](../../README.md) · [HTTP Status Code →](../Chapter%2007.%20-%20HTTP%20Status%20Code/README.md)
