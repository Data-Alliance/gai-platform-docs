# **Ollama User Guide - External API Version**

## **Before You Begin**

To follow this guide, you need the following.

| Item | Description |
| --- | --- |
| gcube account | Sign up at [gcube.ai](https://gcube.ai/) |
| Points | Points are deducted for GPU usage time ([Add Points](../sign-up/point-payment.en.md)) |

---

## **Overview**

### **What Is Ollama?**

Ollama is a platform that lets you download and run open-source AI language models locally.<br>
This guide shows how to run Ollama on gcube's cloud GPU environment and use a DeepSeek model through the Chatbox WebUI.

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
    A workload is **billed by the hour from deployment until you stop it**. Always stop the workload after use.<br>
    For how to stop it, see [Stop a Workload](../workload/stop-workload.en.md).

---

## **Step 1 — Create a Workload on the gcube Platform**

### **1-1. Open the Workload Page**

In the left menu of the gcube console, go to **Deploy Workloads > Workloads**, then click the **Create Workload** button at the top right.
(You can also go directly to **Deploy Workloads > Create Workload** in the left menu.)

![Create workload screen](img/ollama-api/사용자_가이드_chatbox_01.jpg)

---

### **1-2. Enter a Description**

In Step1. Basic Settings, enter a **Workload Description**, then click **Next Step**.

```
Example: ollama
```

![Workload description screen](img/ollama-api/사용자_가이드_chatbox_02.jpg)

---

### **1-3. Container Settings**

Enter the following in order.

| Item | Value |
| --- | --- |
| Registry Type | Docker Hub |
| Container Image | `ollama/ollama:latest` |
| Container Port | `11434` |

!!! tip
    `ollama/ollama` is a public image, so you do not need to check **Registry credentials**. (If you have registered Docker Hub credentials, the box is checked automatically.)<br>
    After entering the container image, click **Verify Image** next to it. When verification completes, the container port (`11434`) is filled in automatically.<br>
    Official image: [https://hub.docker.com/r/ollama/ollama](https://hub.docker.com/r/ollama/ollama)

![Container settings screen](img/ollama-api/사용자_가이드_chatbox_03.jpg)

---

### **1-4. Environment Variables**

On the same screen, enter the following two environment variables in **Optional Settings > Container Environment Variables**. After entering the first one, click the **+** button to add a row.

| Key | Value | Description |
| --- | --- | --- |
| `OLLAMA_HOST` | `0.0.0.0` | Allows access from all network interfaces (needed to connect an external WebUI) |
| `OLLAMA_ORIGINS` | `*` | Removes CORS restrictions so external clients such as Chatbox can call the API |

![Environment variables screen](img/ollama-api/사용자_가이드_chatbox_04.jpg)

---

### **1-5. Select a GPU**

In Step3. GPU Settings, click the GPU that fits your purpose. When **Show Available GPUs Only** is on, only GPUs that can be deployed right now are shown.

| Tier | Description |
| --- | --- |
| Tier 1 | High performance |
| Tier 2 | High reliability |
| Tier 3 | Individual users |

The GPU memory you need depends on the model size (number of parameters).

| Model tag | Parameters | Download size | Recommended GPU memory |
| --- | --- | --- | --- |
| deepseek-r1:1.5b | 1.5B | About 1.1GB | 4GB or more |
| deepseek-r1:7b | 7B | About 4.7GB | 8GB or more |
| **deepseek-r1:8b** | **8B** | **About 5.2GB** | **8GB or more** |
| deepseek-r1:14b | 14B | About 9GB | 16GB or more |

!!! tip "Setup used in this guide"
    This guide uses the **`deepseek-r1:8b`** model with a **TIER3 RTX 5060 (8GB)**.

![GPU selection screen](img/ollama-api/사용자_가이드_chatbox_05.jpg)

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

![Estimated total screen](img/ollama-api/사용자_가이드_chatbox_06.jpg)

---

## **Step 2 — Run the DeepSeek Model**

### **2-1. Check the Created Workload**

After you click Deploy, you are taken to the **Workloads** screen. When the status changes from **Deploying** to **Running**, click the workload name to open the detail screen.

![Workload information screen](img/ollama-api/사용자_가이드_chatbox_07.jpg)

The main items on the detail screen are as follows. (For details, see [Manage Workloads and Details](../workload/workload-detail.en.md).)

- **Workload information**: Status, container image, GPU, points used, and more
- **HTTP Services**: The service URL you can access from outside
- **Container list**: **Logs**, **Container terminal**, and **SSH access** icons for each container

![Workload details screen](img/ollama-api/사용자_가이드_chatbox_08.jpg)

---

### **2-2. Open the Container Terminal**

When the container status is **Running**, click the **Container terminal** icon in the container row. A web terminal opens in a new tab.

!!! tip
    Right after deployment, it can take a few minutes to download the image and prepare the container. Wait until the status is **Running** before you continue.

![Container terminal screen](img/ollama-api/사용자_가이드_chatbox_09.jpg)

---

### **2-3. Download and Run the DeepSeek Model**

Enter the following command in the terminal. The model is about **5.2GB**, and the download may take a few minutes.

```bash
ollama run deepseek-r1:8b
```

![Model download screen](img/ollama-api/사용자_가이드_chatbox_10.jpg)

When the download completes, the model runs automatically and the `>>>` prompt appears. You can ask a question right in the terminal to check that it works. Enter `/bye` to end the conversation (the model and the Ollama server keep running).

---

## **Step 3 — Connect DeepSeek in the Chatbox WebUI**

Chatbox is a WebUI you can use right in the browser without installation.<br>
Enter the gcube workload's service URL as the API host to connect to the running DeepSeek model.

Go to [https://web.chatboxai.app](https://web.chatboxai.app).

!!! note
    The web version of Chatbox stores settings and chat history only in your browser.

---

### **3-1. Open Chatbox Settings**

In Chatbox, click **Settings** at the bottom of the left menu.

![Chatbox settings menu](img/ollama-api/사용자_가이드_chatbox_11.jpg)

---

### **3-2. Select the Ollama API**

In the settings menu, click **Model Provider**, then select **Ollama** from the provider list.

![Ollama provider selection](img/ollama-api/사용자_가이드_chatbox_12.jpg)

---

### **3-3. Enter the Service URL and Model**

Copy the **Service URL** from **HTTP Services** on the gcube workload detail screen.

!!! tip
    The service URL looks like `https://xxxxxxxx.service.gcube.ai:port`. The port at the end is an external port that differs from the container port (`11434`), so copy the URL as is with the **copy** icon next to it.

Paste the copied service URL into the **API Host** field in Chatbox.<br>
Click **Fetch** in the model section. A pop-up lists the models downloaded to the workload.<br>
Click **+** next to the model you want (`deepseek-r1:8b`), then close the pop-up to add it to the model list.

![API host and model settings](img/ollama-api/사용자_가이드_chatbox_13.jpg)

---

### **3-4. Start Using It**

Click the **ESC** (X) button at the top right of the settings screen to return to the main screen.

![Close settings](img/ollama-api/사용자_가이드_chatbox_14.jpg)

Click **New Chat** in the left menu of the main screen.

![New chat screen](img/ollama-api/사용자_가이드_chatbox_15.jpg)

Click the **model selector** at the bottom right of the input box, then click the model you added (`deepseek-r1:8b`) under **Ollama**. Type the model name in the search box to find it quickly.

![Model selection screen](img/ollama-api/사용자_가이드_chatbox_16.jpg)

Type a question in the input box and send it. The DeepSeek model replies.

![Question input screen](img/ollama-api/사용자_가이드_chatbox_17.jpg)

---

## **Example**

**Q: Write a short Python function that prints the Fibonacci sequence**

![Example screen](img/ollama-api/사용자_가이드_chatbox_18.jpg)

---

## **Step 4 — Stop and Delete the Workload**

!!! warning "Be sure to check"
    If you do not stop the workload, **points keep being deducted** even while you are not using it.

### **4-1. Stop the Workload**

In **Workloads**, click the **Stop** button of the running workload, then click **Confirm** in the confirmation pop-up.
When the workload status changes to **Stopping** and then **Finished**, point deduction stops.

!!! tip
    If no external storage is connected, you need to download the model again when you redeploy after stopping. To keep the model, connect storage in [Settings (Registry Credentials, External Storage)](../sign-up/storage-management.en.md) and select it under **Storage** when creating the workload.

![Stop screen](img/ollama-api/사용자_가이드_chatbox_19.jpg)

### **4-2. Delete the Workload**

If you no longer need it, hover over the finished workload card and click the **trash** icon to delete it.

---

## **Troubleshooting (FAQ)**

**Q. The workload status does not change to 'Running'.**

The workload needs some time to start after deployment. Refresh the page after a few minutes.<br>
If that does not help, click the **Logs** icon in the container list on the workload detail screen to check the container logs.

**Q. The model download is too slow.**

The deepseek-r1:8b model is about 5.2GB.<br>
It may take a while depending on the network. Do not close the terminal; wait until it completes.

**Q. The model does not appear in Chatbox.**

Check the following in order.

1. The workload status is **Running**
2. The service URL entered as the API host is correct (including `https://` and the port number at the end)
3. You entered the environment variables `OLLAMA_HOST` and `OLLAMA_ORIGINS` when creating the workload
4. The model was downloaded (`ollama list` in the terminal)

**Q. Do I need to reinstall the model after stopping and restarting the workload?**

If no external storage is connected, the data inside the container is not kept when you redeploy after **Stop**, so you need to download the model again.

---

<div style="text-align: center;" markdown>
[Next: Ollama - SSH Version →](ollama-ssh.en.md){ .md-button .md-button--primary }
</div>
