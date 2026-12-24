# **멀티 컨테이너 등록 예시**

설정이 다른 컨테이너를 하나의 워크로드에 여러 개 구성합니다.

!!! tip
    멀티 컨테이너는 이미지나 설정이 서로 다른 컨테이너 A, B를 하나의 워크로드 안에 함께 등록하는 방식입니다.<br> 동일한 이미지를 복수로 구성하는 것도 가능합니다.

---

## **멀티 컨테이너란?**

하나의 워크로드에 컨테이너를 2개 이상 등록하는 구성입니다.<br> 각 컨테이너는 **이미지, 포트, 환경변수, 명령어 등을 독립적으로 설정**할 수 있습니다.

| 구성 | 컨테이너 A | 컨테이너 B |
|---|---|---|
| 이미지 | `ollama/ollama:latest` | `ghcr.io/open-webui/open-webui:ollama` |
| 역할 | LLM 추론 서버 | 채팅 UI |
| 포트 | 11434 | 8080 |

!!! note
    컨테이너가 늘어나도 비용은 할당된 GPU 기준으로 산정됩니다.<br> 레플리카를 추가하지 않는 한 GPU 비용의 상한은 변하지 않으며, 컨테이너들이 할당된 GPU 자원을 나눠 사용합니다.

!!! warning "레플리카와 멀티 컨테이너 혼동 주의"
    gcube에서 **레플리카**는 하나의 워크로드에 다수의 GPU를 병행 투입하는 단위입니다.<br> 멀티 컨테이너는 이와 별개로, 하나의 워크로드 안에 **역할이 다른 컨테이너를 복수로 구성**하는 방식입니다.

---

## **등록 예시 — Ollama + Open WebUI**

Ollama(추론 서버)와 Open WebUI(채팅 인터페이스)를 하나의 워크로드에 함께 구성하는 예시입니다.

### **① 첫 번째 컨테이너 설정 (Ollama)**

| 항목 | 입력값 |
|---|---|
| 레지스트리 유형 | Docker Hub |
| 컨테이너 이미지 | `ollama/ollama:latest` |
| 컨테이너 포트 | 11434 (이미지 검증 시 자동 입력) |

![001_example-multi-container](img/example-multi-container/001_example-multi-container.png)

!!! tip
    `ollama/ollama`는 공개 이미지라 **레지스트리 인증 정보**를 체크하지 않아도 됩니다. Docker Hub 인증 정보가 등록되어 있으면 자동으로 체크됩니다.

### **② 두 번째 컨테이너 추가**

1. 워크로드 생성 Step2에서 **컨테이너 #1** 탭 옆의 **+** 버튼을 클릭합니다.

    ![002_example-multi-container](img/example-multi-container/002_example-multi-container.png)

2. 두 번째 컨테이너 정보를 입력합니다.

    | 항목 | 입력값 |
    |---|---|
    | 레지스트리 유형 | GitHub |
    | 컨테이너 이미지 | `ghcr.io/open-webui/open-webui:ollama` |
    | 컨테이너 포트 | 8080 (이미지 검증 시 자동 입력) |

    ![003_example-multi-container](img/example-multi-container/003_example-multi-container.png)

    !!! note
        GitHub 이미지는 검증이 끝나면 `ghcr.io/` 접두사가 빠진 경로(`open-webui/open-webui:ollama`)로 표시됩니다.

### **③ GPU 설정**

| 항목 | 입력값 |
|---|---|
| GPU | TIER2 RTX 5090 × 1 / 32GB |
| 레플리카 | 1 |

![004_example-multi-container](img/example-multi-container/004_example-multi-container.png)

### **④ 최종 배포**

1. **컨테이너 설정** 요약에서 **컨테이너 #1 / #2** 탭을 눌러 각 컨테이너 설정을 확인하고, 총 예상 금액을 확인합니다.

    ![005_example-multi-container](img/example-multi-container/005_example-multi-container.png)

2. 배포 방식으로 **즉시 배포**를 선택하고 **배포** 버튼을 클릭합니다.

---

## **배포 후 확인**

워크로드 상세 화면의 노드 아래 컨테이너 목록과 **이벤트**에서 두 컨테이너가 모두 실행 중인지 확인합니다. **HTTP 서비스** 영역에서 컨테이너별 서비스 URL을 확인할 수 있습니다. ([워크로드 관리 및 상세](workload-detail.ko.md))

!!! warning
    컨테이너 간 통신이 필요한 경우 (예: Open WebUI → Ollama 호출) 포트와 환경변수 설정을 사전에 확인하세요.

---

<div style="text-align: center;" markdown>
[다음: 워크로드 템플릿 →](workload-templates.ko.md){ .md-button .md-button--primary }
</div>