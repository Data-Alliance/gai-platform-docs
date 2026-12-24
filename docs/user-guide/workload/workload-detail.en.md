# **Manage Workloads and Details**

Manage the list of workloads you created, and check the details and events of each workload.

!!! tip
    On the Workload Management screen, you can view workloads by status. Click a workload name to open its detail screen.<br>
    On the detail screen, you can deploy, set a schedule, view usage, monitor, and connect to containers in one place.

---

## **Workload Management (List)**

1. In the Deploy Mode left menu, click **Deploy Workloads > Workloads**.
![001_workload-detail](img_en/workload-detail/001_workload-detail.png)

| **Item** | **Description** |
| --- | --- |
| Deploy Status | Filter by All / Not Deployed / Running / Finished |
| Card / List view | Switch the view with the icons at the top right |
| Create Workload | Go to the workload creation screen |
| Workload card | Status, name, creation date, container image, GPU, and accumulated points used |
| Edit / Delete | Shown at the top right of a card when you hover over it |
| Deploy | Start deploying the workload |

---

## **Workload Details**

Click a workload name to open its detail screen.

![002_workload-detail](img_en/workload-detail/002_workload-detail.png)

### **Top Section**

| **Item** | **Description** |
| --- | --- |
| Status · #ID · Name | Current status, workload number, and name |
| Created / Last Deployed | When the workload was created and last deployed |
| + Set schedule | Scheduled deployment settings ([Scheduled Deployment](schedule-deploy.en.md)) |
| Deploy | Deploy the workload |
| Usage Detail | Daily usage history ([Check Usage Details](check-usage.en.md)) |
| Monitoring | Resource usage graphs ([Monitoring](workload-monitoring.en.md)) |
| ⋯ | **Edit** or **Delete** the workload |

### **Node · Container Information**

![003_workload-detail](img_en/workload-detail/003_workload-detail.png)

| **Item** | **Description** |
| --- | --- |
| Node | Deployed GPU (Tier, model, VRAM) with ID, CPU, RAM, Disk, Driver, CUDA Toolkit, and Network |
| Container | Container image. Expand it to see the registry, max concurrent connections, start command, and environment variables |
| Container icons | **Logs** / **Container terminal** / **SSH access** ([Container Terminal and SSH Access](ssh-terminal.en.md)) |
| Other Settings | Istio Proxy, Session Affinity, Min CUDA Version, Shared Memory |
| Cost Summary | Total / Base / Usage |

### **While Running**

While the workload is running, the top button changes to **Stop**, and the **HTTP Services** section and node details are shown.

![005_workload-detail](img_en/workload-detail/005_workload-detail.png)

| **Item** | **Description** |
| --- | --- |
| HTTP Services | Container image, port, and service URL. Open it with the link icon and copy the URL with the copy icon |
| Node ID | Deployed node and pod name |
| Driver / CUDA Toolkit | Driver and CUDA version of the node |
| Network | Network speed of the node |

### **Container Logs**

Click the **Logs** icon in the container row to open the container logs in a new tab.

![006_workload-detail](img_en/workload-detail/006_workload-detail.png)

### **Events**

Check the recent status changes of the workload in **Events** on the right. Click **View All** to see all events by date.

![004_workload-detail](img_en/workload-detail/004_workload-detail.png)

| **Example event** | **Meaning** |
| --- | --- |
| Node activation started / completed | The GPU node is being prepared |
| Node join started / completed | The node is being connected to the cluster |
| Downloading container image / Container image downloaded | The container image is being downloaded |
| Container created · Container started | The container is running |
| Forcibly terminating container | The workload is stopping |

!!! note
    When the same event repeats, the count is shown, such as **×2**, and you can see when each event first and last occurred.

---

## **Edit · Delete a Workload**

- **Edit**: Use the edit icon on the list card or **⋯ > Edit** on the detail screen to change settings on the same screens as creation.
- **Delete**: Click the delete icon on the list card or **⋯ > Delete** on the detail screen.

!!! warning
    A deleted workload cannot be restored. If no external storage is connected, the container data is also lost.

!!! note
    A running workload cannot be edited. **Stop** it first, then edit.

---

<div style="text-align: center;" markdown>
[Next: Scheduled Deployment →](schedule-deploy.en.md){ .md-button .md-button--primary }
</div>
