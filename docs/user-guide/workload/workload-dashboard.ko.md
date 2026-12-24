# **워크로드 대시보드**

보유 포인트와 워크로드 현황을 한 화면에서 확인합니다.

!!! tip
    워크로드 대시보드는 배포 모드의 첫 화면입니다.<br>
    포인트 잔액, 최근 알림, 전체 워크로드 현황을 한 곳에서 확인할 수 있습니다.

## **확인할 수 있는 정보**

| **항목** | **설명** |
| --- | --- |
| Point | 현재 보유 포인트와 사용가능 포인트 (아래 참고) |
| Notification | 워크로드 배포·종료 등 최근 알림 3건 |
| 워크로드 | 워크로드 카드(상태, GPU, 총 지출·기본료·사용료, 종료일시)와 상태별 개수(전체/배포/종료/미배포) |
| 워크로드 현황 | 워크로드별 진행 단계 타임라인 (스케쥴링 → 이미지 풀링 → 배포 → 종료) |

## **대시보드 사용 방법**

1. 배포 모드에서 좌측 메뉴의 **대시보드**를 클릭합니다.
![001_workload-dashboard](img/workload-dashboard/001_workload-dashboard.png)
1. 상단에서 보유 포인트를 확인합니다. 화면 우측 상단에도 보유 포인트가 표시되며, 클릭하면 포인트 충전으로 이동합니다.
![002_workload-dashboard](img/workload-dashboard/002_workload-dashboard.png)
1. 워크로드 목록에서 각 워크로드의 상태와 비용을 확인합니다. 워크로드 이름을 클릭하면 상세 화면으로 이동합니다.
![003_workload-dashboard](img/workload-dashboard/003_workload-dashboard.png)

!!! note "현재 보유 포인트 vs 사용가능 포인트"
    - **현재 보유 포인트**: GPU 공유로 얻은 수익 포인트까지 합산한 전체 포인트
    - **사용가능 포인트**: 워크로드 배포에 사용할 수 있는 포인트

!!! warning
    워크로드 목록이 비어 있다면 아직 워크로드를 생성하지 않은 상태입니다.<br>
    아래 **다음: 워크로드 생성하기** 버튼을 눌러 생성을 시작하세요.

---

<div style="text-align: center;" markdown>
[다음: 워크로드 생성하기 →](register-workload.ko.md){ .md-button .md-button--primary }
</div>
