# **Check Usage Details**

Check the point deductions for a single workload by day and by hour.

!!! tip
    Usage Detail shows the history of one workload.<br>
    To see the spending of all workloads at once, use [Workload Expenses](expense-history.en.md).

## **How to Check Usage Details**

1. Click the **Usage Detail** button at the top of the workload detail screen.
![001_check-usage](img_en/check-usage/001_check-usage.png)
1. Select the month at the top right and check the daily usage (dates are in UTC).
![002_check-usage](img_en/check-usage/002_check-usage.png)
1. For hourly details, click the date or **Detail**.
![003_check-usage](img_en/check-usage/003_check-usage.png)

## **Daily Usage Items**

| **Item** | **Description** |
| --- | --- |
| Date (UTC) | Usage date (UTC) |
| Point | Points deducted |
| Basic Amount | Base fee for the GPU allocation |
| Usage Amount | Fee for actual resource usage |
| GPU Model | GPU used |
| GPU Usage | GPU utilization for that day |
| Network Usage | Network usage for that day |

## **Hourly Usage Items**

On the hourly screen, you can change the date and click **Search**. The following items are also shown.

| **Item** | **Description** |
| --- | --- |
| Time (UTC) | Usage hour |
| Pod | Name of the pod that ran |
| GPU Memory Usage · CPU Usage · Memory Usage | Resource utilization by hour |
| Usage Time | Actual usage time in that hour |

!!! note
    Used points are rounded and reflected in the daily usage amount.

---

<div style="text-align: center;" markdown>
[Next: Workload Expenses →](expense-history.en.md){ .md-button .md-button--primary }
</div>
