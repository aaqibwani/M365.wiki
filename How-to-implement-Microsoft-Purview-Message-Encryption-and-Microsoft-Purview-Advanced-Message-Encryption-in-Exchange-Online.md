Microsoft Purview Message Encryption is an intuitive service that enables email users to send encrypted messages to people inside and outside their organization. Selected recipients can easily view their encrypted messages and return encrypted replies. This is done regardless of the destination email service, whether it's Microsoft 365, Outlook.com, Yahoo, Gmail, or another service.

Microsoft Purview Advanced Message Encryption provides organizations with greater control. It can be used to create multiple templates for encrypted emails originating from within the organization. These templates can be used to control parts of the end-user experience.

## Configure Microsoft Purview Message Encryption

*  Check if Azure RMS is enabled using AIP PowerShell:

```
Install-Module -Name AIPService -Scope CurrentUser
Connect-AipService
Get-AipService
```

* If Azure RMS is not enabled for some reason for you tenant, enable it by running:

```
Enable-AipService
```

![image](https://github.com/user-attachments/assets/846222bc-bf8f-4348-801f-feb5b716990a)


* Check if Purview Encryption is enabled using EXO PowerShell:

```
Get-IRMConfiguration
```

![image](https://github.com/user-attachments/assets/cf5810b8-e146-4d7b-abfe-2db1de456b87)


* If it is disabled, enable it by running:

```
Set-IRMConfiguration -AzureRMSLicensingEnabled $true
```

* Test IRM configuration by running:

```
Test-IRMConfiguration [-Sender <email address> -Recipient <email address>]
```

![image](https://github.com/user-attachments/assets/12e6a392-f2b9-4dfe-a107-71e869d11dd7)

* If the test FAILS, disable and re-enable InternalLicensingEnabled 

```
Set-IRMConfiguration -InternalLicensingEnabled $false
Set-IRMConfiguration -InternalLicensingEnabled $true
```

* If the LicensingLocation in the Get-IRMConfiguration is empty, run:

```
$location = (Get-AadrmConfiguration).LicensingExtranetDistributionPointUrl
Set-IRMConfiguration -LicensingLocation $location
```

