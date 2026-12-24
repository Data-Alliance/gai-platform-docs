# gcube Docs 업데이트 패키지 (2026-11-02)

이 폴더는 `data-alliance/gai-platform-docs` 저장소 루트 구조와 같습니다.
압축을 풀어 저장소 루트에 그대로 덮어쓰면 됩니다. (국문 `.ko.md`만 수정, 영문 `.en.md`는 미수정)

- 로컬 검증: `mkdocs build --strict` 통과
- 이미지: 콘솔 실제 화면 캡처 이미지 77개(일부 화면은 여러 페이지에서 재사용). 이메일·전화·이름·토큰·버킷명은 예시 값으로 가림 처리
- 문서 안 `<!-- TODO(...) -->` 주석 5곳(모두 노드 관련): 남은 확인·재캡처 위치 (빌드 결과에는 보이지 않음)
- 2차 반영(14:51 답변): 동시 배포, 실행 중 수정 불가, 예약 실패 처리, 포인트 정의, 팀 권한·초대, 팀 보관 설명 제거, 지출 내역 팀 기준, 저장소 등록일시, 환경 설정 즉시 저장, 결제 영수증·관리 설명 제거, 수상 공식 명칭, 예시를 GitHub 이미지로 변경

## 1. 신규 파일 (11)

| 파일 | nav 제목 |
| --- | --- |
| docs/user-guide/sign-up/account-settings.ko.md | 액세스 토큰 및 알림 설정 |
| docs/user-guide/sign-up/point-payment.ko.md | 포인트 충전 및 결제 내역 |
| docs/user-guide/sign-up/support.ko.md | 고객 지원 및 공지사항 |
| docs/user-guide/workload/workload-templates.ko.md | 워크로드 템플릿 |
| docs/user-guide/workload/workload-detail.ko.md | 워크로드 관리 및 상세 |
| docs/user-guide/workload/schedule-deploy.ko.md | 예약/스케줄 배포 |
| docs/user-guide/workload/expense-history.ko.md | 워크로드 지출 내역 |
| docs/user-guide/team/create-team.ko.md | 팀 만들기 및 전환 (신규 섹션 "팀으로 사용하기") |
| docs/user-guide/team/team-members.ko.md | 멤버 초대 및 역할 |
| docs/user-guide/team/team-settings.ko.md | 팀 설정 |
| docs/user-guide/node/node-stop-history.ko.md | 노드 중지 이력 |

## 2. 수정 파일 (24 + mkdocs.yml)

- 전면 개편: register-workload, multi-gpu-workload, deploy-workload, ssh-terminal(제목 "컨테이너 터미널·SSH 접속"), workload-monitoring, check-usage, stop-workload, workload-dashboard, profile-settings, storage-management(제목 "설정 (레지스트리 인증·외부 저장소)"), provider-vs-consumer(제목 "배포 모드와 공유 모드"), node-dashboard, connect-node, sharing-info, check-income
- 부분 수정: index, what-is-gcube, sign-up, example-multi-container, vscode-extension, check-monitoring(다음 버튼), ollama-api, ollama-ssh, openwebui-comfyui, README.md
- mkdocs.yml: nav 신규 11페이지 + "팀으로 사용하기" 섹션, 제목 변경, `nav_translations` 영문 제목 추가, `extra.homepage` → https://gcube.ai/

## 3. 교체된 이미지 (같은 파일명 덮어쓰기)

workload-dashboard 001~003, deploy-workload 002, stop-workload 001, register-workload 001~006(+007~011 신규), check-usage 001~003, workload-monitoring 001~002, deploy-workload 001, profile-settings 001~003, storage-management 001~005, node-dashboard 001, sharing-info 001, check-income 001, connect-node 001

## 4. 삭제해도 되는 이전 이미지 (더 이상 참조 안 함)

```
docs/user-guide/sign-up/img/profile-settings/004_profile-settings.png
docs/user-guide/sign-up/img/storage-management/006_storage-management.png
docs/user-guide/sign-up/img/storage-management/007_storage-management.png
docs/user-guide/workload/img/multi-gpu-workload/001_컨테이너_설정_화면.png
docs/user-guide/workload/img/multi-gpu-workload/002_레플리카_수량_화면.png
docs/user-guide/workload/img/multi-gpu-workload/003_GPU_선택_화면.png
docs/user-guide/workload/img/multi-gpu-workload/004_총_예상_금액_화면.png
docs/user-guide/workload/img/ssh-terminal/001_워크로드_세부_정보_화면.png
docs/user-guide/workload/img/ssh-terminal/002_파드_상태_실행_확인_화면.png
docs/user-guide/workload/img/ssh-terminal/003_컨테이너_SSH_버튼_화면.png
docs/user-guide/workload/img/ssh-terminal/004_컨테이너_SSH_접속_화면.png
docs/user-guide/workload/img/ssh-terminal/005_SSH_접속_정보_팝업_화면.png
docs/user-guide/workload/img/example-multi-container/001_첫_번째_컨테이너_설정_화면.png
docs/user-guide/workload/img/example-multi-container/002_컨테이너_추가_버튼_화면.png
docs/user-guide/workload/img/example-multi-container/003_두_번째_컨테이너_설정_화면.png
docs/user-guide/workload/img/example-multi-container/004_GPU_선택_화면.png
docs/user-guide/workload/img/example-multi-container/005_총_예산_금액_화면.png
docs/user-guide/workload/img/example-multi-container/006_배포_상태_탭_화면.png
docs/user-guide/node/img/node-dashboard/002_node-dashboard.png
docs/user-guide/node/img/node-dashboard/003_node-dashboard.png
docs/user-guide/node/img/sharing-info/002_sharing-info.png
docs/user-guide/node/img/connect-node/002_connect-node.png
```

## 5. 아직 남은 재캡처·확인 (TODO 5곳 (모두 노드 관련))

| 위치 | 필요 조건 |
| --- | --- |
| check-income 002~004, node-dashboard·sharing-info 노드 화면 | 노드가 연결된 계정 |
| sharing-info 노드 상태, node-stop-history '구분' 값 | 별도 설명 예정 |

## 6. 신규 캡처 (실행 중 워크로드)

workload-detail 005(실행 중 상세·HTTP 서비스)·006(로그), ssh-terminal 002(웹 터미널)·003(공인 IP 등록 팝업)·004(SSH 접속 정보), workload-monitoring 003(그래프)

## 7. 3차 반영

stop-workload 002(종료 확인 팝업)·003(종료 상태), example-multi-container 001~005 신규 캡처(이전 한글 파일명 이미지 6개 대체)

## 8. 4차 반영 (2026-11-03)

수정한 md가 참조하지만 이번에 바꾸지 않은 기존 이미지 65개를 패키지에 포함했습니다(업로드된 기존 docs 원본). 노드 페이지는 대상에서 제외했습니다.

- sign-up 001~006, vscode-extension 001~006
- ssh-terminal 006~008 (터미널·PuTTY 접속 화면)
- platform-guide: ollama-api 19개, ollama-ssh 15개, openwebui-comfyui 16개

## 9. 5차 반영 (2026-11-25) — AI 모델 실행하기 실행 검증·재캡처

gcube 콘솔에서 각 가이드를 실제로 실행해 확인하고, 문제가 있던 부분을 본문에서 고쳤습니다. 테스트 워크로드 3개(ollama, openwebui-comfyui, openclaw)는 모두 **배포 중지(종료)** 했습니다.

| 페이지 | 검증 결과 | 주요 수정 |
| --- | --- | --- |
| ollama-api | RTX 5060에서 deepseek-r1:8b 실행 → Chatbox 연결·대화 성공 | 모델 크기 4.7GB→5.2GB, 서비스 URL 위치(HTTP 서비스)·포트(외부 포트) 안내, Docker Hub 인증 체크박스, 종료 상태 표기, admonition 들여쓰기, 예시 질문 교체 |
| ollama-ssh | llama3 실행·대화 성공(웹 터미널) | 제목, claude.ai 링크 제거, 접속 주소 entry.gcube.ai, 선택 설정 표 최신화, PuTTY 공식 링크, 웹 터미널 대안 안내 |
| openwebui-comfyui | RTX 5090에서 Bllossom 한국어 대화 + ComfyUI(SDXL-Lightning) 이미지 생성 성공 | PyTorch cu118→cu128, `pip -U huggingface_hub` 제거(Open WebUI 의존성 충돌), `hf download` 사용, "does not support tools" 해결(함수 호출=레거시), Open WebUI 0.13 새 이미지 설정 화면(연결 추가 + 워크플로 JSON 업로드) 반영, 6단계(종료) 추가 |
| openclaw-user-guide (패키지에 신규 포함) | 설치·온보딩·Gateway 실행·서비스 URL로 Control UI 로그인 화면까지 확인 | 비어 있던 heredoc 제거→설정 스크립트로 교체, 서비스 URL이 `https://xxxx.service.gcube.ai:포트`임을 반영, `trustedProxies` 필수 설정 추가, tzdata 멈춤·npm allowScripts 대응, 비대화형 온보딩 명령 추가, wizard/meta 노이즈 제거 |

- 이미지: ollama-api 01~19, ollama-ssh 01~10·13~15, openwebui-comfyui 01~20(17~20 신규, 16은 .jpg→.png), open-claw 001·013 교체 + 015 신규
- 기존 이미지 유지: ollama-ssh 11·12(PuTTY 화면), open-claw 002~005·009~012·014
- 삭제해도 되는 이전 이미지: `docs/user-guide/platform-guide/img/openwebui-comfyui/opencomfy_16.jpg`, `img/open-claw/006_node설치.png`, `img/open-claw/008_node설치.png`(미참조)

### 확인 결과 반영 (2026-11-25 답변)

- OpenClaw 토큰 입력 이후(대시보드 내부·에이전트 대화·Telegram): 기존 이미지(012·014)와 설명 유지
- OpenClaw 권장 사양: VRAM 8GB 이상 + RAM 32GB 이상 (예: TIER3 RTX 4060 Ti / RAM 32GB, TIER2 RTX 5090 / RAM 63GB). RTX 5060(RAM 16GB)에서는 Gateway 실행 후 터미널 연결이 끊기는 현상이 있었음
- PuTTY 화면(ollama-ssh 11·12, open-claw 003): 기존 이미지 유지
- Open WebUI 관리자 계정 생성 화면: 생성 전 화면(opencomfy_07)만 사용

## 10. 6차 반영 (2026-11-26) — 오탈자·형식 검수

노드 페이지를 제외한 국문 문서 전체를 검수했습니다. (`mkdocs build --strict` 통과, 렌더 결과에 마크다운 문법 노출 없음)

- 형식: 제목 굵게 표기 통일(platform-guide 4개, what-is-gcube, vscode-extension), 줄끝 공백 제거, 줄바꿈 누락(`<br>`) 보완, 표·이미지 사이에서 번호가 1로 다시 시작하던 목록을 ①~④ 단계로 정리(openwebui-comfyui 5-3), 이미지 대체 텍스트를 파일명 대신 화면 설명으로 변경(ollama-api·ollama-ssh)
- 용어: 크레딧 → 포인트, 파드 상태 → 워크로드 상태, VSCode → VS Code, 엑세스 → 액세스, 디렉토리 → 디렉터리, LLaMA3 → Llama 3
- 맞춤법: 따라하기 → 따라 하려면, 해두세요/비워두면 → 해 두세요/비워 두면, 닫게되면 → 닫으면, 고 동시성 → 고동시성 등
- 내용 오류: multi-gpu 활용 예시 A100 × 8 용량(640GB → 320GB), register-workload Docker Hub 안내를 인증 체크박스 방식에 맞게 수정, sign-up 이메일 가입 안내 보완, ollama-ssh 대화 예시를 실제 캡처 화면과 일치시킴, Chatbox 단계 설명을 현재 화면 기준으로 다시 씀
- 일관성: 메뉴 이름 "ComfyUI + WebUI 실행하기" → "Open WebUI + ComfyUI 실행하기"(mkdocs.yml nav·nav_translations·페이지 제목), Ollama 두 페이지에 다음 페이지 버튼 추가
- 콘솔 표기 그대로 둔 항목(콘솔 쪽 오탈자로 보임): `스케쥴링`(→ 스케줄링), `이용율`(→ 이용률), 템플릿 카테고리 `LLMA`(→ LLM)
