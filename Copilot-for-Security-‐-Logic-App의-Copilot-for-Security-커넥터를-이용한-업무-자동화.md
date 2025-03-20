Logic Apps을 사용하면, 많은 작업을 자동화 시킬 수 있습니다. Security Copilot에 Prompt를 작성하고 답변을 받아 보는 것도 또 하나의 작업입니다. Logic Apps에 Security Copilot 커넥터가 지원되고 있으며, 이를 통해 Security Copilot 관리 포탈에 접속하지 않고도 자동을 Prompt를 실행시키고 그 결과를 다른 작업들하고 연동하는 식의 자동화를 구현할 수 있습니다.

![connector](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/copilot%20for%20security%20connector.png)

Logic App의 Copilot for Security Connector를 이용하여, 간단한 작업을 자동화 시켜보도록 하겠습니다.

## 1. Copilot for Security 커넥터 확인하기

먼저, 테스트 할 Logic App을 하나 생성합니다. 그리고, 아래 디자인 같이 Trigger로 Recurrence 하나와 Copilot for Security에 간단한 prompt를 작성한 Connector를 연결합니다.

![CfSConnector](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/CfSConnector.png)
  - Recurrence의 정보는 매일 또는 매주 월요일 등의 정보를 편의에 따라 설정합니다.
  - Copilot for Security는 ConnectionName을 지정해야 하는데, 따로 기억까지는 할 필요는 없으므로 Prompt 목적과 관련된 고유의 이름으로 지정합니다.

테스트를 위한 App이기 때문에, 저장 후 실행을 합니다. 그럼, 아래와 같이 Standard Portal에서 'Logic App'이라는 표시와 함께 하나의 세션이 실행된 것을 확인할 수 있습니다. Prompt 내용에 따라 스스로 Threat Intelligence 서비스를 선택하여 관련 데이터를 반환하게 됩니다.

![CfSConnectorResult](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/CfSConnectorResult.png)


## 2. 간단한 Logic App 구성해보기

그 다음에는, 위에서 테스트 한 내용을 응용한 App을 구성해 보겠습니다. [Microsoft Copilot for Security GitHub](https://github.com/Azure/Copilot-For-Security/tree/main/Logic%20Apps/ThreatBulletinCopilot) 에 공유된 자료를 이용하여 빠르게 구성할 수 있습니다.

"[**Deploy to Azure**](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2FCopilot-For-Security%2Fmain%2FLogic%2520Apps%2FThreatBulletinCopilot%2Fazuredeploy.json)" 를 클릭하면 리소스를 빠르게 배포할 수 있습니다.

위 리소스가 배포되면, Logic Apps에 ThreatBulletinCopilot 이라는 Logic App이 생성됩니다. 이를 클릭하면 아래와 같이 App이 이미 Design되어 있는 것을 확인할 수 있습니다. 최신 Threat Article을 정리해서 이메일에 HTML 형태로 전송하는 시나리오 입니다. 

![TBCopilot](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/TBLogicApp.png)
  - 가운데 Copilot for Security의 연결에 알람이 뜰 텐데요, 적절한 이름으로 새로운 연결을 구성해 줍니다.

Prompt들을 동일한 Session으로 연결해 주지 않는다면, 이전 Prompt의 결과를 하나의 Context로 이해하지 못하고 개별 Prompt가 진행됩니다. 따라서, 동일한 Context내에서는 SessionId로 연결이 필요합니다. 아래 번개 모양의 아이콘을 선택 후 'SessionId'를 선택하면, 이전 Prompt가 실행 된 Session을 받아오게 되어있습니다.

![SessionId](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/SessionId.png)

이 Logic App에 에러가 없다면, 저장 후 실행을 합니다. 그러면, 아래와 같이 Security Copilot의 Standalone Partal에서 3개의 Prompt가 하나의 Session에서 실행이 된 것을 알 수 있습니다. 

![TBResult1](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/TBCopilotResult1.png)

![TBResult2](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/TBCopilotResult2.png)

![TBResult3](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/TBCopilotResult3.png)

그리고, Logic App에서 지정한 대로 위 결과를 이메일로 HTML 형태로 전송할 것 까지 확인할 수 있습니다.

![Email](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/TBCopilotEmail.png)


이 외에도 다양한 업무 시나리오를 Logic Apps의 Copilot for Security Connector를 통해서 자동화를 시킬 수 있습니다.
