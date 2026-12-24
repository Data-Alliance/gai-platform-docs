# **Scheduled Deployment**

Set a workload to start and stop automatically at the times and days you choose.

!!! tip
    Use this to run a workload only during business hours, or to run it once at a specific time.<br>
    The workload stops automatically when it is not needed, so you save points.

## **Before You Begin**

- Scheduled times are based on **Asia/Seoul**.
- You can set a schedule **when creating a workload** or on the **detail screen of an existing workload**.

---

## **Method ① When Creating a Workload**

1. In **Step5. Final Deployment** of workload creation, check **Enable scheduled deployment**.
1. Default rules (start at 09:00 on weekdays, stop at 18:00 on weekdays) are shown. Change them as needed.
![001_schedule-deploy](img_en/schedule-deploy/001_schedule-deploy.png)
1. Click the **Deploy** button to save the schedule rules together with the workload.

## **Method ② On an Existing Workload**

1. Click **+ Set schedule** at the top of the workload detail screen.
![002_schedule-deploy](img_en/schedule-deploy/002_schedule-deploy.png)
1. Enter the rules on the **Settings** tab of the **Scheduled Deployment** pop-up.
![003_schedule-deploy](img_en/schedule-deploy/003_schedule-deploy.png)
1. Click the **Save** button.

---

## **Rule Items**

| **Item** | **Description** |
| --- | --- |
| Start / Stop | Whether this rule starts or stops the workload |
| Time | Time the rule runs |
| Run once | When checked, the rule runs only once on the specified date instead of repeating |
| Repeat days | Days of the week to run (Mon–Sun) |
| End date | Date to stop repeating. Leave blank to repeat indefinitely |
| Toggle | Enable or disable the rule |
| × | Delete the rule |
| + Add schedule | Add a rule |

**Example — Run only during weekday business hours**

| **Rule** | **Start/Stop** | **Time** | **Repeat days** |
| --- | --- | --- | --- |
| 1 | Start | 09:00 AM | Mon–Fri |
| 2 | Stop | 06:00 PM | Mon–Fri |

!!! note
    The time and date fields follow your browser's language, so they may appear in another language (for example, Korean) in the screenshots.

!!! warning
    A rule does not run if its toggle is off. Before saving, make sure the toggle of each rule you want to use is on.

---

## **Check Run History**

Check the records of executed schedule rules on the **Run history** tab of the **Scheduled Deployment** pop-up.

![004_schedule-deploy](img_en/schedule-deploy/004_schedule-deploy.png)

!!! warning "When a scheduled start does not run"
    - **Not enough points**: If your available points are insufficient, the scheduled start does not run. Charge points in advance.
    - **No GPU available**: If the selected GPU is not available, a pop-up says there is no GPU and recommends using a different GPU.

---

<div style="text-align: center;" markdown>
[Next: Container Terminal and SSH Access →](ssh-terminal.en.md){ .md-button .md-button--primary }
</div>
