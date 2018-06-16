## 시작 전 준비물 확인 ##

* [Windows Subsystem for Linux (WSL): Ubuntu](https://docs.microsoft.com/ko-kr/windows/wsl/install-win10)
* [Azure CLI](https://docs.microsoft.com/ko-kr/cli/azure/install-azure-cli)
* [Azure 무료 구독](https://azure.microsoft.com/ko-kr/free/)
* [Docker Hub 계정](https://hub.docker.com)


## 체크 아웃 ##

아래 명령어를 입력하여 애저 포탈에 필요한 스크립트를 준비합니다.

```bash
git checkout step-04
```


## 애저 펑션 인스턴스 생성 및 설치 ##

애저 CLI를 사용해서 애저 펑션 컨테이너 인스턴스를 설치하려면 우선 로그인을 해야 합니다. 아래 명령어를 이용해서 로그인 합니다.

```bash
az login
```

아래와 같은 메시지가 나올 경우 웹 브라우저를 이용해 로그인 절차를 마무리합니다.

![](images/04-deploying-through-azure-cli-01.png)

로그인이 끝나면 아래 명령어를 이용해서 애저 펑션 인스턴스를 생성합니다.

```bash
az functionapp create \
    -g [리소스 그룹 이름] \
    -n [애저 펑션 이름] \
    -s [스토리지 어카운트 이름] \
    -p [앱서비스 플랜 이름] \
    -i [도커 계정]/function_app
```

웹브라우저를 통해 `https://[애저 펑션 이름].azurewebsites.net/api/test?name=[아무거나]`를 입력하고 결과를 확인합니다.

![](images/04-deploying-through-azure-cli-02.png)
