[Part 07. - Kubernetes 워크로드](../README.md)

# 07.02 Pod Lifecycle

Pod의 단계는 Pending, Running, Succeeded, Failed, Unknown으로 요약된다. Pending에는 배치 대기뿐 아니라 이미지 준비처럼 노드가 정해진 뒤의 대기도 포함된다.

| 단계 | 주요 의미 | 함께 확인할 항목 |
| --- | --- | --- |
| Pending | 배정 또는 준비 대기 | 노드와 이벤트 |
| Running | 컨테이너 실행 단계 | Ready와 재시작 횟수 |
| Succeeded | 모든 컨테이너 정상 종료 | 작업의 완료 조건 |
| Failed | 실패로 종료 | 종료 코드와 원인 |
| Unknown | 상태를 확인하기 어려움 | 노드와 통신 상태 |

## 2.1 단계와 준비 조건

Running 상태라도 일부 컨테이너는 재시작 중일 수 있다. 요청을 처리할 수 있는지는 Ready 조건을 따로 살핀다. 화면에 나타나는 이미지 다운로드 오류나 반복 재시작 표시는 상세 원인으로, Pod 단계와 별개의 정보다.

## 2.2 종료 유예 시간

삭제가 시작되면 프로세스에 종료 신호가 전달되고 정리할 시간이 주어진다. 기한을 넘기면 강제 종료될 수 있으므로 오래 걸리는 결과 저장을 종료 신호 하나에만 맡기면 유실 위험이 있다.

---

[← Pod](../Chapter%2001.%20-%20Pod/README.md) · [전체 목차](../../README.md) · [Init Container와 Sidecar →](../Chapter%2003.%20-%20Init%20Container와%20Sidecar/README.md)
