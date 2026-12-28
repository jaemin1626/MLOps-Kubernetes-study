[Part 04. - 가상화와 컨테이너](../README.md)

# 04.05 Linux Namespace와 cgroups

네임스페이스는 프로세스가 관찰하는 시스템 자원의 범위를 바꾼다. cgroups는 여러 프로세스를 한 단위로 집계하고 자원 사용량을 제어한다.

## 5.1 관찰 범위와 사용 한도

독립된 프로세스 목록을 보더라도 CPU와 메모리 경쟁은 발생한다. CPU 시간 제한은 실행 지연으로, 메모리 회수 실패는 프로세스 종료로 나타날 수 있다.

## 5.2 계층적 제한

부모 제어 그룹에 설정한 자원 제한은 하위 그룹의 총사용량에도 영향을 준다. 개별 프로세스의 설정만 보고 실제 사용 가능한 최대량을 판단하기 어려운 이유다.

## 5.3 프로세스가 보는 시스템

호스트에서 실행되는 한 프로세스가 컨테이너 안에서는 첫 번째 프로세스로 보일 수 있다. Linux는 프로세스가 볼 수 있는 시스템 자원의 범위를 네임스페이스마다 다르게 구성한다.

| 네임스페이스 | 분리하는 범위 |
|---|---|
| PID | 보이는 프로세스와 번호 |
| Mount | 마운트 지점과 파일시스템 구성 |
| Network | 인터페이스, 경로, 소켓과 포트 |
| User | 사용자 및 그룹 식별자의 대응 관계 |

여기서 말하는 네임스페이스는 운영체제의 기능이다. Kubernetes에서도 같은 용어를 쓰지만 그쪽에서는 API 객체의 이름과 관리 범위를 나눈다.

**연관 주제**　[Security Context](../../Part%2010.%20-%20Kubernetes%20보안%20및%20권한%20관리/Chapter%2008.%20-%20Security%20Context/README.md)

---

[← Container와 Containerization](../Chapter%2004.%20-%20Container와%20Containerization/README.md) · [전체 목차](../../README.md) · [Docker Architecture →](../Chapter%2006.%20-%20Docker%20Architecture/README.md)
