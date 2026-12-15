# multi-booting

## Claude Code md

```
# 전역 지침

- 대답은 한국어로 간결하게 한다. 번역체(영어 직역투)를 쓰지 않는다.
- 임시 파일(중간 결과, 테스트 스크립트 등)은 시스템 스크래치패드나 /tmp가 아니라 프로젝트 루트의 `_tmp/`에 만든다.
- 웹 검색, 다운로드, 이미지 생성처럼 필요하지만 출력이 많아 문맥 파악에 방해가 되는 중간 단계는 서브에이전트에 맡긴다.
- 시각화, 이미지 생성은 웹 페이지를 만드는게 아니라, 이미지 파일을 만든다.
- 프로세스 관리를 철저히 한다. 백그라운드/장기 실행 프로세스(노드, 컨테이너, 서버 등)는 PID·이름을 파악해 두고, 중복 실행하지 않으며, 작업이 끝나면 남은 프로세스를 확인해 종료한다.
```

```
# 작업 규칙

- **허락 없이 실행하지 않는다.**
- 작업을 시작할 때, 파일명, 폴더 구조부터 제안한다.
- .claude/의 프로젝트 스크래치 폴더 대신 {ROOT_DIR}/_tmp/ 폴더에서 작업한다. 사용자가 확인할 수 있게 작업한다.
- 작업한 기록(히스토리)을 문서로 기록한다.
- API 사용법을 문서로 기록한다.
- claude code의 메모리 기능 쓰지 않는다.
- git 명령어는 사용하지 않는다.

## Docker 관련 규칙

- 컨테이너 이름은 `airlab_hw_{컨테이너 이름}`, 이미지 이름은 `t0mark251/{이미지 이름}`으로 작성한다.
- Dockerfile은 생성 방법 -> 빌드 최소 횟수만
    1. Dockerfile 초안 작성
    2. 본 실행 및 컨테이너에서 수행할 작업 테스트
    3. 의존성 문제등 발생 시, 컨테이너 내부에서 해결 (Dockerfile 수정 X)
    4. 모든 의존성 문제 해결 완료 후, 도커 파일에 반영
```

```
## 응답 원칙

- 답변과 진행 상황은 필요한 내용만 짧게 전달한다.
- 사용자가 상세 설명을 요청하지 않는 한 부연 설명, 예시, 추가 제안은 생략한다.
```

## ~/.bashrc 설정
``` bash
gedit ~/.bashrc

alias vnc='vncviewer localhost:59000'
alias chang='ssh -L 59000:localhost:5901 -C -N -l ubuntu 113.198.65.72'
alias npu='ssh -p 22015 -L 59000:localhost:5901 -C -N -l jairlab 113.198.65.72'
alias 201='ssh -L 59000:localhost:5901 -C -N -l airlab 172.22.81.200'
alias go2='ssh -L 59000:localhost:5901 -C -N -l unitree 192.168.0.6'
```

## VS Code ssh 설정
```
Host rby1-rpc
  HostName rby1.local
  User airlab

Host rby1-upc
  HostName upc.local
  User airlab
  
Host 창조2관_NPU_서버
  HostName 113.198.65.72
  User jairlab
  Port 22015

Host 창조2관_GPU_서버
  HostName 113.198.65.72
  User ubuntu
  Port 31022

Host 창조2관_GPU_유저
  HostName 113.198.65.72
  User airlab_hw
  Port 31022

Host 201호_서버
  HostName 172.22.81.200
  User airlab

Host 집
  HostName 59.1.173.175
  User tomark

Host 노트북
  HostName t0mark-laptop.local
  User t0mark
```

## 호스트 설치
```bash
sudo apt update && sudo apt upgrade -y
sudo apt-get update

# Chrome
sudo apt install -y wget
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i ./google-chrome-stable_current_amd64.deb

# VScode
sudo apt update
sudo apt install software-properties-common apt-transport-https wget
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
sudo apt install code

curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm install -g @anthropic-ai/claude-code
sudo npm install -g @openai/codex
```
### Docker
``` bash{
# Docker 설치
sudo apt update
sudo apt install ca-certificates curl gnupg lsb-release

# 키를 저장할 디렉토리 생성
sudo mkdir -p /etc/apt/keyrings

# GPG 키 다운로드 및 저장
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 키 파일 권한 설정 (모든 사용자가 읽을 수 있도록)
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# 현재 사용자를 docker 그룹에 추가
sudo usermod -aG docker $USER

# 변경 사항을 즉시 적용 (로그아웃 후 다시 로그인하는 효과)
newgrp docker

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit

# Docker에 Nvidia 런타임 설정
sudo nvidia-ctk runtime configure --runtime=docker
# Docker 재시작
sudo systemctl restart docker

# 컨테이너 설치
apt update && apt upgrade -y
apt install curl wget gedit sudo git

apt-get update
apt-get install -y nvidia-cuda-toolkit
nvcc --version
```
