[Part 09. - Kubernetes 설정 및 스토리지](../README.md)

# 09.04 Volume과 VolumeMount

Pod의 볼륨은 저장소의 출처를 선언하고 컨테이너별 마운트는 그 볼륨이 보일 경로와 접근 모드를 정한다. 같은 볼륨을 컨테이너마다 다른 위치에 연결할 수 있다.

## 4.1 임시 데이터의 공유

초기화 컨테이너가 만든 중간 파일을 주 컨테이너에서 사용하려면 두 컨테이너가 공통 볼륨을 참조해야 한다. 각자의 이미지에 같은 디렉터리 이름이 있다는 이유만으로 내용이 공유되지 않는다.

## 4.2 하위 경로 연결

볼륨 전체 대신 지정한 하위 경로만 노출하면 기존 디렉터리의 다른 파일을 유지할 수 있다. 다만 ConfigMap을 subPath 방식으로 연결하면 이후의 자동 갱신이 반영되지 않는다.

## 4.3 저장소의 수명

| 저장 위치 | 컨테이너 교체 | Pod 교체 |
|---|---|---|
| 컨테이너 쓰기 계층 | 새로 시작 | 새로 시작 |
| Pod 임시 볼륨(emptyDir) | 같은 Pod 안에서는 유지 | 기존 데이터 소멸 |
| PVC로 연결한 볼륨 | 유지 가능 | 같은 저장소를 다시 연결하면 유지 가능 |

PV는 실제 저장 자원을 표현하고 PVC는 용량과 접근 방식에 대한 요청을 표현한다. StorageClass는 어떤 방식으로 저장소를 제공할지 정한다. PVC를 삭제한 뒤에도 원본 데이터가 남는지는 회수 정책에 달려 있다.

**연관 주제**　[Volume과 Bind Mount](../../Part%2004.%20-%20가상화와%20컨테이너/Chapter%2010.%20-%20Volume과%20Bind%20Mount/README.md)

---

[← Environment Variable](../Chapter%2003.%20-%20Environment%20Variable/README.md) · [전체 목차](../../README.md) · [PersistentVolume →](../Chapter%2005.%20-%20PersistentVolume/README.md)
