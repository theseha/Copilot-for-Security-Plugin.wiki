Security Copilot (또는 Copilot for Security)는 OpenAI의 GPT 모델을 이용하여 보안 전문가들이 수행해야 할 작업을 빠르게 처리해 주어 생산성을 제공하고, 분석을 통해 인사이트를 제공하는 최신 보안 서비스입니다. 이 서비스는 독특한 과금 방식을 채택하고 있습니다. Security Compute Unit (SCU) 단위로 일정 양 만큼의 Workload (Prompt 처리, insight 제공 등)가 처리되며, 1 SCU 당 $4 의 금액이 발생합니다. (https://azure.microsoft.com/en-us/pricing/details/microsoft-copilot-for-security/) 이 때, SCU를 설정해 두면 따로 Security Copilot을 사용하지 않더라도 시간 당 SCU의 금액이 계속 발생하기 때문에, SCU의 용량을 관리할 필요성이 생깁니다.

SCU를 일정에 따라 자동으로 조정하기 위해서 여러 방법을 사용할 수 있는데요, Logic Apps를 통한 방법을 소개합니다. 이 내용은 Aaron의 [Medium 게시글](https://medium.com/@aaron.hoffmann/scheduling-microsoft-copilot-for-security-capacities-20f4b26f1999)을 참고하여 작성한 자료입니다. 이 외에도 [Stefano](https://www.linkedin.com/pulse/scheduling-provisioning-capacity-scus-copilot-guide-pescosolido-bffef/), [Jan Vidar Elven](https://gotoguy.blog/2024/04/05/automatic-provisioning-and-deprovisioning-of-copilot-for-security-capacity-unit/)의 글도 참고하여 다른 방법을 검토해 볼 수 있습니다.

아래 소개드리는 방법을 통해 SCU를 효율적으로 관리하여 비용은 절약할 수 있습니다. SCU의 비용은 차감되지만, Storage Account와 Logic Apps에 대한 비용이 발생할 수는 있습니다. 그래도 이 비용은 SCU 보다 훨씬 적을 것으로 예상됩니다.

먼저, 이 과정에서 필요한 리소스 그룹을 새로 생성 또는 기존 그룹 중 지정을 합니다.

Storage Account를 생성하고,
![Storage Account](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Storage%20Account.png)

Bloc Container를 추가로 생성합니다.
![Blob Container](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Blob%20Container.png)

그 다음에는 
아래의 리소스를 생성할 Code를 담은 Template과 Parameter 파일을 생성 후 Blob Container에 업로드 합니다.

**[Template.json]**

---------------------------------------------------------------------------------------------------------
"""
{
    "$schema": "http://schema.management.azure.com/schemas/2014-04-01-preview/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {

        "capacityName": {
            "type": "String"
        },
        "location": {
            "type": "String"
        },
        "numberOfUnits": {
            "type": "Int"
        },
        "crossGeoCompute": {
            "type": "String"
        },
        "geo": {
            "type": "String"
        }
    },
    "resources": [
        {
            "type": "Microsoft.SecurityCopilot/capacities",
            "apiVersion": "2023-12-01-preview",
            "name": "[parameters('capacityName')]",
            "location": "[parameters('location')]",
            "properties": {
                "numberOfUnits": "[parameters('numberOfUnits')]",
                "crossGeoCompute": "[parameters('crossGeoCompute')]",
                "geo": "[parameters('geo')]"
            }
        }
    ]
}
"""
---------------------------------------------------------------------------------------------------------

**[Parameter1.json]**

---------------------------------------------------------------------------------------------------------
"""
{
    "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "capacityName": {
            "value": "aliasscu"
        },
        "location": {
            "value": "eastus"
        },
        "numberOfUnits": {
            "value": 2
        },
        "crossGeoCompute": {
            "value": "Allowed"
        },
        "geo": {
            "value": "US"
        }
    }
}
"""
---------------------------------------------------------------------------------------------------------
  - CapacityName 변수에 "aliasscu"라고 쓰여진 값을 본인의 SCU 이름으로 치환합니다. 이 이름으로 SCU가 생성될 겁니다.
  - Location은 현재 선택할 수 있는 옵션에는 한국이 없습니다. US, UK, EU, AU 중 가장 기본인 eastus로 지정했습니다만, 원하시는 지역으로 변경하셔도 됩니다.
  - numbeOfUnites는 SCU의 단위를 지정하는 변수입니다. Parameter1.json에는 평상시 업무시간에 사용할 만큼의 단위를 지정하시면 됩니다. 이 예시에서는 2로 지정하였으나, 필요에 따라 5 또는 10 과 같이 SOC에서 분석 및 조사 작업을 할 때의 기준으로 필요한 양 만큼 숫자로 지정하시면 됩니다.
  - crossGeoCompute는, 해당 지역의 SCU 리소스가 부족할 경우 다른 지역의 리소스를 사용하게끔 허용할지에 대한 부분으로 Allowed 또는 NotAllowed로 유지 또는 변경하시면 됩니다.
  - geo는 위 Location의 값에 따라 해당 지역 값을 넣어주시면 됩니다.

**[Parameter2.json]**

---------------------------------------------------------------------------------------------------------
{
    "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "capacityName": {
            "value": "aliasscu"
        },
        "location": {
            "value": "eastus"
        },
        "numberOfUnits": {
            "value": 1
        },
        "crossGeoCompute": {
            "value": "Allowed"
        },
        "geo": {
            "value": "US"
        }
    }
}
---------------------------------------------------------------------------------------------------------
  - 위의 Parameter1.json의 변수와 모든 값을 유지해 주시되, numberOfUnits만 비업무 시간 또는 휴일과 같이 분석 및 조사 작업을 대체로 하지 않을 경우를 가정하여 숫자를 적어주시면 됩니다. 보안의 영역은 혹시 모를 사건에 신속하게 대응해야 할 경우가 있기 때문에 0 보다는 적어도 1로 지정하시는 것을 권장드리며, embedded mode에서 insights 분석을 하기 위해서라도 일부 SCU를 유지하는 것을 권장드립니다.

이렇게 파일을 생성하셨다면, 이 3개의 파일을 처음에 생성한 Blob Container에 업로드 합니다. 
![File upload to blob container](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/File%20Upload.png)

그 다음에는 Logic Apps에서 이를 사용하기 위해 각 파일의 SAS 토큰과 URL을 생성하고 잠시 메모장에 복사를 해 둡니다.
*이 때 SAS 만료 기간을 충분히 길게 설정해야 추후 Logic Apps의 Error 핸들링과 같은 운영의 불편성을 제거할 수 있습니다.
![Generate SAS](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/SAS%20Generation.png)

그 다음에는 Logic Apps를 통해 자동화시키는 작업을 수행합니다.
SCU를 늘리는 작업을 수행할 Logic App과 줄이는 작업을 수행할 Logic App하나씩 해서 총 2개를 생성합니다.
![Logic Apps](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Logic%20Apps.png)

이 때, 생성한 각 Logic App이 해당 리소스 그룹에 내에 함께 저장된 Template.json, Parameter1.json, Parameter2.json 파일들과 Security Copilot 리소스에 접근 권한이 있어야 자동을 제어를 할 수 있습니다. 따라서, 각 Logic App에 Managed Identity를 활성화를 먼저 시킨 후에, 
![Managed Identity](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Managed%20Identity.png)

해당 리소스 그룹에 '기여자 (Contributor)' 권한을 갖도록 설정해줍니다. 
![Permission](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Permission.png)
  - 역할 할당 추가를 선택합니다.
![Contributor](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Contributor.png)
  - 기여자 권한을 선택합니다.
![Assign Permission](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Assign%20Permission.png)
  - 이 권한을 각각의 Logic App의 Managed Identity에 부여합니다.

그럼, 다시 Logic App으로 돌아와서 App을 디자인 합니다.
![Logic App Recurrence](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Logic%20App%20recurrence.png)
  - 트리거로 Recurrence 커넥터의 '일정'을 선택하시면, 위의 이미지와 같이 값을 설정할 수 있습니다. 원하시는 '주기'와 '시간'을 입력합니다. 이 때는 SCU를 평상 업무 때를 전제를 할당하기 때문에, SCU를 많이 소비할 시작 시간 기준으로 값을 지정하시면 됩니다.
![Logic App ARM Template](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/Logic%20App%20ARM%20Template.png)
  - 그 다음, '템플릿 배포 만들기 또는 업데이트' 커넥터를 선택한 후 제일 처음 요청하는 OAuth 인증을 거친 후, 알맞은 구독/리소스 그룹/배포 이름 을 지정하신 후에 템플릿 URI와 매개 변수 URI 항목에 Blob Container에서 확보한 SAS URI (Template.json, Parameter1.json) 값을 각각 추가합니다.

그럼 SCU 자동 배포는 완료되었습니다.

그 다음 비업무 시간을 위해 SCU를 낮추는 작업을 위해 위에 설정한 것을 그대로 반복하되, 매개 변수 URI에 Parameter2.json의 SAS URI로 지정합니다. 

Logic App의 결과로 아래와 같이 SCU가 생성되는 것을 확인할 수 있습니다.
![SCU](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/SCU.png)