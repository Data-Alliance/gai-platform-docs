# **Install and Run OpenClaw on gcube**

This guide shows how to run the Ollama-based gemma4:e4b model in a gcube workload<br> and set up the OpenClaw Gateway and Control UI (web dashboard).

## **Steps**

This guide proceeds in the following order.

1. Create and deploy a workload
2. Connect to the container (web terminal or SSH)
3. Download the Ollama gemma4:e4b model
4. Install Node.js and npm
5. Install OpenClaw
6. OpenClaw onboarding
7. Set up access through the gcube service URL
8. Run the OpenClaw Gateway
9. Open the web dashboard
10. (Optional) Connect Telegram
11. Troubleshooting
12. Security notes

!!! note "Tested environment"
    These steps were verified in November 2026 with OpenClaw `2026.11.10` and Node.js `26.x`.<br>
    OpenClaw is updated often. If commands or screens differ, also check the [OpenClaw official documentation](https://docs.openclaw.ai).

!!! note "About the screenshots"
    The console screenshots in this guide were taken with the console set to Korean. The menus and buttons are in the same places in the English console.

---

## **Step 1 — Create and Deploy a Workload**

In **Deploy Workloads > Create Workload**, register a workload with the following settings and choose **Immediate Deploy**. (How to create: [Create a Workload](../workload/register-workload.en.md))

| Item | Value |
|---|---|
| Registry Type | Docker Hub (public image, so no need to check **Registry credentials**) |
| Container Image | `ollama/ollama:latest` |
| Container Port | `18789` (replace the `11434` filled in after image verification) |
| GPU | At least 8GB of VRAM and **at least 32GB of RAM** (e.g., TIER3 RTX 4060 Ti / RAM 32GB, TIER2 RTX 5090 / RAM 63GB) |
| Other options | Shared memory `4` GB |

!!! warning "Recommended specs"
    The OpenClaw Gateway uses about 2GB or more of memory while running, and the Ollama model (gemma4:e4b, about 6.6GB) also uses memory.<br>
    With only 16GB of RAM, the environment can become unstable; for example, the terminal may disconnect after the Gateway starts. When selecting a GPU, choose one whose card shows **32GB or more RAM**.

!!! note
    Port `18789` is used to access the **OpenClaw Gateway** and **Control UI**. Ollama keeps running on port `11434` inside the container, so you do not need to open it.

![Create workload screen](img/open-claw/001_gcube_워크로드생성.png)

![Shared memory setting](img/open-claw/015_gcube_공유메모리.png)

---

## **Step 2 — Connect to the Container**

When the workload is **Running**, connect to the web terminal with the **Container terminal** icon in the container row on the detail screen.<br>
To use SSH, search for and register your public IP with the **SSH access** icon, then connect with the connection information shown. ([Container Terminal and SSH Access](../workload/ssh-terminal.en.md))

![SSH connection information](img/open-claw/002_SSH접속.png)

```bash
ssh -p [SSH Connection Port] [User ID]@entry.gcube.ai
```

If you use PuTTY, log in with the user ID and password.

![PuTTY connection](img/open-claw/003_putty접속.png)

!!! tip
    In PuTTY, paste with a **right-click**.

---

## **Step 3 — Download the Ollama Model**

Download the `gemma4:e4b` model (about 6.6GB) with the following commands.

```bash
ollama pull gemma4:e4b
ollama list
```

![gemma4 model download](img/open-claw/004_젬마4모델다운로드.png)

!!! tip
    You can also run `ollama run gemma4:e4b` to chat right away. In the chat screen, exit with the `/bye` command.

---

## **Step 4 — Install Node.js and npm**

Install **Node.js, npm, and git** for OpenClaw.

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y curl git
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
apt-get install -y nodejs
```

!!! warning
    Without `DEBIAN_FRONTEND=noninteractive`, a time zone (tzdata) selection screen appears and the installation stops. In that case, enter the region number and city number to continue.

![Package update](img/open-claw/005_패키지업데이트.png)

After installation, check that everything is installed correctly.

```bash
node -v
npm -v
git --version
```

---

## **Step 5 — Install OpenClaw**

```bash
npm i -g openclaw --allow-scripts=@google/genai,esbuild,protobufjs,openclaw
openclaw --version
```

![OpenClaw installation](img/open-claw/009_오픈클로설치.png)

!!! warning
    Recent npm versions do not run package install scripts by default. If you install without `--allow-scripts`, an `install-scripts ... not yet covered by allowScripts` warning appears, the bundled plugin installation step is skipped, and plugin errors may occur during onboarding.

---

## **Step 6 — OpenClaw Onboarding**

Onboarding is the initial setup of the model provider, Gateway, and workspace.

### **Method 1 — One-line setup (recommended)**

```bash
openclaw onboard --non-interactive --accept-risk \
  --auth-choice ollama \
  --gateway-bind lan --gateway-port 18789 --gateway-auth token \
  --skip-channels --skip-daemon --skip-search --skip-skills --skip-hooks --skip-health
```

When it finishes, `Default Ollama model: gemma4:e4b` and `Updated config: ~/.openclaw/openclaw.json` are shown. The Ollama model downloaded in the container is selected as the default model automatically, and a token for Gateway access is generated automatically.

### **Method 2 — Interactive wizard**

```bash
openclaw onboard
```

![OpenClaw onboarding](img/open-claw/010_오픈클로온보드.png)

Answer the questions. Set the model provider to **Ollama**, the default model to **`gemma4:e4b`**, Gateway bind to **lan**, the port to **18789**, and authentication to **token**.

![OpenClaw onboarding rerun](img/open-claw/011_오픈클로온보드.png)

!!! warning
    For `default model` during onboarding, make sure to select **`gemma4:e4b`**.

---

## **Step 7 — Set Up Access Through the gcube Service URL**

A gcube HTTP service is exposed through a proxy at an address like `https://xxxxxxxx.service.gcube.ai:port`. To open the Control UI at this address, add two settings to the OpenClaw configuration file.

| Setting | Value | Description |
|---|---|---|
| `gateway.trustedProxies` | `["127.0.0.1", "::1"]` | Registers the proxy inside the container as a trusted proxy |
| `gateway.controlUi.allowedOrigins` | `["https://xxxxxxxx.service.gcube.ai:port"]` | The service URL from **HTTP Services** on the workload detail screen (without the trailing `/`) |

Replace `<SERVICE_URL>` in the command below with your actual service URL and run it.

```bash
SERVICE_URL="<SERVICE_URL>"   # e.g., https://xxxxxxxx.service.gcube.ai:24999

node -e '
const fs = require("fs");
const f = process.env.HOME + "/.openclaw/openclaw.json";
const c = JSON.parse(fs.readFileSync(f));
c.gateway.trustedProxies = ["127.0.0.1", "::1"];
c.gateway.controlUi = { ...(c.gateway.controlUi || {}), allowedOrigins: [process.argv[1]] };
fs.writeFileSync(f, JSON.stringify(c, null, 2));
console.log(c.gateway);
' "$SERVICE_URL"
```

!!! warning
    If you do not set `trustedProxies`, opening the service URL shows the `Proxy client attribution is required` (`proxy_attribution_required`) error.<br>
    In `allowedOrigins`, enter the **https service URL** issued by gcube, not `http://...:18789`.

---

## **Step 8 — Run the OpenClaw Gateway**

```bash
# Run in the background (keeps running after you close the terminal)
nohup openclaw gateway > /tmp/openclaw-gateway.log 2>&1 &

# Check the log (it is running when you see [gateway] ready)
tail -f /tmp/openclaw-gateway.log
```

To restart the Gateway, stop the existing process and run it again.

```bash
openclaw gateway stop || pkill -f openclaw
ps -ef | grep openclaw
nohup openclaw gateway > /tmp/openclaw-gateway.log 2>&1 &
```

!!! note
    If a previous Gateway is still running, the new Gateway does not start and shows `Another gateway (pid ...) already owns this state directory`.

---

## **Step 9 — Open the Web Dashboard**

1. Click the service URL in **HTTP Services** on the workload detail screen.
1. When the **This Gateway expects its token** screen appears, check the Gateway token in the terminal with the following command.

    ```bash
    openclaw gateway auth-token --show
    ```

1. Paste the printed token into the **Gateway secret** field and click **Connect**.

![Web dashboard access](img/open-claw/013_웹대시보드접속.png)

In the OpenClaw web dashboard, you can chat with the agent, view and change settings, and use connected features.

![OpenClaw web dashboard](img/open-claw/014_오픈클로웹대시보드.png)

---

## **Step 10 — (Optional) Connect Telegram**

To use OpenClaw through Telegram, create a bot with Telegram BotFather, get a bot token, and set up the channel.

```bash
openclaw configure
```

In the channel settings, select Telegram, enter the bot token, and restart the Gateway. When you send a message to the bot in Telegram, a Pairing Code is shown. Approve it with the following command.

```bash
openclaw pairing approve telegram <PAIRING_CODE>
```

![Telegram pairing](img/open-claw/012_텔레그램페어링.png)

!!! warning
    Be careful not to expose the bot token and Pairing Code.

---

## **Step 11 — Troubleshooting**

| Problem | Cause | Solution |
|---|---|---|
| `proxy_attribution_required` error when opening the service URL | The gcube proxy is not set as trusted | Set `gateway.trustedProxies` in Step 7, then restart the Gateway |
| Control UI access blocked (origin error) | `controlUi.allowedOrigins` differs from the service URL | Enter `https://xxxxxxxx.service.gcube.ai:port` in `allowedOrigins` |
| Cannot open the web dashboard | Container port and bind settings do not match | Check that the workload container port is `18789`, `gateway.bind` is `lan`, and `gateway.port` is `18789` |
| Node.js installation stops | Waiting for tzdata time zone selection | Run `export DEBIAN_FRONTEND=noninteractive` and install again |
| Plugin errors | npm install scripts did not run | Reinstall with the `--allow-scripts` option in Step 5 |
| Gateway does not start | A previous Gateway process is still running | Run `openclaw gateway stop` or `pkill -f openclaw`, then start again |
| Model fails to run | The Ollama model is not downloaded | Run `ollama pull gemma4:e4b` |
| Pairing fails | Request code does not match | Check the latest pairing request again |

!!! note
    OpenClaw is updated often, so commands, settings, and screens may change. <br>If you run into a problem not covered here, check the [OpenClaw official documentation](https://docs.openclaw.ai) first.

---

## **Step 12 — Security Notes**

!!! warning
    - Do not share the Gateway token. Anyone with the service URL and token can open the dashboard.
    - Do not leave the Telegram bot token or Pairing Code in documents or chats.
    - Enter only the service URL you actually use in `allowedOrigins`.
    - When you are done, **Stop** the workload to shut down the Gateway. If no external storage is connected, stopping deletes the installed OpenClaw and models.

---

<div style="text-align: center;" markdown>
[Get started with gcube CLI →](../gcube-cli/cli-overview.en.md){ .md-button .md-button--primary }
[Use workloads →](../workload/workload-dashboard.en.md){ .md-button }
</div>
