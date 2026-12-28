[전체 목차](../README.md)

# Part 02. - 네트워크 기초

웹에 입력한 하나의 주소에서 이름을 해석하는 주체, 패킷을 보내는 주체, 애플리케이션에 데이터를 넘기는 주체가 다르다. 통신이 실패할 때 이 경계를 구분하면 어디까지 전달됐는지 판단할 수 있다.

![MAC Address와 ARP — 경로 결정 → 다음 홉 IP → 이웃 주소 확인 → 프레임 전송 / Socket — 연결 대기 → 접속 요청 → 연결 수락 → 바이트 교환 / Proxy와 Reverse Proxy — 클라이언트 → 공통 진입점 → 라우팅 규칙 → 내부 서버](overview.png)

링크와 라우팅에서 출발해 TCP 연결이 만들어지는 지점까지 내려간 뒤, 여러 연결을 중계하는 네트워크 구성으로 범위를 넓힌다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [네트워크의 기본 개념](Chapter%2001.%20-%20네트워크의%20기본%20개념/README.md) | 대역폭과 지연 시간 · 연결성의 방향 |
| 02 | [OSI 7계층과 TCP/IP 모델](Chapter%2002.%20-%20OSI%207계층과%20TCP-IP%20모델/README.md) | 계층 경계와 캡슐화 · 계층별 장애의 범위 |
| 03 | [IP Address와 Subnet](Chapter%2003.%20-%20IP%20Address와%20Subnet/README.md) | 주소 블록의 크기 · 주소와 장비의 대응 |
| 04 | [MAC Address와 ARP](Chapter%2004.%20-%20MAC%20Address와%20ARP/README.md) | 다른 서브넷으로 보낼 때 · 브로드캐스트의 경계 |
| 05 | [Routing과 Gateway](Chapter%2005.%20-%20Routing과%20Gateway/README.md) | 기본 경로와 반환 경로 · 직접 연결과 기본 게이트웨이 |
| 06 | [Port](Chapter%2006.%20-%20Port/README.md) | 수신 범위 · TCP 연결의 식별 |
| 07 | [TCP와 UDP](Chapter%2007.%20-%20TCP와%20UDP/README.md) | 손실과 지연의 관계 · 흐름 제어와 혼잡 제어 |
| 08 | [Socket](Chapter%2008.%20-%20Socket/README.md) | 버퍼와 흐름 제어 · 연결 종료의 해석 |
| 09 | [Packet과 데이터 송수신 과정](Chapter%2009.%20-%20Packet과%20데이터%20송수신%20과정/README.md) | 패킷 경계와 메시지 경계 · 문자 인코딩의 경계 |
| 10 | [DNS](Chapter%2010.%20-%20DNS/README.md) | 레코드와 캐시 · 이름과 포트의 독립성 |
| 11 | [NAT와 Port Forwarding](Chapter%2011.%20-%20NAT와%20Port%20Forwarding/README.md) | 연결 추적 · 매핑의 수명 |
| 12 | [Proxy와 Reverse Proxy](Chapter%2012.%20-%20Proxy와%20Reverse%20Proxy/README.md) | 주소 전달과 신뢰 범위 · 연결 풀 |
| 13 | [Load Balancing](Chapter%2013.%20-%20Load%20Balancing/README.md) | 균등 분배와 실제 부하 · 세션 고정 |

## 참고 자료

- [네트워크 기초 관련 문서](https://www.rfc-editor.org/rfc/rfc9293)
- [DNS](https://www.rfc-editor.org/rfc/rfc1034)
