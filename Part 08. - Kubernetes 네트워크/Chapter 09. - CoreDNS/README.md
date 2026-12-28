[Part 08. - Kubernetes 네트워크](../README.md)

# 08.09 CoreDNS

CoreDNS는 Kubernetes API의 서비스 정보를 이용해 클러스터 내부 이름에 응답한다. 같은 네임스페이스의 짧은 이름은 Pod의 검색 도메인을 통해 전체 이름으로 확장될 수 있다.

![이름을 찾는 연결과 서비스에 접속하는 연결 / 클라이언트 → CoreDNS · 서비스 이름 질의 / CoreDNS → 클라이언트 · 일반 Service의 가상 주소 반환 / 클라이언트 → Service 경로 · 가상 주소의 포트로 연결 / Service 경로 → Service 경로 · 준비된 Pod로 전달 / Service 경로 → 클라이언트 · 서비스 응답](diagram.png)

## 9.1 DNS 성공과 접속 성공

서비스 이름이 해석돼도 준비된 Pod가 없거나 실제 포트가 맞지 않으면 연결은 실패한다. DNS에서 확인할 수 있는 것은 질의한 이름과 주소의 대응이다. 다른 네임스페이스의 서비스를 찾을 때는 대상 영역까지 포함해 이름을 지정한다.

## 9.2 캐시와 변경 지연

이름과 주소의 대응은 캐시 수명 동안 남을 수 있다. 반면 같은 ClusterIP 뒤에서 백엔드만 바뀌는 경우 DNS의 주소는 그대로이고 서비스 전달 대상이 갱신된다.

**연관 주제**　[DNS](../../Part%2002.%20-%20네트워크%20기초/Chapter%2010.%20-%20DNS/README.md)

---

[← EndpointSlice](../Chapter%2008.%20-%20EndpointSlice/README.md) · [전체 목차](../../README.md) · [kube-proxy와 패킷 전달 →](../Chapter%2010.%20-%20kube-proxy와%20패킷%20전달/README.md)
