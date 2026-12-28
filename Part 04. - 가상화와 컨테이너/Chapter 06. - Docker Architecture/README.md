[Part 04. - 가상화와 컨테이너](../README.md)

# 04.06 Docker Architecture

Docker 클라이언트는 데몬에 이미지와 컨테이너 관련 요청을 보낸다. 데몬은 네트워크, 볼륨, 실행 설정을 조정하고 컨테이너 생명주기 관리에 containerd를 사용한다.

![원격 Docker 데몬에서 실행되는 컨테이너 / 클라이언트 → Docker 데몬 · 이미지와 실행 옵션 전달 / Docker 데몬 → 런타임 · 컨테이너 생성 요청 / 런타임 → Docker 데몬 · 식별자와 생성 상태 / Docker 데몬 → 런타임 · 프로세스 시작 요청 / 런타임 → Docker 데몬 · 실행 상태 보고 / Docker 데몬 → 클라이언트 · 결과 반환](diagram.png)

## 6.1 어느 호스트에서 실행되는가

클라이언트와 데몬은 서로 다른 컴퓨터에 있을 수 있다. 호스트 디렉터리를 직접 연결하는 구성은 데몬이 실행되는 쪽에서 해당 경로를 찾는다. 빌드 입력으로 전달하는 파일과 실행 시 연결하는 디렉터리는 이 점에서 구분된다.

## 6.2 빌드와 실행의 분리

이미지 빌더가 결과를 레지스트리에 직접 게시하는 구성에서는 빌드 머신의 로컬 이미지 목록에 결과가 없을 수 있다. 배포 단계는 실제로 게시된 참조를 기준으로 실행한다.

---

[← Linux Namespace와 cgroups](../Chapter%2005.%20-%20Linux%20Namespace와%20cgroups/README.md) · [전체 목차](../../README.md) · [Dockerfile과 Docker Image →](../Chapter%2007.%20-%20Dockerfile과%20Docker%20Image/README.md)
