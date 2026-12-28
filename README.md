# MLOps와 Kubernetes

모델을 만드는 과정과 그 모델을 실행하는 시스템을 함께 다룬다. 먼저 재현할 대상과 운영 목표를 정하고, 서버 간 통신과 컨테이너의 원리를 거쳐 Kubernetes에서 작업을 관리하는 방법으로 넘어간다. 마지막 네 부에서는 이 기반 위에 연구 도구를 연결하고 모델을 운영하는 과정을 다룬다.

**16개 PART · 본편 181장 · 보충 3장**

![데이터 준비부터 학습 실행, 독립 평가, 모델 등록과 추론 서비스까지. 운영에서 검토한 표본은 다시 데이터 준비에 반영한다.](lifecycle.png)

## 목차를 읽는 기준

PART는 관리 대상이나 기술 영역이 달라지는 지점에서 나뉜다. 한 영역 안에서는 개념을 이해하는 데 먼저 필요한 내용을 앞에 배치했다. 같은 이름이 다시 나올 때는 관점을 구분한다. 가령 5부의 kube-proxy는 클러스터 안에서 맡는 역할을, 8부에서는 실제 연결에 적용되는 전달 규칙을 다룬다.

| 학습 범위 | 읽는 순서 |
|---|---|
| MLOps의 목적과 기반 기술 | 01 개론 → 02 네트워크 → 03 웹과 API → 04 컨테이너 |
| Kubernetes 핵심 구조 | 05 아키텍처 → 06 API → 07 워크로드 → 08 네트워크 |
| 공유 연구 환경 | 09 저장소 → 10 권한 → 11 GPU → 12 개발 환경 |
| 플랫폼 확장과 운영 | 13 확장 → 14 실험 추적 → 15 분산 학습 → 16 배포 |

## 주제별 읽기

- **학습 요청이 실행되기까지**  
  [HTTP Method](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2005.%20-%20HTTP%20Method/README.md) → [API 경로 읽기](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2013.%20-%20보충%20·%20API%20경로%20읽기/README.md) → [Job](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2008.%20-%20Job/README.md) → [GPU 예약과 실제 할당](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2013.%20-%20보충%20·%20GPU%20예약과%20실제%20할당/README.md) → [학습 요청부터 모델 배포까지](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2011.%20-%20보충%20·%20학습%20요청부터%20모델%20배포까지/README.md)
- **개인 개발 서버와 파일 저장**  
  [Proxy와 Reverse Proxy](Part%2002.%20-%20네트워크%20기초/Chapter%2012.%20-%20Proxy와%20Reverse%20Proxy/README.md) → [Service](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2004.%20-%20Service/README.md) → [PersistentVolumeClaim](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2006.%20-%20PersistentVolumeClaim/README.md) → [JupyterHub Architecture](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2006.%20-%20JupyterHub%20Architecture/README.md) → [개인 Workspace와 영구 저장소](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2010.%20-%20개인%20Workspace와%20영구%20저장소/README.md)
- **여러 GPU로 모델을 최적화하는 과정**  
  [Kubernetes GPU Scheduling](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2006.%20-%20Kubernetes%20GPU%20Scheduling/README.md) → [Experiment, Run, Trial](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2002.%20-%20Experiment,%20Run,%20Trial/README.md) → [Data Parallelism](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2007.%20-%20Data%20Parallelism/README.md) → [Hyperparameter Optimization](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2010.%20-%20Hyperparameter%20Optimization/README.md) → [Katib](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2012.%20-%20Katib/README.md)

## 전체 목차

### [Part 01. - MLOps 개론](Part%2001.%20-%20MLOps%20개론/README.md)

모델 개발에서 운영까지

- [01 · 머신러닝 개발 프로세스](Part%2001.%20-%20MLOps%20개론/Chapter%2001.%20-%20머신러닝%20개발%20프로세스/README.md)
- [02 · 전통적인 머신러닝 개발 및 운영 방식의 한계](Part%2001.%20-%20MLOps%20개론/Chapter%2002.%20-%20전통적인%20머신러닝%20개발%20및%20운영%20방식의%20한계/README.md)
- [03 · DevOps의 개념과 등장 배경](Part%2001.%20-%20MLOps%20개론/Chapter%2003.%20-%20DevOps의%20개념과%20등장%20배경/README.md)
- [04 · MLOps의 정의와 필요성](Part%2001.%20-%20MLOps%20개론/Chapter%2004.%20-%20MLOps의%20정의와%20필요성/README.md)
- [05 · DevOps와 MLOps의 차이](Part%2001.%20-%20MLOps%20개론/Chapter%2005.%20-%20DevOps와%20MLOps의%20차이/README.md)
- [06 · 머신러닝 모델의 생명주기](Part%2001.%20-%20MLOps%20개론/Chapter%2006.%20-%20머신러닝%20모델의%20생명주기/README.md)
- [07 · MLOps의 주요 구성 요소](Part%2001.%20-%20MLOps%20개론/Chapter%2007.%20-%20MLOps의%20주요%20구성%20요소/README.md)
- [08 · CI, CD, CT](Part%2001.%20-%20MLOps%20개론/Chapter%2008.%20-%20CI,%20CD,%20CT/README.md)
- [09 · MLOps 성숙도와 자동화 수준](Part%2001.%20-%20MLOps%20개론/Chapter%2009.%20-%20MLOps%20성숙도와%20자동화%20수준/README.md)

### [Part 02. - 네트워크 기초](Part%2002.%20-%20네트워크%20기초/README.md)

바이트가 다른 호스트에 도달하는 과정

- [01 · 네트워크의 기본 개념](Part%2002.%20-%20네트워크%20기초/Chapter%2001.%20-%20네트워크의%20기본%20개념/README.md)
- [02 · OSI 7계층과 TCP/IP 모델](Part%2002.%20-%20네트워크%20기초/Chapter%2002.%20-%20OSI%207계층과%20TCP-IP%20모델/README.md)
- [03 · IP Address와 Subnet](Part%2002.%20-%20네트워크%20기초/Chapter%2003.%20-%20IP%20Address와%20Subnet/README.md)
- [04 · MAC Address와 ARP](Part%2002.%20-%20네트워크%20기초/Chapter%2004.%20-%20MAC%20Address와%20ARP/README.md)
- [05 · Routing과 Gateway](Part%2002.%20-%20네트워크%20기초/Chapter%2005.%20-%20Routing과%20Gateway/README.md)
- [06 · Port](Part%2002.%20-%20네트워크%20기초/Chapter%2006.%20-%20Port/README.md)
- [07 · TCP와 UDP](Part%2002.%20-%20네트워크%20기초/Chapter%2007.%20-%20TCP와%20UDP/README.md)
- [08 · Socket](Part%2002.%20-%20네트워크%20기초/Chapter%2008.%20-%20Socket/README.md)
- [09 · Packet과 데이터 송수신 과정](Part%2002.%20-%20네트워크%20기초/Chapter%2009.%20-%20Packet과%20데이터%20송수신%20과정/README.md)
- [10 · DNS](Part%2002.%20-%20네트워크%20기초/Chapter%2010.%20-%20DNS/README.md)
- [11 · NAT와 Port Forwarding](Part%2002.%20-%20네트워크%20기초/Chapter%2011.%20-%20NAT와%20Port%20Forwarding/README.md)
- [12 · Proxy와 Reverse Proxy](Part%2002.%20-%20네트워크%20기초/Chapter%2012.%20-%20Proxy와%20Reverse%20Proxy/README.md)
- [13 · Load Balancing](Part%2002.%20-%20네트워크%20기초/Chapter%2013.%20-%20Load%20Balancing/README.md)

### [Part 03. - 웹 및 API 통신](Part%2003.%20-%20웹%20및%20API%20통신/README.md)

연결 위에서 요청의 의미를 전달하는 규칙

- [01 · Client와 Server](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2001.%20-%20Client와%20Server/README.md)
- [02 · HTTP와 HTTPS](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2002.%20-%20HTTP와%20HTTPS/README.md)
- [03 · URL과 URI](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2003.%20-%20URL과%20URI/README.md)
- [04 · HTTP Request와 Response](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2004.%20-%20HTTP%20Request와%20Response/README.md)
- [05 · HTTP Method](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2005.%20-%20HTTP%20Method/README.md)
- [06 · Header와 Body](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2006.%20-%20Header와%20Body/README.md)
- [07 · HTTP Status Code](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2007.%20-%20HTTP%20Status%20Code/README.md)
- [08 · JSON과 직렬화](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2008.%20-%20JSON과%20직렬화/README.md)
- [09 · API와 REST API](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2009.%20-%20API와%20REST%20API/README.md)
- [10 · Routing과 Endpoint](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2010.%20-%20Routing과%20Endpoint/README.md)
- [11 · 인증과 인가](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2011.%20-%20인증과%20인가/README.md)
- [12 · Token과 Session](Part%2003.%20-%20웹%20및%20API%20통신/Chapter%2012.%20-%20Token과%20Session/README.md)

### [Part 04. - 가상화와 컨테이너](Part%2004.%20-%20가상화와%20컨테이너/README.md)

실행 환경을 분리하고 다른 서버로 옮기는 과정

- [01 · 운영체제와 프로세스](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2001.%20-%20운영체제와%20프로세스/README.md)
- [02 · 가상화의 개념](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2002.%20-%20가상화의%20개념/README.md)
- [03 · Virtual Machine과 Hypervisor](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2003.%20-%20Virtual%20Machine과%20Hypervisor/README.md)
- [04 · Container와 Containerization](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2004.%20-%20Container와%20Containerization/README.md)
- [05 · Linux Namespace와 cgroups](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2005.%20-%20Linux%20Namespace와%20cgroups/README.md)
- [06 · Docker Architecture](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2006.%20-%20Docker%20Architecture/README.md)
- [07 · Dockerfile과 Docker Image](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2007.%20-%20Dockerfile과%20Docker%20Image/README.md)
- [08 · Image Layer와 파일시스템](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2008.%20-%20Image%20Layer와%20파일시스템/README.md)
- [09 · Container Network](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2009.%20-%20Container%20Network/README.md)
- [10 · Volume과 Bind Mount](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2010.%20-%20Volume과%20Bind%20Mount/README.md)
- [11 · Container Registry와 Harbor](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2011.%20-%20Container%20Registry와%20Harbor/README.md)
- [12 · OCI, containerd, runc](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2012.%20-%20OCI,%20containerd,%20runc/README.md)
- [13 · NVIDIA Container Toolkit](Part%2004.%20-%20가상화와%20컨테이너/Chapter%2013.%20-%20NVIDIA%20Container%20Toolkit/README.md)

### [Part 05. - Kubernetes 아키텍처](Part%2005.%20-%20Kubernetes%20아키텍처/README.md)

제어 영역과 실행 노드의 역할

- [01 · Container Orchestration의 필요성](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2001.%20-%20Container%20Orchestration의%20필요성/README.md)
- [02 · Kubernetes의 개념](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2002.%20-%20Kubernetes의%20개념/README.md)
- [03 · Kubernetes와 K3s](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2003.%20-%20Kubernetes와%20K3s/README.md)
- [04 · Cluster와 Node](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2004.%20-%20Cluster와%20Node/README.md)
- [05 · Control Plane과 Worker Node](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2005.%20-%20Control%20Plane과%20Worker%20Node/README.md)
- [06 · API Server](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2006.%20-%20API%20Server/README.md)
- [07 · etcd와 클러스터 상태 저장](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2007.%20-%20etcd와%20클러스터%20상태%20저장/README.md)
- [08 · Scheduler](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2008.%20-%20Scheduler/README.md)
- [09 · Controller Manager](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2009.%20-%20Controller%20Manager/README.md)
- [10 · kubelet](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2010.%20-%20kubelet/README.md)
- [11 · kube-proxy](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2011.%20-%20kube-proxy/README.md)
- [12 · Container Runtime Interface](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2012.%20-%20Container%20Runtime%20Interface/README.md)
- [13 · Desired State와 Reconciliation](Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2013.%20-%20Desired%20State와%20Reconciliation/README.md)

### [Part 06. - Kubernetes API와 리소스](Part%2006.%20-%20Kubernetes%20API와%20리소스/README.md)

리소스 종류에서 실제 요청 경로까지

- [01 · Kubernetes Object와 Resource](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2001.%20-%20Kubernetes%20Object와%20Resource/README.md)
- [02 · YAML과 Manifest](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2002.%20-%20YAML과%20Manifest/README.md)
- [03 · apiVersion, kind, metadata, spec, status](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2003.%20-%20apiVersion,%20kind,%20metadata,%20spec,%20status/README.md)
- [04 · API Group과 API Version](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2004.%20-%20API%20Group과%20API%20Version/README.md)
- [05 · Kubernetes API 경로 구성](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2005.%20-%20Kubernetes%20API%20경로%20구성/README.md)
- [06 · API Discovery와 OpenAPI](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2006.%20-%20API%20Discovery와%20OpenAPI/README.md)
- [07 · kubectl의 동작 원리](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2007.%20-%20kubectl의%20동작%20원리/README.md)
- [08 · Create, Apply, Patch, Delete](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2008.%20-%20Create,%20Apply,%20Patch,%20Delete/README.md)
- [09 · Namespace](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2009.%20-%20Namespace/README.md)
- [10 · Label과 Selector](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2010.%20-%20Label과%20Selector/README.md)
- [11 · Annotation](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2011.%20-%20Annotation/README.md)
- [12 · Watch와 리소스 변경 감지](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2012.%20-%20Watch와%20리소스%20변경%20감지/README.md)
- [13 · 보충 · API 경로 읽기](Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2013.%20-%20보충%20·%20API%20경로%20읽기/README.md)

### [Part 07. - Kubernetes 워크로드](Part%2007.%20-%20Kubernetes%20워크로드/README.md)

Pod를 누가 어떤 조건까지 유지하는가

- [01 · Pod](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2001.%20-%20Pod/README.md)
- [02 · Pod Lifecycle](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2002.%20-%20Pod%20Lifecycle/README.md)
- [03 · Init Container와 Sidecar](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2003.%20-%20Init%20Container와%20Sidecar/README.md)
- [04 · ReplicaSet](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2004.%20-%20ReplicaSet/README.md)
- [05 · Deployment](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2005.%20-%20Deployment/README.md)
- [06 · StatefulSet](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2006.%20-%20StatefulSet/README.md)
- [07 · DaemonSet](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2007.%20-%20DaemonSet/README.md)
- [08 · Job](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2008.%20-%20Job/README.md)
- [09 · CronJob](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2009.%20-%20CronJob/README.md)
- [10 · Restart Policy와 Backoff Limit](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2010.%20-%20Restart%20Policy와%20Backoff%20Limit/README.md)
- [11 · Liveness, Readiness, Startup Probe](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2011.%20-%20Liveness,%20Readiness,%20Startup%20Probe/README.md)
- [12 · Resource Requests와 Limits](Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2012.%20-%20Resource%20Requests와%20Limits/README.md)

### [Part 08. - Kubernetes 네트워크](Part%2008.%20-%20Kubernetes%20네트워크/README.md)

Pod의 교체와 무관하게 서비스에 접근하는 원리

- [01 · Kubernetes Network Model](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2001.%20-%20Kubernetes%20Network%20Model/README.md)
- [02 · Pod IP와 Node IP](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2002.%20-%20Pod%20IP와%20Node%20IP/README.md)
- [03 · CNI](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2003.%20-%20CNI/README.md)
- [04 · Service](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2004.%20-%20Service/README.md)
- [05 · ClusterIP](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2005.%20-%20ClusterIP/README.md)
- [06 · NodePort](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2006.%20-%20NodePort/README.md)
- [07 · LoadBalancer](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2007.%20-%20LoadBalancer/README.md)
- [08 · EndpointSlice](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2008.%20-%20EndpointSlice/README.md)
- [09 · CoreDNS](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2009.%20-%20CoreDNS/README.md)
- [10 · kube-proxy와 패킷 전달](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2010.%20-%20kube-proxy와%20패킷%20전달/README.md)
- [11 · Ingress와 Ingress Controller](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2011.%20-%20Ingress와%20Ingress%20Controller/README.md)
- [12 · Gateway API](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2012.%20-%20Gateway%20API/README.md)
- [13 · NetworkPolicy](Part%2008.%20-%20Kubernetes%20네트워크/Chapter%2013.%20-%20NetworkPolicy/README.md)

### [Part 09. - Kubernetes 설정 및 스토리지](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/README.md)

설정과 연구 데이터의 수명

- [01 · ConfigMap](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2001.%20-%20ConfigMap/README.md)
- [02 · Secret](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2002.%20-%20Secret/README.md)
- [03 · Environment Variable](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2003.%20-%20Environment%20Variable/README.md)
- [04 · Volume과 VolumeMount](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2004.%20-%20Volume과%20VolumeMount/README.md)
- [05 · PersistentVolume](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2005.%20-%20PersistentVolume/README.md)
- [06 · PersistentVolumeClaim](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2006.%20-%20PersistentVolumeClaim/README.md)
- [07 · StorageClass](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2007.%20-%20StorageClass/README.md)
- [08 · CSI](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2008.%20-%20CSI/README.md)
- [09 · NAS와 NFS](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2009.%20-%20NAS와%20NFS/README.md)
- [10 · Object Storage](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2010.%20-%20Object%20Storage/README.md)
- [11 · 데이터 영속성과 저장소 생명주기](Part%2009.%20-%20Kubernetes%20설정%20및%20스토리지/Chapter%2011.%20-%20데이터%20영속성과%20저장소%20생명주기/README.md)

### [Part 10. - Kubernetes 보안 및 권한 관리](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/README.md)

요청자 신원에서 실행 경계까지

- [01 · Authentication](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2001.%20-%20Authentication/README.md)
- [02 · Authorization](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2002.%20-%20Authorization/README.md)
- [03 · ServiceAccount](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2003.%20-%20ServiceAccount/README.md)
- [04 · RBAC](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2004.%20-%20RBAC/README.md)
- [05 · Role과 RoleBinding](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2005.%20-%20Role과%20RoleBinding/README.md)
- [06 · ClusterRole과 ClusterRoleBinding](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2006.%20-%20ClusterRole과%20ClusterRoleBinding/README.md)
- [07 · Admission Controller](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2007.%20-%20Admission%20Controller/README.md)
- [08 · Security Context](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2008.%20-%20Security%20Context/README.md)
- [09 · Pod Security Standards](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2009.%20-%20Pod%20Security%20Standards/README.md)
- [10 · 멀티테넌시와 사용자 격리](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2010.%20-%20멀티테넌시와%20사용자%20격리/README.md)

### [Part 11. - GPU 및 컴퓨팅 자원 관리](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/README.md)

장치의 처리 능력과 할당 정책

- [01 · GPU Architecture](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2001.%20-%20GPU%20Architecture/README.md)
- [02 · CUDA와 NVIDIA Driver](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2002.%20-%20CUDA와%20NVIDIA%20Driver/README.md)
- [03 · GPU Memory와 연산 자원](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2003.%20-%20GPU%20Memory와%20연산%20자원/README.md)
- [04 · NVIDIA Device Plugin](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2004.%20-%20NVIDIA%20Device%20Plugin/README.md)
- [05 · GPU Operator](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2005.%20-%20GPU%20Operator/README.md)
- [06 · Kubernetes GPU Scheduling](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2006.%20-%20Kubernetes%20GPU%20Scheduling/README.md)
- [07 · Node Selector와 Affinity](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2007.%20-%20Node%20Selector와%20Affinity/README.md)
- [08 · Taint와 Toleration](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2008.%20-%20Taint와%20Toleration/README.md)
- [09 · MIG와 Time-Slicing](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2009.%20-%20MIG와%20Time-Slicing/README.md)
- [10 · Dynamic Resource Allocation](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2010.%20-%20Dynamic%20Resource%20Allocation/README.md)
- [11 · GPU 자원 예약과 할당](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2011.%20-%20GPU%20자원%20예약과%20할당/README.md)
- [12 · GPU 모니터링과 DCGM](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2012.%20-%20GPU%20모니터링과%20DCGM/README.md)
- [13 · 보충 · GPU 예약과 실제 할당](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/Chapter%2013.%20-%20보충%20·%20GPU%20예약과%20실제%20할당/README.md)

### [Part 12. - 머신러닝 개발 환경](Part%2012.%20-%20머신러닝%20개발%20환경/README.md)

개인 세션과 연산 환경의 수명

- [01 · 머신러닝 개발 환경의 구성](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2001.%20-%20머신러닝%20개발%20환경의%20구성/README.md)
- [02 · Python 가상환경과 Conda](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2002.%20-%20Python%20가상환경과%20Conda/README.md)
- [03 · 개발 환경의 격리와 재현성](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2003.%20-%20개발%20환경의%20격리와%20재현성/README.md)
- [04 · Jupyter Notebook과 JupyterLab](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2004.%20-%20Jupyter%20Notebook과%20JupyterLab/README.md)
- [05 · Jupyter Kernel](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2005.%20-%20Jupyter%20Kernel/README.md)
- [06 · JupyterHub Architecture](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2006.%20-%20JupyterHub%20Architecture/README.md)
- [07 · Authenticator, Spawner, Proxy](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2007.%20-%20Authenticator,%20Spawner,%20Proxy/README.md)
- [08 · KubeSpawner](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2008.%20-%20KubeSpawner/README.md)
- [09 · VS Code 기반 원격 개발 환경](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2009.%20-%20VS%20Code%20기반%20원격%20개발%20환경/README.md)
- [10 · 개인 Workspace와 영구 저장소](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2010.%20-%20개인%20Workspace와%20영구%20저장소/README.md)
- [11 · 개발 환경과 학습 환경의 분리](Part%2012.%20-%20머신러닝%20개발%20환경/Chapter%2011.%20-%20개발%20환경과%20학습%20환경의%20분리/README.md)

### [Part 13. - Kubernetes 확장 구조](Part%2013.%20-%20Kubernetes%20확장%20구조/README.md)

새 리소스와 실제 동작을 연결하는 방식

- [01 · Kubernetes API 확장 방식](Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2001.%20-%20Kubernetes%20API%20확장%20방식/README.md)
- [02 · Custom Resource](Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2002.%20-%20Custom%20Resource/README.md)
- [03 · Custom Resource Definition](Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2003.%20-%20Custom%20Resource%20Definition/README.md)
- [04 · Custom Controller](Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2004.%20-%20Custom%20Controller/README.md)
- [05 · Operator Pattern](Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2005.%20-%20Operator%20Pattern/README.md)
- [06 · Informer와 Watch](Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2006.%20-%20Informer와%20Watch/README.md)
- [07 · Helm과 Helm Chart](Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2007.%20-%20Helm과%20Helm%20Chart/README.md)

### [Part 14. - 머신러닝 실험 및 모델 관리](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/README.md)

실행 기록을 배포 가능한 버전으로 연결하는 과정

- [01 · Experiment Tracking](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2001.%20-%20Experiment%20Tracking/README.md)
- [02 · Experiment, Run, Trial](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2002.%20-%20Experiment,%20Run,%20Trial/README.md)
- [03 · Parameter와 Metric](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2003.%20-%20Parameter와%20Metric/README.md)
- [04 · Artifact와 Checkpoint](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2004.%20-%20Artifact와%20Checkpoint/README.md)
- [05 · Dataset Versioning](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2005.%20-%20Dataset%20Versioning/README.md)
- [06 · Model Registry](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2006.%20-%20Model%20Registry/README.md)
- [07 · Model Lineage](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2007.%20-%20Model%20Lineage/README.md)
- [08 · MLflow Architecture](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2008.%20-%20MLflow%20Architecture/README.md)
- [09 · ClearML Architecture](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2009.%20-%20ClearML%20Architecture/README.md)
- [10 · MLflow와 ClearML 비교](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2010.%20-%20MLflow와%20ClearML%20비교/README.md)

### [Part 15. - ML 파이프라인과 분산 학습](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/README.md)

실행 순서와 병렬화의 단위를 설계하는 방법

- [01 · Machine Learning Pipeline](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2001.%20-%20Machine%20Learning%20Pipeline/README.md)
- [02 · Workflow와 DAG](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2002.%20-%20Workflow와%20DAG/README.md)
- [03 · Kubeflow Architecture](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2003.%20-%20Kubeflow%20Architecture/README.md)
- [04 · Kubeflow Pipelines](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2004.%20-%20Kubeflow%20Pipelines/README.md)
- [05 · Kubeflow Trainer](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2005.%20-%20Kubeflow%20Trainer/README.md)
- [06 · 분산 학습의 기본 개념](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2006.%20-%20분산%20학습의%20기본%20개념/README.md)
- [07 · Data Parallelism](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2007.%20-%20Data%20Parallelism/README.md)
- [08 · Model Parallelism](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2008.%20-%20Model%20Parallelism/README.md)
- [09 · Ray와 KubeRay](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2009.%20-%20Ray와%20KubeRay/README.md)
- [10 · Hyperparameter Optimization](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2010.%20-%20Hyperparameter%20Optimization/README.md)
- [11 · Optuna](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2011.%20-%20Optuna/README.md)
- [12 · Katib](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2012.%20-%20Katib/README.md)
- [13 · Ray Tune](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2013.%20-%20Ray%20Tune/README.md)

### [Part 16. - 모델 배포 및 운영](Part%2016.%20-%20모델%20배포%20및%20운영/README.md)

배포된 모델의 품질을 추적하고 변경하는 과정

- [01 · Model Serving](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2001.%20-%20Model%20Serving/README.md)
- [02 · Batch Inference와 Online Inference](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2002.%20-%20Batch%20Inference와%20Online%20Inference/README.md)
- [03 · ONNX와 TensorRT](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2003.%20-%20ONNX와%20TensorRT/README.md)
- [04 · KServe](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2004.%20-%20KServe/README.md)
- [05 · 모델 배포 전략](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2005.%20-%20모델%20배포%20전략/README.md)
- [06 · Monitoring과 Observability](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2006.%20-%20Monitoring과%20Observability/README.md)
- [07 · Prometheus와 Grafana](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2007.%20-%20Prometheus와%20Grafana/README.md)
- [08 · Data Drift와 Concept Drift](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2008.%20-%20Data%20Drift와%20Concept%20Drift/README.md)
- [09 · Continuous Training](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2009.%20-%20Continuous%20Training/README.md)
- [10 · 모델 Rollback과 운영 생명주기](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2010.%20-%20모델%20Rollback과%20운영%20생명주기/README.md)
- [11 · 보충 · 학습 요청부터 모델 배포까지](Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2011.%20-%20보충%20·%20학습%20요청부터%20모델%20배포까지/README.md)
 
