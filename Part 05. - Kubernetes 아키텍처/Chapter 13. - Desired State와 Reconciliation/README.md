[Part 05. - Kubernetes 아키텍처](../README.md)

# 05.13 Desired State와 Reconciliation

원하는 상태는 시스템이 유지할 조건이고 관찰 상태는 현재 확인한 결과다. 컨트롤러는 두 값의 차이를 줄이는 동작을 반복한다.

![복제본 하나가 사라진 뒤의 조정 / API 서버 → 컨트롤러 · 현재 상태 변경 알림 / 컨트롤러 → API 서버 · 목표 3개 · 현재 2개 확인 / 컨트롤러 → API 서버 · 부족한 Pod 한 개 생성 / API 서버 → 노드 · 배정된 새 Pod 전달 / 노드 → API 서버 · 새 복제본의 준비 상태 보고 / API 서버 → 컨트롤러 · 목표 수 충족 확인](diagram.png)

## 13.1 중복 처리의 안전성

하위 객체를 생성한 직후 응답이 유실될 수 있다. 다시 실행할 때 먼저 기존 객체와 소유 관계를 확인하면 동일한 작업이 두 번 생길 위험을 줄일 수 있다. 조정은 실행 횟수보다 최종 상태를 기준으로 설계한다.

## 13.2 실패를 다루는 주기

잘못된 입력을 같은 속도로 계속 재시도하면 상태는 바뀌지 않고 API 부하만 증가한다. 관련 조건의 변경을 기다리거나 재시도 간격을 늘리고 실패 이유를 객체 상태에 남긴다.

## 13.3 관찰과 조정

컨트롤러는 일반적으로 목록 조회로 초기 상태를 얻고 변경 스트림인 watch를 통해 갱신을 받는다. 연결이 끊어지거나 너무 오래된 버전부터 변경을 요청하면 목록을 다시 조회해 상태를 복구할 수 있다.

조정 로직은 같은 대상을 여러 차례 처리할 수 있다. 이전 처리에서 생성한 객체가 이미 존재하는지 확인하고 부족한 만큼만 만드는 이유다. 이러한 반복적인 조정을 **Reconciliation**이라고 부른다.

**연관 주제**　[Custom Controller](../../Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2004.%20-%20Custom%20Controller/README.md)

---

[← Container Runtime Interface](../Chapter%2012.%20-%20Container%20Runtime%20Interface/README.md) · [전체 목차](../../README.md) · [Kubernetes Object와 Resource →](../../Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2001.%20-%20Kubernetes%20Object와%20Resource/README.md)
