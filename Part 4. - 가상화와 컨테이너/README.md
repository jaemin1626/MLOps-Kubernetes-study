[전체 목차](../README.md)

# Part 4. - 가상화와 컨테이너

프로세스가 실행되려면 파일과 라이브러리, 커널 기능, 물리 장치가 필요하다. 이 중 어떤 부분을 패키지로 옮기고 어느 부분을 호스트에 맡기는지가 실행 환경의 이식성을 결정한다.

![Dockerfile과 Docker Image — 빌드 문맥 → 기반 이미지 → 의존성 설치 → 실행 기본값 / Container Registry와 Harbor — 게시 → 버전 선택 → 매니페스트 조회 → 계층 다운로드 / OCI, containerd, runc — 이미지 준비 → 실행 명세 → 런타임 호출 → 격리 프로세스](overview.png)

프로세스의 격리 경계를 먼저 정리하고 이미지의 제작과 배포, 노드에서의 실행을 각각 담당하는 도구를 연결한다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [운영체제와 프로세스](chapter-01/README.md) | 커널과 사용자 공간 · 프로세스와 스레드 |
| 02 | [가상화의 개념](chapter-02/README.md) | 추상화와 자원 보장 · 장치 가상화 |
| 03 | [Virtual Machine과 Hypervisor](chapter-03/README.md) | 격리 경계의 선택 · 부팅과 시작 |
| 04 | [Container와 Containerization](chapter-04/README.md) | 이식성의 범위 · 패키징 경계 |
| 05 | [Linux Namespace와 cgroups](chapter-05/README.md) | 관찰 범위와 사용 한도 · 계층적 제한 |
| 06 | [Docker Architecture](chapter-06/README.md) | 어느 호스트에서 실행되는가 · 빌드와 실행의 분리 |
| 07 | [Dockerfile과 Docker Image](chapter-07/README.md) | 빌드와 실행의 시간 차이 · 변경되는 계층의 순서 |
| 08 | [Image Layer와 파일시스템](chapter-08/README.md) | 처음 수정할 때의 비용 · 삭제 표시 |
| 09 | [Container Network](chapter-09/README.md) | 포트 게시와 내부 수신 · 이름 해석의 위치 |
| 10 | [Volume과 Bind Mount](chapter-10/README.md) | 권한과 경로 해석 · 데이터 이동 |
| 11 | [Container Registry와 Harbor](chapter-11/README.md) | 태그와 다이제스트 · 접근 주체 |
| 12 | [OCI, containerd, runc](chapter-12/README.md) | 실행 이후의 관리 · 이미지 저장소와 관리 소켓 |
| 13 | [NVIDIA Container Toolkit](chapter-13/README.md) | 장치 선택과 실행 준비 · 사용 가능한 장치의 범위 |

## 참고 자료

- [가상화와 컨테이너 관련 문서](https://docs.docker.com/get-started/docker-overview/)
- [OCI 규격](https://opencontainers.org/)
