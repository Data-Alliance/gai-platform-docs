# **워크로드 종료**

실행 중인 워크로드를 중단합니다.

!!! tip
    워크로드를 종료하면 포인트 차감이 중단됩니다.<br>
    종료 전 데이터 저장 여부를 반드시 확인하세요.

!!! warning
    외부 저장소를 연결하지 않은 경우 종료 시 작업 중이던 데이터와 환경이 모두 삭제됩니다.<br>
    사전에 **설정 > 외부 저장소**에서 저장소를 연결하고, 워크로드 생성 시 **저장소** 항목에서 선택하세요.

## **종료 방법**

1. 좌측 메뉴 **워크로드 배포 > 워크로드 관리**에서 종료할 워크로드를 찾습니다.
1. 워크로드 카드 또는 상세 화면 상단의 **배포 중지** 버튼을 클릭합니다.
![001_stop-workload.png](img/stop-workload/001_stop-workload.png)
1. **워크로드 종료** 확인 팝업에서 **확인** 버튼을 클릭합니다.
![002_stop-workload.png](img/stop-workload/002_stop-workload.png)
1. 워크로드 상태가 **실행 → 종료 중 → 종료**로 변경되며 서비스가 중단됩니다. 종료된 워크로드는 **배포** 버튼으로 다시 실행할 수 있습니다.
![003_stop-workload.png](img/stop-workload/003_stop-workload.png)

!!! tip "자동 종료"
    정해진 시각에 자동으로 종료하려면 [예약/스케줄 배포](schedule-deploy.ko.md)에서 **종료** 규칙을 추가하세요.

## **종료 후 데이터 보존 방법**

워크로드 종료 후에도 데이터를 보존하려면 사전에 외부 저장소를 연결하고 워크로드 생성 시 설정해야 합니다.

- **설정 > 외부 저장소**에서 저장소 연결 ([설정 (레지스트리 인증·외부 저장소)](../sign-up/storage-management.ko.md))
- 워크로드 생성 Step2 → **저장소** 항목에서 해당 저장소와 컨테이너 마운트 경로 입력

---

<div style="text-align: center;" markdown>
[다음: 팀으로 사용하기 →](../team/create-team.ko.md){ .md-button .md-button--primary }
[AI 모델 실행하기 →](../platform-guide/ollama-api.ko.md){ .md-button }
</div>
