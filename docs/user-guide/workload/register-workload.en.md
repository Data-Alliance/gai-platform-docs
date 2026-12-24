# **Create a Workload**

Select a container image and GPU to create a workload.

!!! tip
    A workload is the basic unit for using GPU resources in gcube.<br>
    You create one in five steps: **Basic Settings → Container Settings → GPU Settings → Other Options → Final Deployment**.

## **Before You Begin**

- You need enough charged points.
- Have the URL of the container image you want to use ready.
- If you use a private image, register its credentials first in **Settings > Registry credentials**. ([Settings (Registry Credentials, External Storage)](../sign-up/storage-management.en.md))
- To create the workload as a team, switch to the team at the top of the sidebar first. ([Create and Switch Teams](../team/create-team.en.md))

---

## **Step1. Basic Settings**

1. In the Deploy Mode left menu, click **Deploy Workloads > Create Workload**.
![001_register-workload](img_en/register-workload/001_register-workload.png)
1. Briefly describe the purpose of the workload in **Workload Description**. The owner (personal or team) is shown below the description.
1. To use pre-configured settings, turn on **Use Template** and select a template. For details, see [Workload Templates](workload-templates.en.md).
![002_register-workload](img_en/register-workload/002_register-workload.png)
1. Click the **Next Step** button.

---

## **Step2. Container Settings**

### **Required Settings**

1. Select the **Registry Type**.
![003_register-workload](img_en/register-workload/003_register-workload.png)
1. Enter the image path in **Container Image** and click the **Verify Image** button.
1. When verification is complete, the button changes to **Verified**, and **Container Port** is automatically filled in with the port defined in the image.
![004_register-workload](img_en/register-workload/004_register-workload.png)

| **Item** | **Description** |
| --- | --- |
| Registry Type | Registry where the container image is stored (Docker Hub, GitHub, AWS ECR, Red Hat Quay, Hugging Face, NVIDIA, Red Hat Registry) |
| Registry credentials | Check this when you use a private image. If no credentials are registered, register them with the **Authenticate** link. |
| Container Image | Full path of the container image to deploy |
| Container Port | Port the container exposes. It is filled in automatically when the image is verified, and you can edit it. |

**Image input examples by registry**

| **Registry** | **Format** | **Example** |
| --- | --- | --- |
| Docker Hub | username/repository:tag | `ollama/ollama:latest` |
| GitHub | ghcr.io/owner/repository:tag | `ghcr.io/data-alliance/edu-llm-train:latest` |
| NVIDIA | nvcr.io/nvidia/repository:tag | `nvcr.io/nvidia/cuda:12.0.0-base-ubuntu22.04` |
| Red Hat Quay | quay.io/namespace/repository:tag | `quay.io/redhat/ubi8:latest` |

!!! note "Checking Registry credentials"
    Public images (e.g., `ollama/ollama:latest`) can be verified and used without checking **Registry credentials**.<br>
    For a private image, register the credentials for its registry in **Settings > Registry credentials**, then check **Registry credentials**. If credentials are registered, the box is checked automatically when you choose the registry type.

### **Optional Settings**

![005_register-workload](img_en/register-workload/005_register-workload.png)

| **Item** | **Description** |
| --- | --- |
| Container Command | Command to run when the container starts. If left blank, the image's default CMD runs. |
| Container Environment Variables | Enter in Key/Value format. Add more with the **+** button. |
| Storage | Select storage registered in **Settings > External storage** and enter the mount path inside the container. Add more with the **+** button. |
| Max Concurrent Connections | Number of HTTP requests or connections that can be passed to the service at once (default 4) |

**Recommended Max Concurrent Connections**

| **Use** | **Recommended** |
| --- | --- |
| GPU inference | 2 ~ 4 |
| General API | 10 |
| Web UI | 20 ~ 40 |
| High-concurrency service | 50 ~ 100 |

!!! note
    Even when one user opens a web page, the browser sends many JS, CSS, image, API, and WebSocket requests at once.<br>
    If the value is too low, parts of the page may not load or a 503 error may occur. If it is too high, resource usage increases.

!!! tip "Multiple containers"
    Add a container with the **+** button next to the container tab. ([Multi-container Example](example-multi-container.en.md))

---

## **Step3. GPU Settings**

1. Filter the list in **GPU Search Filter** by GPU model, minimum vRAM, and cost per hour.
![007_register-workload](img_en/register-workload/007_register-workload.png)
1. Click the GPU cards you want to use. You can select up to **10**, and the workload is **deployed to all of them at the same time**.
1. In the **Selected GPU** list at the bottom, set the number of **Replicas** for each GPU. Drag the handle (☰) to reorder the list.
![008_register-workload](img_en/register-workload/008_register-workload.png)
1. Check the **Estimated Total Cost per Hour** and click **Next Step**.

| **Item** | **Description** |
| --- | --- |
| GPU Model | Search for the GPU model you want |
| vRAM | Show only GPUs with at least the entered capacity (GB) |
| Cost per Hour | Filter by minimum and maximum cost per hour |
| Show Available GPUs Only | Show only GPUs that can be used right now |
| Replica | Number of replicas to deploy on the selected GPU |

**Tier categories**

- Tier 1: Cloud providers
- Tier 2: Dedicated servers
- Tier 3: PC cafés and individuals

---

## **Step4. Other Options**

![009_register-workload](img_en/register-workload/009_register-workload.png)

| **Item** | **Description** |
| --- | --- |
| Use Istio Proxy | Whether to use the Istio service mesh sidecar proxy. Enabled by default. Disable it if container errors occur. |
| Istio L7 Consistent Hash | Uses L7 request hashing to route the same client to the same pod. Available when there are 2 or more replicas. |
| Minimum CUDA Version | Deploys only to GPU nodes with the selected version (12.0.0 ~ 12.9.0) or later. The default is **Any version**. |
| Shared Memory | Size (GB) of shared memory (tmpfs) for the container. The default is 1GB. Set it high enough when loading deep learning models. |

---

## **Step5. Final Deployment**

1. Review the summary of each step. To change something, click the **Edit** button of that step.
![010_register-workload](img_en/register-workload/010_register-workload.png)
1. Check the estimated hourly and monthly cost of each GPU and the **Estimated Total** (based on 24 hours a day, 30 days a month).
1. Select a **Deploy Method** and click the **Deploy** button.
![011_register-workload](img_en/register-workload/011_register-workload.png)

| **Deploy Method** | **Description** |
| --- | --- |
| Immediate Deploy | Starts deployment as soon as the workload is created. |
| Manual Deploy | Only creates the workload. Deploy it later from the workload list. |
| Enable scheduled deployment | Starts and stops automatically at the times and days you set. ([Scheduled Deployment](schedule-deploy.en.md)) |

---

## **Example — JupyterLab LLM Practice Environment**

!!! tip
    This example runs a JupyterLab-based LLM practice environment from a public image in the GitHub registry.

| **Item** | **Value** |
| --- | --- |
| Workload Description | LLM fine-tuning practice |
| Registry Type | GitHub |
| Container Image | `ghcr.io/data-alliance/edu-llm-train:latest` |
| Container Port | 8888 (filled in automatically) |
| GPU | 16GB VRAM or more (e.g., TIER2 RTX 5080 × 1 / 16GB) |
| Replica | 1 |
| Deploy Method | Immediate Deploy |

When deployment is complete, open JupyterLab with the **HTTP Services** link on the workload detail screen.

---

<div style="text-align: center;" markdown>
[Next: Register a Multi-GPU Workload →](multi-gpu-workload.en.md){ .md-button .md-button--primary }
</div>
