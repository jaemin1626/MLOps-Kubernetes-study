[전체 목차](../README.md)

# Part 16. - 모델 배포 및 운영

학습이 끝난 뒤에는 실제 요청을 처리하는 환경에서의 성능과 호환성이 중요해진다. 동일한 모델도 변환 방식, 입력 분포와 요청 집중도에 따라 다른 결과를 보인다.

![ONNX와 TensorRT — 학습 모델 → ONNX 그래프 → 엔진 빌드 → 동등성 검증 / 모델 배포 전략 — 후보 준비 → 제한 노출 → 지표 비교 → 확대 또는 복구 / 모델 Rollback과 운영 생명주기 — 장애 판정 → 이전 버전 선택 → 트래픽 복구 → 품질 확인](overview.png)

모델 변환과 배포에서 운영 관찰, 재학습과 복구까지 연결한다. 마지막 보충 장에서는 전체 과정에서 발생하는 상태와 식별자를 정리한다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Model Serving](chapter-01/README.md) | 응답 시간의 구성 · 준비 상태와 실제 처리 |
| 02 | [Batch Inference와 Online Inference](chapter-02/README.md) | 동적 배치의 절충 · 부분 실패의 복구 |
| 03 | [ONNX와 TensorRT](chapter-03/README.md) | 변환 전후의 검증 · 정밀도 변화 |
| 04 | [KServe](chapter-04/README.md) | 모델 로딩과 준비 상태 · 서빙 런타임의 조건 |
| 05 | [모델 배포 전략](chapter-05/README.md) | 사용자 영향과 비교 방법 · 승격 판단의 표본 수 |
| 06 | [Monitoring과 Observability](chapter-06/README.md) | 시계열과 개별 요청 · 평균값의 함정 |
| 07 | [Prometheus와 Grafana](chapter-07/README.md) | 측정값과 레이블 선택 · 결측과 영점 |
| 08 | [Data Drift와 Concept Drift](chapter-08/README.md) | 정답이 늦게 도착하는 환경 · 정답 표본의 편향 |
| 09 | [Continuous Training](chapter-09/README.md) | 자동화와 승인 기준 · 피드백의 편향 |
| 10 | [모델 Rollback과 운영 생명주기](chapter-10/README.md) | 복구가 끝나는 시점 · 복구 훈련 |
| 11 | [보충 · 학습 요청부터 모델 배포까지](chapter-11/README.md) | 시스템 사이의 인계 조건 · 실패한 지점부터 재개하기 |

## 참고 자료

- [모델 배포 및 운영 관련 문서](https://kserve.github.io/website/)
- [Prometheus](https://prometheus.io/docs/introduction/overview/)
