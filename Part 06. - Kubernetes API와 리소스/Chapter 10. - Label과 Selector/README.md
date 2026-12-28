[Part 06. - Kubernetes API와 리소스](../README.md)

# 06.10 Label과 Selector

라벨은 객체에 붙이는 분류용 키와 값이다. 셀렉터는 라벨 조건을 만족하는 객체 집합을 찾는다. 이름으로 한 대상을 참조하는 방식과 달리 대상 수가 계속 바뀔 수 있다.

![Service가 같은 영역의 Pod를 선택하는 조건 / 셀렉터 · app = api / Pod A · api → 준비 완료 → 일반 전달 대상 / Pod B · api → 초기화 중 → 준비 대기 / Pod C · web → 라벨 불일치 → 선택 제외](diagram.png)

## 10.1 대상 집합의 변화

여러 조건을 함께 지정하면 모두 만족해야 선택된다. Service가 참조하는 라벨을 바꾸면 Pod 자체를 재시작하지 않아도 트래픽 대상이 달라질 수 있다. 상위 워크로드에 붙인 라벨과 하위 Pod 템플릿의 라벨도 구분해야 한다.

## 10.2 선택과 소유의 구분

Service가 Pod를 선택한다고 그 수명까지 관리하지는 않는다. 대상 목록에서 빠지는 동작과 상위 워크로드가 해당 Pod를 교체하는 동작은 서로 독립적이다.

---

[← Namespace](../Chapter%2009.%20-%20Namespace/README.md) · [전체 목차](../../README.md) · [Annotation →](../Chapter%2011.%20-%20Annotation/README.md)
