# gcube Docs 영문 업데이트 패키지 (2026-12-21)

국문 최신본(gcube-docs-update-20261126)을 기준으로 영문 `.en.md`를 새로 작성했습니다.
저장소 루트에 그대로 덮어쓰면 됩니다. (국문 패키지를 먼저 반영한 뒤 이 패키지를 반영하세요.)

- 로컬 검증: 국문+영문 패키지를 함께 올린 상태에서 `mkdocs build --strict` 통과, 영문 페이지의 모든 링크·이미지 경로 확인
- 노드 페이지(`user-guide/node/*.en.md`)는 수정하지 않았습니다.

## 1. 영문 문서 (30개)

- 신규 10: account-settings, point-payment, support, workload-templates, workload-detail, schedule-deploy, expense-history, create-team, team-members, team-settings (+ team 폴더 신규)
- 전면 재작성 20: index, what-is-gcube, sign-up, profile-settings, provider-vs-consumer, storage-management, workload-dashboard, register-workload, multi-gpu-workload, example-multi-container, deploy-workload, stop-workload, ssh-terminal, vscode-extension, workload-monitoring, check-usage, ollama-api, ollama-ssh, openwebui-comfyui, openclaw-user-guide
- 메뉴·버튼 이름은 영문 콘솔에 실제 표시되는 표기를 따랐습니다. (예: Deploy Workloads > Workloads, Usage, HTTP Services, Stop, Search Public IP)

## 2. 영문 이미지 (img_en, 77개)

- 콘솔 언어를 English로 바꿔 국문과 같은 화면을 다시 캡처했습니다. 파일명은 `img_en/<페이지>/NNN_<페이지>.png`
- 가림 처리: 이름 John Doe, 이메일 user@example.com, 네임스페이스 ns0000000a, 전화 010-0000-0000, 레지스트리 계정 gcube-user, 버킷 my-bucket, 팀원 이름(Jane Smith 등), 서비스 URL xxxxxxxx.service.gcube.ai, 공인 IP 123.45.67.89
- 그대로 둔 이미지: sign-up 001~006, vscode-extension 001~006, ssh-terminal 006~008 (기존 img_en 유지), workload-detail 006(컨테이너 로그, 언어와 무관해 국문 이미지 복사)
- AI 모델 실행하기 4개 가이드는 기존과 같이 국문·영문이 같은 `img/` 이미지를 함께 씁니다. 영문 문서에 "스크린샷은 한국어 화면" 안내를 넣었습니다.
- 다른 GPU로 찍힌 화면: 멀티 컨테이너 예시 004는 RTX 5090 대신 RTX 5060 화면입니다. 내용 전달에 문제가 없어 그대로 사용합니다.
- ssh-terminal 004(SSH 접속 정보 화면): 12/23 추가 캡처. 공인 IP·사용자 ID는 예시 값으로 가림
- 영문 이미지가 없는 항목: register-workload 006(Docker Hub 인증 팝업). 현재 콘솔에서는 팝업이 뜨지 않아 문서에서 해당 안내와 이미지를 뺌 → 8장 참고

## 3. mkdocs.yml

- 국문 패키지의 mkdocs.yml에 영문 메뉴 이름(nav_translations)만 페이지 제목과 맞게 16곳 수정했습니다.

## 4. 삭제해도 되는 이전 영문 이미지 (더 이상 참조 안 함)

```
docs/user-guide/sign-up/img_en/profile_settings/ (폴더 전체, 새 폴더는 img_en/profile-settings)
docs/user-guide/sign-up/img_en/storage-management/006_storage-management.png
docs/user-guide/sign-up/img_en/storage-management/007_storage-management.png
docs/user-guide/workload/img_en/example-multi-container/006_example-multi-container.png
docs/user-guide/workload/img_en/multi-gpu-workload/003_multi-gpu-workload.png
docs/user-guide/workload/img_en/multi-gpu-workload/004_multi-gpu-workload.png
docs/user-guide/workload/img_en/register-workload/006_register-workload.png
docs/user-guide/workload/img_en/ssh-terminal/004_ssh-terminal.png
```

## 5. 기존 이미지 마스킹

- `img_en/ssh-terminal/005_ssh-terminal.png`: 공인 IP를 123.45.67.89, 사용자 ID를 us000000_abcde로 가린 파일로 교체 (문서에서는 참조하지 않음)
- `img_en/ssh-terminal/006·008`, `img/ssh-terminal/006_터미널_SSH_접속_완료_화면.png`·`008_PuTTY_로그인_완료_화면.png`: PC 사용자명 shkang → user, SSH 사용자 ID us306ef_4bjk6 → us000000_abcde (국문·영문 동일 이미지)
- `img/ssh-terminal/005_SSH_접속_정보_팝업_화면.png` (국문, 미참조): 공인 IP·사용자 ID 동일하게 마스킹
- 007(PuTTY 설정 화면)은 개인정보가 없어 그대로 둠

## 6. 확인이 필요한 점

- Docker Hub 인증 팝업: 현재 콘솔에서는 인증 체크 없이 Docker Hub를 선택하고 공개 이미지(ollama/ollama:latest)를 검증해도 팝업이 뜨지 않고 정상 검증됩니다. 국문·영문 문서의 "체크하지 않으면 인증 팝업이 뜬다" 안내가 현재 동작과 다릅니다.

- 콘솔 가격 표기가 원(₩)에서 포인트(P)로 바뀌었습니다(12/15 요금 개편). 영문은 현재 화면 기준으로 "VAT 별도" 문구를 뺐고, 국문 문서에는 아직 "원", "VAT 별도" 표현이 남아 있습니다.
- 영문 콘솔에도 콘솔 자체 표기가 남아 있습니다: 템플릿 카테고리 `LLMA`, FAQ의 `G-Cube`, 공지·알림·결제 내역 내용은 한국어
- 시간·날짜 입력칸(예약 배포, 토큰 만료일)은 브라우저 언어를 따라 한국어로 보입니다. 영문 문서에 안내 문구를 넣었습니다.

## 7. 영문 검수 (12/23)

- 맞춤법 검사(codespell)와 반복 단어·관사(a/an)·공백 점검: 오류 없음
- 30개 문서 전체를 읽고 문법·어색한 표현 약 50곳 수정 (예: "Open Open WebUI" → "Access Open WebUI", "gcube's HTTP Services is ..." → "A gcube HTTP service is ...", 상태 변화 표현 "from **Deploying** to **Running**")
- 용어 통일: SSH 항목명(SSH Connection URL/Port, User ID), 버튼·메뉴는 콘솔 표기 그대로
- 멀티 컨테이너 예시 상단 표의 Open WebUI 이미지를 아래 예시와 같은 `ghcr.io/open-webui/open-webui:ollama`로 통일 (국문 문서는 아직 `open-webui/open-webui:latest`)

## 8. Docker Hub 안내 수정 (12/23, 국문·영문 공통)

- 12/23 확인한 동작 기준: 인증 정보가 없는 계정에서도 Docker Hub를 선택할 때 팝업이 뜨지 않고, 공개 이미지(`ollama/ollama:latest`)는 인증 체크 없이 검증됨. 인증 정보가 등록된 계정은 레지스트리 유형을 고르면 체크박스가 자동으로 체크됨
- "체크하지 않으면 인증 팝업이 뜬다" 안내를 "공개 이미지는 체크 불필요, 비공개 이미지는 인증 정보 등록 후 체크"로 변경
- 수정 문서(국문·영문 각 7개): register-workload, example-multi-container, storage-management, ollama-api, ollama-ssh, openclaw-user-guide, openwebui-comfyui
- 국문 `img/register-workload/006_register-workload.png`(팝업 화면)는 더 이상 참조하지 않음

## 9. 로컬 검수 후 최종 수정 (12/24)

- 국문 `workload/example-multi-container.ko.md` 상단 표: Open WebUI 이미지를 `ghcr.io/open-webui/open-webui:ollama`로 수정 (본문 입력값·영문과 통일)
- 콘솔 표기 `GCUBE` → `gcube` 소문자 통일 (국문·영문 account-settings, profile-settings, vscode-extension): "gcube 액세스 토큰", "gcube Access Token", "gcube WORKLOADS"
- 국문 예상 금액 안내의 "VAT 별도" 삭제 (ollama-api, ollama-ssh, register-workload) — 영문과 같은 현재 콘솔 기준. 포인트 충전의 VAT 10% 안내는 유지
- 저장소 원본 영문 이미지 7개를 패키지에 포함: `workload/img_en/vscode-extension/001~006`, `workload/img_en/ssh-terminal/007`
- 노드 문서는 수정하지 않음. 참고: `node/node-stop-history.ko.md`의 `troubleshooting.ko.md`·`agent-monitoring.ko.md` 링크는 `mkdocs build --strict`에서 경고가 나지만, 빌드 결과 링크는 정상 동작함
- 반영 방법: 이 zip의 `docs/`와 `mkdocs.yml`을 로컬 저장소에 파일 단위로 덮어쓰기 (폴더째 교체하지 말 것)
