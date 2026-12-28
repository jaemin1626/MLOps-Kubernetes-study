[전체 목차](../README.md)

# Part 13. - Kubernetes 확장 구조

새로운 리소스 종류를 등록하면 Kubernetes API에서 그 대상을 조회하고 변경할 수 있다. 해당 선언을 읽고 실제 외부 환경을 바꾸는 프로그램까지 있어야 사용자가 기대한 동작이 일어난다.

![Custom Resource Definition — 스키마 정의 → 버전 등록 → 경로 제공 → 객체 검증 / Custom Controller — 변경 감지 → 현재 상태 조회 → 조정 → 결과 기록 / Informer와 Watch — 목록과 감시 → 로컬 캐시 → 작업 큐 → 조정 루프](overview.png)

타입과 개별 객체, 조정 루프와 이벤트 전달, 설치 패키지를 서로 구분한다. Helm과 Operator의 차이는 설치 뒤 누가 상태를 계속 관찰하는지에서 드러난다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Kubernetes API 확장 방식](Chapter%2001.%20-%20Kubernetes%20API%20확장%20방식/README.md) | 저장과 조회의 책임 · 확장 없이 해결하는 범위 |
| 02 | [Custom Resource](Chapter%2002.%20-%20Custom%20Resource/README.md) | 인스턴스의 경계 · 상태 공개 |
| 03 | [Custom Resource Definition](Chapter%2003.%20-%20Custom%20Resource%20Definition/README.md) | 버전 변경과 기존 객체 · 등록과 실행 |
| 04 | [Custom Controller](Chapter%2004.%20-%20Custom%20Controller/README.md) | 중단 이후의 재처리 · 삭제된 대상 처리 |
| 05 | [Operator Pattern](Chapter%2005.%20-%20Operator%20Pattern/README.md) | 삭제 중 외부 자원 정리 · 업그레이드의 단계 |
| 06 | [Informer와 Watch](Chapter%2006.%20-%20Informer와%20Watch/README.md) | 캐시와 작업 큐 · 초기 동기화 |
| 07 | [Helm과 Helm Chart](Chapter%2007.%20-%20Helm과%20Helm%20Chart/README.md) | 릴리스와 운영 상태 · Chart와 앱의 버전 |

## 참고 자료

- [Kubernetes 확장 구조 관련 문서](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Helm](https://helm.sh/docs/)
