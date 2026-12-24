# **워크로드 생성하기**

컨테이너 이미지와 GPU를 선택해 워크로드를 생성합니다.

!!! tip
    워크로드는 gcube에서 GPU 자원을 사용하기 위한 기본 단위입니다.<br>
    **기본 설정 → 컨테이너 설정 → GPU 설정 → 기타 옵션 → 최종 배포** 5단계로 생성합니다.

## **시작 전 확인사항**

- 포인트가 충분히 충전되어 있어야 합니다.
- 사용할 컨테이너 이미지의 URL을 미리 준비해 두세요.
- 비공개 이미지를 사용한다면 **설정 > 레지스트리 인증**에서 인증 정보를 먼저 등록하세요. ([설정 (레지스트리 인증·외부 저장소)](../sign-up/storage-management.ko.md))
- 팀으로 생성하려면 사이드바 상단에서 팀으로 전환한 뒤 진행합니다. ([팀 만들기 및 전환](../team/create-team.ko.md))

---

## **Step1. 기본 설정**

1. 배포 모드 좌측 메뉴에서 **워크로드 배포 > 워크로드 생성**을 클릭합니다.
![001_register-workload](img/register-workload/001_register-workload.png)
1. **워크로드 설명**란에 워크로드의 용도를 간단히 작성합니다. 설명 아래에 소유 주체(개인 또는 팀)가 표시됩니다.
1. 미리 구성된 설정을 사용하려면 **템플릿 사용**을 켜고 템플릿을 선택합니다. 자세한 내용은 [워크로드 템플릿](workload-templates.ko.md)을 참고하세요.
![002_register-workload](img/register-workload/002_register-workload.png)
1. **다음 단계** 버튼을 클릭합니다.

---

## **Step2. 컨테이너 설정**

### **필수 설정 입력**

1. **레지스트리 유형**을 선택합니다.
![003_register-workload](img/register-workload/003_register-workload.png)
1. **컨테이너 이미지**에 이미지 경로를 입력하고 **이미지 검증** 버튼을 클릭합니다.
1. 검증이 완료되면 버튼이 **검증완료**로 바뀌고, 이미지에 정의된 포트가 **컨테이너 포트**에 자동 입력됩니다.
![004_register-workload](img/register-workload/004_register-workload.png)

| **항목** | **설명** |
| --- | --- |
| 레지스트리 유형 | 컨테이너 이미지가 저장된 레지스트리 (Docker Hub, GitHub, AWS ECR, Red Hat Quay, Hugging Face, NVIDIA, Red Hat Registry) |
| 레지스트리 인증 정보 | 비공개 이미지를 사용할 때 체크합니다. 등록된 인증 정보가 없으면 **인증하기** 링크로 등록합니다. |
| 컨테이너 이미지 | 배포할 컨테이너 이미지의 전체 경로 |
| 컨테이너 포트 | 컨테이너가 외부에 노출할 포트. 이미지 검증 시 자동 입력되며, 직접 수정할 수 있습니다. |

**레지스트리별 이미지 입력 예시**

| **레지스트리** | **입력 형식** | **예시** |
| --- | --- | --- |
| Docker Hub | username/repository:tag | `ollama/ollama:latest` |
| GitHub | ghcr.io/owner/repository:tag | `ghcr.io/data-alliance/edu-llm-train:latest` |
| NVIDIA | nvcr.io/nvidia/repository:tag | `nvcr.io/nvidia/cuda:12.0.0-base-ubuntu22.04` |
| Red Hat Quay | quay.io/namespace/repository:tag | `quay.io/redhat/ubi8:latest` |

!!! note "레지스트리 인증 정보 체크"
    공개 이미지(예: `ollama/ollama:latest`)는 **레지스트리 인증 정보**를 체크하지 않아도 이미지 검증과 사용이 가능합니다.<br>
    비공개 이미지는 **설정 > 레지스트리 인증**에서 해당 레지스트리의 인증 정보를 등록한 뒤 **레지스트리 인증 정보**를 체크하세요. 인증 정보가 등록되어 있으면 레지스트리 유형을 고를 때 자동으로 체크됩니다.

### **선택 설정 입력**

![005_register-workload](img/register-workload/005_register-workload.png)

| **항목** | **설명** |
| --- | --- |
| 컨테이너 명령 | 컨테이너 시작 시 실행할 명령어. 비워 두면 이미지 기본 CMD가 실행됩니다. |
| 컨테이너 환경변수 | Key/Value 형식으로 입력하며, **+** 버튼으로 항목을 추가합니다. |
| 저장소 | **설정 > 외부 저장소**에 등록한 저장소를 선택하고, 컨테이너 내부 마운트 경로를 입력합니다. **+** 버튼으로 여러 개를 추가할 수 있습니다. |
| 동시 처리 요청 수 | 서비스로 한 번에 전달할 수 있는 HTTP 요청 또는 연결 수 (기본값 4) |

**동시 처리 요청 수 권장값**

| **용도** | **권장값** |
| --- | --- |
| GPU 추론 | 2 ~ 4 |
| 일반 API | 10 |
| 웹 UI | 20 ~ 40 |
| 고동시성 서비스 | 50 ~ 100 |

!!! note
    웹페이지는 사용자 1명이 접속해도 JS, CSS, 이미지, API, WebSocket 요청을 동시에 여러 개 보냅니다.<br>
    값이 너무 낮으면 일부 화면이 로딩되지 않거나 503 오류가 발생할 수 있고, 너무 높으면 리소스 사용량이 늘어납니다.

!!! tip "멀티 컨테이너"
    컨테이너 탭 옆의 **+** 버튼으로 컨테이너를 추가할 수 있습니다. ([멀티 컨테이너 등록 예시](example-multi-container.ko.md))

---

## **Step3. GPU 설정**

1. **GPU 조건 검색**에서 GPU 모델명, 최소 vRAM, 시간당 비용 범위로 목록을 필터링합니다.
![007_register-workload](img/register-workload/007_register-workload.png)
1. 사용할 GPU 카드를 클릭해 선택합니다. 최대 **10개**까지 선택할 수 있으며, 선택한 GPU에는 모두 **동시에 배포**됩니다.
1. 하단 **선택한 GPU** 목록에서 GPU별 **레플리카** 수를 지정합니다. 드래그 핸들(☰)로 목록 순서를 바꿀 수 있습니다.
![008_register-workload](img/register-workload/008_register-workload.png)
1. **시간당 예상 총 비용**을 확인하고 **다음 단계**를 클릭합니다.

| **항목** | **설명** |
| --- | --- |
| GPU 모델명 | 원하는 GPU 모델 검색 |
| vRAM | 입력한 용량(GB) 이상인 GPU만 표시 |
| 시간당 비용 | 시간당 최소~최대 비용 범위로 필터링 |
| 사용가능 GPU만 보기 | 현재 즉시 사용 가능한 GPU만 표시 |
| 레플리카 | 선택한 GPU에 배포할 복제 수 |

**Tier 구분 기준**

- Tier 1: 클라우드 사업자
- Tier 2: 전용 서버
- Tier 3: PC방, 개인

---

## **Step4. 기타 옵션**

![009_register-workload](img/register-workload/009_register-workload.png)

| **항목** | **설명** |
| --- | --- |
| Istio 프록시 사용 | Istio 서비스 메시의 사이드카 프록시 사용 여부. 기본은 사용이며, 컨테이너 오류 시 해제하세요. |
| Istio L7 Consistent Hash | L7 요청 해싱으로 동일 클라이언트를 동일 파드로 연결합니다. 레플리카 2개 이상일 때 사용할 수 있습니다. |
| 최소 CUDA 버전 | 선택한 버전(12.0.0 ~ 12.9.0) 이상의 GPU 노드에만 배포합니다. 기본값은 제한 없음입니다. |
| 공유 메모리 | 컨테이너에 할당할 공유 메모리(tmpfs) 크기(GB). 기본값 1GB이며, 딥러닝 모델 로드 시 충분히 설정하세요. |

---

## **Step5. 최종 배포**

1. 단계별 설정 요약을 확인합니다. 수정이 필요하면 각 단계의 **수정** 버튼을 클릭합니다.
![010_register-workload](img/register-workload/010_register-workload.png)
1. GPU별 시간당·월 예상 금액과 **총 예상 금액**을 확인합니다. (일 24시간, 월 30일 기준)
1. **배포 방식**을 선택하고 **배포** 버튼을 클릭합니다.
![011_register-workload](img/register-workload/011_register-workload.png)

| **배포 방식** | **설명** |
| --- | --- |
| 즉시 배포 | 워크로드 생성과 동시에 배포를 시작합니다. |
| 수동 배포 | 워크로드만 생성하고, 이후 워크로드 관리 목록에서 직접 배포합니다. |
| 예약/스케줄 배포 설정 | 지정한 시각·요일에 자동으로 시작/종료합니다. ([예약/스케줄 배포](schedule-deploy.ko.md)) |

---

## **생성 예시 — JupyterLab LLM 실습 환경**

!!! tip
    GitHub 레지스트리의 공개 이미지로 JupyterLab 기반 LLM 실습 환경을 실행하는 예시입니다.

| **항목** | **입력값** |
| --- | --- |
| 워크로드 설명 | LLM 파인튜닝 실습 |
| 레지스트리 유형 | GitHub |
| 컨테이너 이미지 | `ghcr.io/data-alliance/edu-llm-train:latest` |
| 컨테이너 포트 | 8888 (자동 입력) |
| GPU | VRAM 16GB 이상 (예: TIER2 RTX 5080 × 1 / 16GB) |
| 레플리카 | 1 |
| 배포 방식 | 즉시 배포 |

배포가 완료되면 워크로드 상세 화면의 **HTTP 서비스** 링크로 JupyterLab에 접속합니다.

---

<div style="text-align: center;" markdown>
[다음: 멀티 GPU 워크로드 등록 →](multi-gpu-workload.ko.md){ .md-button .md-button--primary }
</div>
