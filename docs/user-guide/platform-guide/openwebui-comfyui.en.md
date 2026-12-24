# **Run Open WebUI + ComfyUI**

This guide shows how to bundle Open WebUI + Ollama + ComfyUI in one GPU workload so you can use Korean-language chat and image generation together.

## **Before You Begin**

| Item | Description |
|---|---|
| gcube account | Sign up at [gcube.ai](https://gcube.ai/) |
| Points | Points are deducted for GPU usage time ([Add Points](../sign-up/point-payment.en.md)) |

!!! note "About the screenshots"
    The screenshots in this guide were taken with the console and Open WebUI set to Korean. The menus and buttons are in the same places in English.

---

## **Step 1 — Register the Workload**

### **1-1. Create a New Workload**

In the left menu of the console, go to **Deploy Workloads > Workloads**, then click the **Create Workload** button at the top right.<br>
In Step1. Basic Settings, enter a **Workload Description** (e.g., `openwebui-comfyui`) and click **Next Step**.

![Create workload screen](img/openwebui-comfyui/opencomfy_01.png)

---

### **1-2. Container Settings**

Enter the following.

| Item | Value |
|---|---|
| Registry Type | GitHub |
| Container Image | `open-webui/open-webui:ollama` |
| Container Port | `8080` (filled in automatically when image verification completes) |

!!! tip
    `open-webui/open-webui` is a public image, so you do not need to check **Registry credentials**.<br>
    The GitHub registry type points to `ghcr.io` images, so enter the image name without `ghcr.io/`.<br>
    After entering the container image, click the **Verify Image** button. If the image is valid, the button changes to **Verified** and the container port is filled in automatically.

![Container settings screen](img/openwebui-comfyui/opencomfy_02.png)

---

### **1-3. Select a GPU and Register**

Select a GPU in Step3. GPU Settings. This guide loads both an LLM and an image generation model, so it uses a **TIER2 RTX 5090 (32GB)**.

![GPU selection screen](img/openwebui-comfyui/opencomfy_17.png)

Leave Step4. Other Options at the defaults. In Step5. Final Deployment, select **Manual Deploy** as the **Deploy Method** and click the **Deploy** button.

![Manual deploy selection](img/openwebui-comfyui/opencomfy_03.png)

---

### **1-4. Deploy the Workload**

On the Workloads screen, click the **Deploy** button of the workload in the **Not Deployed** state, then click **Confirm** in the confirmation pop-up.

![Workload deploy button](img/openwebui-comfyui/opencomfy_04.png)

Once deployment starts, you can check the progress (GPU node creation → node ready → deployment started → deployment complete) and the service URL in **HTTP Services** on the workload detail screen.

![Deployment progress](img/openwebui-comfyui/opencomfy_05.png)

!!! warning
    Depending on the container image size and network, deployment can take 5–10 minutes.<br> For Tier 1 cloud GPUs, it can take up to 30 minutes.

---

## **Step 2 — Access Open WebUI and Create an Admin Account**

### **2-1. Access Open WebUI**

Click the service URL in **HTTP Services** on the workload detail screen to open the Open WebUI web page.

!!! tip
    For 1–2 minutes right after deployment, while Open WebUI initializes, `500: Internal Error` may be shown. Refresh after a moment.

![Click the service URL](img/openwebui-comfyui/opencomfy_06.png)

### **2-2. Create an Admin Account**

On your first visit, click **Get started**, enter a name, email, and password, then click **Create Admin Account**. This account is stored only in the Open WebUI inside the workload.

![Create admin account](img/openwebui-comfyui/opencomfy_07.png)

### **2-3. Check the LLM Models**

In Open WebUI, you can pick an LLM from the **model selector** in the input box and chat.<br> At this point, however, no LLM has been downloaded yet, so there is no model to select.

In the next step, install the **Bllossom model**, a Llama 3-based model with strong Korean-language performance.

---

## **Step 3 — Install a Korean LLM (Bllossom)**

### **3-1. Open the Workload Terminal**

In **Workloads**, click the name of the running workload to open the detail screen.

![Workload information screen](img/openwebui-comfyui/opencomfy_09.png)

Click the **Container terminal** icon in the container row to open a web terminal in a new tab.

![Container terminal](img/openwebui-comfyui/opencomfy_10.png)

---

### **3-2. Download the Bllossom GGUF Model**

Enter the following commands in the terminal in order.

```bash
# Create the Bllossom GGUF download folder
mkdir -p /root/models/bllossom
cd /root/models/bllossom

# Download the GGUF model (about 4.9GB)
hf download MLP-KTLim/llama-3-Korean-Bllossom-8B-gguf-Q4_K_M --local-dir .

# Check the download
ls -lh
```

!!! warning
    Do not upgrade the Hugging Face library with `pip install -U huggingface_hub`. The version already installed in the image is enough for downloading, and upgrading to the latest version (2.x) causes version conflicts with the `transformers` and `tokenizers` used by Open WebUI.

---

### **3-3. Create a Modelfile**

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

The SYSTEM prompt tells the model to act as a helpful AI assistant that answers kindly and accurately, in Korean by default. Change it to English if you want English answers by default.

---

### **3-4. Register and Run the Model in Ollama**

```bash
# Register the model in Ollama
cd /root/models/bllossom
ollama create korean-bllossom -f Modelfile

# Check the registration
ollama list
```

Registration is complete when you see `success` and `korean-bllossom:latest` appears in `ollama list`.

![Bllossom model registered](img/openwebui-comfyui/opencomfy_11.png)

Refresh Open WebUI, and `korean-bllossom:latest` appears in the **model selector** list.

![LLM model selection](img/openwebui-comfyui/opencomfy_08.png)

!!! warning "If you get a \"does not support tools\" error"
    Models that do not support tool calling, such as Bllossom, may show `... does not support tools` instead of an answer.<br>
    Click the **Controls** (slider) icon on the right of the input box → **Advanced Params** → **Function Calling**, change it to **Legacy**, and ask again.

![Function Calling set to Legacy](img/openwebui-comfyui/opencomfy_18.png)

![Korean chat with Bllossom](img/openwebui-comfyui/opencomfy_12.png)

---

## **Step 4 — Install ComfyUI and Download an Image Generation Model**

### **4-1. Install ComfyUI**

Enter the following commands in the gcube workload terminal in order.

```bash
# Install system packages
apt update && apt install -y git python3-venv python3-pip

# Create the ComfyUI folder
mkdir -p /comfyui
cd /comfyui

# Download the source
git clone https://github.com/comfy-org/ComfyUI.git
cd /comfyui/ComfyUI

# Create and activate a virtual environment
python3 -m venv .venv
. .venv/bin/activate

# Upgrade pip
pip install -U pip

# Install PyTorch for NVIDIA (CUDA 12.8 build, supports RTX 50 series)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128

# Check that the GPU is detected (should print True and the GPU name)
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"

# Install ComfyUI dependencies
pip install -r requirements.txt

# Run in the background
nohup python3 main.py --listen 0.0.0.0 > /comfyui/comfyui.log 2>&1 &

# Check the log (it is running when you see "To see the GUI go to: http://0.0.0.0:8188"; press Ctrl+C to stop viewing the log)
tail -f /comfyui/comfyui.log
```

!!! warning "When using the RTX 50 series (RTX 5090, etc.)"
    The RTX 50 series needs PyTorch built with CUDA 12.8 or later. If you install wheels for older versions such as `cu118` or `cu121`, you get the `no kernel image is available for execution on the device` error.

---

### **4-2. Download the ByteDance/SDXL-Lightning Model**

```bash
# Go to the ComfyUI folder
cd /comfyui/ComfyUI

# Activate the virtual environment
[ -f .venv/bin/activate ] && . .venv/bin/activate

# Create the checkpoints folder
mkdir -p models/checkpoints

# Install download tools
python3 -m pip install -U pip huggingface_hub hf_xet

# Download the SDXL-Lightning 4-step model (about 6.9GB)
hf download ByteDance/SDXL-Lightning sdxl_lightning_4step.safetensors --local-dir ./models/checkpoints
```

!!! note
    While a large model downloads, the container's CPU usage rises, and Open WebUI may briefly show `no healthy upstream` or stop loading. Refresh after the download finishes.

---

## **Step 5 — Connect Open WebUI and ComfyUI**

### **5-1. Open the Admin Panel**

Click the **profile** icon at the bottom left of Open WebUI, then click **Admin Panel**.

![Open the admin panel](img/openwebui-comfyui/opencomfy_13.png)

---

### **5-2. Prepare the ComfyUI Workflow File**

For Open WebUI to generate images with ComfyUI, it needs a ComfyUI **workflow in API format (JSON)**. Save the following on your PC as `sdxl_lightning_workflow_api.json`. (Recommended values for SDXL-Lightning 4-step: Steps 4, CFG 1, Sampler `euler`, Scheduler `sgm_uniform`)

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

### **5-3. Add an Image Generation Connection**

**① Turn on image generation**

In the **Images** menu of the admin settings, turn on **Image Generation**.

**② Add a ComfyUI connection**

Click the **+** button to the right of **Manage Image Connections** and enter the following.

| Item | Value |
|---|---|
| Connection type | ComfyUI |
| Name | `ComfyUI` (any name) |
| URL | `http://127.0.0.1:8188` (after entering it, click the refresh icon to **verify the server connection**) |
| Auth | None |
| Model IDs | Enter `sdxl_lightning_4step.safetensors`, then click **+** |
| Advanced > Image Size | `1024x1024` |
| Advanced > Steps | `4` |

![Add a ComfyUI connection](img/openwebui-comfyui/opencomfy_16.png)

**③ Upload the workflow and map the nodes**

Click **Upload** under **Generation Workflow** to upload the JSON file you saved in 5-2, then enter the following node IDs in the node mapping that appears.

| Item | Key | Node ID |
|---|---|---|
| Prompt | text | 6 |
| Model | ckpt_name | 4 |
| Width | width | 5 |
| Height | height | 5 |
| Steps | steps | 3 |
| Seed | seed | 3 |

![ComfyUI workflow node settings](img/openwebui-comfyui/opencomfy_20.png)

**④ Save**

Click **Save** in the connection window. The `ComfyUI sdxl_lightning_4step.safetensors` connection is added to the list.

![Image generation settings](img/openwebui-comfyui/opencomfy_14.png)

!!! warning
    If you do not upload a workflow, image generation fails with the `No image model is available` error.

---

### **5-4. Ask Questions and Generate Images**

1. In a new chat, select the model (`korean-bllossom:latest`), then click the **Controls** icon → **Advanced Params** and set **Function Calling** to **Legacy**. (See 3-4.)
1. Click the **+** button on the left of the input box and turn on the **Image** toggle.
    ![Image toggle](img/openwebui-comfyui/opencomfy_19.png)
1. Describe the scene you want, and the image generated by ComfyUI appears in the chat.

![Text and image generation in Open WebUI](img/openwebui-comfyui/opencomfy_15.png)

!!! tip
    SDXL models understand English prompts better. If a Korean request produces an image different from what you meant, try English. (e.g., `Draw a cute corgi wearing an astronaut suit floating in space, digital art`)

---

## **Step 6 — Stop the Workload**

When you are done, click **Stop** in **Workloads**, then click **Confirm** to stop the workload. The RTX 5090 has a high hourly rate, so always stop it when you are not using it.

!!! warning
    If no external storage is connected, stopping deletes the installed ComfyUI, models, and Open WebUI account data. (See [Stop a Workload](../workload/stop-workload.en.md).)

---

<div style="text-align: center;" markdown>
[Next: Run OpenClaw →](openclaw-user-guide.en.md){ .md-button .md-button--primary }
</div>
