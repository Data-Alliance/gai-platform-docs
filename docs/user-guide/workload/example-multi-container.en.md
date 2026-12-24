# **Multi-container Example**

Configure several containers with different settings in one workload.

!!! tip
    Multi-container means registering containers A and B, with different images or settings, together in one workload.<br> You can also configure several copies of the same image.

---

## **What Is Multi-container?**

A configuration that registers two or more containers in one workload.<br> Each container can **set its image, port, environment variables, command, and more independently**.

| Configuration | Container A | Container B |
|---|---|---|
| Image | `ollama/ollama:latest` | `ghcr.io/open-webui/open-webui:ollama` |
| Role | LLM inference server | Chat UI |
| Port | 11434 | 8080 |

!!! note
    Even with more containers, the cost is calculated based on the allocated GPU.<br> Unless you add replicas, the GPU cost ceiling does not change, and the containers share the allocated GPU resources.

!!! warning "Do not confuse replicas with multiple containers"
    In gcube, a **replica** is a unit for running one workload on multiple GPUs in parallel.<br> Multi-container is separate from this: it **configures several containers with different roles** inside one workload.

---

## **Example — Ollama + Open WebUI**

This example configures Ollama (inference server) and Open WebUI (chat interface) together in one workload.

### **① First Container (Ollama)**

| Item | Value |
|---|---|
| Registry Type | Docker Hub |
| Container Image | `ollama/ollama:latest` |
| Container Port | 11434 (filled in when the image is verified) |

![001_example-multi-container](img_en/example-multi-container/001_example-multi-container.png)

!!! tip
    `ollama/ollama` is a public image, so you do not need to check **Registry credentials**. If Docker Hub credentials are registered, the box is checked automatically.

### **② Add a Second Container**

1. In Step 2 of workload creation, click the **+** button next to the **Container #1** tab.

    ![002_example-multi-container](img_en/example-multi-container/002_example-multi-container.png)

2. Enter the second container's information.

    | Item | Value |
    |---|---|
    | Registry Type | GitHub |
    | Container Image | `ghcr.io/open-webui/open-webui:ollama` |
    | Container Port | 8080 (filled in when the image is verified) |

    ![003_example-multi-container](img_en/example-multi-container/003_example-multi-container.png)

    !!! note
        After verification, a GitHub image is shown without the `ghcr.io/` prefix (`open-webui/open-webui:ollama`).

### **③ GPU Settings**

| Item | Value |
|---|---|
| GPU | TIER2 RTX 5090 × 1 / 32GB |
| Replica | 1 |

![004_example-multi-container](img_en/example-multi-container/004_example-multi-container.png)

!!! note
    The screenshot shows a different GPU (Tier3 RTX5060) because the RTX 5090 was not available at the time of capture. Select the GPU that fits your models.

### **④ Final Deployment**

1. In the **Container Settings** summary, click the **Container #1 / #2** tabs to check each container's settings, and check the estimated total.

    ![005_example-multi-container](img_en/example-multi-container/005_example-multi-container.png)

2. Select **Immediate Deploy** as the deploy method and click the **Deploy** button.

---

## **Check After Deployment**

On the workload detail screen, check that both containers are running in the container list under the node and in **Events**. You can find the service URL of each container in the **HTTP Services** section. ([Manage Workloads and Details](workload-detail.en.md))

!!! warning
    If the containers need to communicate with each other (e.g., Open WebUI calling Ollama), check the port and environment variable settings in advance.

---

<div style="text-align: center;" markdown>
[Next: Workload Templates →](workload-templates.en.md){ .md-button .md-button--primary }
</div>
