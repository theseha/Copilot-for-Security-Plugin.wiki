Security Copilot은 기본적으로 Prompt 기반으로 보안에 관련된 정보를 찾거나 조사 및 분석을 하는 Tool 입니다. 따라서, Prompt 작업을 간소화 및 자동화 시킨다면 더 많은 효율성을 확보할 수 있습니다. 이를 도울 수 있는 기능이 Promptbook이라는 것이 있습니다. Prompt 2개 이상을 한번에 동작시키는 방식입니다. 

Standalone Portal에서 기본 Template으로 제공드리는 Promptbook이 있고, Customized promptbook을 새로 만들 수도 있습니다.
![Promptbook](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Promptbook.png)

하나의 Promptbook을 예시로 확인하면, 아래는 Microsoft 365 Defender 를 통해 Incident를ecurity Copilot은 기본적으로 Prompt 기반으로 보안에 관련된 정보를 찾거나 조사 및 분석을 하는 Tool 입니다. 따라서, Prompt 작업을 간소화 및 자동화 시킨다면 더 많은 효율성을 확보할 수 있습니다. 이를 도울 수 있는 기능이 Promptbook이라는 것이 있습니다. Prompt 2개 이상을 한번에 동작시키는 방식입니다. 

Standalone Portal에서 기본 Template으로 제공드리는 Promptbook이 있고, Customized promptbook을 새로 만들 수도 있습니다.
![Promptbook](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Promptbook.png)

하나의 Promptbook을 예시로 확인하면, 아래는 Microsoft 365 Defender 에서 탐지된 Incident를 조사할 때 사용할 만한 Promptbook인 것을 알 수 있습니다. 총 7개의 Prompt가 하나의 book으로 묶여 있고, 1번의 Prompt 부터 순차적으로 처리됩니다.
![Promptbook2](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Promptbook2.png)
  - 이 때, blank에 Defender Incident ID를 넣을 수 있도록 되어있습니다. 그리고, 첫번째 prompt에는 <Defender_Incident_ID>가 꺽쇠괄호로 표시되어 있는 것이 보입니다. 즉, 꺽쇠괄호는 Parameter를 받을 수 있는 Variable 역할을 하는 것을 알 수 있습니다. 이를 통해 Promptbook을 여러 상황에 알맞고 편하게 사용할 수 있습니다.
  - Prompt가 순차적으로 처리되기 때문에, 먼저 Incident에 대한 요약을 통해 상황을 이해하고, 관련된 Entity들을 확인하게 됩니다. Entity에는 ID, Device, IP Address 등 여러 데이터가 포함되어 있는데, 그 때 관련된 IP Address의 평판정보를 확인하고, 그 다음 ID와 Device의 상태 및 설정 정보 등을 차례대로 확인하게 됩니다. Security Copilot을 사용하기 전 기존에 수작업을 했던 순서에 맞게 Prompt를 book으로 정리해 둔 것이라 이해할 수 있습니다.

  