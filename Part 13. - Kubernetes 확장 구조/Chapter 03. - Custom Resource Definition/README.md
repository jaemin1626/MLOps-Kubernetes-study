[Part 13. - Kubernetes 확장 구조](../README.md)

# 13.03 Custom Resource Definition

CRD는 사용자 정의 리소스의 API 그룹, 제공 버전, 종류 이름, 복수 이름, 적용 범위와 검증 스키마를 정한다. 한 CRD 아래에 여러 인스턴스가 생길 수 있다.

| 대상 | 선언할 내용 | 미치는 범위 |
| --- | --- | --- |
| CRD | 종류와 버전, 필드 규칙 | 해당 리소스 종류 전체 |
| 개별 객체 | 이름과 원하는 상태 | 객체 한 건 |
| 컨트롤러 | 조정 로직 | 관찰하는 대상 집합 |

## 3.1 버전 변경과 기존 객체

클라이언트가 사용하는 제공 버전과 실제 저장 버전을 구분한다. 필드 의미가 달라지면 이전 버전과 새 버전 사이의 변환 방식을 결정해야 한다. CRD 자체의 삭제는 그 종류의 전체 객체에 영향을 주므로 개별 작업 삭제와 다르게 취급한다.

## 3.2 등록과 실행

타입 등록이 끝나면 클라이언트가 객체를 생성할 수 있어도 이를 처리할 프로그램이 실행 중이라는 보장은 없다. API 제공 여부와 컨트롤러의 준비 여부를 독립적으로 관찰한다.

**연관 주제**　[Kubeflow Architecture](../../Part%2015.%20-%20ML%20파이프라인과%20분산%20학습/Chapter%2003.%20-%20Kubeflow%20Architecture/README.md)

---

[← Custom Resource](../Chapter%2002.%20-%20Custom%20Resource/README.md) · [전체 목차](../../README.md) · [Custom Controller →](../Chapter%2004.%20-%20Custom%20Controller/README.md)
