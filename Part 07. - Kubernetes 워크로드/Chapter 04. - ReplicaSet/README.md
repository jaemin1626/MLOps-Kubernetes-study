[Part 07. - Kubernetes 워크로드](../README.md)

# 07.04 ReplicaSet

ReplicaSet은 조건에 맞는 활성 Pod 수를 목표 복제본 수에 맞춘다. Pod 템플릿은 새 복제본의 출발점이고 셀렉터는 관리할 집합을 결정한다.

![복제본 목표가 3개인 상태에서의 교체 / 정상 · 1:Pod A · 1:Pod B · 1:Pod C / 한 개 소실 · 1:Pod A · 1:비활성 · 1:Pod C / 대체본 준비 · 1:Pod A · 1:Pod D · 1:Pod C](diagram.png)

## 4.1 개별 Pod 삭제의 결과

한 복제본을 지워도 목표 수가 그대로면 대체본이 생긴다. 새 객체는 이전 UID나 파일시스템을 물려받지 않는다. 복제 수 자체를 줄이려면 ReplicaSet을 소유하는 Deployment 등 최상위 관리 주체의 설정을 바꾼다.

## 4.2 일치하는 기존 객체

조건과 일치하고 다른 제어기가 소유하지 않은 Pod를 관리 대상으로 받아들일 수 있다. 서로 다른 제어기에 중복되는 셀렉터를 부여하면 소유 관계를 예상하기 어려워진다.

---

[← Init Container와 Sidecar](../Chapter%2003.%20-%20Init%20Container와%20Sidecar/README.md) · [전체 목차](../../README.md) · [Deployment →](../Chapter%2005.%20-%20Deployment/README.md)
