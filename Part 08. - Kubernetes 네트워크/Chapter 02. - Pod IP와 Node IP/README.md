[Part 08. - Kubernetes 네트워크](../README.md)

# 08.02 Pod IP와 Node IP

Node IP는 호스트에 도달할 주소이고 Pod IP는 그 안의 작업 환경에 도달할 주소다. 한 노드에서 여러 Pod가 같은 내부 포트를 사용해도 각 주소가 구분된다.

![한 노드에서 같은 포트를 쓰는 세 Pod / 노드 주소 · Node IP / Pod A → 주소 A → TCP 8000 / Pod B → 주소 B → TCP 8000 / Pod C → 주소 C → TCP 8000](diagram.png)

## 2.1 교체 이후의 주소

Pod를 새로 만들면 이전 IP를 계속 사용한다는 보장이 없다. 노드 주소를 알고 있어도 임의의 Pod 포트가 그 주소에 그대로 열리지는 않는다. 호스트 네트워크를 공유하는 구성은 포트 공간도 공유하므로 충돌 조건이 달라진다.

## 2.2 주소의 관측 위치

노드에서 확인한 수신 소켓 목록이 Pod 안의 목록과 같을 필요는 없다. 네트워크 공간이 다르면 같은 번호라도 연결을 기다리는 프로그램이 서로 다르다.

---

[← Kubernetes Network Model](../Chapter%2001.%20-%20Kubernetes%20Network%20Model/README.md) · [전체 목차](../../README.md) · [CNI →](../Chapter%2003.%20-%20CNI/README.md)
