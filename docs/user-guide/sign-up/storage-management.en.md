# **Settings (Registry Credentials, External Storage)**

Set registry credentials for private container images and external storage for keeping data.

!!! tip
    Manage **Registry credentials** and **External storage** in **Settings** in the Deploy Mode left menu.<br>
    When you have switched to a team, use the Registry credentials tab in **Team settings**. ([Team Settings](../team/team-settings.en.md))

## **How to Open Settings**

1. Click **Settings** in the Deploy Mode left menu.
1. The **Personal settings** screen shows the **Registry credentials** and **External storage** tabs.
![001_storage-management](img_en/storage-management/001_storage-management.png)

---

## **Registry Credentials**

To use a container image from a private registry in a workload, register its credentials first.

1. On the **Registry credentials** tab, click the **+ Register** button.
1. Select a registry and enter the username and the Personal Access Token (PAT) or password.
![002_storage-management](img_en/storage-management/002_storage-management.png)
1. Click the **Register** button to finish.

| **Item** | **Description** |
| --- | --- |
| Registry | Docker Hub, GitHub, AWS ECR, Red Hat Quay, Hugging Face |
| Username | Registry account name (access key for AWS ECR) |
| Personal Access Token (PAT) or Password | Registry access token or password (secret key for AWS ECR) |

Registered credentials can be edited or deleted from the **⋯** menu on the right of the list. Only part of the secret key is shown.

!!! warning
    Public images can be used without credentials. Register credentials only when you use a private image from that registry.<br>
    When creating a workload, you can also select NVIDIA or Red Hat Registry as the registry type, but they are not available for credential registration.

---

## **External Storage**

To keep data after a workload ends, connect external storage (Dropbox, AWS S3).

1. On the **External storage** tab, click the **+ Connect Storage** button.
![003_storage-management](img_en/storage-management/003_storage-management.png)
1. Select a **Storage Type** and enter the required information.
![004_storage-management](img_en/storage-management/004_storage-management.png)
1. Click the **Register** button to finish.

| **Item** | **Description** |
| --- | --- |
| Storage Type | Dropbox / AWS S3 |
| Access Key ID · Secret Access Key · Region | Entered when AWS S3 is selected |
| Storage Description | Alias shown in the list |
| Storage Path | Directory of the storage (`bucket/directory` for S3) |
| Storage Access Mode | ReadWriteMany (default) / ReadWriteOnce |
| Storage Capacity | Network storage capacity (Gi). Enter a value larger than the actual capacity. Default 10Gi |

**AWS S3 input screen**

![005_storage-management](img_en/storage-management/005_storage-management.png)

Dropbox needs no keys. Enter only the storage description, path, access mode, and capacity to connect.

**External storage list items**

| **Item** | **Description** |
| --- | --- |
| Type · Alias · Path · Capacity | Registered storage information |
| PV / PVC | Volume connection status (Bound when connected normally) |
| Registration Date | When the storage connection was last refreshed (refreshed periodically to keep the connection) |

!!! warning
    Data is actually saved only when you select this storage under **Storage** in Step 2 of workload creation and enter a container mount path (e.g., `/data`).

---

<div style="text-align: center;" markdown>
[Next: Add Points and Payment History →](point-payment.en.md){ .md-button .md-button--primary }
</div>
