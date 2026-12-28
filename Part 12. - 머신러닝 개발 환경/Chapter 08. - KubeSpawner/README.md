[Part 12. - 머신러닝 개발 환경](../README.md)

# 12.08 KubeSpawner

KubeSpawner는 JupyterHub의 개인 서버를 Kubernetes Pod로 실행하는 구성 요소다. 관리자 프로필과 사용자 선택을 결합해 이미지, 자원 요청, 저장소 연결 조건을 만든다.

| 프로필 항목 | 반영할 대상 | 필요한 조건 |
| --- | --- | --- |
| 개발 이미지 | 컨테이너 이미지 | 노드에서 다운로드 가능 |
| CPU와 메모리 | 요청량과 한도 | 가용량과 영역별 한도 |
| GPU | 장치 요청과 배치 조건 | 허용된 사용권과 장치 가용성 |
| 개인 홈 | PVC와 마운트 | 연결 가능한 저장소 |

## 8.1 권한과 배치 정책

Pod를 만들 권한은 Hub가 사용하는 계정에 필요하다. 개인 서버의 계정은 연구 작업에 필요한 권한만 갖도록 구분한다. 사용자가 제출한 옵션은 서버에서 허용 범위를 검증해야 하며 GPU 프로필 선택과 실제 예약 확정도 별개로 처리한다.

## 8.2 시작 대기와 시간 제한

클러스터 자원 대기, 이미지 다운로드, 개인 볼륨 연결, 서버 응답 확인은 각각 다른 시간 비용을 가진다. 접속 화면의 지연만으로 Spawner 자체의 실패를 단정하기 어렵다.

**연관 주제**　[JupyterHub Architecture](../Chapter%2006.%20-%20JupyterHub%20Architecture/README.md)

---

[← Authenticator, Spawner, Proxy](../Chapter%2007.%20-%20Authenticator,%20Spawner,%20Proxy/README.md) · [전체 목차](../../README.md) · [VS Code 기반 원격 개발 환경 →](../Chapter%2009.%20-%20VS%20Code%20기반%20원격%20개발%20환경/README.md)
