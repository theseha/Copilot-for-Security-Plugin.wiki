Security Copilot은 기본적으로 Prompt 기반으로 보안에 관련된 정보를 찾거나 조사 및 분석을 하는 Tool 입니다. 따라서, Prompt 작업을 간소화 및 자동화 시킨다면 더 많은 효율성을 확보할 수 있습니다. 이를 도울 수 있는 기능이 Promptbook이라는 것이 있습니다. Prompt 2개 이상을 한번에 동작시키는 방식입니다. 

하나의 Promptbook을 예시로 확인하면, 아래는 Microsoft 365 Defender 를 통해 Incident를ecurity Copilot은 기본적으로 Prompt 기반으로 보안에 관련된 정보를 찾거나 조사 및 분석을 하는 Tool 입니다. 따라서, Prompt 작업을 간소화 및 자동화 시킨다면 더 많은 효율성을 확보할 수 있습니다. 이를 도울 수 있는 기능이 Promptbook이라는 것이 있습니다. Prompt 2개 이상을 한번에 동작시키는 방식입니다. 

## 1. Promptbook Overview

Standalone Portal에서 기본 Template으로 제공드리는 Promptbook이 있고, Customized promptbook을 새로 만들 수도 있습니다.
![Promptbook](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Promptbook.png)

하나의 Promptbook을 예시로 확인하면, 아래는 Microsoft 365 Defender 에서 탐지된 Incident를 조사할 때 사용할 만한 Promptbook인 것을 알 수 있습니다. 총 7개의 Prompt가 하나의 book으로 묶여 있고, 1번의 Prompt 부터 순차적으로 처리됩니다.
![Promptbook2](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Promptbook2.png)
  - 이 때, blank에 Defender Incident ID를 넣을 수 있도록 되어있습니다. 그리고, 첫번째 prompt에는 <Defender_Incident_ID>가 꺽쇠괄호로 표시되어 있는 것이 보입니다. 즉, 꺽쇠괄호는 Parameter를 받을 수 있는 Variable 역할을 하는 것을 알 수 있습니다. 이를 통해 Promptbook을 여러 상황에 알맞고 편하게 사용할 수 있습니다.
  - Prompt가 순차적으로 처리되기 때문에, 먼저 Incident에 대한 요약을 통해 상황을 이해하고, 관련된 Entity들을 확인하게 됩니다. Entity에는 ID, Device, IP Address 등 여러 데이터가 포함되어 있는데, 그 때 관련된 IP Address의 평판정보를 확인하고, 그 다음 ID와 Device의 상태 및 설정 정보 등을 차례대로 확인하게 됩니다. Security Copilot을 사용하기 전 기존에 수작업을 했던 순서에 맞게 Prompt를 book으로 정리해 둔 것이라 이해할 수 있습니다.

## 2. 반복적인 Triage-Investigation-Response 시나리오

보안팀의 업무 스펙트럼은 매우 넓기에 여러 Use Case를 생각해 볼 수 있습니다. Promptbook의 경우 Depth있는 작업을 모두 자동화시킬 때 사용한다기 보다는, 아침에 뉴스 요약본을 정리해서 받아 보는 Feed 처럼, 현재 보안 상태 또는 이슈 현황을 빠르고 간단하게 확인하기 위한 용도로 많이 쓰일 수 있을 것 같습니다. 따라서, 매번 사람이 직접 prompt를 하나하나 작성할 필요없이, 자동으로 처리해도 문제없는 시나리오에 적합하다고 볼 수 있습니다.

먼저, Incident를 모니터링하고 분석 및 대응 하는 과정을 살펴 보겠습니다.
![Incident Response Workflow](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/incidents-example-workflow.png)
  - 거의 대부분의 환경에서 이 Workflow대로 작업은 진행하지만 각 환경마다 사용하는 Tool과 Approach는 다를 수 있기 때문에, 자신의 환경에 맞는 독자적인 promptbook을 고려할 수 있습니다.
  - Security Copilot이 추후에 실제 Response 작업까지 수행할 수 있기를 기대하지만, 현재는 대체로 Triage/Investigation 단계에서 정보와 인사이트를 확인하는 범위 내에서 기능적 도움을 받을 수 있습니다.
  - 따라서, 아래의 질문들을 통해 어떻게 이를 활용할지 고민이 필요합니다. 아래 질문들에 대답하는 과정을 통해 어떤 부분을 Promptbook으로 자동화 시켜볼지 아이디어를 찾아낼 수 있습니다.
    
'Monitor'
    - 현재 어느 보안 Tool 들로부터 보안 모니터링을 하고 있는지?

    - 각 보안 Tool로 부터의 Log를 SIEM에 수집하여 모니터링하고 있는지? 아니면, 각 관리 Portal에서 확인하는 정도로 모니터링하고 있는지?

    - Incident 발생하기 전에 주기적으로 확인하는 보안 Log 또는 정보가 있는지? 있다면 그게 무엇인지?
    
'Triage'
    - Incident 발생 후, 어느 Process로 상황을 파악하는지? 

    - 이때 함께 확인하는 정보는 무엇인지? 

    - Threat Intelligence는 어디서 확인하는지?

  - 이 외에는 마지막으로 내부 보고용으로 Executive Summary를 작성하게끔 Prompt를 추가하면, 시간을 더 절약할 수 있습니다.

## 3. Promptbook에 Variable 사용

Promptbook을 만들기 위해서는 먼저 동일한 세션 내에서 prompt를 각각 실행합니다. 각 prompt 마다 좌측에 checkbox가 있는데, 필요한 prompt만 선택 또는 최상단의 checkbox 선택을 통해서 전체 prompt를 선택합니다. 그럼 상단 우측에 promptbook을 만들기 위한 아이콘을 선택합니다.
![pb](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Promptbook%20creation1.png)

Promptbook 만들기 창이 뜨면서, 이름/설명/프롬프트/권한 에 대해서 설정을 할 수 있습니다.
![pb2](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Promptbook%20creation2.png)
  - prompt는 '프롬프트 추가' 버튼을 통해 추가할 수 있고, 각 prompt의 우측에 마우스를 가져가면 편집 또는 삭제, 그리고 순서 이동을 할 수 있습니다.
  - prompt에 parameter를 받고 싶은 Variable을 넣고 싶다면, 띄어쓰기 없는 영어 변수를 생성하시고 <> (꺽쇠괄호) 로 감싸줍니다. 그럼, 아래 '필요한 입력' 항목에 Variable이 잘 인식되었는지 확인 가능합니다.
  - 마지막으로 이 promptbook을 본인 혼자 사용할지, Tenant내 모든 Security Copilot 사용자가 사용하게 할지 권한을 설정할 수 있습니다.

최상단 좌측 메뉴의 '프롬프트 북 라이브러리' 에서 전체 promptbook 리스트를 확인할 수 있습니다.
![pb3](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Promptbook%20creation3.png)

프롬프트 북 라이브러리에서 또는 Portal 첫 페이지의 Prompt 창에서 바로 Promptbook에 접근이 가능하며, 이를 실행시키면 요구되는 Parameter를 입력하라고 빈칸이 나오며, 즉석에서 Prompt를 추가, 삭제 또는 변경을 할 수 있습니다.
![pb4](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/Promptbook%20creation4.png) 
