## 1. Copilot for Security의 Plugin

Security Copilot은 여러 데이터 소스로 부터의 데이터를 처리하여 빠르고 의미있는 대답을 내놓습니다. 기본적으로는 Micosoft의 보안 솔루션들과 연동하기 쉽게 Plugin들을 미리 제공하고 있습니다. 하지만, 보안 운영과 조사하는 환경에서는 여러 다른 보안 Tool들을 함께 사용하시는 경우가 많을 겁니다. 따라서, Gen AI 기반으로 보안 업무를 더욱 생산적으로 돕기 위해 3rd party 보안 Tool들도 Plugin 형태로 연동하여 Security Copilot에서 함께 사용할 수 있습니다.

아래 Prompt bar의 우측 아이콘이 Plugin 선택 후, 설정하고 추가할 수 있습니다.
![plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/plugin%20icon.png)

Plugin 은 4개의 영역으로 구분되어 있습니다.

  1) Microsoft [details](https://learn.microsoft.com/en-us/copilot/security/plugin-overview#microsoft-plugins)
  2) Non-Microsoft [details](https://learn.microsoft.com/en-us/copilot/security/plugin-overview#other-plugins)
  3) 웹 사이트
  4) 사용자 지정

Microsoft와 Non-Microsoft Plugin 모두 계속해서 추가될 예정이고 각 Plugin별 상세 기능 및 설정 방법은 위의 'details'의 링크에 설명되어 있습니다. 

![MS Plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Plugin1.png)

웹 사이트 Plugin은, 내부 환경의 Log 또는 데이터 기반의 답변 뿐 아니라, 관련 정보를 웹에서 참고하여 확인하고자 할 때 연동할 수 있습니다. 사용자 지정은, 위에서 제공되지 않은 다른 데이터를 연동하고자 할 때 사용할 수 있습니다.

![Web plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Plugin2.png)

yaml 또는 json 포맷으로 해당 서비스의 Manifest file을 생성하여 업로드해 주시면 바로 연동이 가능합니다.

![custom plugin](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Plugin3.png)


## 2. Plugin 생성 및 연동

먼저, 하나의 예시를 살펴보겠습니다. Have I Been Pwned 라는 서비스를 통해 빠르게 비밀번호가 유출되었는지 확인을 할 수 있는 Plugin을 연동해보겠습니다.

'사용자 지정' 부분에 새로운 Plugin이 연동되어 있는 것이 보이고, 활성화까지 되어있는 것을 알 수 있습니다. 이름과 간단한 설명까지 나와 있습니다.

![hibp1](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/hibp1.png)

Prompt bar에서 바로 선택할 수 있는 시스템 기능 옵션 리스트에도 검색이 됩니다.

![hibp2](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/hibp2.png)

이 Plugin을 선택하니, prompt bar에 정의된 대로 parameter를 받는 prompt가 알아서 작성됩니다.

![hibp3](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/hibp3.png)

parameter를 입력 후 prompt를 실행시켰더니, 아래와 같은 결과를 확인할 수 있었습니다. 상단의 'Chose Have I Been Pwned' 라는 문구를 통해서, 이 prompt의 결과는 Have I Been Pwned라는 Plugin을 선택해서 답변을 내 놓았다는 것을 확인할 수 있습니다. 그리고, 답변의 결과로서 해당 비밀번호가 유출되었는지에 대한 여부도 확인을 할 수 있었습니다.

![hibp4](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/hibp4.png)

이 작업을 위해서 아래의 Manifest file을 생성했습니다.

[hibp.yaml](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/plugins/hibp.yaml)

이 예시처럼 API를 통해 3rd Party 서비스와 Security Copilot을 연동하기 위해서는 manifest file을 생성하는 과정이 필요합니다. manifest file 생성하는 방법에 대해서는 Microsoft의 Learn 사이트에 상세한 정보가 공유되어 있습니다. [https://learn.microsoft.com/en-us/copilot/security/custom-plugins](https://learn.microsoft.com/en-us/copilot/security/custom-plugins)

Manifest File에는 크게 2개의 Key가 필요합니다. Descriptor 와 SkillGroups 입니다.
Descriptor에는 아래 표처럼, 여러 Field 값을 가질 수 있지만 'Required' 열에 'Yes'라고 표시된 Field는 필수로 작성이 필요하며, 그 외에는 경우에 따라 생략해도 괜찮습니다. Name은 사용자가 어떤 Plugin인지 확인하기 위해 직관적인 이름으로 짓는 것을 권장드립니다.

![Descriptor](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Descriptor.png)

SkillGroups의 경우, Format이 무엇이냐에 따라 Settings 또는 Skills의 Field 값이 요구됩니다. 위의 예시의 경우, API 포맷이었기 때문에 Settings만 작성하였습니다.

![SkillGroups](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/SkillGroups.png)

manifest file의 SkillGroups - Settings에는 해당 Plugin의 상세 정보를 포함한 OpenAPISpec의 URL를 입력하게 됩니다. 실제로 값을 불러오는 API의 Endpoint 어디인지, 그리고 어떤 Parameter를 받을지, 또는 어떤 에러 메세지를 출력할지 등 상세 정보들이 포함됩니다. 위의 예시에서 사용된 OpenAPISpec 파일은 아래에서 확인 가능합니다.

[hibp_openapispec.yaml](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/plugins/hibp_openapispec.yaml)

Plugin 은 1) API, 2) GPT, 3) KQL, 이렇게 3가지 방식이 있습니다. 위에서 살펴본 방식은 API 방식에 해당하며, API를 통한 외부 서비스를 연동하는 것뿐이 아니라, GPT 및 KQL방식을 통해 Prompt에 대한 답변의 정확도와 확장성을 확보할 수 있습니다. 

GPT와 KQL의 각각에 대한 설명은 [GPT - Plugin](https://learn.microsoft.com/en-us/copilot/security/plugin-gpt) [KQL - Plugin](https://learn.microsoft.com/en-us/copilot/security/plugin-kql) 에서 확인 가능합니다.

또한 Community에서 이미 만들어 놓은 Plugin 파일들과 그 외의 다른 정보들은 아래 GitHut에서 확인 가능합니다.
[Microsoft Copilot for Security](https://github.com/Azure/Copilot-For-Security/tree/main/Plugins) 
