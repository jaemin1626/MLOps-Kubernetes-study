[전체 목차](../README.md)

# Part 09. - Kubernetes 설정 및 스토리지

프로그램에는 시작할 때 읽는 설정, 실행 중에 쓰는 임시 파일, 장기간 보존할 결과 파일이 모두 필요하다. 각 파일이 누구의 소유이며 언제까지 남아야 하는지가 저장 방식의 기준이 된다.

![ConfigMap — 키와 값 → Pod 참조 → 설정 주입 → 프로그램 읽기 / PersistentVolumeClaim — 용량 요청 → 조건 대조 → PV 바인딩 → Pod 연결 / CSI — 저장소 생성 → 노드 연결 → 마운트 준비 → 경로 게시](overview.png)

설정 주입과 파일 경로를 먼저 정리하고 PVC가 실제 저장소에 연결되는 과정, 여러 노드에서 데이터를 공유할 때의 제약을 살펴본다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [ConfigMap](Chapter%2001.%20-%20ConfigMap/README.md) | 설정이 바뀌는 시점 · 설정과 결과 파일 |
| 02 | [Secret](Chapter%2002.%20-%20Secret/README.md) | 배포와 교체 · 읽기 권한의 간접 경로 |
| 03 | [Environment Variable](Chapter%2003.%20-%20Environment%20Variable/README.md) | 프로세스 시작 시점의 값 · 환경 변수와 파일의 선택 |
| 04 | [Volume과 VolumeMount](Chapter%2004.%20-%20Volume과%20VolumeMount/README.md) | 임시 데이터의 공유 · 하위 경로 연결 |
| 05 | [PersistentVolume](Chapter%2005.%20-%20PersistentVolume/README.md) | 사용 종료 후의 상태 · 저장 용량과 성능 |
| 06 | [PersistentVolumeClaim](Chapter%2006.%20-%20PersistentVolumeClaim/README.md) | 연결과 배치 위치 · 요청과 실사용량 |
| 07 | [StorageClass](Chapter%2007.%20-%20StorageClass/README.md) | 즉시 생성과 지연 생성 · 기본 클래스 |
| 08 | [CSI](Chapter%2008.%20-%20CSI/README.md) | 제어 측과 노드 측 · 저장소 기능 탐색 |
| 09 | [NAS와 NFS](Chapter%2009.%20-%20NAS와%20NFS/README.md) | 작은 파일과 동시 접근 · 장애의 전파 |
| 10 | [Object Storage](Chapter%2010.%20-%20Object%20Storage/README.md) | 데이터셋 게시 절차 · 버전과 삭제 |
| 11 | [데이터 영속성과 저장소 생명주기](Chapter%2011.%20-%20데이터%20영속성과%20저장소%20생명주기/README.md) | 복구 시점과 복구 시간 · 복구 검증 |

## 참고 자료

- [Kubernetes 설정 및 스토리지 관련 문서](https://kubernetes.io/docs/concepts/storage/)
- [볼륨](https://kubernetes.io/docs/concepts/storage/volumes/)
