[Part 06. - Kubernetes API와 리소스](../README.md)

# 06.03 apiVersion, kind, metadata, spec, status

apiVersion과 kind는 어떤 버전의 객체로 해석할지 정한다. metadata는 이름, 소속, 라벨처럼 객체를 식별하고 분류할 정보를 담는다.

| 필드 | 담는 정보 | 주요 관리 주체 |
| --- | --- | --- |
| apiVersion · kind | 표현 버전과 종류 | 요청자 |
| metadata | 이름과 라벨, 식별 정보 | 요청자와 서버 |
| spec | 원하는 구성 | 사용자나 상위 제어기 |
| status | 관찰한 결과 | 담당 제어기와 노드 |

## 3.1 선언과 관찰 결과

많은 리소스에서 spec은 원하는 구성이고 status는 시스템이 마지막으로 관찰한 상태다. 관측 세대 정보가 있는 객체라면 컨트롤러가 최근 변경까지 처리했는지 비교할 수 있다. ConfigMap처럼 실제 값을 별도 데이터 필드에 두는 종류도 있다.

## 3.2 중첩된 명세

Job의 metadata와 Pod 템플릿의 metadata는 서로 다른 객체에 적용된다. 상위 작업을 분류할 정보와 실제 Pod를 찾는 데 쓸 정보를 어느 위치에 두는지에 따라 검색 결과가 달라진다.

---

[← YAML과 Manifest](../Chapter%2002.%20-%20YAML과%20Manifest/README.md) · [전체 목차](../../README.md) · [API Group과 API Version →](../Chapter%2004.%20-%20API%20Group과%20API%20Version/README.md)
