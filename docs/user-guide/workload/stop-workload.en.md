# **Stop a Workload**

Stop a running workload.

!!! tip
    When you stop a workload, point deduction stops.<br>
    Before stopping, make sure your data has been saved.

!!! warning
    If no external storage is connected, all data and the environment you were working in are deleted when the workload stops.<br>
    Connect storage in **Settings > External storage** in advance, and select it under **Storage** when creating the workload.

## **How to Stop**

1. In the left menu, go to **Deploy Workloads > Workloads** and find the workload to stop.
1. Click the **Stop** button on the workload card or at the top of the detail screen.
![001_stop-workload.png](img_en/stop-workload/001_stop-workload.png)
1. Click **Confirm** in the **Workload Stop** pop-up.
![002_stop-workload.png](img_en/stop-workload/002_stop-workload.png)
1. The workload status changes in the order **Running → Stopping → Finished**, and the service stops. A finished workload can be run again with the **Deploy** button.
![003_stop-workload.png](img_en/stop-workload/003_stop-workload.png)

!!! tip "Automatic stop"
    To stop automatically at a set time, add a **Stop** rule in [Scheduled Deployment](schedule-deploy.en.md).

## **How to Keep Data After Stopping**

To keep data after a workload stops, connect external storage in advance and set it when creating the workload.

- Connect storage in **Settings > External storage** ([Settings (Registry Credentials, External Storage)](../sign-up/storage-management.en.md))
- In Step 2 of workload creation → **Storage**, select the storage and enter the container mount path

---

<div style="text-align: center;" markdown>
[Next: Use as a Team →](../team/create-team.en.md){ .md-button .md-button--primary }
[Run AI Models →](../platform-guide/ollama-api.en.md){ .md-button }
</div>
