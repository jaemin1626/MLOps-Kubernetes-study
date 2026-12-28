[Part 06. - Kubernetes API와 리소스](../README.md)

# 06.02 YAML과 Manifest

Manifest는 원하는 리소스 구성을 기록한 문서다. YAML과 JSON은 그 구조를 표현하는 형식이다. 동일한 객체를 두 형식으로 표현할 수 있다.

| 처리 단계 | 확인하는 내용 | 이 단계만으로 알 수 없는 것 |
| --- | --- | --- |
| 문서 파싱 | 들여쓰기와 자료 구조 | 필드의 허용 여부 |
| 스키마 검증 | 필드 이름과 자료형 | 실제 배치 가능성 |
| 노드 실행 | 이미지와 실행 조건 | 최종 모델의 품질 |

## 2.1 파싱과 스키마 검증

들여쓰기는 YAML에서 값의 소속을 결정한다. 문법에 맞는 문서라도 정수 자리에 문자열을 쓰거나 컨테이너 필드를 Pod 상위에 두면 스키마에 맞지 않을 수 있다. 실행에 필요한 이미지 접근 여부는 문서 검증만으로 판단할 수 없다.

## 2.2 기본값과 저장 결과

서버에서 기본값을 채우거나 승인 단계에서 필드를 추가할 수 있다. 최초 작성한 파일과 현재 조회한 객체가 다른 경우에는 사용자가 명시한 설정과 서버가 보완한 값을 구별한다.

---

[← Kubernetes Object와 Resource](../Chapter%2001.%20-%20Kubernetes%20Object와%20Resource/README.md) · [전체 목차](../../README.md) · [apiVersion, kind, metadata, spec, status →](../Chapter%2003.%20-%20apiVersion,%20kind,%20metadata,%20spec,%20status/README.md)
