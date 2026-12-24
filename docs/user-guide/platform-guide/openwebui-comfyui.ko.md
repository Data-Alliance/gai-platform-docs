# **Open WebUI + ComfyUI 실행하기**

Open WebUI + Ollama + ComfyUI를 하나의 GPU 워크로드에 묶어 한국어 채팅과 이미지 생성을 함께 사용하는 방법을 안내합니다.

## **시작 전 확인사항**

| 항목 | 설명 |
|---|---|
| gcube 계정 | [gcube.ai](https://gcube.ai/) 회원가입 필요 |
| 포인트 | GPU 사용 시간만큼 포인트 차감 ([포인트 충전](../sign-up/point-payment.ko.md)) |

---

## **1단계 — 워크로드 등록**

### **1-1. 새 워크로드 등록**

콘솔 좌측 메뉴 **워크로드 배포 > 워크로드 관리**에 접속한 뒤 우측 상단 **워크로드 생성** 버튼을 클릭합니다.<br>
Step1. 기본 설정에서 **워크로드 설명**(예: `openwebui-comfyui`)을 입력하고 **다음 단계**를 클릭합니다.

![새 워크로드 등록 화면](img/openwebui-comfyui/opencomfy_01.png)

---

### **1-2. 컨테이너 설정**

아래 내용을 입력합니다.

| 항목 | 입력값 |
|---|---|
| 레지스트리 유형 | GitHub |
| 컨테이너 이미지 | `open-webui/open-webui:ollama` |
| 컨테이너 포트 | `8080` (이미지 검증 완료 시 자동 입력) |

!!! tip
    `open-webui/open-webui`는 공개 이미지라 **레지스트리 인증 정보**를 체크하지 않아도 됩니다.<br>
    레지스트리 유형 GitHub는 `ghcr.io` 이미지를 가리키므로, 이미지 이름은 `ghcr.io/` 없이 입력합니다.<br>
    컨테이너 이미지 입력 후 **이미지 검증** 버튼을 클릭하면, 이미지가 정상일 때 버튼이 **검증완료**로 바뀌고 컨테이너 포트가 자동으로 입력됩니다.

![컨테이너 설정 화면](img/openwebui-comfyui/opencomfy_02.png)

---

### **1-3. GPU 선택 및 등록**

Step3. GPU 설정에서 GPU를 선택합니다. 이 가이드는 LLM과 이미지 생성 모델을 함께 올리므로 **TIER2 RTX 5090 (32GB)** 를 기준으로 합니다.

![GPU 선택 화면](img/openwebui-comfyui/opencomfy_17.png)

Step4. 기타 옵션은 기본값으로 두고, Step5. 최종 배포의 **배포 방식**에서 **수동 배포**를 선택한 뒤 **배포** 버튼을 클릭합니다.

![수동 배포 선택 화면](img/openwebui-comfyui/opencomfy_03.png)

---

### **1-4. 워크로드 배포**

워크로드 관리 화면에서 **미배포** 상태인 워크로드의 **배포** 버튼을 클릭하고, 확인 팝업에서 **확인**을 클릭합니다.

![워크로드 배포 버튼](img/openwebui-comfyui/opencomfy_04.png)

배포가 시작되면 워크로드 상세 화면에서 배포 진행 상황(GPU 노드 생성 → 노드 준비 → 배포 시작 → 배포 완료)과 **HTTP 서비스**의 서비스 URL을 확인할 수 있습니다.

![배포 진행 화면](img/openwebui-comfyui/opencomfy_05.png)

!!! warning
    컨테이너 이미지 다운로드 용량·네트워크 환경에 따라 배포까지 5~10분이 소요될 수 있습니다.<br> Tier 1 클라우드 GPU의 경우 최대 30분이 소요될 수 있습니다.

---

## **2단계 — Open WebUI 접속 및 관리자 계정 생성**

### **2-1. Open WebUI 접속**

워크로드 상세 화면 **HTTP 서비스**의 서비스 URL을 클릭해 Open WebUI 웹페이지에 접속합니다.

!!! tip
    배포 직후 Open WebUI가 초기화되는 1~2분 동안은 `500: Internal Error`가 표시될 수 있습니다. 잠시 후 새로고침하세요.

![서비스 URL 클릭 화면](img/openwebui-comfyui/opencomfy_06.png)

### **2-2. 관리자 계정 생성**

처음 접속 시 **시작하기**를 클릭한 뒤 이름·이메일·비밀번호를 입력하고 **관리자 계정 생성**을 클릭합니다. 이 계정은 워크로드 안의 Open WebUI에만 저장됩니다.

![관리자 계정 생성 화면](img/openwebui-comfyui/opencomfy_07.png)

### **2-3. LLM 모델 확인**

Open WebUI에 접속하면 입력창의 **모델 선택**에서 LLM 모델을 골라 대화할 수 있습니다.<br> 단, 현재 상태에서는 LLM을 아직 다운로드하지 않아 선택할 모델이 없습니다.

다음 단계에서 한국어 능력이 뛰어난 Llama-3 기반의 **Bllossom 모델**을 설치합니다.

---

## **3단계 — 한국어 LLM 설치 (Bllossom)**

### **3-1. 워크로드 터미널 접속**

**워크로드 관리**에서 실행 중인 워크로드 이름을 클릭해 상세 화면으로 이동합니다.

![워크로드 정보 화면](img/openwebui-comfyui/opencomfy_09.png)

컨테이너 행의 **컨테이너 터미널** 아이콘을 클릭하면 새 탭에 웹 터미널이 열립니다.

![컨테이너 터미널 접속 화면](img/openwebui-comfyui/opencomfy_10.png)

---

### **3-2. Bllossom GGUF 모델 다운로드**

터미널에서 아래 명령어를 순서대로 입력합니다.

```bash
# Bllossom GGUF 다운로드 폴더 생성
mkdir -p /root/models/bllossom
cd /root/models/bllossom

# GGUF 모델 다운로드 (약 4.9GB)
hf download MLP-KTLim/llama-3-Korean-Bllossom-8B-gguf-Q4_K_M --local-dir .

# 다운로드 확인
ls -lh
```

!!! warning
    `pip install -U huggingface_hub`로 Hugging Face 라이브러리를 업그레이드하지 마세요. 이미지에 이미 설치된 버전으로 다운로드할 수 있으며, 최신 버전(2.x)으로 올리면 Open WebUI가 사용하는 `transformers`·`tokenizers`와 버전 충돌이 발생합니다.

---

### **3-3. Modelfile 생성**

```bash
cat > /root/models/bllossom/Modelfile <<'EOF'
FROM ./llama-3-Korean-Bllossom-8B-Q4_K_M.gguf

SYSTEM """
당신은 유용한 AI 어시스턴트입니다.
사용자의 질의에 대해 친절하고 정확하게 답변해야 합니다.
기본 답변 언어는 한국어입니다.
"""
EOF
```

---

### **3-4. Ollama에 모델 등록 및 실행**

```bash
# Ollama에 모델 등록
cd /root/models/bllossom
ollama create korean-bllossom -f Modelfile

# 등록 확인
ollama list
```

`success`와 함께 `ollama list`에 `korean-bllossom:latest`가 표시되면 등록이 완료된 것입니다.

![Bllossom 모델 등록 화면](img/openwebui-comfyui/opencomfy_11.png)

Open WebUI 화면을 새로고침하면 **모델 선택** 목록에 `korean-bllossom:latest`가 표시됩니다.

![LLM 모델 선택 화면](img/openwebui-comfyui/opencomfy_08.png)

!!! warning "\"does not support tools\" 오류가 나오는 경우"
    Bllossom처럼 도구 호출(tool calling)을 지원하지 않는 모델은 답변 대신 `... does not support tools` 메시지가 표시될 수 있습니다.<br>
    입력창 오른쪽의 **컨트롤**(슬라이더) 아이콘 → **고급 매개변수** → **함수 호출**을 클릭해 **레거시**로 바꾼 뒤 다시 질문하세요.

![함수 호출 레거시 설정 화면](img/openwebui-comfyui/opencomfy_18.png)

![Bllossom 한국어 대화 화면](img/openwebui-comfyui/opencomfy_12.png)

---

## **4단계 — ComfyUI 설치 및 이미지 생성 모델 다운로드**

### **4-1. ComfyUI 설치**

gcube 워크로드 터미널에서 아래 명령어를 순서대로 입력합니다.

```bash
# 시스템 패키지 설치
apt update && apt install -y git python3-venv python3-pip

# ComfyUI 폴더 생성
mkdir -p /comfyui
cd /comfyui

# 소스 다운로드
git clone https://github.com/comfy-org/ComfyUI.git
cd /comfyui/ComfyUI

# 가상환경 생성 및 활성화
python3 -m venv .venv
. .venv/bin/activate

# pip 업그레이드
pip install -U pip

# NVIDIA용 PyTorch 설치 (CUDA 12.8 빌드, RTX 50 시리즈 지원)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128

# GPU 인식 확인 (True와 GPU 이름이 출력되어야 함)
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"

# ComfyUI 의존성 설치
pip install -r requirements.txt

# 백그라운드 실행
nohup python3 main.py --listen 0.0.0.0 > /comfyui/comfyui.log 2>&1 &

# 로그 확인 (To see the GUI go to: http://0.0.0.0:8188 이 보이면 실행 완료, Ctrl+C로 로그 보기 종료)
tail -f /comfyui/comfyui.log
```

!!! warning "RTX 50 시리즈(RTX 5090 등) 사용 시"
    RTX 50 시리즈는 CUDA 12.8 이상으로 빌드된 PyTorch가 필요합니다. `cu118`, `cu121` 등 이전 버전 휠을 설치하면 `no kernel image is available for execution on the device` 오류가 발생합니다.

---

### **4-2. ByteDance/SDXL-Lightning 모델 다운로드**

```bash
# ComfyUI 폴더 이동
cd /comfyui/ComfyUI

# 가상환경 활성화
[ -f .venv/bin/activate ] && . .venv/bin/activate

# checkpoints 폴더 생성
mkdir -p models/checkpoints

# 다운로드 도구 설치
python3 -m pip install -U pip huggingface_hub hf_xet

# SDXL-Lightning 4step 모델 다운로드 (약 6.9GB)
hf download ByteDance/SDXL-Lightning sdxl_lightning_4step.safetensors --local-dir ./models/checkpoints
```

!!! note
    대용량 모델을 내려받는 동안 컨테이너 CPU 사용량이 높아져 Open WebUI 화면이 잠시 `no healthy upstream`으로 표시되거나 로딩이 멈출 수 있습니다. 다운로드가 끝난 뒤 새로고침하세요.

---

## **5단계 — Open WebUI ↔ ComfyUI 연동 설정**

### **5-1. 관리자 패널 접속**

Open WebUI 화면 왼쪽 아래 **프로필** 아이콘을 클릭한 뒤 **관리자 패널**을 클릭합니다.

![관리자 패널 접속 화면](img/openwebui-comfyui/opencomfy_13.png)

---

### **5-2. ComfyUI 워크플로 파일 준비**

Open WebUI가 ComfyUI로 이미지를 생성하려면 ComfyUI **API 형식 워크플로(JSON)** 가 필요합니다. 아래 내용을 PC에 `sdxl_lightning_workflow_api.json` 파일로 저장합니다. (SDXL-Lightning 4step 권장값: Steps 4, CFG 1, Sampler `euler`, Scheduler `sgm_uniform`)

```json
{
  "3": {
    "class_type": "KSampler",
    "inputs": {
      "seed": 0, "steps": 4, "cfg": 1,
      "sampler_name": "euler", "scheduler": "sgm_uniform", "denoise": 1,
      "model": ["4", 0], "positive": ["6", 0], "negative": ["7", 0], "latent_image": ["5", 0]
    }
  },
  "4": { "class_type": "CheckpointLoaderSimple", "inputs": { "ckpt_name": "sdxl_lightning_4step.safetensors" } },
  "5": { "class_type": "EmptyLatentImage", "inputs": { "width": 1024, "height": 1024, "batch_size": 1 } },
  "6": { "class_type": "CLIPTextEncode", "inputs": { "text": "a photo of a cat", "clip": ["4", 1] } },
  "7": { "class_type": "CLIPTextEncode", "inputs": { "text": "", "clip": ["4", 1] } },
  "8": { "class_type": "VAEDecode", "inputs": { "samples": ["3", 0], "vae": ["4", 2] } },
  "9": { "class_type": "SaveImage", "inputs": { "filename_prefix": "openwebui", "images": ["8", 0] } }
}
```

---

### **5-3. 이미지 생성 연결 추가**

**① 이미지 생성 켜기**

관리자 설정의 **이미지들** 메뉴에서 **이미지 생성**을 켭니다.

**② ComfyUI 연결 추가**

**Manage Image Connections** 오른쪽의 **+** 버튼을 클릭하고 아래와 같이 입력합니다.

| 항목 | 설정값 |
|---|---|
| 연결 방식 | ComfyUI |
| 이름 | `ComfyUI` (자유롭게 입력) |
| URL | `http://127.0.0.1:8188` (입력 후 새로고침 아이콘으로 **서버 연결 확인**) |
| 인증 | 없음 |
| 모델 IDs | `sdxl_lightning_4step.safetensors` 입력 후 **+** |
| 고급 > Image Size | `1024x1024` |
| 고급 > Steps | `4` |

![ComfyUI 연결 추가 화면](img/openwebui-comfyui/opencomfy_16.png)

**③ 워크플로 업로드 및 노드 매핑**

**Generation Workflow**의 **업로드**를 클릭해 5-2에서 저장한 JSON 파일을 올리고, 표시되는 노드 매핑에 아래 노드 ID를 입력합니다.

| 항목 | 키 | 노드 ID |
|---|---|---|
| Prompt | text | 6 |
| Model | ckpt_name | 4 |
| Width | width | 5 |
| Height | height | 5 |
| Steps | steps | 3 |
| Seed | seed | 3 |

![ComfyUI 워크플로 노드 설정 화면](img/openwebui-comfyui/opencomfy_20.png)

**④ 저장**

연결 창의 **저장**을 클릭하면 목록에 `ComfyUI sdxl_lightning_4step.safetensors` 연결이 추가됩니다.

![이미지 생성 설정 화면](img/openwebui-comfyui/opencomfy_14.png)

!!! warning
    워크플로를 업로드하지 않으면 이미지 생성 시 `No image model is available` 오류가 발생합니다.

---

### **5-4. 텍스트 질문 및 이미지 생성**

1. 새 채팅에서 모델(`korean-bllossom:latest`)을 선택하고, **컨트롤** 아이콘 → **고급 매개변수** → **함수 호출**을 **레거시**로 설정합니다. (3-4 참고)
1. 입력창 왼쪽 **+** 버튼을 클릭하고 **이미지** 토글을 켭니다.
    ![이미지 토글 화면](img/openwebui-comfyui/opencomfy_19.png)
1. 그리고 싶은 장면을 입력하면 ComfyUI로 생성된 이미지가 채팅에 표시됩니다.

![Open WebUI 텍스트 및 이미지 생성 화면](img/openwebui-comfyui/opencomfy_15.png)

!!! tip
    SDXL 모델은 영어 프롬프트를 더 잘 이해합니다. 한국어로 요청했을 때 의도와 다른 이미지가 나오면 영어로 입력해 보세요. (예: `Draw a cute corgi wearing an astronaut suit floating in space, digital art`)

---

## **6단계 — 워크로드 종료**

사용이 끝나면 **워크로드 관리**에서 **배포 중지** → **확인**을 클릭해 워크로드를 종료합니다. RTX 5090은 시간당 요금이 높으므로 사용하지 않을 때는 반드시 종료하세요.

!!! warning
    외부 저장소를 연결하지 않았다면 종료 시 설치한 ComfyUI·모델·Open WebUI 계정 데이터가 모두 삭제됩니다. ([워크로드 종료](../workload/stop-workload.ko.md) 참고)

---

<div style="text-align: center;" markdown>
[다음: OpenClaw 실행하기 →](openclaw-user-guide.ko.md){ .md-button .md-button--primary }
</div>