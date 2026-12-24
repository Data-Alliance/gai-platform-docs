# **Deploy a Workload**

Deploy a created workload to start using GPU resources.

!!! tip
    If you selected **Immediate Deploy** when creating the workload, you do not need to deploy it separately.<br>
    Use this method for a workload created with **Manual Deploy** or to run a finished workload again. Deployment may take a few minutes.

## **How to Deploy**

1. In the left menu, go to **Deploy Workloads > Workloads** and click the **Deploy** button on the card of the workload you want to deploy.
![001_deploy-workload](img_en/deploy-workload/001_deploy-workload.png)
1. You can also deploy with the **Deploy** button at the top of the workload detail screen. ([Manage Workloads and Details](workload-detail.en.md))
1. When deployment is complete, the workload status changes to **Running**, and you can open the service with the link icon next to the container image.
![002_deploy-workload](img_en/deploy-workload/002_deploy-workload.png)
1. You can also check and copy the service URL in the **HTTP Services** section of the workload detail screen.

!!! warning
    It may take a few minutes for the status to change to **Running**. Check the progress in **Events** on the workload detail screen.

## **Deployment Stages**

You can see the following stages in **Workload Status** on the dashboard and in **Events** on the detail screen.

| **Stage** | **Description** |
| --- | --- |
| Scheduled | Finding a GPU node that meets the conditions |
| Pulled | Downloading the container image on the node |
| Deployed | The container is running and serving |
| Finished | Deployment has stopped |

## **Deployment Statuses**

| **Status** | **Description** |
| --- | --- |
| Not Deployed | Created but not deployed yet |
| Deploying | Deployment is in progress |
| Running | Running normally |
| Finished | Deployment has stopped |

!!! note "When deployment does not proceed"
    If no node meets the requested GPU, VRAM, or CUDA conditions, a notification says that no node was found that meets the requested resources or placement conditions.<br>
    Select additional GPUs or relax conditions such as the minimum CUDA version, then deploy again.

---

<div style="text-align: center;" markdown>
[Next: Manage Workloads and Details →](workload-detail.en.md){ .md-button .md-button--primary }
</div>
