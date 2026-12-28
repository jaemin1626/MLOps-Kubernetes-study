[Part 04. - 가상화와 컨테이너](../README.md)

# 04.12 OCI, containerd, runc

OCI는 이미지와 런타임 등 서로 다른 구현이 따를 수 있는 규격을 정의한다. containerd는 이미지와 컨테이너를 관리하며 runc 같은 저수준 런타임은 실행 명세를 바탕으로 Linux 프로세스를 구성한다.

## 12.1 실행 이후의 관리

일반적인 containerd 구성에서 shim은 실행 중인 프로세스의 입출력과 종료 상태를 관리하는 중간 역할을 한다. 저수준 런타임 명령이 완료돼도 학습 프로세스는 계속 실행될 수 있다.

## 12.2 이미지 저장소와 관리 소켓

하나의 호스트에 여러 런타임 인스턴스가 서로 다른 소켓과 저장 경로를 사용할 수 있다. 조회 결과가 다르면 어떤 데몬과 이미지 저장 영역을 관찰하고 있는지 먼저 구분한다.

## 12.3 Kubernetes에서 실행을 요청하는 경로

| 구성 요소 | 책임 |
|---|---|
| kubelet | 노드에 배정된 Pod 명세와 실제 실행 상태 비교 |
| CRI | 이미지 관리와 컨테이너 실행 요청의 인터페이스 |
| containerd | 이미지 준비, 스냅샷과 실행 수명 관리 |
| 저수준 런타임 | 운영체제의 격리 기능을 설정하고 프로세스 시작 |

컨테이너 런타임 인터페이스(CRI)는 kubelet과 런타임이 주고받는 작업을 정한다. OCI는 이미지 구성과 컨테이너 실행 형식 등에 대한 규격을 제공한다. 적용되는 경계가 서로 다르므로 같은 이미지를 서로 다른 실행 도구로 사용할 수 있다.

## 12.4 동일한 이미지를 실행하는 두 경로

| 경계 | Docker Engine 구성 | Kubernetes와 containerd 구성 |
|---|---|---|
| 실행을 요청하는 쪽 | Docker 클라이언트 | 노드의 kubelet |
| 관리 인터페이스 | Docker Engine API | CRI |
| 이미지와 프로세스 관리 | 데몬과 연결된 containerd | CRI를 제공하는 containerd |
| 하위 프로세스 생성 | 호환되는 OCI 런타임 | 호환되는 OCI 런타임 |

레지스트리를 통해 공유하는 대상은 이미지다. 기존 컨테이너의 메모리나 호스트의 볼륨 연결은 이미지 게시와 함께 전달되지 않는다.

**연관 주제**　[Container Runtime Interface](../../Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2012.%20-%20Container%20Runtime%20Interface/README.md)

---

[← Container Registry와 Harbor](../Chapter%2011.%20-%20Container%20Registry와%20Harbor/README.md) · [전체 목차](../../README.md) · [NVIDIA Container Toolkit →](../Chapter%2013.%20-%20NVIDIA%20Container%20Toolkit/README.md)
