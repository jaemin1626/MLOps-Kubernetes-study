[Part 16. - 모델 배포 및 운영](../README.md)

# 16.04 KServe

KServe는 Kubernetes에서 추론 서비스를 선언하고 관리하는 구성 요소를 제공한다. InferenceService에는 사용할 모델과 런타임 등 원하는 서비스 구성을 기술한다.

| 관찰 지점 | 완료 근거 | 다음 조건 |
| --- | --- | --- |
| Pod 실행 | 서버 프로세스 시작 | 모델 파일 읽기 |
| 모델 준비 | 가중치와 연산 환경 초기화 | 요청 수신 |
| 서비스 검증 | 대표 입력으로 정상 추론 | 트래픽 확대 |

## 4.1 모델 로딩과 준비 상태

실행 Pod가 떠도 외부 저장소 접근과 가중치 로딩이 끝날 때까지 요청을 처리하지 못할 수 있다. 배포 모드에 따라 라우팅과 자동 확장 방식이 달라지며 복제본을 0까지 줄이면 첫 요청에 준비 지연이 포함될 수 있다.

## 4.2 서빙 런타임의 조건

모델 형식이 일치해도 입력 이름과 차원, 전처리 위치가 다르면 호출 규약이 맞지 않는다. 저장소에 있는 가중치의 버전과 이를 해석하는 런타임 이미지 버전을 함께 기록한다.

**연관 주제**　[Liveness, Readiness, Startup Probe](../../Part%2007.%20-%20Kubernetes%20워크로드/Chapter%2011.%20-%20Liveness,%20Readiness,%20Startup%20Probe/README.md) · [Operator Pattern](../../Part%2013.%20-%20Kubernetes%20확장%20구조/Chapter%2005.%20-%20Operator%20Pattern/README.md)

---

[← ONNX와 TensorRT](../Chapter%2003.%20-%20ONNX와%20TensorRT/README.md) · [전체 목차](../../README.md) · [모델 배포 전략 →](../Chapter%2005.%20-%20모델%20배포%20전략/README.md)
