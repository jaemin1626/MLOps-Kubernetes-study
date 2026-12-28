[Part 13. - Kubernetes 확장 구조](../README.md)

# 13.07 Helm과 Helm Chart

Helm은 함께 배포할 Kubernetes 리소스를 Chart로 묶는다. 템플릿에 환경별 값을 적용해 매니페스트를 만들고 설치된 단위를 릴리스로 추적한다.

| 비교 기준 | Helm | Operator |
| --- | --- | --- |
| 동작 계기 | 설치와 변경 요청 | 관찰한 상태의 변화 |
| 관리 대상 | 릴리스와 매니페스트 | 도메인별 운영 상태 |
| 함께 쓰는 방법 | 제어기와 관련 자원 설치 | 설치 이후 상태 조정 |

## 7.1 릴리스와 운영 상태

릴리스 기록은 어떤 설정을 적용했는지 알려 준다. 적용 이후의 복제본 유지와 상태 복구는 클러스터 컨트롤러가 수행한다. 이전 릴리스로 되돌려도 외부 DB의 스키마 변경이나 저장 데이터까지 되돌아가지는 않는다.

## 7.2 Chart와 앱의 버전

같은 애플리케이션 이미지를 사용해도 서비스 포트나 권한 구조를 바꾸면 Chart가 달라질 수 있다. 배포 내역에는 패키지 버전과 실제 이미지 참조, 사용한 값이 함께 필요하다.

**연관 주제**　[Create, Apply, Patch, Delete](../../Part%2006.%20-%20Kubernetes%20API와%20리소스/Chapter%2008.%20-%20Create,%20Apply,%20Patch,%20Delete/README.md)

---

[← Informer와 Watch](../Chapter%2006.%20-%20Informer와%20Watch/README.md) · [전체 목차](../../README.md) · [Experiment Tracking →](../../Part%2014.%20-%20머신러닝%20실험%20및%20모델%20관리/Chapter%2001.%20-%20Experiment%20Tracking/README.md)
