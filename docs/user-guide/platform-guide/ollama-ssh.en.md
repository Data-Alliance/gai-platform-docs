# **Ollama User Guide - SSH Version**

## **Before You Begin**

To follow this guide, you need the following.

| Item | Description |
| --- | --- |
| gcube account | Sign up at [gcube.ai](https://gcube.ai/) |
| SSH terminal program | Built-in terminal SSH (Windows 10 1809 or later, macOS, Linux) or an SSH client such as PuTTY |
| Points | Points are deducted for GPU usage time ([Add Points](../sign-up/point-payment.en.md)) |

!!! tip
    PuTTY can be downloaded for free from the official site [putty.org](https://www.putty.org).

---

## **Overview**

### **What Is Ollama?**

Ollama is a platform that lets you download and run open-source AI language models locally.<br>
This guide shows how to run Ollama on gcube's cloud GPU environment, connect over SSH, and use the Llama3 model.

Popular AI models available in Ollama include:

| Model | Developer | Strengths |
| --- | --- | --- |
| Llama 3 | Meta | Excellent natural language processing |
| Phi 3 | Microsoft Research | Strong reasoning and language understanding |
| Mistral | Mistral AI | Optimized for a wide range of language tasks |
| Gemma 2 | Google | Strong at natural language processing and generation |
| CodeGemma | Google | Specialized in code generation and completion |

!!! note "About the screenshots"
    The console screenshots in this guide were taken with the console set to Korean. The menus and buttons are in the same places in the English console.

---

## **Step 0 — Create a gcube Account and Log In**

### **0-1. Sign Up**

Go to [https://gcube.ai](https://gcube.ai/) and click the **Sign Up** button at the top right.
For details, see [Create an Account](../sign-up/sign-up.en.md).

### **0-2. Log In**

After signing up, log in on the same page.

### **0-3. Check Your Points**

gcube deducts points based on GPU usage time. Check your points at the top right of the screen before you start.

!!! warning "Billing notice"
    A workload is **billed by the hour from deployment until you stop it**.<br>
    Always stop the workload after use. For how to stop it, see **Step 4** below.

---

## **Step 1 — Create a Workload on the gcube Platform**

### **1-1. Open the Workload Page**

In the left menu of the gcube console, go to **Deploy Workloads > Workloads**, then click the **Create Workload** button at the top right.
(You can also go directly to **Deploy Workloads > Create Workload** in the left menu.)

![Create workload screen](img/ollama-ssh/사용자_가이드_SSH접속_01.jpg)

---

### **1-2. Enter a Description**

In Step1. Basic Settings, enter a **Workload Description**, then click **Next Step**.

```
Example: ollama
```

![Workload description screen](img/ollama-ssh/사용자_가이드_SSH접속_02.jpg)

---

### **1-3. Container Settings**

Enter the following in order.

| Item | Value |
| --- | --- |
| Registry Type | Docker Hub |
| Container Image | `ollama/ollama:latest` |
| Container Port | `11434` (filled in automatically after image verification) |

!!! tip
    `ollama/ollama` is a public image, so you do not need to check **Registry credentials**. (If you have registered Docker Hub credentials, the box is checked automatically.)<br>
    After entering the container image, click **Verify Image** next to it. When verification completes, the container port (`11434`) is filled in automatically.<br>
    Official image: [https://hub.docker.com/r/ollama/ollama](https://hub.docker.com/r/ollama/ollama)

![Container settings screen](img/ollama-ssh/사용자_가이드_SSH접속_03.jpg)

---

### **1-4. Optional Settings**

You do not need to set anything under **Optional Settings** on the same screen for this guide. See below for what each item means.

| Option | Description |
| --- | --- |
| Container Command | Command that runs when the container starts (CMD in a Dockerfile, blank by default) |
| Container Environment Variables | Environment variables used inside the container (ENV in a Dockerfile) |
| Storage | Storage registered in **Settings > External storage** and the container mount path. Data is kept even after the workload ends |
| Max Concurrent Connections | Number of requests one container handles at the same time (default 4) |

!!! note
    To connect from an external app such as Chatbox through the API, enter the environment variables `OLLAMA_HOST=0.0.0.0` and `OLLAMA_ORIGINS=*`. (See [Ollama User Guide - External API Version](ollama-api.en.md).)

![Optional settings screen](img/ollama-ssh/사용자_가이드_SSH접속_04.jpg)

---

### **1-5. Select a GPU**

In Step3. GPU Settings, click the GPU that fits your purpose.

| Tier | Description |
| --- | --- |
| Tier 1 | High performance |
| Tier 2 | High reliability |
| Tier 3 | Individual users |

!!! tip "Setup used in this guide"
    Llama3 (8B, about 4.7GB) runs on an 8GB GPU. This guide uses a **TIER3 RTX 5060 (8GB)**.

![GPU selection screen](img/ollama-ssh/사용자_가이드_SSH접속_05.jpg)

---

### **1-6. Review and Deploy**

!!! note "Step4. Other Options"
    This step sets additional options such as the Istio proxy, minimum CUDA version, and shared memory.<br>
    If you have no special requirements, leave the defaults and click **Next Step**.

In Step5. Final Deployment, check your settings and the **Estimated Total**.

!!! info "Pricing"
    The estimated total is based on using the workload 24 hours a day for 30 days.<br>
    Points are actually deducted only for the time you use, so always stop the workload after testing.

If everything is correct, select **Immediate Deploy** in **Deploy Method** and click the **Deploy** button.

![Estimated total screen](img/ollama-ssh/사용자_가이드_SSH접속_06.jpg)

---

## **Step 2 — Run the Llama3 Model**

### **2-1. Check the Created Workload**

After you click Deploy, you are taken to the **Workloads** screen. When the status changes from **Deploying** to **Running**, click the workload name to open the detail screen.

![Workload information screen](img/ollama-ssh/사용자_가이드_SSH접속_07.jpg)

The main items on the detail screen are as follows. (For details, see [Manage Workloads and Details](../workload/workload-detail.en.md).)

- **Workload information**: Status, container image, GPU, points used, and more
- **HTTP Services**: The service URL you can access from outside
- **Container list**: **Logs**, **Container terminal**, and **SSH access** icons for each container

![Workload details screen](img/ollama-ssh/사용자_가이드_SSH접속_08.jpg)

---

### **2-2. Check the SSH Connection Information**

When the container status is **Running**, click the **SSH access** (key) icon in the container row.

!!! tip
    Right after deployment, it can take a few minutes to download the image and prepare the container. Wait until the status is **Running** before you continue.

In the **Container SSH Connection** pop-up, click the **Search Public IP** button to fill in your PC's public IP, then click **Register**. The following SSH connection information is shown.

- **SSH Connection URL** (`entry.gcube.ai`)
- **SSH Connection Port**
- **User ID**
- **User Password**
- **SSH Connection Command** (a command you can paste into a terminal as is)

Note this information. You will enter it in the terminal program in the next step. (For details, see [Container Terminal and SSH Access](../workload/ssh-terminal.en.md).)

![Container SSH connection screen](img/ollama-ssh/사용자_가이드_SSH접속_09.jpg)

![Container SSH connection information](img/ollama-ssh/사용자_가이드_SSH접속_10.jpg)

---

### **2-3. Connect to the Container over SSH**

If you use **built-in terminal SSH**, copy the **SSH Connection Command** from the pop-up, paste it into a terminal (Command Prompt, PowerShell, Terminal), and enter the password.

```bash
ssh -p [SSH Connection Port] [User ID]@entry.gcube.ai
```

If you use **PuTTY**, run PuTTY and enter the SSH connection information you checked above.

| No. | PuTTY field | Value |
| --- | --- | --- |
| 1 | Host Name | SSH Connection URL (`entry.gcube.ai`) |
| 2 | Port | SSH Connection Port |

![Terminal program settings](img/ollama-ssh/사용자_가이드_SSH접속_11.jpg)

Click the **Open** button to open a terminal window.<br>
Enter ③ the User ID at `login as:`, then ④ the password to connect to the container. (The password is not shown on screen as you type.)

![Terminal screen](img/ollama-ssh/사용자_가이드_SSH접속_12.jpg)

---

### **2-4. Download and Run the Llama3 Model**

!!! tip
    Instead of SSH, you can run the same commands in the **Container terminal** (web terminal) on the workload detail screen.

Enter the following command in the terminal. The model is about **4.7GB**, and the download may take a few minutes.

```bash
ollama run llama3
```

![Installation complete screen](img/ollama-ssh/사용자_가이드_SSH접속_13.jpg)

When the download completes, the model runs automatically, and you can chat with the AI right in the terminal.

---

## **Step 3 — Chat with Llama3**

When the model is running, type a question at the `>>>` prompt. Ask in natural language, and Llama3 replies.

**Example**

```
>>> How to make pizza? Answer in 3 short steps.
Here's how to make pizza in 3 short steps:

**Step 1: Prepare the Crust**
Make or buy a pizza crust, and roll it out to your desired thickness. ...
```

![Llama3 running](img/ollama-ssh/사용자_가이드_SSH접속_14.jpg)

To end the conversation, enter the following command.

```bash
/bye
```

---

## **Step 4 — Stop and Delete the Workload**

!!! warning "Be sure to check"
    If you do not stop the workload, **points keep being deducted** even while you are not using it.

### **4-1. Stop the Workload**

In **Workloads**, click the **Stop** button of the running workload, then click **Confirm** in the confirmation pop-up.
When the workload status changes to **Stopping** and then **Finished**, point deduction stops.

!!! tip
    If no external storage is connected, you need to download the model again when you redeploy after stopping. To keep the model, connect storage in [Settings (Registry Credentials, External Storage)](../sign-up/storage-management.en.md) and select it under **Storage** when creating the workload.

![Stop screen](img/ollama-ssh/사용자_가이드_SSH접속_15.jpg)

### **4-2. Delete the Workload**

If you no longer need it, hover over the finished workload card and click the **trash** icon to delete it.

---

## **Troubleshooting (FAQ)**

**Q. The workload status does not change to 'Running'.**

The workload needs some time to start after deployment. Refresh the page after a few minutes.<br>
If that does not help, click the **Logs** icon in the container list on the workload detail screen to check the container logs.

**Q. I cannot connect over SSH.**

Check the following in order.

1. The workload status is **Running**
2. The connection address (`entry.gcube.ai`) and port number are entered correctly
3. Your PC's current public IP is the same as the registered public IP (if it changed, click **Delete** in the pop-up and register again)

**Q. The model download is too slow.**

The Llama3 model is about 4.7GB.<br>
It may take a while depending on the network. Do not close the terminal; wait until it completes.

**Q. Do I need to reinstall the model after stopping and restarting the workload?**

If no external storage is connected, the data inside the container is not kept when you redeploy after **Stop**, so you need to download the model again.

---

<div style="text-align: center;" markdown>
[Next: Run Open WebUI + ComfyUI →](openwebui-comfyui.en.md){ .md-button .md-button--primary }
</div>
