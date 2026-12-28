[Part 08. - Kubernetes 네트워크](../README.md)

# 08.11 Ingress와 Ingress Controller

Ingress는 HTTP 호스트와 경로를 어떤 Service에 연결할지 정의한다. Ingress Controller는 그 규칙을 읽어 실제 프록시나 부하 분산기를 구성한다.

![한 호스트의 경로별 Ingress 라우팅 / HTTPS · Ingress / /models → 모델 Service → 추론 Pod / /lab → 연구 Service → 연구 서버 / /metrics → 관측 Service → 지표 서버](diagram.png)

## 11.1 규칙과 처리기의 관계

IngressClass를 통해 적용할 구현을 구분할 수 있다. 리소스가 저장됐더라도 담당 컨트롤러가 없으면 진입점은 준비되지 않는다. HTTPS를 종료하는 위치와 내부 서비스에 전달할 경로 접두사도 확인해야 한다.

## 11.2 기본 경로의 처리

호스트는 일치하지만 경로가 일치하지 않으면 기본 백엔드가 응답할 수 있다. 이때 반환된 오류를 실제 애플리케이션이 생성한 오류와 구분해야 올바른 설정 지점을 찾을 수 있다.

## 11.3 외부에서 들어오는 경로

| 구성 | 범위 |
|---|---|
| ClusterIP | 주로 클러스터 내부에서 쓰는 가상 주소 |
| NodePort | 노드 주소의 지정된 포트로 접근 |
| LoadBalancer | 지원되는 환경에서 외부 부하 분산기 연동 요청 |
| Ingress | 도메인과 HTTP 경로에 따른 전달 규칙. 실행할 컨트롤러 필요 |

서비스 포트는 호출자가 사용하는 번호이고 대상 포트는 프로그램이 실제 수신하는 번호다. 두 번호를 같게 맞출 필요는 없다. 명세에 포트 번호를 적는 것만으로 애플리케이션이 연결을 받기 시작하지는 않는다.

**연관 주제**　[Proxy와 Reverse Proxy](../../Part%2002.%20-%20네트워크%20기초/Chapter%2012.%20-%20Proxy와%20Reverse%20Proxy/README.md)

---

[← kube-proxy와 패킷 전달](../Chapter%2010.%20-%20kube-proxy와%20패킷%20전달/README.md) · [전체 목차](../../README.md) · [Gateway API →](../Chapter%2012.%20-%20Gateway%20API/README.md)
