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
  [HTTP Method](part-03/chapter-05/README.md) → [API 경로 읽기](part-06/chapter-13/README.md) → [Job](part-07/chapter-08/README.md) → [GPU 예약과 실제 할당](part-11/chapter-13/README.md) → [학습 요청부터 모델 배포까지](part-16/chapter-11/README.md)
- **개인 개발 서버와 파일 저장**  
  [Proxy와 Reverse Proxy](part-02/chapter-12/README.md) → [Service](part-08/chapter-04/README.md) → [PersistentVolumeClaim](part-09/chapter-06/README.md) → [JupyterHub Architecture](part-12/chapter-06/README.md) → [개인 Workspace와 영구 저장소](part-12/chapter-10/README.md)
- **여러 GPU로 모델을 최적화하는 과정**  
  [Kubernetes GPU Scheduling](part-11/chapter-06/README.md) → [Experiment, Run, Trial](part-14/chapter-02/README.md) → [Data Parallelism](part-15/chapter-07/README.md) → [Hyperparameter Optimization](part-15/chapter-10/README.md) → [Katib](part-15/chapter-12/README.md)

## 전체 목차

### [PART 01 · MLOps 개론](part-01/README.md)

모델 개발에서 운영까지

- [01 · 머신러닝 개발 프로세스](part-01/chapter-01/README.md)
- [02 · 전통적인 머신러닝 개발 및 운영 방식의 한계](part-01/chapter-02/README.md)
- [03 · DevOps의 개념과 등장 배경](part-01/chapter-03/README.md)
- [04 · MLOps의 정의와 필요성](part-01/chapter-04/README.md)
- [05 · DevOps와 MLOps의 차이](part-01/chapter-05/README.md)
- [06 · 머신러닝 모델의 생명주기](part-01/chapter-06/README.md)
- [07 · MLOps의 주요 구성 요소](part-01/chapter-07/README.md)
- [08 · CI, CD, CT](part-01/chapter-08/README.md)
- [09 · MLOps 성숙도와 자동화 수준](part-01/chapter-09/README.md)

### [PART 02 · 네트워크 기초](part-02/README.md)

바이트가 다른 호스트에 도달하는 과정

- [01 · 네트워크의 기본 개념](part-02/chapter-01/README.md)
- [02 · OSI 7계층과 TCP/IP 모델](part-02/chapter-02/README.md)
- [03 · IP Address와 Subnet](part-02/chapter-03/README.md)
- [04 · MAC Address와 ARP](part-02/chapter-04/README.md)
- [05 · Routing과 Gateway](part-02/chapter-05/README.md)
- [06 · Port](part-02/chapter-06/README.md)
- [07 · TCP와 UDP](part-02/chapter-07/README.md)
- [08 · Socket](part-02/chapter-08/README.md)
- [09 · Packet과 데이터 송수신 과정](part-02/chapter-09/README.md)
- [10 · DNS](part-02/chapter-10/README.md)
- [11 · NAT와 Port Forwarding](part-02/chapter-11/README.md)
- [12 · Proxy와 Reverse Proxy](part-02/chapter-12/README.md)
- [13 · Load Balancing](part-02/chapter-13/README.md)

### [PART 03 · 웹 및 API 통신](part-03/README.md)

연결 위에서 요청의 의미를 전달하는 규칙

- [01 · Client와 Server](part-03/chapter-01/README.md)
- [02 · HTTP와 HTTPS](part-03/chapter-02/README.md)
- [03 · URL과 URI](part-03/chapter-03/README.md)
- [04 · HTTP Request와 Response](part-03/chapter-04/README.md)
- [05 · HTTP Method](part-03/chapter-05/README.md)
- [06 · Header와 Body](part-03/chapter-06/README.md)
- [07 · HTTP Status Code](part-03/chapter-07/README.md)
- [08 · JSON과 직렬화](part-03/chapter-08/README.md)
- [09 · API와 REST API](part-03/chapter-09/README.md)
- [10 · Routing과 Endpoint](part-03/chapter-10/README.md)
- [11 · 인증과 인가](part-03/chapter-11/README.md)
- [12 · Token과 Session](part-03/chapter-12/README.md)

### [PART 04 · 가상화와 컨테이너](part-04/README.md)

실행 환경을 분리하고 다른 서버로 옮기는 과정

- [01 · 운영체제와 프로세스](part-04/chapter-01/README.md)
- [02 · 가상화의 개념](part-04/chapter-02/README.md)
- [03 · Virtual Machine과 Hypervisor](part-04/chapter-03/README.md)
- [04 · Container와 Containerization](part-04/chapter-04/README.md)
- [05 · Linux Namespace와 cgroups](part-04/chapter-05/README.md)
- [06 · Docker Architecture](part-04/chapter-06/README.md)
- [07 · Dockerfile과 Docker Image](part-04/chapter-07/README.md)
- [08 · Image Layer와 파일시스템](part-04/chapter-08/README.md)
- [09 · Container Network](part-04/chapter-09/README.md)
- [10 · Volume과 Bind Mount](part-04/chapter-10/README.md)
- [11 · Container Registry와 Harbor](part-04/chapter-11/README.md)
- [12 · OCI, containerd, runc](part-04/chapter-12/README.md)
- [13 · NVIDIA Container Toolkit](part-04/chapter-13/README.md)

### [PART 05 · Kubernetes 아키텍처](part-05/README.md)

제어 영역과 실행 노드의 역할

- [01 · Container Orchestration의 필요성](part-05/chapter-01/README.md)
- [02 · Kubernetes의 개념](part-05/chapter-02/README.md)
- [03 · Kubernetes와 K3s](part-05/chapter-03/README.md)
- [04 · Cluster와 Node](part-05/chapter-04/README.md)
- [05 · Control Plane과 Worker Node](part-05/chapter-05/README.md)
- [06 · API Server](part-05/chapter-06/README.md)
- [07 · etcd와 클러스터 상태 저장](part-05/chapter-07/README.md)
- [08 · Scheduler](part-05/chapter-08/README.md)
- [09 · Controller Manager](part-05/chapter-09/README.md)
- [10 · kubelet](part-05/chapter-10/README.md)
- [11 · kube-proxy](part-05/chapter-11/README.md)
- [12 · Container Runtime Interface](part-05/chapter-12/README.md)
- [13 · Desired State와 Reconciliation](part-05/chapter-13/README.md)

### [PART 06 · Kubernetes API와 리소스](part-06/README.md)

리소스 종류에서 실제 요청 경로까지

- [01 · Kubernetes Object와 Resource](part-06/chapter-01/README.md)
- [02 · YAML과 Manifest](part-06/chapter-02/README.md)
- [03 · apiVersion, kind, metadata, spec, status](part-06/chapter-03/README.md)
- [04 · API Group과 API Version](part-06/chapter-04/README.md)
- [05 · Kubernetes API 경로 구성](part-06/chapter-05/README.md)
- [06 · API Discovery와 OpenAPI](part-06/chapter-06/README.md)
- [07 · kubectl의 동작 원리](part-06/chapter-07/README.md)
- [08 · Create, Apply, Patch, Delete](part-06/chapter-08/README.md)
- [09 · Namespace](part-06/chapter-09/README.md)
- [10 · Label과 Selector](part-06/chapter-10/README.md)
- [11 · Annotation](part-06/chapter-11/README.md)
- [12 · Watch와 리소스 변경 감지](part-06/chapter-12/README.md)
- [13 · 보충 · API 경로 읽기](part-06/chapter-13/README.md)

### [PART 07 · Kubernetes 워크로드](part-07/README.md)

Pod를 누가 어떤 조건까지 유지하는가

- [01 · Pod](part-07/chapter-01/README.md)
- [02 · Pod Lifecycle](part-07/chapter-02/README.md)
- [03 · Init Container와 Sidecar](part-07/chapter-03/README.md)
- [04 · ReplicaSet](part-07/chapter-04/README.md)
- [05 · Deployment](part-07/chapter-05/README.md)
- [06 · StatefulSet](part-07/chapter-06/README.md)
- [07 · DaemonSet](part-07/chapter-07/README.md)
- [08 · Job](part-07/chapter-08/README.md)
- [09 · CronJob](part-07/chapter-09/README.md)
- [10 · Restart Policy와 Backoff Limit](part-07/chapter-10/README.md)
- [11 · Liveness, Readiness, Startup Probe](part-07/chapter-11/README.md)
- [12 · Resource Requests와 Limits](part-07/chapter-12/README.md)

### [PART 08 · Kubernetes 네트워크](part-08/README.md)

Pod의 교체와 무관하게 서비스에 접근하는 원리

- [01 · Kubernetes Network Model](part-08/chapter-01/README.md)
- [02 · Pod IP와 Node IP](part-08/chapter-02/README.md)
- [03 · CNI](part-08/chapter-03/README.md)
- [04 · Service](part-08/chapter-04/README.md)
- [05 · ClusterIP](part-08/chapter-05/README.md)
- [06 · NodePort](part-08/chapter-06/README.md)
- [07 · LoadBalancer](part-08/chapter-07/README.md)
- [08 · EndpointSlice](part-08/chapter-08/README.md)
- [09 · CoreDNS](part-08/chapter-09/README.md)
- [10 · kube-proxy와 패킷 전달](part-08/chapter-10/README.md)
- [11 · Ingress와 Ingress Controller](part-08/chapter-11/README.md)
- [12 · Gateway API](part-08/chapter-12/README.md)
- [13 · NetworkPolicy](part-08/chapter-13/README.md)

### [PART 09 · Kubernetes 설정 및 스토리지](part-09/README.md)

설정과 연구 데이터의 수명

- [01 · ConfigMap](part-09/chapter-01/README.md)
- [02 · Secret](part-09/chapter-02/README.md)
- [03 · Environment Variable](part-09/chapter-03/README.md)
- [04 · Volume과 VolumeMount](part-09/chapter-04/README.md)
- [05 · PersistentVolume](part-09/chapter-05/README.md)
- [06 · PersistentVolumeClaim](part-09/chapter-06/README.md)
- [07 · StorageClass](part-09/chapter-07/README.md)
- [08 · CSI](part-09/chapter-08/README.md)
- [09 · NAS와 NFS](part-09/chapter-09/README.md)
- [10 · Object Storage](part-09/chapter-10/README.md)
- [11 · 데이터 영속성과 저장소 생명주기](part-09/chapter-11/README.md)

### [PART 10 · Kubernetes 보안 및 권한 관리](part-10/README.md)

요청자 신원에서 실행 경계까지

- [01 · Authentication](part-10/chapter-01/README.md)
- [02 · Authorization](part-10/chapter-02/README.md)
- [03 · ServiceAccount](part-10/chapter-03/README.md)
- [04 · RBAC](part-10/chapter-04/README.md)
- [05 · Role과 RoleBinding](part-10/chapter-05/README.md)
- [06 · ClusterRole과 ClusterRoleBinding](part-10/chapter-06/README.md)
- [07 · Admission Controller](part-10/chapter-07/README.md)
- [08 · Security Context](part-10/chapter-08/README.md)
- [09 · Pod Security Standards](part-10/chapter-09/README.md)
- [10 · 멀티테넌시와 사용자 격리](part-10/chapter-10/README.md)

### [PART 11 · GPU 및 컴퓨팅 자원 관리](part-11/README.md)

장치의 처리 능력과 할당 정책

- [01 · GPU Architecture](part-11/chapter-01/README.md)
- [02 · CUDA와 NVIDIA Driver](part-11/chapter-02/README.md)
- [03 · GPU Memory와 연산 자원](part-11/chapter-03/README.md)
- [04 · NVIDIA Device Plugin](part-11/chapter-04/README.md)
- [05 · GPU Operator](part-11/chapter-05/README.md)
- [06 · Kubernetes GPU Scheduling](part-11/chapter-06/README.md)
- [07 · Node Selector와 Affinity](part-11/chapter-07/README.md)
- [08 · Taint와 Toleration](part-11/chapter-08/README.md)
- [09 · MIG와 Time-Slicing](part-11/chapter-09/README.md)
- [10 · Dynamic Resource Allocation](part-11/chapter-10/README.md)
- [11 · GPU 자원 예약과 할당](part-11/chapter-11/README.md)
- [12 · GPU 모니터링과 DCGM](part-11/chapter-12/README.md)
- [13 · 보충 · GPU 예약과 실제 할당](part-11/chapter-13/README.md)

### [PART 12 · 머신러닝 개발 환경](part-12/README.md)

개인 세션과 연산 환경의 수명

- [01 · 머신러닝 개발 환경의 구성](part-12/chapter-01/README.md)
- [02 · Python 가상환경과 Conda](part-12/chapter-02/README.md)
- [03 · 개발 환경의 격리와 재현성](part-12/chapter-03/README.md)
- [04 · Jupyter Notebook과 JupyterLab](part-12/chapter-04/README.md)
- [05 · Jupyter Kernel](part-12/chapter-05/README.md)
- [06 · JupyterHub Architecture](part-12/chapter-06/README.md)
- [07 · Authenticator, Spawner, Proxy](part-12/chapter-07/README.md)
- [08 · KubeSpawner](part-12/chapter-08/README.md)
- [09 · VS Code 기반 원격 개발 환경](part-12/chapter-09/README.md)
- [10 · 개인 Workspace와 영구 저장소](part-12/chapter-10/README.md)
- [11 · 개발 환경과 학습 환경의 분리](part-12/chapter-11/README.md)

### [PART 13 · Kubernetes 확장 구조](part-13/README.md)

새 리소스와 실제 동작을 연결하는 방식

- [01 · Kubernetes API 확장 방식](part-13/chapter-01/README.md)
- [02 · Custom Resource](part-13/chapter-02/README.md)
- [03 · Custom Resource Definition](part-13/chapter-03/README.md)
- [04 · Custom Controller](part-13/chapter-04/README.md)
- [05 · Operator Pattern](part-13/chapter-05/README.md)
- [06 · Informer와 Watch](part-13/chapter-06/README.md)
- [07 · Helm과 Helm Chart](part-13/chapter-07/README.md)

### [PART 14 · 머신러닝 실험 및 모델 관리](part-14/README.md)

실행 기록을 배포 가능한 버전으로 연결하는 과정

- [01 · Experiment Tracking](part-14/chapter-01/README.md)
- [02 · Experiment, Run, Trial](part-14/chapter-02/README.md)
- [03 · Parameter와 Metric](part-14/chapter-03/README.md)
- [04 · Artifact와 Checkpoint](part-14/chapter-04/README.md)
- [05 · Dataset Versioning](part-14/chapter-05/README.md)
- [06 · Model Registry](part-14/chapter-06/README.md)
- [07 · Model Lineage](part-14/chapter-07/README.md)
- [08 · MLflow Architecture](part-14/chapter-08/README.md)
- [09 · ClearML Architecture](part-14/chapter-09/README.md)
- [10 · MLflow와 ClearML 비교](part-14/chapter-10/README.md)

### [PART 15 · ML 파이프라인과 분산 학습](part-15/README.md)

실행 순서와 병렬화의 단위를 설계하는 방법

- [01 · Machine Learning Pipeline](part-15/chapter-01/README.md)
- [02 · Workflow와 DAG](part-15/chapter-02/README.md)
- [03 · Kubeflow Architecture](part-15/chapter-03/README.md)
- [04 · Kubeflow Pipelines](part-15/chapter-04/README.md)
- [05 · Kubeflow Trainer](part-15/chapter-05/README.md)
- [06 · 분산 학습의 기본 개념](part-15/chapter-06/README.md)
- [07 · Data Parallelism](part-15/chapter-07/README.md)
- [08 · Model Parallelism](part-15/chapter-08/README.md)
- [09 · Ray와 KubeRay](part-15/chapter-09/README.md)
- [10 · Hyperparameter Optimization](part-15/chapter-10/README.md)
- [11 · Optuna](part-15/chapter-11/README.md)
- [12 · Katib](part-15/chapter-12/README.md)
- [13 · Ray Tune](part-15/chapter-13/README.md)

### [PART 16 · 모델 배포 및 운영](part-16/README.md)

배포된 모델의 품질을 추적하고 변경하는 과정

- [01 · Model Serving](part-16/chapter-01/README.md)
- [02 · Batch Inference와 Online Inference](part-16/chapter-02/README.md)
- [03 · ONNX와 TensorRT](part-16/chapter-03/README.md)
- [04 · KServe](part-16/chapter-04/README.md)
- [05 · 모델 배포 전략](part-16/chapter-05/README.md)
- [06 · Monitoring과 Observability](part-16/chapter-06/README.md)
- [07 · Prometheus와 Grafana](part-16/chapter-07/README.md)
- [08 · Data Drift와 Concept Drift](part-16/chapter-08/README.md)
- [09 · Continuous Training](part-16/chapter-09/README.md)
- [10 · 모델 Rollback과 운영 생명주기](part-16/chapter-10/README.md)
- [11 · 보충 · 학습 요청부터 모델 배포까지](part-16/chapter-11/README.md)
"# MLOps-Kubernetes-study" 
