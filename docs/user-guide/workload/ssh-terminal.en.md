# **Container Terminal and SSH Access**

Connect to the container of a deployed workload with a web terminal or SSH.

!!! tip
    You can run commands directly inside the container.<br> Download models, install packages, check logs, and more.

---

## **Before You Begin**

- The workload must be in the **Running** state.
- Choose one of the connection methods below.

| Method | Description |
|---|---|
| Container terminal (web) | Connect right in the browser without installing anything |
| Built-in terminal SSH | Supported on Windows 10 build 1809 or later, macOS, and Linux |
| External SSH client | A GUI program for those not used to the terminal |

---

## **Where the Connection Icons Are**

1. In the left menu, go to **Deploy Workloads > Workloads** and click the workload name to open the detail screen.
1. Use the icons on the right of the container row below the node information.
![001_ssh-terminal](img_en/ssh-terminal/001_ssh-terminal.png)

| Icon | Function |
|---|---|
| Logs (document icon) | View the container logs |
| Container terminal (>_ icon) | Connect to a web terminal in the browser |
| SSH access (key icon) | Register and view SSH connection information |

---

## **Container Terminal (Web)**

1. Click the **Container terminal** icon in the container row.
1. When the terminal opens in a new tab, type commands right away. (Below is an example of running `nvidia-smi`.)
![002_ssh-terminal](img_en/ssh-terminal/002_ssh-terminal.png)

!!! tip
    The **Logs** icon also opens the container logs in a new tab. ([Manage Workloads and Details](workload-detail.en.md))

---

## **Check the SSH Connection Information**

1. Click the **SSH access** icon in the container row.
1. In the **Container SSH Connection** pop-up, click the **Search Public IP** button to fill in your PC's current public IP.
![003_ssh-terminal](img_en/ssh-terminal/003_ssh-terminal.png)

1. Click the **Register** button to register the public IP. The SSH connection information is then shown.
1. Check the following information in the **Container SSH Connection** pop-up.
![004_ssh-terminal](img_en/ssh-terminal/004_ssh-terminal.png)

| Item | Description |
|---|---|
| SSH Connection URL | Domain address for SSH (`entry.gcube.ai`) |
| SSH Connection Port | SSH port number |
| User ID | SSH login account name |
| User Password | SSH login password (copy it with the copy icon) |
| Public IP Address | The registered public IP |
| SSH Connection Command | A connection command you can paste into a terminal as is (copy it with the copy icon) |

!!! warning
    If your public IP address changes, click **Delete** in the pop-up to delete the connection information, then register again.

---

## **How to Connect over SSH**

### **Method 1 — Built-in Terminal SSH (Windows / macOS / Linux)**

1. Open a terminal (Command Prompt, PowerShell, Terminal) and enter the following command.

    ```bash
    ssh -p [SSH Connection Port] [User ID]@[SSH Connection URL]
    ```

    Example:
    ```bash
    ssh -p 34000 us000000_abcde@entry.gcube.ai
    ```

2. Enter the password to connect. (It is not shown on screen as you type.)

    ![Screenshot: Terminal SSH connection complete](img_en/ssh-terminal/006_ssh-terminal.png)

---

### **Method 2 — External SSH Client**

If you are not used to the terminal, you can use a GUI-based external SSH client.<br> Commonly used programs are listed below.

| Program | Platform | Cost | Download |
|---|---|---|---|
| PuTTY | Windows | Free | [putty.org](https://www.putty.org) |
| MobaXterm | Windows | Free (Home Edition) | [mobaxterm.mobatek.net](https://mobaxterm.mobatek.net) |
| Bitvise SSH Client | Windows | Free | [bitvise.com](https://www.bitvise.com/ssh-client) |
| Termius | Windows / macOS / Linux | Free (Starter plan, some features paid) | [termius.com](https://termius.com) |

!!! note "PuTTY example"
    1. Run PuTTY.
    2. Enter the SSH Connection URL (e.g., `entry.gcube.ai`) in **Host Name** and the SSH Connection Port (e.g., `34000`) in **Port**.
    3. Select **SSH** as the **Connection type** and click **Open**.
    4. Enter the user ID at `login as:`, then the password. (The password is not shown on screen as you type.)

    ![Screenshot: PuTTY connection settings](img_en/ssh-terminal/007_ssh-terminal.png)

    ![Screenshot: PuTTY login complete](img_en/ssh-terminal/008_ssh-terminal.png)

---

## **What You Can Do After Connecting**

| Task | Example command |
|---|---|
| Download an AI model | `ollama pull deepseek-r1:8b` |
| Install a package | `pip install [package name]` |
| Check container logs | `tail -f /var/log/[service name].log` |
| Check GPU status | `nvidia-smi` |
| Check processes | `ps aux` |

!!! warning
    Do not share your SSH connection information (password). The connection information may change when you redeploy the workload.

---

<div style="text-align: center;" markdown>
[Next: VS Code Extension →](vscode-extension.en.md){ .md-button .md-button--primary }
</div>
