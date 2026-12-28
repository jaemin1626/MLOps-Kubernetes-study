[Part 05. - Kubernetes 아키텍처](../README.md)

# 05.11 kube-proxy

kube-proxy는 Service와 EndpointSlice 변경을 감시해 각 노드의 서비스 전달 규칙을 관리한다. 설정에 따라 다른 네트워크 구현이 이 기능을 대신할 수도 있다.

![서비스 상태에서 실제 패킷 전달까지 / 제어 정보 · Service · 가상 주소와 서비스 포트 / 대상 정보 · EndpointSlice · 연결 가능한 주소 목록 / 노드 프로그램 · kube-proxy · 커널 전달 규칙 갱신 / 데이터 경로 · 노드 커널 · 실제 연결 처리](diagram.png)

## 11.1 제어와 전달의 분리

일반적인 Linux 구성에서는 프로그램이 커널 규칙을 설정하고 실제 패킷은 커널의 데이터 경로를 따라간다. 규칙이 이미 설정돼 있으면 제어 프로그램의 일시 중단 중에도 기존 대상에 대한 통신이 가능할 수 있지만 새 대상 변경이 늦어진다.

## 11.2 서비스 이름과의 관계

DNS는 클라이언트가 연결할 주소를 제공한다. 이름이 정상 해석돼도 노드에 반영된 전달 규칙이나 백엔드 목록에 문제가 있으면 실제 통신은 실패할 수 있다.

---

[← kubelet](../Chapter%2010.%20-%20kubelet/README.md) · [전체 목차](../../README.md) · [Container Runtime Interface →](../Chapter%2012.%20-%20Container%20Runtime%20Interface/README.md)
