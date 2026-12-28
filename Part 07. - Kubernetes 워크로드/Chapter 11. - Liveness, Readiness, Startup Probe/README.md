[Part 07. - Kubernetes 워크로드](../README.md)

# 07.11 Liveness, Readiness, Startup Probe

시작 검사는 초기화가 끝났는지, 생존 검사는 프로세스를 다시 시작해야 할지, 준비 검사는 지금 트래픽을 받아도 될지 판단한다.

| 검사 | 검사하는 조건 | 실패 임계값 도달 시 |
| --- | --- | --- |
| Startup | 초기화 완료 | 컨테이너 종료 후 재시작 정책 적용 |
| Readiness | 현재 요청 처리 가능 | 일반 서비스 전달 대상에서 제외 |
| Liveness | 계속 실행해도 되는 상태 | 컨테이너 종료 후 재시작 정책 적용 |

## 11.1 실패 후 조치

시작 검사를 설정하면 성공 전까지 생존 검사와 준비 검사를 미룬다. 준비 검사 실패는 일반적인 서비스 대상에서 제외되는 결과를 낳지만 프로세스 재시작을 직접 요구하지 않는다. 외부 의존성의 일시 장애를 생존 실패로 간주하면 여러 복제본이 동시에 재시작할 수 있다.

## 11.2 검사 간격과 판정 지연

한 번 실패하자마자 교체하면 잠깐의 부하에도 재시작이 반복될 수 있다. 검사 간격과 연속 실패 횟수를 늘리면 일시적 장애의 영향은 작아지지만 실제 장애 감지까지 오래 걸린다.

**연관 주제**　[KServe](../../Part%2016.%20-%20모델%20배포%20및%20운영/Chapter%2004.%20-%20KServe/README.md)

---

[← Restart Policy와 Backoff Limit](../Chapter%2010.%20-%20Restart%20Policy와%20Backoff%20Limit/README.md) · [전체 목차](../../README.md) · [Resource Requests와 Limits →](../Chapter%2012.%20-%20Resource%20Requests와%20Limits/README.md)
