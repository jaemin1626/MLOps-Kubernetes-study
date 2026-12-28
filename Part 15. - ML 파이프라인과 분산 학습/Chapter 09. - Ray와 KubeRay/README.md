[Part 15. - ML 파이프라인과 분산 학습](../README.md)

# 15.09 Ray와 KubeRay

Ray는 독립적인 함수 실행을 Task로, 상태를 유지하는 실행 단위를 Actor로 관리한다. KubeRay는 Kubernetes에서 Ray 클러스터와 작업의 생명주기를 조정하는 Operator다.

![Kubernetes와 Ray가 각각 배치하는 대상 / 클러스터 관리 · KubeRay · Ray 클러스터 구성 조정 / 노드 배치 · Kubernetes · Ray 작업자 Pod 배치 / 연산 배치 · Ray 스케줄러 · 가용 논리 자원에 작업 분배 / 실행 · Task · Actor · 프로세스에서 계산](diagram.png)

## 9.1 두 스케줄러의 관계

Kubernetes가 Ray 작업자 Pod를 노드에 배치하면 Ray는 그 작업자가 제공하는 논리 자원을 이용해 작업을 분배한다. Ray 내부에 대기 중인 연산이 있어도 클러스터에 여유 GPU가 없으면 작업자 증설은 완료되지 않는다.

## 9.2 논리 요청과 실제 사용

분산 스케줄러가 계산에 사용하는 논리 CPU 수와 프로세스가 실제 생성하는 연산 스레드 수는 다를 수 있다. 작업별 병렬도와 Pod 한도를 맞추지 않으면 한 노드에서 과도한 경합이 발생한다.

---

[← Model Parallelism](../Chapter%2008.%20-%20Model%20Parallelism/README.md) · [전체 목차](../../README.md) · [Hyperparameter Optimization →](../Chapter%2010.%20-%20Hyperparameter%20Optimization/README.md)
