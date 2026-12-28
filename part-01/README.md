[전체 목차](../README.md)

# PART 01 · MLOps 개론

머신러닝 시스템의 변경 원인은 소스 수정, 학습 입력의 교체, 운영 환경의 변화로 나뉜다. 세 변화가 모두 새 모델로 이어지는 것은 아니다. 데이터 오류는 수집 절차를 고쳐야 하고 응답 지연은 실행 환경을 바꿔 해결할 수도 있다.

![머신러닝 개발 프로세스 — 목표 정의 → 평가 기준 → 후보 학습 → 독립 검증 / DevOps의 개념과 등장 배경 — 변경 → 자동 검증 → 릴리스 → 운영 관찰 / 머신러닝 모델의 생명주기 — 후보 등록 → 제한 배포 → 전체 전환 → 퇴역](overview.png)

모델을 만드는 절차와 이를 운영하는 절차를 구분한 뒤 버전 관리, 검증과 자동화를 어느 경계에 적용할지 살펴본다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [머신러닝 개발 프로세스](chapter-01/README.md) | 평가 설계가 학습에 앞서는 이유 · 검증 집합과 테스트 집합 |
| 02 | [전통적인 머신러닝 개발 및 운영 방식의 한계](chapter-02/README.md) | 학습과 서빙의 불일치 · 재현성 부채 |
| 03 | [DevOps의 개념과 등장 배경](chapter-03/README.md) | 작은 변경과 짧은 피드백 · 릴리스 단위 |
| 04 | [MLOps의 정의와 필요성](chapter-04/README.md) | 운영 단위의 확장 · 관리 범위 |
| 05 | [DevOps와 MLOps의 차이](chapter-05/README.md) | 검증 결과를 읽는 단위 · 시간에 따라 약해지는 검증 |
| 06 | [머신러닝 모델의 생명주기](chapter-06/README.md) | 교체 이후에도 남는 이력 · 등록과 배포의 관계 |
| 07 | [MLOps의 주요 구성 요소](chapter-07/README.md) | 구성 요소 사이의 계약 · 상태의 기준점 |
| 08 | [CI, CD, CT](chapter-08/README.md) | 서로 다른 실행 주기 · 자동화의 중단 조건 |
| 09 | [MLOps 성숙도와 자동화 수준](chapter-09/README.md) | 무엇을 다시 배포하는가 · 단계 선택의 기준 |

## 참고 자료

- [MLOps 개론 관련 문서](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [MLflow](https://mlflow.org/docs/latest/ml/)
