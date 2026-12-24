# **Connect to Workloads with the VS Code Extension**

Use the gcube extension in VS Code to connect remotely to a workload container.

!!! tip
    With the gcube VS Code extension, you can connect directly to a gcube workload container from your local VS Code to edit files, run code, and debug.

---

## **Flow Overview**

```
VS Code → gcube Extension → Platform API → Create GPU workload → Run Pod
```

| Step | Description |
|---|---|
| Step 1 | The developer requests Tunnel Setup from the gcube Platform through the gcube Extension in VS Code. |
| Step 2 | The gcube Platform creates a Pod on a GPU Node, installs VS Code Server, and configures the Tunnel. |
| Step 3 | When VS Code Server in the Pod is ready, it sends the Auth URL and Code needed for authentication to the gcube Extension. |
| Step 4 | After GitHub authentication, a Tunnel is set up between VS Code Server ↔ VS Code Tunnel ↔ GitHub Site. |
| Step 5 | The developer connects to the remote Pod environment from local VS Code through the VS Code Tunnel. |

---

## **Before You Begin**

- The workload must be in the **Running** state.
- Complete all of the preparations below before you start.

---

## **Step 1 — Prepare the Required Accounts**

### **GitHub Account**

Required for:

- Creating a Git repository
- Running GitHub Actions
- Registering images in GHCR (GitHub Container Registry)
- Issuing a GitHub PAT (Personal Access Token)

!!! note "GitHub PAT scopes"
    Issue a classic token and check the `repo`, `workflow`, `write:packages`, and `delete:packages` scopes.

### **gcube Account**

Required for:

- Creating workloads
- Allocating GPU resources
- Connecting to and running Pods
- Creating service URLs

!!! note
    To issue a gcube Access Token, click your name at the top right of the console → **Manage Account > gcube Access Token**. ([Access Tokens and Notification Settings](../sign-up/account-settings.en.md))

---

## **Step 2 — Install Visual Studio Code**

Install it from the [official VS Code site](https://code.visualstudio.com/).

- The latest version is recommended (minimum version: 1.96.0)
- After installation, check that you can open the Extensions menu.

---

## **Step 3 — Install the Required Extensions**

Install the following extensions first so that the gcube Extension works properly.

| Extension name | Publisher | Version |
|---|---|---|
| Remote - SSH | Microsoft | 0.120.0 |
| Remote - Tunnels | Microsoft | 1.5.2 |
| Remote Explorer | Microsoft | 0.5.0 |
| Container Tools | Microsoft | 2.1.0 |
| Docker Extension Pack | Jun Han | 0.0.1 |

**How to install**

1. Click the **Extensions** icon on the left side of VS Code.
2. Search for the extension name.
3. Click the **Install** button.

![001_vscode-extension](img_en/vscode-extension/001_vscode-extension.png)

!!! note
    Restarting VS Code after installation is recommended.

---

## **Step 4 — Install the gcube Extension**

1. Enter `gcube` in the VS Code Extensions search box.
2. Find **gcube Extension** (publisher: Data Alliance) and click the **Install** button.

    ![002_vscode-extension](img_en/vscode-extension/002_vscode-extension.png)

3. When installation is complete, the **gcube WORKLOADS** menu appears in the Explorer area on the left.

    ![003_vscode-extension](img_en/vscode-extension/003_vscode-extension.png)

---

## **Step 5 — Configure the gcube Extension**

After installing the extension, configure it to connect to the gcube platform.

**Settings path**: Extensions → gcube Extension → click the **Manage** button → select **Settings**

![004_vscode-extension](img_en/vscode-extension/004_vscode-extension.png)

Enter each item exactly as shown below.

| Item | Value |
|---|---|
| gcube User ID | Your gcube ID |
| gcube Access Token | The token issued in **Manage Account > gcube Access Token** |
| gcube Platform URL | `https://api.gcube.ai` |
| gcube Websocket Base URL | `wss://console.gcube.ai:61443` |
| Log Refresh Interval | `2000` |

![005_vscode-extension](img_en/vscode-extension/005_vscode-extension.png)

!!! warning
    The connection works only when every item is entered correctly. You can issue an access token on the [gcube Access Token](https://gcube.ai/en/demand/user/access-token) page of the console.

---

## **Step 6 — Check the Setup**

When the setup is complete, your existing workloads appear in the **gcube WORKLOADS** area.

![006_vscode-extension](img_en/vscode-extension/006_vscode-extension.png)

If the list does not appear, check your settings again with the table below.

| Problem | Cause |
|---|---|
| Workload list does not appear | Access Token error |
| Connection failure message | Typo in the Platform URL |
| Remote items are not shown | Remote - Tunnels is not installed |

---

<div style="text-align: center;" markdown>
[Next: Monitoring →](workload-monitoring.en.md){ .md-button .md-button--primary }
</div>
