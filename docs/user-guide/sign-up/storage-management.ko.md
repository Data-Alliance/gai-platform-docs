# **설정 (레지스트리 인증·외부 저장소)**

비공개 컨테이너 이미지용 레지스트리 인증 정보와 데이터 보관용 외부 저장소를 설정합니다.

!!! tip
    배포 모드 좌측 메뉴의 **설정**에서 **레지스트리 인증**과 **외부 저장소**를 관리합니다.<br>
    팀으로 전환한 상태에서는 **팀 설정**의 레지스트리 인증 탭을 사용합니다. ([팀 설정](../team/team-settings.ko.md))

## **설정 진입 방법**

1. 배포 모드 좌측 메뉴에서 **설정**을 클릭합니다.
1. **개인 설정** 화면에 **레지스트리 인증**과 **외부 저장소** 탭이 표시됩니다.
![001_storage-management](img/storage-management/001_storage-management.png)

---

## **레지스트리 인증**

비공개(프라이빗) 레지스트리의 컨테이너 이미지를 워크로드에 사용하려면 인증 정보를 먼저 등록해야 합니다.

1. **레지스트리 인증** 탭에서 **+ 등록** 버튼을 클릭합니다.
1. 레지스트리를 선택하고 사용자 이름과 개인접속토큰(PAT) 또는 비밀번호를 입력합니다.
![002_storage-management](img/storage-management/002_storage-management.png)
1. **등록** 버튼을 클릭하면 완료됩니다.

| **항목** | **설명** |
| --- | --- |
| 레지스트리 | Docker Hub, GitHub, AWS ECR, Red Hat Quay, Hugging Face |
| 사용자 이름 | 레지스트리 계정 이름 (AWS ECR은 접근 키) |
| 개인접속토큰(PAT) 또는 사용자 비밀번호 | 레지스트리 접근 토큰 또는 비밀번호 (AWS ECR은 비밀 키) |

등록된 인증 정보는 목록 우측 **⋯** 메뉴에서 **편집**하거나 **삭제**할 수 있습니다. 비밀 키는 일부만 표시됩니다.

!!! warning
    공개 이미지는 인증 정보 없이 사용할 수 있습니다. 비공개 이미지를 사용할 때만 해당 레지스트리의 인증 정보를 등록하세요.<br>
    워크로드 생성 시 레지스트리 유형으로 NVIDIA, Red Hat Registry도 선택할 수 있지만, 인증 정보 등록 대상에는 포함되어 있지 않습니다.

---

## **외부 저장소**

워크로드 종료 후에도 데이터를 보존하려면 외부 저장소(Dropbox, AWS S3)를 연결합니다.

1. **외부 저장소** 탭에서 **+ 저장소 연결** 버튼을 클릭합니다.
![003_storage-management](img/storage-management/003_storage-management.png)
1. **저장소 유형**을 선택하고 필요한 정보를 입력합니다.
![004_storage-management](img/storage-management/004_storage-management.png)
1. **등록** 버튼을 클릭하면 완료됩니다.

| **항목** | **설명** |
| --- | --- |
| 저장소 유형 | 드롭박스 / AWS S3 |
| Access Key ID · Secret Access Key · Region | AWS S3 선택 시 입력 |
| 저장소 설명 | 목록에 표시할 별명 |
| 저장소 경로 | 저장소의 디렉터리 (S3는 `버킷/디렉터리`) |
| 저장소 접근방식 | ReadWriteMany(기본) / ReadWriteOnce |
| 저장소 용량 | 네트워크 저장소 용량(Gi). 실제 용량보다 큰 값을 입력하세요. 기본 10Gi |

**AWS S3 입력 화면**

![005_storage-management](img/storage-management/005_storage-management.png)

드롭박스는 별도의 키 입력 없이 저장소 설명, 경로, 접근방식, 용량만 입력해 연결합니다.

**외부 저장소 목록 항목**

| **항목** | **설명** |
| --- | --- |
| 유형 · 별명 · 경로 · 용량 | 등록한 저장소 정보 |
| PV / PVC | 저장소 볼륨 연결 상태 (정상 연결 시 Bound) |
| 등록일시 | 저장소 연결 갱신 일시 (연결 유지를 위해 주기적으로 최신 시각으로 갱신) |

!!! warning
    워크로드 생성 Step2의 **저장소** 항목에서 이 저장소를 선택하고 컨테이너 마운트 경로(예: `/data`)를 입력해야 실제로 데이터가 저장됩니다.

---

<div style="text-align: center;" markdown>
[다음: 포인트 충전 및 결제 내역 →](point-payment.ko.md){ .md-button .md-button--primary }
</div>
