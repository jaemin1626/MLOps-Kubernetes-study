[Part 13. - Kubernetes 확장 구조](../README.md)

# 13.04 Custom Controller

사용자 정의 컨트롤러는 관찰한 객체를 바탕으로 필요한 하위 리소스를 만들거나 외부 시스템을 호출한다. 변경 알림은 작업이 필요할 수 있음을 알려 주는 신호다.

![응답이 유실된 작업을 다시 조정하는 과정 / 컨트롤러 → 외부 실행기 · 요청 키로 작업 제출 / 외부 실행기 → 외부 실행기 · 작업 생성 · 응답 유실 / 컨트롤러 → 외부 실행기 · 같은 키의 기존 작업 조회 / 외부 실행기 → 컨트롤러 · 이미 생성된 실행 식별자 / 컨트롤러 → 상태 저장소 · 실행 식별자 기록 / 상태 저장소 → 컨트롤러 · 상태 반영 확인](diagram.png)

## 4.1 중단 이후의 재처리

외부 작업 생성 직후 상태를 기록하기 전에 컨트롤러가 중단될 수 있다. 재시작 후 동일 요청을 식별할 키로 기존 결과를 조회하면 중복 실행을 줄일 수 있다. 일시적 장애와 입력 오류를 구분해 재시도 간격과 상태 표시를 정한다.

## 4.2 삭제된 대상 처리

변경 신호를 받은 뒤 작업자가 실제 조회할 때 이미 객체가 사라졌을 수 있다. 이때 처리의 기준은 과거 이벤트에 담긴 내용보다 현재 남은 하위 자원과 소유 관계다.

**연관 주제**　[Desired State와 Reconciliation](../../Part%2005.%20-%20Kubernetes%20아키텍처/Chapter%2013.%20-%20Desired%20State와%20Reconciliation/README.md)

---

[← Custom Resource Definition](../Chapter%2003.%20-%20Custom%20Resource%20Definition/README.md) · [전체 목차](../../README.md) · [Operator Pattern →](../Chapter%2005.%20-%20Operator%20Pattern/README.md)
