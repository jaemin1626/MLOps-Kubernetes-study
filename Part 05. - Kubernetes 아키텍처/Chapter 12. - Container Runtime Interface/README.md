[Part 05. - Kubernetes 아키텍처](../README.md)

# 05.12 Container Runtime Interface

CRI는 kubelet이 컨테이너 런타임에 작업을 요청하는 표준 인터페이스다. 이미지 관련 서비스와 실행 관련 서비스를 구분한다.

| 경계 | 규격 | 담당하는 동작 |
| --- | --- | --- |
| 노드와 런타임 | CRI | 이미지 관리와 실행 요청 |
| 네트워크 구성 | CNI | 인터페이스와 경로 준비 |
| 이미지와 저수준 실행 | OCI | 이미지 구조와 프로세스 실행 조건 |

## 12.1 Pod 샌드박스

런타임은 Pod의 공유 실행 환경인 샌드박스를 준비하고 그 안에 개별 컨테이너를 생성한다. 네트워크 설정 단계의 실패는 학습 프로세스보다 앞서 일어난다. 이미지 다운로드가 성공해도 샌드박스 준비가 실패하면 컨테이너를 시작할 수 없다.

## 12.2 CRI와 OCI

CRI는 kubelet이 런타임 서비스를 요청하는 경계다. OCI의 이미지와 런타임 규격은 파일 구성과 저수준 실행 조건을 다룬다. 같은 시스템 안에서 두 인터페이스를 함께 사용한다.

**연관 주제**　[OCI, containerd, runc](../../Part%2004.%20-%20가상화와%20컨테이너/Chapter%2012.%20-%20OCI,%20containerd,%20runc/README.md)

---

[← kube-proxy](../Chapter%2011.%20-%20kube-proxy/README.md) · [전체 목차](../../README.md) · [Desired State와 Reconciliation →](../Chapter%2013.%20-%20Desired%20State와%20Reconciliation/README.md)
