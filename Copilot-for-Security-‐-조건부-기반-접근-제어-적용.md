Security Copilot은 기본적으로 보안 관련한 관리자가 주로 접속하여 사용하는 서비스입니다. 하지만, 경우에 따라 **보안 관리 담당이 아닌 임직원이 서비스에 접근하여 사용**해야하는 경우가 있을 수 있습니다. 또는 **보안 관리자라 하더라도 접속하는 환경이 안전하지 못하다고 판단될 경우에 접근을 차단**해야하는 순간이 있을 수도 있습니다. 이러한 경우를 대응하여 Entra ID가 제공하는 Conditional Access 기능을 Security Copilot에도 적용할 수 있습니다.

Conditional Access는 여러 조건을 적용할 수 있도록 지원을 합니다. 예를 들어 "어떤 App에, 어떤 User가, 어떤 IP에서 접근을 시도할 경우, 이를 차단 한다" 와 같은 정책을 적용할 수 있습니다.

이 때, App으로 인식이되기 위해서는 Entra ID에서 해당 App을 인식할 수 있는 상태여야 합니다. Security Copilot은 기본적으로 App으로 인식되는 모델이 아니기 때문에, 추가 작업이 필요합니다. 

## 1. Security Copilot의 Service Principal을 생성합니다.
![](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/PowerShell%20Script.png)

_Connect-MgGraph -Scopes "Application.ReadWrite.All"_ 를 실행할 경우 해당 Tenant에 관리자 권한으로 Login을 해야합니다. 그 후, 해당 Permission에 동의를 요구하게 되는데, 승인을 하면 됩니다.

_New-MgServicePrincipal -AppId bb5ffd56-39eb-458c-a53a-775ba21277da_ 의 명령을 추가 실행 하면, Service Principal이 생성됩니다. 

## 2. Conditional Access 정책을 생성합니다.

Entra ID의 Conditional Access에서 App List를 확인하면, Security Copilot이 검색되는 것을 확인할 수 있습니다.

![](https://github.com/theseha/Copilot-for-Security-Plugin/blob/main/images/SC%20Service%20Principal.png)

다른 정책들 처럼, 사용자, 위치 등 추가 조건들을 적용하여 Conditional Access 정책을 생성하시면 됩니다.

참고: https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-copilot-ai-security
