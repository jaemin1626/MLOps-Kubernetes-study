[Part 11. - GPU 및 컴퓨팅 자원 관리](../README.md)

# 11.04 NVIDIA Device Plugin

장치 플러그인은 노드에서 GPU를 발견하고 장치 목록과 건강 상태를 kubelet에 전달한다. 노드는 확장 자원으로 제공 가능한 장치 수를 API에 보고한다.

![GPU 가용량 보고와 실행 시점의 할당 / 장치 플러그인 → kubelet · 장치 목록과 건강 상태 전달 / kubelet → API 서버 · 노드의 GPU 가용량 보고 / API 서버 → API 서버 · 스케줄러가 노드 배정 기록 / API 서버 → kubelet · 노드에 배정된 Pod 감지 / kubelet → 장치 플러그인 · 선택한 장치의 할당 처리 요청 / 장치 플러그인 → kubelet · 컨테이너 접근 설정 반환](diagram.png)

## 4.1 노드 선택 이후

스케줄러는 개수 요청을 수용할 노드를 찾는다. 실제 장치 접근 준비는 kubelet의 장치 관리 기능과 플러그인의 할당 처리에서 이뤄진다. 컨테이너 안의 장치 순번은 호스트에서 본 순번과 다를 수 있어 장기 추적에는 안정적인 식별자가 필요하다.

## 4.2 건강 상태의 변화

장치가 비정상 상태로 보고되면 새 작업에 제공할 수 있는 수량이 줄어들 수 있다. 이미 할당된 작업이 다른 장치로 자동 이동하는 것은 아니므로 오류 상태와 재시작 방식을 함께 살핀다.

**연관 주제**　[NVIDIA Container Toolkit](../../Part%2004.%20-%20가상화와%20컨테이너/Chapter%2013.%20-%20NVIDIA%20Container%20Toolkit/README.md)

---

[← GPU Memory와 연산 자원](../Chapter%2003.%20-%20GPU%20Memory와%20연산%20자원/README.md) · [전체 목차](../../README.md) · [GPU Operator →](../Chapter%2005.%20-%20GPU%20Operator/README.md)
