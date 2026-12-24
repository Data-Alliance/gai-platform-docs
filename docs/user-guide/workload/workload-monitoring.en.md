# **Monitoring**

Check a workload's GPU, CPU, memory, and network usage in graphs.

!!! tip
    Set the time range and sampling interval to view metrics for the period you want.<br>
    Metrics are collected only while the workload is running.

## **How to Open Monitoring**

1. Click the **Monitoring** button at the top of the workload detail screen.
![001_workload-monitoring](img_en/workload-monitoring/001_workload-monitoring.png)
1. The **Workload Monitoring** screen appears.
![002_workload-monitoring](img_en/workload-monitoring/002_workload-monitoring.png)

## **Search Conditions**

| **Item** | **Description** |
| --- | --- |
| Target · GPU · GPU memory · Pod | Information about the monitored target, shown at the top right |
| Time range | Last 30 minutes / 1 hour / 2 hours / 3 hours / 5 hours / 8 hours / 12 hours / 1 day / 2 days / 3 days / 7 days |
| Sampling Interval | 1 minute / 2 / 3 / 5 / 10 / 15 minutes / 1 hour / 2 / 3 / 5 hours (default 15 minutes) |
| Start / End | Set the search period directly |
| Search | Refresh the graphs with the conditions you set |

!!! note
    If the workload did not run during the search period, "No metrics were collected in this period" is shown. If no pod is running at all, "No Pods are running, so there are no metrics to show" is shown.

## **Available Metrics**

![003_workload-monitoring](img_en/workload-monitoring/003_workload-monitoring.png)

| **Metric** | **Unit** | **Description** |
| --- | --- | --- |
| GPU usage | % | GPU compute utilization |
| GPU memory | GB | GPU memory usage (dashed line: allocation per pod) |
| CPU usage | % | CPU utilization |
| Memory | GB | System memory usage |
| Network received | Interval total | Total received per sampling interval |
| Network sent | Interval total | Total sent per sampling interval |

The latest value and the maximum in the period are shown at the top of each graph. With multiple replicas, use the **Pod** selector at the top to view each pod separately.

---

<div style="text-align: center;" markdown>
[Next: Check Usage Details →](check-usage.en.md){ .md-button .md-button--primary }
</div>
