# **Access Tokens and Notification Settings**

Issue access tokens for connecting the VS Code extension, and set your language, time zone, and notifications.

!!! tip
    Click your name at the top right → **Manage Account**, then use the **gcube Access Token** and **Preferences** tabs.

---

## **gcube Access Token**

Access tokens are used to connect to the gcube platform from the gcube VS Code extension. ([Connect to Workloads with the VS Code Extension](../workload/vscode-extension.en.md))

### **How to Create a Token**

1. On the **Manage Account > gcube Access Token** tab, click the **+ Create** button.
![001_account-settings](img_en/account-settings/001_account-settings.png)
1. Enter a **Token Name** and, if needed, select an **Expiry Date**.
![002_account-settings](img_en/account-settings/002_account-settings.png)
1. Click the **Create Token** button, then copy the displayed token and store it in a safe place.

| **Item** | **Description** |
| --- | --- |
| Token Name (required) | A name that identifies what the token is for (e.g., VSCode Server-product) |
| Expiry Date (optional) | The date the token expires |

!!! warning
    For security, a token can be viewed **only when it is created**. If you lose it, create a new one.

### **Token List**

| **Item** | **Description** |
| --- | --- |
| Token Name | The name entered when the token was created |
| Issued Date / Expiry Date | Issue date and expiry date |
| Last Used | The date the token was last used |
| Manage | Manage the token |

---

## **Preferences**

![003_account-settings](img_en/account-settings/003_account-settings.png)

### **Language & Time Zone**

| **Item** | **Description** |
| --- | --- |
| Language | 한국어 / English |
| Time Zone | Time zone shown in the console (e.g., Asia/Seoul) |

### **Notification Settings**

You always receive notifications on the homepage (console notifications), and you can add **Email** delivery for each item. The receiving email address is shown under **Recipient**.

| **Notification Item** | **Description** |
| --- | --- |
| gcube Notices | Service announcements |
| Critical Incident Notices | Outages and emergency maintenance |
| Workload/Node Operation Alerts | Workload deployment and termination, node status changes |
| gcube Events/Marketing | Event and promotion news |
| Point Alerts | Point depletion alerts |
| Low Balance Threshold | Get notified when your points fall to or below the value you enter (default 5,000P) |

!!! note
    Preferences are saved as soon as you change them, without a separate save button.

---

<div style="text-align: center;" markdown>
[Next: Settings (Registry Credentials, External Storage) →](storage-management.en.md){ .md-button .md-button--primary }
</div>
