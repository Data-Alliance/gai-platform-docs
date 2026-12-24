# **컨테이너 터미널·SSH 접속**

배포된 워크로드의 컨테이너에 웹 터미널 또는 SSH로 접속합니다.

!!! tip
    컨테이너 내부에서 직접 명령어를 실행할 수 있습니다.<br> 모델 다운로드, 패키지 설치, 로그 확인 등 다양한 작업이 가능합니다.

---

## **시작 전 확인사항**

- 워크로드가 **실행** 상태여야 합니다.
- 아래 접속 방법 중 하나를 선택합니다.

| 방법 | 설명 |
|---|---|
| 컨테이너 터미널 (웹) | 별도 설치 없이 브라우저에서 바로 접속 |
| 터미널 내장 SSH | Windows 10 build 1809 이상, macOS, Linux 지원 |
| 외부 SSH 클라이언트 | GUI 기반 프로그램으로 터미널이 익숙하지 않은 경우 사용 |

---

## **접속 아이콘 위치**

1. 좌측 메뉴 **워크로드 배포 > 워크로드 관리**에서 워크로드 이름을 클릭해 상세 화면으로 이동합니다.
1. 노드 정보 아래 컨테이너 행 오른쪽의 아이콘을 사용합니다.
![001_ssh-terminal](img/ssh-terminal/001_ssh-terminal.png)

| 아이콘 | 기능 |
|---|---|
| 로그 (문서 아이콘) | 컨테이너 로그 확인 |
| 컨테이너 터미널 (>_ 아이콘) | 브라우저에서 웹 터미널 접속 |
| SSH 접속 (열쇠 아이콘) | SSH 접속 정보 등록·확인 |

---

## **컨테이너 터미널 (웹)**

1. 컨테이너 행의 **컨테이너 터미널** 아이콘을 클릭합니다.
1. 새 탭에 터미널이 열리면 바로 명령어를 입력합니다. (아래는 `nvidia-smi` 실행 예시)
![002_ssh-terminal](img/ssh-terminal/002_ssh-terminal.png)

!!! tip
    **로그** 아이콘도 새 탭에서 컨테이너 로그를 엽니다. ([워크로드 관리 및 상세](workload-detail.ko.md))

---

## **SSH 접속 정보 확인**

1. 컨테이너 행의 **SSH 접속** 아이콘을 클릭합니다.
1. **컨테이너 SSH 접속** 팝업에서 **공인IP 조회** 버튼을 클릭하면 현재 PC의 공인 IP가 입력됩니다.
![003_ssh-terminal](img/ssh-terminal/003_ssh-terminal.png)

1. **등록** 버튼을 클릭하면 공인 IP가 등록되고 SSH 접속 정보가 표시됩니다.
1. **컨테이너 SSH 접속** 팝업에서 아래 정보를 확인합니다.
![004_ssh-terminal](img/ssh-terminal/004_ssh-terminal.png)

| 항목 | 설명 |
|---|---|
| SSH 접속 주소 | SSH 접속에 사용할 도메인 주소 (`entry.gcube.ai`) |
| SSH 접속 포트 | SSH 접속 포트 번호 |
| 사용자 아이디 | SSH 로그인 계정명 |
| 사용자 비밀번호 | SSH 로그인 비밀번호 (복사 아이콘으로 복사) |
| 공인 IP 주소 | 등록한 공인 IP |
| SSH 접속 명령 | 터미널에 그대로 붙여넣을 수 있는 접속 명령 (복사 아이콘 제공) |

!!! warning
    공인 IP 주소가 변경되면 팝업의 **삭제** 버튼으로 접속 정보를 삭제한 뒤 다시 등록해야 합니다.

---

## **SSH 접속 방법**

### **방법 1 — 터미널 내장 SSH (Windows / macOS / Linux)**

1. 터미널(명령 프롬프트, PowerShell, Terminal)을 실행하고 아래 명령어를 입력합니다.

    ```bash
    ssh -p [SSH 접속 포트] [사용자 아이디]@[SSH 접속 주소]
    ```

    예시:
    ```bash
    ssh -p 34000 us000000_abcde@entry.gcube.ai
    ```

2. 비밀번호를 입력하면 접속이 완료됩니다. (입력 시 화면에 표시되지 않습니다.)

    ![스크린샷: 터미널 SSH 접속 완료 화면](img/ssh-terminal/006_터미널_SSH_접속_완료_화면.png)

---

### **방법 2 — 외부 SSH 클라이언트**

터미널이 익숙하지 않은 경우 GUI 기반의 외부 SSH 클라이언트를 사용할 수 있습니다.<br> 자주 사용되는 프로그램은 아래와 같습니다.

| 프로그램 | 플랫폼 | 비용 | 다운로드 |
|---|---|---|---|
| PuTTY | Windows | 무료 | [putty.org](https://www.putty.org) |
| MobaXterm | Windows | 무료 (Home Edition) | [mobaxterm.mobatek.net](https://mobaxterm.mobatek.net) |
| Bitvise SSH Client | Windows | 무료 | [bitvise.com](https://www.bitvise.com/ssh-client) |
| Termius | Windows / macOS / Linux | 무료 (Starter 플랜, 일부 기능 유료) | [termius.com](https://termius.com) |

!!! note "PuTTY 접속 예시"
    1. PuTTY를 실행합니다.
    2. **Host Name**에 SSH 접속 주소(예: `entry.gcube.ai`)를 입력하고 **Port**에 SSH 접속 포트(예: `34000`)를 입력합니다.
    3. Connection type을 **SSH**로 선택 후 **Open**을 클릭합니다.
    4. `login as:`에 사용자 아이디, 이어서 비밀번호를 입력합니다. (비밀번호 입력 시 화면에 표시되지 않습니다.)

    ![스크린샷: PuTTY 접속 설정 화면](img/ssh-terminal/007_PuTTY_접속_설정_화면.png)

    ![스크린샷: PuTTY 로그인 완료 화면](img/ssh-terminal/008_PuTTY_로그인_완료_화면.png)

---

## **접속 후 활용 예시**

| 작업 | 명령어 예시 |
|---|---|
| AI 모델 다운로드 | `ollama pull deepseek-r1:8b` |
| 패키지 설치 | `pip install [패키지명]` |
| 컨테이너 로그 확인 | `tail -f /var/log/[서비스명].log` |
| GPU 상태 확인 | `nvidia-smi` |
| 프로세스 확인 | `ps aux` |

!!! warning
    SSH 접속 정보(비밀번호)는 외부에 공유하지 마세요. 워크로드를 다시 배포하면 접속 정보가 변경될 수 있습니다.

---

<div style="text-align: center;" markdown>
[다음: VS Code 익스텐션 →](vscode-extension.ko.md){ .md-button .md-button--primary }
</div>