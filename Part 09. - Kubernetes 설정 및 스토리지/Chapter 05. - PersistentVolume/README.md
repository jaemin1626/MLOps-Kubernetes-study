[Part 09. - Kubernetes 설정 및 스토리지](../README.md)

# 09.05 PersistentVolume

PV는 Kubernetes가 관리하는 저장 자원의 표현이다. 용량, 접근 모드, 저장소 종류, 노드 제약과 회수 정책으로 실제 저장소의 사용 조건을 설명한다.

| 회수 정책 | PVC 삭제 후 | 후속 관리 |
| --- | --- | --- |
| Retain | 기존 저장 데이터 보존 | 관리자가 회수와 재사용 판단 |
| Delete | 지원 구현에서 외부 자원 삭제 | 삭제 범위와 복구 수단 확인 |

## 5.1 사용 종료 후의 상태

PVC가 삭제되면 Retain 정책은 관리자가 데이터를 검토하고 정리할 수 있도록 저장 자원을 남긴다. Delete 정책은 지원되는 구현에서 외부 저장소까지 삭제할 수 있다. Pod 삭제와 PVC 삭제, 외부 디스크 삭제는 각각 별도 사건이다.

## 5.2 저장 용량과 성능

같은 용량이라도 처리량, 초당 입출력 횟수, 지연 시간과 연결 가능한 노드 범위가 다를 수 있다. 파일 크기 분포와 동시 읽기 패턴을 함께 고려해야 한다.

---

[← Volume과 VolumeMount](../Chapter%2004.%20-%20Volume과%20VolumeMount/README.md) · [전체 목차](../../README.md) · [PersistentVolumeClaim →](../Chapter%2006.%20-%20PersistentVolumeClaim/README.md)
