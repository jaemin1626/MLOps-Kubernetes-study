[전체 목차](../README.md)

# Part 12. - 머신러닝 개발 환경

브라우저나 편집기를 닫을 때 서버 프로세스와 저장된 연구 파일은 어떻게 되는지 알아야 한다. 접속, 계산, 파일 저장이 별도 구성 요소에서 이뤄지기 때문이다.

![JupyterHub Architecture — 브라우저 → 프록시 → 개인 서버 → 커널 / KubeSpawner — 프로필 선택 → Pod 명세 → 스케줄링 → 서버 준비 / 개발 환경과 학습 환경의 분리 — 대화형 개발 → 입력 고정 → 독립 학습 → 결과 조회](overview.png)

개인 개발 환경의 구성에서 출발해 JupyterHub의 로그인과 서버 준비 과정, 사용자별 저장소, 장기 학습 분리를 다룬다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [머신러닝 개발 환경의 구성](Chapter%2001.%20-%20머신러닝%20개발%20환경의%20구성/README.md) | 실행 위치에 따른 차이 · 작업 경로 |
| 02 | [Python 가상환경과 Conda](Chapter%2002.%20-%20Python%20가상환경과%20Conda/README.md) | 활성화의 실제 효과 · 환경의 복원 |
| 03 | [개발 환경의 격리와 재현성](Chapter%2003.%20-%20개발%20환경의%20격리와%20재현성/README.md) | 저장된 환경과 환경 정의 · 재현성의 수준 |
| 04 | [Jupyter Notebook과 JupyterLab](Chapter%2004.%20-%20Jupyter%20Notebook과%20JupyterLab/README.md) | 문서의 순서와 실행의 순서 · 문서 공유의 경계 |
| 05 | [Jupyter Kernel](Chapter%2005.%20-%20Jupyter%20Kernel/README.md) | 중단과 재시작 · 커널의 연결 관계 |
| 06 | [JupyterHub Architecture](Chapter%2006.%20-%20JupyterHub%20Architecture/README.md) | 접속 경로와 실행 경로 · 제어 상태와 사용자 데이터 |
| 07 | [Authenticator, Spawner, Proxy](Chapter%2007.%20-%20Authenticator,%20Spawner,%20Proxy/README.md) | 서버 시작이 늦어질 때 · 유휴 상태의 해석 |
| 08 | [KubeSpawner](Chapter%2008.%20-%20KubeSpawner/README.md) | 권한과 배치 정책 · 시작 대기와 시간 제한 |
| 09 | [VS Code 기반 원격 개발 환경](Chapter%2009.%20-%20VS%20Code%20기반%20원격%20개발%20환경/README.md) | 세션과 자원 접근 · 터미널과 디버거 |
| 10 | [개인 Workspace와 영구 저장소](Chapter%2010.%20-%20개인%20Workspace와%20영구%20저장소/README.md) | 프로세스 밖에 남는 것 · 여러 노드에서의 동시 편집 |
| 11 | [개발 환경과 학습 환경의 분리](Chapter%2011.%20-%20개발%20환경과%20학습%20환경의%20분리/README.md) | 학습 도중의 소스 변경 · 대화형 GPU 사용 |

## 참고 자료

- [머신러닝 개발 환경 관련 문서](https://jupyterhub.readthedocs.io/en/stable/reference/technical-overview.html)
- [KubeSpawner](https://jupyterhub-kubespawner.readthedocs.io/en/latest/spawner.html)
