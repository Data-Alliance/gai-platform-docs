# **gcube에서 OpenClaw 설치 및 실행하기**

gcube 워크로드 환경에서 Ollama 기반 gemma4:e4b 모델을 실행하고,<br> OpenClaw Gateway 및 Control UI(웹 대시보드)를 구성하는 방법을 안내합니다.

## **진행 순서**

이 가이드는 아래 순서로 진행됩니다.

1. 워크로드 생성 및 배포
2. 컨테이너 접속 (웹 터미널 또는 SSH)
3. Ollama gemma4:e4b 모델 다운로드
4. Node.js 및 npm 설치
5. OpenClaw 설치
6. OpenClaw 온보딩
7. gcube 서비스 URL 접속 설정
8. OpenClaw Gateway 실행
9. 웹 대시보드 접속
10. (선택) Telegram 연결
11. 문제 해결
12. 보안 주의사항

!!! note "검증 환경"
    2026년 11월 기준 OpenClaw `2026.11.10`, Node.js `26.x` 환경에서 확인한 절차입니다.<br>
    OpenClaw는 업데이트가 잦으므로 명령어나 화면이 다르면 [OpenClaw 공식 문서](https://docs.openclaw.ai)를 함께 확인하세요.

---

## **1단계 — 워크로드 생성 및 배포**

**워크로드 배포 > 워크로드 생성**에서 아래 설정값으로 워크로드를 등록하고 **즉시 배포**합니다. (생성 방법: [워크로드 등록](../workload/register-workload.ko.md))

| 항목 | 설정값 |
|---|---|
| 레지스트리 유형 | Docker Hub (공개 이미지라 인증 정보 체크 불필요) |
| 컨테이너 이미지 | `ollama/ollama:latest` |
| 컨테이너 포트 | `18789` (이미지 검증 후 자동 입력된 `11434`를 지우고 직접 입력) |
| GPU | VRAM 8GB 이상 + **RAM 32GB 이상** (예: TIER3 RTX 4060 Ti / RAM 32GB, TIER2 RTX 5090 / RAM 63GB) |
| 기타 옵션 | 공유 메모리 `4` GB |

!!! warning "권장 사양"
    OpenClaw Gateway는 실행 중 약 2GB 이상의 메모리를 사용하고, Ollama 모델(gemma4:e4b, 약 6.6GB)도 함께 메모리를 씁니다.<br>
    RAM이 16GB인 GPU에서는 Gateway 실행 후 터미널 연결이 끊기는 등 불안정할 수 있으므로, GPU 선택 시 카드에 표시된 **RAM이 32GB 이상**인 GPU를 선택하세요.

!!! note
    `18789` 포트는 **OpenClaw Gateway**와 **Control UI** 접속에 사용됩니다. Ollama는 컨테이너 내부에서 `11434` 포트로 그대로 동작하므로 따로 열 필요가 없습니다.

![워크로드 생성 화면](img/open-claw/001_gcube_워크로드생성.png)

![공유 메모리 설정 화면](img/open-claw/015_gcube_공유메모리.png)

---

## **2단계 — 컨테이너 접속**

워크로드가 **실행** 상태가 되면 상세 화면 컨테이너 행의 **컨테이너 터미널** 아이콘으로 웹 터미널에 접속합니다.<br>
SSH를 사용하려면 **SSH 접속** 아이콘에서 공인 IP를 조회·등록한 뒤 표시되는 접속 정보로 접속합니다. ([컨테이너 터미널·SSH 접속](../workload/ssh-terminal.ko.md))

![SSH 접속 정보 화면](img/open-claw/002_SSH접속.png)

```bash
ssh -p [SSH 접속 포트] [사용자 아이디]@entry.gcube.ai
```

PuTTY를 사용하는 경우 아이디와 비밀번호로 로그인합니다.

![PuTTY 접속 화면](img/open-claw/003_putty접속.png)

!!! tip
    PuTTY에서 붙여넣기는 **마우스 오른쪽 클릭**으로 할 수 있습니다.

---

## **3단계 — Ollama 모델 다운로드**

아래 명령어로 `gemma4:e4b` 모델(약 6.6GB)을 다운로드합니다.

```bash
ollama pull gemma4:e4b
ollama list
```

![gemma4 모델 다운로드 화면](img/open-claw/004_젬마4모델다운로드.png)

!!! tip
    `ollama run gemma4:e4b`로 실행해 바로 대화해 볼 수도 있습니다. 채팅 화면에서는 `/bye` 명령어로 나갈 수 있습니다.

---

## **4단계 — Node.js 및 npm 설치**

OpenClaw 설치를 위해 **Node.js, npm, git**을 설치합니다.

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get install -y curl git
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
apt-get install -y nodejs
```

!!! warning
    `DEBIAN_FRONTEND=noninteractive` 없이 설치하면 중간에 시간대(tzdata) 선택 화면이 나타나 설치가 멈춥니다. 이 경우 지역 번호와 도시 번호를 입력하면 계속 진행됩니다.

![패키지 업데이트 화면](img/open-claw/005_패키지업데이트.png)

설치 완료 후 아래 명령어로 정상 설치 여부를 확인합니다.

```bash
node -v
npm -v
git --version
```

---

## **5단계 — OpenClaw 설치**

```bash
npm i -g openclaw --allow-scripts=@google/genai,esbuild,protobufjs,openclaw
openclaw --version
```

![OpenClaw 설치 화면](img/open-claw/009_오픈클로설치.png)

!!! warning
    최신 npm은 패키지 설치 스크립트를 기본으로 실행하지 않습니다. `--allow-scripts` 없이 설치하면 `install-scripts ... not yet covered by allowScripts` 경고가 표시되고, 번들 플러그인 설치 단계가 건너뛰어져 온보딩 중 플러그인 오류가 날 수 있습니다.

---

## **6단계 — OpenClaw 온보딩**

온보딩은 모델 공급자, Gateway, 워크스페이스를 설정하는 초기 설정 단계입니다.

### **방법 1 — 명령 한 줄로 설정 (권장)**

```bash
openclaw onboard --non-interactive --accept-risk \
  --auth-choice ollama \
  --gateway-bind lan --gateway-port 18789 --gateway-auth token \
  --skip-channels --skip-daemon --skip-search --skip-skills --skip-hooks --skip-health
```

실행이 끝나면 `Default Ollama model: gemma4:e4b`와 `Updated config: ~/.openclaw/openclaw.json`이 표시됩니다. 컨테이너에 받아 둔 Ollama 모델이 기본 모델로 자동 선택되고, Gateway 접속용 토큰이 자동 생성됩니다.

### **방법 2 — 대화형 마법사**

```bash
openclaw onboard
```

![OpenClaw 온보드 화면](img/open-claw/010_오픈클로온보드.png)

질문에 따라 선택합니다. 모델 공급자는 **Ollama**, 기본 모델은 **`gemma4:e4b`**, Gateway bind는 **lan**, 포트는 **18789**, 인증은 **token**으로 설정합니다.

![OpenClaw 온보드 재실행 화면](img/open-claw/011_오픈클로온보드.png)

!!! warning
    온보드 설정 중 `default model`에서는 정확한 **`gemma4:e4b`** 모델을 선택해야 합니다.

---

## **7단계 — gcube 서비스 URL 접속 설정**

gcube의 HTTP 서비스는 프록시를 거쳐 `https://xxxxxxxx.service.gcube.ai:포트번호` 형태의 주소로 연결됩니다. 이 주소로 Control UI에 접속하려면 OpenClaw 설정 파일에 두 가지를 추가해야 합니다.

| 설정 | 값 | 설명 |
|---|---|---|
| `gateway.trustedProxies` | `["127.0.0.1", "::1"]` | 컨테이너 내부 프록시를 신뢰할 프록시로 등록 |
| `gateway.controlUi.allowedOrigins` | `["https://xxxxxxxx.service.gcube.ai:포트번호"]` | 워크로드 상세 화면 **HTTP 서비스**의 서비스 URL (끝의 `/` 제외) |

아래 명령어의 `<서비스_URL>`을 실제 서비스 URL로 바꿔 실행합니다.

```bash
SERVICE_URL="<서비스_URL>"   # 예: https://xxxxxxxx.service.gcube.ai:24999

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
    `trustedProxies`를 설정하지 않으면 서비스 URL로 접속했을 때 `Proxy client attribution is required` (`proxy_attribution_required`) 오류가 표시됩니다.<br>
    `allowedOrigins`에는 `http://...:18789`가 아니라 gcube가 발급한 **https 서비스 URL**을 입력해야 합니다.

---

## **8단계 — OpenClaw Gateway 실행**

```bash
# 백그라운드 실행 (터미널을 닫아도 유지)
nohup openclaw gateway > /tmp/openclaw-gateway.log 2>&1 &

# 로그 확인 ([gateway] ready 가 보이면 실행 완료)
tail -f /tmp/openclaw-gateway.log
```

Gateway를 다시 시작해야 하면 기존 프로세스를 종료한 뒤 다시 실행합니다.

```bash
openclaw gateway stop || pkill -f openclaw
ps -ef | grep openclaw
nohup openclaw gateway > /tmp/openclaw-gateway.log 2>&1 &
```

!!! note
    이전 Gateway가 남아 있으면 `Another gateway (pid ...) already owns this state directory` 메시지와 함께 새 Gateway가 시작되지 않습니다.

---

## **9단계 — 웹 대시보드 접속**

1. 워크로드 상세 화면 **HTTP 서비스**의 서비스 URL을 클릭합니다.
1. **This Gateway expects its token** 화면이 표시되면, 터미널에서 아래 명령어로 Gateway 토큰을 확인합니다.

    ```bash
    openclaw gateway auth-token --show
    ```

1. 출력된 토큰을 **Gateway secret** 입력란에 붙여 넣고 **Connect**를 클릭합니다.

![웹 대시보드 접속 화면](img/open-claw/013_웹대시보드접속.png)

OpenClaw 웹 대시보드에서는 에이전트와 대화하고, 설정 확인 및 수정, 연결된 기능을 사용할 수 있습니다.

![OpenClaw 웹 대시보드 화면](img/open-claw/014_오픈클로웹대시보드.png)

---

## **10단계 — (선택) Telegram 연결**

Telegram으로 OpenClaw를 사용하려면 Telegram BotFather에서 봇을 만들고 봇 토큰을 발급받은 뒤 채널을 설정합니다.

```bash
openclaw configure
```

채널 설정에서 Telegram을 선택하고 봇 토큰을 입력한 뒤 Gateway를 다시 시작합니다. Telegram에서 봇에게 메시지를 보내면 Pairing Code가 표시되며, 아래 명령어로 승인합니다.

```bash
openclaw pairing approve telegram <PAIRING_CODE>
```

![Telegram Pairing 화면](img/open-claw/012_텔레그램페어링.png)

!!! warning
    봇 토큰과 Pairing Code는 외부에 노출하지 않도록 주의하세요.

---

## **11단계 — 문제 해결**

| 문제 | 원인 | 해결 방법 |
|---|---|---|
| 서비스 URL 접속 시 `proxy_attribution_required` 오류 | gcube 프록시를 신뢰하도록 설정하지 않음 | 7단계의 `gateway.trustedProxies` 설정 후 Gateway 재시작 |
| Control UI 접속 차단(origin 오류) | `controlUi.allowedOrigins`가 서비스 URL과 다름 | `allowedOrigins`에 `https://xxxxxxxx.service.gcube.ai:포트번호` 입력 |
| 웹 대시보드 접속 불가 | 컨테이너 포트·bind 설정 불일치 | 워크로드 컨테이너 포트 `18789`, `gateway.bind`는 `lan`, `gateway.port`는 `18789`인지 확인 |
| Node.js 설치 중 멈춤 | tzdata 시간대 선택 대기 | `export DEBIAN_FRONTEND=noninteractive` 후 다시 설치 |
| 플러그인 오류 발생 | npm 설치 스크립트 미실행 | 5단계의 `--allow-scripts` 옵션으로 재설치 |
| Gateway가 시작되지 않음 | 이전 Gateway 프로세스가 남아 있음 | `openclaw gateway stop` 또는 `pkill -f openclaw` 후 재실행 |
| 모델 실행 실패 | Ollama 모델 미다운로드 | `ollama pull gemma4:e4b` 실행 |
| Pairing 실패 | 요청 코드 불일치 | 최신 Pairing 요청을 다시 확인 |

!!! note
    OpenClaw는 자주 업데이트되는 서비스이므로 명령어, 설정 항목, 화면 구성이 변경될 수 있습니다. <br>문서와 다른 문제가 발생하면 [OpenClaw 공식 문서](https://docs.openclaw.ai)를 먼저 확인하세요.

---

## **12단계 — 보안 주의사항**

!!! warning
    - Gateway 토큰은 외부에 공개하지 않습니다. 서비스 URL과 토큰을 알면 누구나 대시보드에 접속할 수 있습니다.
    - Telegram 봇 토큰, Pairing Code는 문서나 채팅에 남기지 않습니다.
    - `allowedOrigins`에는 실제 사용하는 서비스 URL만 입력합니다.
    - 사용이 끝나면 워크로드를 **배포 중지**해 Gateway를 종료합니다. 외부 저장소를 연결하지 않았다면 종료 시 설치한 OpenClaw와 모델이 삭제됩니다.

---

<div style="text-align: center;" markdown>
[gcube CLI 시작하기 →](../gcube-cli/cli-overview.ko.md){ .md-button .md-button--primary }
[워크로드 사용하기 →](../workload/workload-dashboard.ko.md){ .md-button }
</div>
