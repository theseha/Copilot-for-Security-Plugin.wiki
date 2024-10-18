## 1. Copilot for Security의 Plugin

Security Copilot은 여러 데이터 소스로 부터의 데이터를 처리하여 빠르고 의미있는 대답을 내놓습니다. 기본적으로는 Micosoft의 보안 솔루션들과 연동하기 쉽게 Plugin들을 미리 제공하고 있습니다. 하지만, 보안 운영과 조사하는 환경에서는 여러 다른 보안 Tool들을 함께 사용하시는 경우가 많을 겁니다. 따라서, Gen AI 기반으로 보안 업무를 더욱 생산적으로 돕기 위해 3rd party 보안 Tool들도 Plugin 형태로 연동하여 Security Copilot에서 함께 사용할 수 있습니다.

아래 Prompt bar의 우측 아이콘이 Plugin 선택 후, 설정하고 추가할 수 있습니다.
![plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/plugin%20icon.png)

Plugin 은 4개의 영역으로 구분되어 있습니다.

  1) Microsoft [details](https://learn.microsoft.com/en-us/copilot/security/plugin-overview#microsoft-plugins)
  2) Non-Microsoft [details](https://learn.microsoft.com/en-us/copilot/security/plugin-overview#other-plugins)
  3) 웹 사이트
  4) 사용자 지정

Microsoft와 Non-Microsoft Plugin 모두 계속해서 추가될 예정이고 각 Plugin별 상세 기능 및 설정 방법은 위의 'details'의 링크에 설명되어 있습니다. 

![MS Plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Plugin1.png)

웹 사이트 Plugin은, 내부 환경의 Log 또는 데이터 기반의 답변 뿐 아니라, 관련 정보를 웹에서 참고하여 확인하고자 할 때 연동할 수 있습니다. 사용자 지정은, 위에서 제공되지 않은 다른 데이터를 연동하고자 할 때 사용할 수 있습니다.

![Web plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Plugin2.png)

yaml 또는 json 포맷으로 해당 서비스의 Manifest file을 생성하여 업로드해 주시면 바로 연동이 가능합니다.

![custom plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Plugin3.png)


## 2. Plugin 생성 및 연동

custom plugin에는 3가지 형태가 있습니다.
  1) API
  2) GPT
  3) KQL

