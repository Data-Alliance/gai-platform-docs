# **Register a Multi-GPU Workload**

Connect multiple GPUs to one workload to handle large-scale AI tasks.

!!! tip
    Multi-GPU workloads are used for large model training, inference, and rendering that are hard to handle with a single GPU.<br>
    In **Step3. GPU Settings** of workload creation, select multiple GPUs or increase the number of replicas per GPU.

---

## **Ways to Configure Multiple GPUs**

| **Method** | **Description** | **Example** |
| --- | --- | --- |
| Select a multi-GPU product | Select a product with several GPUs installed in one node. | TIER1 A100 × 8 / 320GB, TIER1 V100 × 4 / 128GB |
| Add replicas | Set the number of replicas for the selected GPU to 2 or more. | RTX 5090 × 1, 2 replicas |
| Select several GPU types | Select different GPUs together. The workload is deployed to all of them at the same time. (Up to 10) | RTX 5060 + RTX 5080 |

!!! warning "Do not confuse replicas with multiple containers"
    A **replica** is a unit for running the same workload on additional GPUs in parallel.<br>
    **Multiple containers** means configuring several containers with different roles inside one workload. ([Multi-container Example](example-multi-container.en.md))

---

## **Before You Begin**

- You need enough charged points. (Number of GPUs × replicas × hourly price)
- Prepare a container image that supports multiple GPUs.
- Decide on the number and model of GPUs you need.

---

## **How to Register**

1. Complete Step 1 and Step 2 of [Create a Workload](register-workload.en.md).
1. In **Step3. GPU Settings**, select the GPU cards you want. When you select several GPUs, they are added to the **Selected GPU** list and all of them are deployed at the same time.
1. Set the number of **Replicas** for each GPU with the **+ / −** buttons. Drag the handle (☰) to change the order.
![001_multi-gpu-workload](img_en/multi-gpu-workload/001_multi-gpu-workload.png)

    !!! warning
        Make sure the selected GPUs are available in the requested quantity. If not enough are available, deployment may be delayed.

1. In **Step5. Final Deployment**, check the estimated cost of each GPU and the estimated total. The cost increases with the number of GPUs and replicas.
![002_multi-gpu-workload](img_en/multi-gpu-workload/002_multi-gpu-workload.png)
1. Select a deploy method and click the **Deploy** button.

---

## **Multi-GPU Use Cases**

| **Model** | **Recommended GPU configuration** | **Use** |
| --- | --- | --- |
| Llama 3 70B | A100 × 8 / 320GB | Large LLM inference (uses 8 GPUs in one node) |
| Large-scale training (fine-tuning) | A100 × 8 / 320GB | Multi-GPU distributed training |
| Image generation API service | RTX 5090 × 1, 2 replicas | Distributing concurrent requests |

!!! note
    Replicas run several copies of the same container and split requests among them.<br>
    If one model has to be split across several GPUs, select a product with multiple GPUs in one node (× 2, × 4, × 8).

---

<div style="text-align: center;" markdown>
[Next: Multi-container Example →](example-multi-container.en.md){ .md-button .md-button--primary }
</div>
