[전체 목차](../README.md)

# Part 14. - 머신러닝 실험 및 모델 관리

성능 그래프에서 특정 지점을 선택했을 때 당시 설정과 데이터, 대응하는 가중치와 실제 배포 버전을 찾을 수 있어야 한다. 이 연결을 만들기 위해 실험과 실행, 파일, 등록 모델을 개별적으로 식별한다.

![Experiment, Run, Trial — 실험 목적 → 후보 설정 → 실행 시도 → 집계 지표 / Dataset Versioning — 수집 → 라벨 확정 → 분할 고정 → 버전 게시 / Model Registry — 모델 등록 → 버전 검증 → 별칭 지정 → 배포 확인](overview.png)

먼저 기록할 정보와 관계를 정리한 뒤 MLflow와 ClearML이 그 정보를 어떻게 관리하는지 비교한다.

## 장별 구성

| 장 | 주제 | 세부 내용 |
|---|---|---|
| 01 | [Experiment Tracking](Chapter%2001.%20-%20Experiment%20Tracking/README.md) | 비교 가능성 · 지표의 누락과 실패 기록 |
| 02 | [Experiment, Run, Trial](Chapter%2002.%20-%20Experiment,%20Run,%20Trial/README.md) | 후보와 시도의 관계 · 재시도와 새로운 가설 |
| 03 | [Parameter와 Metric](Chapter%2003.%20-%20Parameter와%20Metric/README.md) | 시간축과 집계 단위 · 집계 방식의 차이 |
| 04 | [Artifact와 Checkpoint](Chapter%2004.%20-%20Artifact와%20Checkpoint/README.md) | 최고 성능과 최신 상태 · 복구 가능성의 검증 |
| 05 | [Dataset Versioning](Chapter%2005.%20-%20Dataset%20Versioning/README.md) | 스냅샷과 파일 목록 · 분할의 고정 |
| 06 | [Model Registry](Chapter%2006.%20-%20Model%20Registry/README.md) | 승인과 실제 배포 · 삭제와 역참조 |
| 07 | [Model Lineage](Chapter%2007.%20-%20Model%20Lineage/README.md) | 순방향과 역방향 추적 · 재사용과 파생의 구분 |
| 08 | [MLflow Architecture](Chapter%2008.%20-%20MLflow%20Architecture/README.md) | 메타데이터와 파일의 경로 · 실행과 모델의 연결 |
| 09 | [ClearML Architecture](Chapter%2009.%20-%20ClearML%20Architecture/README.md) | 기록과 원격 실행 · 대기와 실행의 분리 |
| 10 | [MLflow와 ClearML 비교](Chapter%2010.%20-%20MLflow와%20ClearML%20비교/README.md) | 통합에서의 선택 기준 · 공통 식별자 |

## 참고 자료

- [머신러닝 실험 및 모델 관리 관련 문서](https://mlflow.org/docs/latest/ml/)
- [ClearML](https://clear.ml/docs/latest/docs/)
