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
  [HTTP Method](Part%203.%20-%20웹%20및%20API%20통신/chapter-05/README.md) → [API 경로 읽기](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-13/README.md) → [Job](Part%207.%20-%20Kubernetes%20워크로드/chapter-08/README.md) → [GPU 예약과 실제 할당](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-13/README.md) → [학습 요청부터 모델 배포까지](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-11/README.md)
- **개인 개발 서버와 파일 저장**  
  [Proxy와 Reverse Proxy](Part%202.%20-%20네트워크%20기초/chapter-12/README.md) → [Service](Part%208.%20-%20Kubernetes%20네트워크/chapter-04/README.md) → [PersistentVolumeClaim](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-06/README.md) → [JupyterHub Architecture](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-06/README.md) → [개인 Workspace와 영구 저장소](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-10/README.md)
- **여러 GPU로 모델을 최적화하는 과정**  
  [Kubernetes GPU Scheduling](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-06/README.md) → [Experiment, Run, Trial](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-02/README.md) → [Data Parallelism](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-07/README.md) → [Hyperparameter Optimization](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-10/README.md) → [Katib](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-12/README.md)

## 전체 목차

### [Part 1. - MLOps 개론](Part%201.%20-%20MLOps%20개론/README.md)

모델 개발에서 운영까지

- [01 · 머신러닝 개발 프로세스](Part%201.%20-%20MLOps%20개론/chapter-01/README.md)
- [02 · 전통적인 머신러닝 개발 및 운영 방식의 한계](Part%201.%20-%20MLOps%20개론/chapter-02/README.md)
- [03 · DevOps의 개념과 등장 배경](Part%201.%20-%20MLOps%20개론/chapter-03/README.md)
- [04 · MLOps의 정의와 필요성](Part%201.%20-%20MLOps%20개론/chapter-04/README.md)
- [05 · DevOps와 MLOps의 차이](Part%201.%20-%20MLOps%20개론/chapter-05/README.md)
- [06 · 머신러닝 모델의 생명주기](Part%201.%20-%20MLOps%20개론/chapter-06/README.md)
- [07 · MLOps의 주요 구성 요소](Part%201.%20-%20MLOps%20개론/chapter-07/README.md)
- [08 · CI, CD, CT](Part%201.%20-%20MLOps%20개론/chapter-08/README.md)
- [09 · MLOps 성숙도와 자동화 수준](Part%201.%20-%20MLOps%20개론/chapter-09/README.md)

### [Part 2. - 네트워크 기초](Part%202.%20-%20네트워크%20기초/README.md)

바이트가 다른 호스트에 도달하는 과정

- [01 · 네트워크의 기본 개념](Part%202.%20-%20네트워크%20기초/chapter-01/README.md)
- [02 · OSI 7계층과 TCP/IP 모델](Part%202.%20-%20네트워크%20기초/chapter-02/README.md)
- [03 · IP Address와 Subnet](Part%202.%20-%20네트워크%20기초/chapter-03/README.md)
- [04 · MAC Address와 ARP](Part%202.%20-%20네트워크%20기초/chapter-04/README.md)
- [05 · Routing과 Gateway](Part%202.%20-%20네트워크%20기초/chapter-05/README.md)
- [06 · Port](Part%202.%20-%20네트워크%20기초/chapter-06/README.md)
- [07 · TCP와 UDP](Part%202.%20-%20네트워크%20기초/chapter-07/README.md)
- [08 · Socket](Part%202.%20-%20네트워크%20기초/chapter-08/README.md)
- [09 · Packet과 데이터 송수신 과정](Part%202.%20-%20네트워크%20기초/chapter-09/README.md)
- [10 · DNS](Part%202.%20-%20네트워크%20기초/chapter-10/README.md)
- [11 · NAT와 Port Forwarding](Part%202.%20-%20네트워크%20기초/chapter-11/README.md)
- [12 · Proxy와 Reverse Proxy](Part%202.%20-%20네트워크%20기초/chapter-12/README.md)
- [13 · Load Balancing](Part%202.%20-%20네트워크%20기초/chapter-13/README.md)

### [Part 3. - 웹 및 API 통신](Part%203.%20-%20웹%20및%20API%20통신/README.md)

연결 위에서 요청의 의미를 전달하는 규칙

- [01 · Client와 Server](Part%203.%20-%20웹%20및%20API%20통신/chapter-01/README.md)
- [02 · HTTP와 HTTPS](Part%203.%20-%20웹%20및%20API%20통신/chapter-02/README.md)
- [03 · URL과 URI](Part%203.%20-%20웹%20및%20API%20통신/chapter-03/README.md)
- [04 · HTTP Request와 Response](Part%203.%20-%20웹%20및%20API%20통신/chapter-04/README.md)
- [05 · HTTP Method](Part%203.%20-%20웹%20및%20API%20통신/chapter-05/README.md)
- [06 · Header와 Body](Part%203.%20-%20웹%20및%20API%20통신/chapter-06/README.md)
- [07 · HTTP Status Code](Part%203.%20-%20웹%20및%20API%20통신/chapter-07/README.md)
- [08 · JSON과 직렬화](Part%203.%20-%20웹%20및%20API%20통신/chapter-08/README.md)
- [09 · API와 REST API](Part%203.%20-%20웹%20및%20API%20통신/chapter-09/README.md)
- [10 · Routing과 Endpoint](Part%203.%20-%20웹%20및%20API%20통신/chapter-10/README.md)
- [11 · 인증과 인가](Part%203.%20-%20웹%20및%20API%20통신/chapter-11/README.md)
- [12 · Token과 Session](Part%203.%20-%20웹%20및%20API%20통신/chapter-12/README.md)

### [Part 4. - 가상화와 컨테이너](Part%204.%20-%20가상화와%20컨테이너/README.md)

실행 환경을 분리하고 다른 서버로 옮기는 과정

- [01 · 운영체제와 프로세스](Part%204.%20-%20가상화와%20컨테이너/chapter-01/README.md)
- [02 · 가상화의 개념](Part%204.%20-%20가상화와%20컨테이너/chapter-02/README.md)
- [03 · Virtual Machine과 Hypervisor](Part%204.%20-%20가상화와%20컨테이너/chapter-03/README.md)
- [04 · Container와 Containerization](Part%204.%20-%20가상화와%20컨테이너/chapter-04/README.md)
- [05 · Linux Namespace와 cgroups](Part%204.%20-%20가상화와%20컨테이너/chapter-05/README.md)
- [06 · Docker Architecture](Part%204.%20-%20가상화와%20컨테이너/chapter-06/README.md)
- [07 · Dockerfile과 Docker Image](Part%204.%20-%20가상화와%20컨테이너/chapter-07/README.md)
- [08 · Image Layer와 파일시스템](Part%204.%20-%20가상화와%20컨테이너/chapter-08/README.md)
- [09 · Container Network](Part%204.%20-%20가상화와%20컨테이너/chapter-09/README.md)
- [10 · Volume과 Bind Mount](Part%204.%20-%20가상화와%20컨테이너/chapter-10/README.md)
- [11 · Container Registry와 Harbor](Part%204.%20-%20가상화와%20컨테이너/chapter-11/README.md)
- [12 · OCI, containerd, runc](Part%204.%20-%20가상화와%20컨테이너/chapter-12/README.md)
- [13 · NVIDIA Container Toolkit](Part%204.%20-%20가상화와%20컨테이너/chapter-13/README.md)

### [Part 5. - Kubernetes 아키텍처](Part%205.%20-%20Kubernetes%20아키텍처/README.md)

제어 영역과 실행 노드의 역할

- [01 · Container Orchestration의 필요성](Part%205.%20-%20Kubernetes%20아키텍처/chapter-01/README.md)
- [02 · Kubernetes의 개념](Part%205.%20-%20Kubernetes%20아키텍처/chapter-02/README.md)
- [03 · Kubernetes와 K3s](Part%205.%20-%20Kubernetes%20아키텍처/chapter-03/README.md)
- [04 · Cluster와 Node](Part%205.%20-%20Kubernetes%20아키텍처/chapter-04/README.md)
- [05 · Control Plane과 Worker Node](Part%205.%20-%20Kubernetes%20아키텍처/chapter-05/README.md)
- [06 · API Server](Part%205.%20-%20Kubernetes%20아키텍처/chapter-06/README.md)
- [07 · etcd와 클러스터 상태 저장](Part%205.%20-%20Kubernetes%20아키텍처/chapter-07/README.md)
- [08 · Scheduler](Part%205.%20-%20Kubernetes%20아키텍처/chapter-08/README.md)
- [09 · Controller Manager](Part%205.%20-%20Kubernetes%20아키텍처/chapter-09/README.md)
- [10 · kubelet](Part%205.%20-%20Kubernetes%20아키텍처/chapter-10/README.md)
- [11 · kube-proxy](Part%205.%20-%20Kubernetes%20아키텍처/chapter-11/README.md)
- [12 · Container Runtime Interface](Part%205.%20-%20Kubernetes%20아키텍처/chapter-12/README.md)
- [13 · Desired State와 Reconciliation](Part%205.%20-%20Kubernetes%20아키텍처/chapter-13/README.md)

### [Part 6. - Kubernetes API와 리소스](Part%206.%20-%20Kubernetes%20API와%20리소스/README.md)

리소스 종류에서 실제 요청 경로까지

- [01 · Kubernetes Object와 Resource](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-01/README.md)
- [02 · YAML과 Manifest](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-02/README.md)
- [03 · apiVersion, kind, metadata, spec, status](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-03/README.md)
- [04 · API Group과 API Version](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-04/README.md)
- [05 · Kubernetes API 경로 구성](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-05/README.md)
- [06 · API Discovery와 OpenAPI](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-06/README.md)
- [07 · kubectl의 동작 원리](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-07/README.md)
- [08 · Create, Apply, Patch, Delete](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-08/README.md)
- [09 · Namespace](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-09/README.md)
- [10 · Label과 Selector](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-10/README.md)
- [11 · Annotation](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-11/README.md)
- [12 · Watch와 리소스 변경 감지](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-12/README.md)
- [13 · 보충 · API 경로 읽기](Part%206.%20-%20Kubernetes%20API와%20리소스/chapter-13/README.md)

### [Part 7. - Kubernetes 워크로드](Part%207.%20-%20Kubernetes%20워크로드/README.md)

Pod를 누가 어떤 조건까지 유지하는가

- [01 · Pod](Part%207.%20-%20Kubernetes%20워크로드/chapter-01/README.md)
- [02 · Pod Lifecycle](Part%207.%20-%20Kubernetes%20워크로드/chapter-02/README.md)
- [03 · Init Container와 Sidecar](Part%207.%20-%20Kubernetes%20워크로드/chapter-03/README.md)
- [04 · ReplicaSet](Part%207.%20-%20Kubernetes%20워크로드/chapter-04/README.md)
- [05 · Deployment](Part%207.%20-%20Kubernetes%20워크로드/chapter-05/README.md)
- [06 · StatefulSet](Part%207.%20-%20Kubernetes%20워크로드/chapter-06/README.md)
- [07 · DaemonSet](Part%207.%20-%20Kubernetes%20워크로드/chapter-07/README.md)
- [08 · Job](Part%207.%20-%20Kubernetes%20워크로드/chapter-08/README.md)
- [09 · CronJob](Part%207.%20-%20Kubernetes%20워크로드/chapter-09/README.md)
- [10 · Restart Policy와 Backoff Limit](Part%207.%20-%20Kubernetes%20워크로드/chapter-10/README.md)
- [11 · Liveness, Readiness, Startup Probe](Part%207.%20-%20Kubernetes%20워크로드/chapter-11/README.md)
- [12 · Resource Requests와 Limits](Part%207.%20-%20Kubernetes%20워크로드/chapter-12/README.md)

### [Part 8. - Kubernetes 네트워크](Part%208.%20-%20Kubernetes%20네트워크/README.md)

Pod의 교체와 무관하게 서비스에 접근하는 원리

- [01 · Kubernetes Network Model](Part%208.%20-%20Kubernetes%20네트워크/chapter-01/README.md)
- [02 · Pod IP와 Node IP](Part%208.%20-%20Kubernetes%20네트워크/chapter-02/README.md)
- [03 · CNI](Part%208.%20-%20Kubernetes%20네트워크/chapter-03/README.md)
- [04 · Service](Part%208.%20-%20Kubernetes%20네트워크/chapter-04/README.md)
- [05 · ClusterIP](Part%208.%20-%20Kubernetes%20네트워크/chapter-05/README.md)
- [06 · NodePort](Part%208.%20-%20Kubernetes%20네트워크/chapter-06/README.md)
- [07 · LoadBalancer](Part%208.%20-%20Kubernetes%20네트워크/chapter-07/README.md)
- [08 · EndpointSlice](Part%208.%20-%20Kubernetes%20네트워크/chapter-08/README.md)
- [09 · CoreDNS](Part%208.%20-%20Kubernetes%20네트워크/chapter-09/README.md)
- [10 · kube-proxy와 패킷 전달](Part%208.%20-%20Kubernetes%20네트워크/chapter-10/README.md)
- [11 · Ingress와 Ingress Controller](Part%208.%20-%20Kubernetes%20네트워크/chapter-11/README.md)
- [12 · Gateway API](Part%208.%20-%20Kubernetes%20네트워크/chapter-12/README.md)
- [13 · NetworkPolicy](Part%208.%20-%20Kubernetes%20네트워크/chapter-13/README.md)

### [Part 9. - Kubernetes 설정 및 스토리지](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/README.md)

설정과 연구 데이터의 수명

- [01 · ConfigMap](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-01/README.md)
- [02 · Secret](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-02/README.md)
- [03 · Environment Variable](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-03/README.md)
- [04 · Volume과 VolumeMount](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-04/README.md)
- [05 · PersistentVolume](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-05/README.md)
- [06 · PersistentVolumeClaim](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-06/README.md)
- [07 · StorageClass](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-07/README.md)
- [08 · CSI](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-08/README.md)
- [09 · NAS와 NFS](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-09/README.md)
- [10 · Object Storage](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-10/README.md)
- [11 · 데이터 영속성과 저장소 생명주기](Part%209.%20-%20Kubernetes%20설정%20및%20스토리지/chapter-11/README.md)

### [Part 10. - Kubernetes 보안 및 권한 관리](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/README.md)

요청자 신원에서 실행 경계까지

- [01 · Authentication](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-01/README.md)
- [02 · Authorization](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-02/README.md)
- [03 · ServiceAccount](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-03/README.md)
- [04 · RBAC](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-04/README.md)
- [05 · Role과 RoleBinding](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-05/README.md)
- [06 · ClusterRole과 ClusterRoleBinding](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-06/README.md)
- [07 · Admission Controller](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-07/README.md)
- [08 · Security Context](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-08/README.md)
- [09 · Pod Security Standards](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-09/README.md)
- [10 · 멀티테넌시와 사용자 격리](Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/chapter-10/README.md)

### [Part 11. - GPU 및 컴퓨팅 자원 관리](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/README.md)

장치의 처리 능력과 할당 정책

- [01 · GPU Architecture](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-01/README.md)
- [02 · CUDA와 NVIDIA Driver](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-02/README.md)
- [03 · GPU Memory와 연산 자원](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-03/README.md)
- [04 · NVIDIA Device Plugin](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-04/README.md)
- [05 · GPU Operator](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-05/README.md)
- [06 · Kubernetes GPU Scheduling](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-06/README.md)
- [07 · Node Selector와 Affinity](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-07/README.md)
- [08 · Taint와 Toleration](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-08/README.md)
- [09 · MIG와 Time-Slicing](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-09/README.md)
- [10 · Dynamic Resource Allocation](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-10/README.md)
- [11 · GPU 자원 예약과 할당](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-11/README.md)
- [12 · GPU 모니터링과 DCGM](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-12/README.md)
- [13 · 보충 · GPU 예약과 실제 할당](Part%2011.%20-%20GPU%20및%20컴퓨팅%20자원%20관리/chapter-13/README.md)

### [Part 12. - 머신러닝 개발 환경](Part%2012.%20-%20머신러닝%20개발%20환경/README.md)

개인 세션과 연산 환경의 수명

- [01 · 머신러닝 개발 환경의 구성](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-01/README.md)
- [02 · Python 가상환경과 Conda](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-02/README.md)
- [03 · 개발 환경의 격리와 재현성](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-03/README.md)
- [04 · Jupyter Notebook과 JupyterLab](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-04/README.md)
- [05 · Jupyter Kernel](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-05/README.md)
- [06 · JupyterHub Architecture](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-06/README.md)
- [07 · Authenticator, Spawner, Proxy](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-07/README.md)
- [08 · KubeSpawner](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-08/README.md)
- [09 · VS Code 기반 원격 개발 환경](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-09/README.md)
- [10 · 개인 Workspace와 영구 저장소](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-10/README.md)
- [11 · 개발 환경과 학습 환경의 분리](Part%2012.%20-%20머신러닝%20개발%20환경/chapter-11/README.md)

### [Part 13. - Kubernetes 확장 구조](Part%2013.%20-%20Kubernetes%20확장%20구조/README.md)

새 리소스와 실제 동작을 연결하는 방식

- [01 · Kubernetes API 확장 방식](Part%2013.%20-%20Kubernetes%20확장%20구조/chapter-01/README.md)
- [02 · Custom Resource](Part%2013.%20-%20Kubernetes%20확장%20구조/chapter-02/README.md)
- [03 · Custom Resource Definition](Part%2013.%20-%20Kubernetes%20확장%20구조/chapter-03/README.md)
- [04 · Custom Controller](Part%2013.%20-%20Kubernetes%20확장%20구조/chapter-04/README.md)
- [05 · Operator Pattern](Part%2013.%20-%20Kubernetes%20확장%20구조/chapter-05/README.md)
- [06 · Informer와 Watch](Part%2013.%20-%20Kubernetes%20확장%20구조/chapter-06/README.md)
- [07 · Helm과 Helm Chart](Part%2013.%20-%20Kubernetes%20확장%20구조/chapter-07/README.md)

### [Part 14. - 머신러닝 실험 및 모델 관리](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/README.md)

실행 기록을 배포 가능한 버전으로 연결하는 과정

- [01 · Experiment Tracking](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-01/README.md)
- [02 · Experiment, Run, Trial](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-02/README.md)
- [03 · Parameter와 Metric](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-03/README.md)
- [04 · Artifact와 Checkpoint](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-04/README.md)
- [05 · Dataset Versioning](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-05/README.md)
- [06 · Model Registry](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-06/README.md)
- [07 · Model Lineage](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-07/README.md)
- [08 · MLflow Architecture](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-08/README.md)
- [09 · ClearML Architecture](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-09/README.md)
- [10 · MLflow와 ClearML 비교](Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/chapter-10/README.md)

### [Part 15. - ML 파이프라인과 분산 학습](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/README.md)

실행 순서와 병렬화의 단위를 설계하는 방법

- [01 · Machine Learning Pipeline](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-01/README.md)
- [02 · Workflow와 DAG](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-02/README.md)
- [03 · Kubeflow Architecture](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-03/README.md)
- [04 · Kubeflow Pipelines](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-04/README.md)
- [05 · Kubeflow Trainer](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-05/README.md)
- [06 · 분산 학습의 기본 개념](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-06/README.md)
- [07 · Data Parallelism](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-07/README.md)
- [08 · Model Parallelism](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-08/README.md)
- [09 · Ray와 KubeRay](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-09/README.md)
- [10 · Hyperparameter Optimization](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-10/README.md)
- [11 · Optuna](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-11/README.md)
- [12 · Katib](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-12/README.md)
- [13 · Ray Tune](Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/chapter-13/README.md)

### [Part 16. - 모델 배포 및 운영](Part%2016.%20-%20모델%20배포%20및%20운영/README.md)

배포된 모델의 품질을 추적하고 변경하는 과정

- [01 · Model Serving](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-01/README.md)
- [02 · Batch Inference와 Online Inference](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-02/README.md)
- [03 · ONNX와 TensorRT](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-03/README.md)
- [04 · KServe](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-04/README.md)
- [05 · 모델 배포 전략](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-05/README.md)
- [06 · Monitoring과 Observability](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-06/README.md)
- [07 · Prometheus와 Grafana](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-07/README.md)
- [08 · Data Drift와 Concept Drift](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-08/README.md)
- [09 · Continuous Training](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-09/README.md)
- [10 · 모델 Rollback과 운영 생명주기](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-10/README.md)
- [11 · 보충 · 학습 요청부터 모델 배포까지](Part%2016.%20-%20모델%20배포%20및%20운영/chapter-11/README.md)
 
