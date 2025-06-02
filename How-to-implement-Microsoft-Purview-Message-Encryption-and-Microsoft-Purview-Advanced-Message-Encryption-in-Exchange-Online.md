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

## User Experience

One of the key strengths of Purview Message Encryption is that it works across many platforms, including Outlook for desktop, mobile, and web. External recipients using Gmail, Yahoo, or other services can access encrypted messages through a secure web portal. They don't need to install special apps or sign in with a Microsoft 365 account.

The reading experience varies depending on the client. Users in Outlook often see the message natively, while other recipients receive a wrapper message with a link to the secure portal. 

You can customize the look and feel of encrypted messages by modifying the branding template used in the encrypted message portal. This helps ensure that external recipients know the message is legitimate and tied to your organization.

If you plan to use Advanced Message Encryption features, such as message expiration or revocation, custom branding is required. This branding is what allows the portal wrapper to be applied consistently and trigger the desired behavior.

## Manually applying Encryption using the default Encrypt-Only and Do Not Forward templates

* Encrypt-only option. This option enables organizations to **encrypt data without other restrictions**. The recipients have all usage rights except Save As, Export and Full Control. This combination of usage rights means the recipients have no restrictions except that they can't remove the protection.

* Do Not Forward option. When the system applies this option to an email message, the email is encrypted. This process forces the recipients to authenticate. **Recipients can't forward the message, print it, or copy from it**.

***


### Encrypt

![Screenshot 2025-06-02 214629](https://github.com/user-attachments/assets/6f681e04-ee68-4feb-9398-6170cfdc4eb9)

![Screenshot 2025-06-02 215045](https://github.com/user-attachments/assets/c32e4015-cb64-4ee9-bc0b-410701670aa4)

![Screenshot 2025-06-02 215201](https://github.com/user-attachments/assets/4d471147-6dd8-4d3c-8f51-adb4ecf10423)

***


### Do Not Forward

![image](https://github.com/user-attachments/assets/d238d1b0-fa29-4ec4-9d79-3d1744d6a398)

![Screenshot 2025-06-03 001847](https://github.com/user-attachments/assets/d55115a3-3838-42a9-a3b7-ce843a2ae53a)

![Screenshot 2025-06-03 002300](https://github.com/user-attachments/assets/f41e07db-b07c-48a8-b772-9ca5e4d13810)

![Screenshot 2025-06-03 002429](https://github.com/user-attachments/assets/2d0a767b-f8ef-412d-b148-b933c80a6a77)

![Screenshot 2025-06-03 002041](https://github.com/user-attachments/assets/669a2b91-1062-406c-9206-ea82ff0f3218)

![image](https://github.com/user-attachments/assets/73b4f994-919a-48cc-bc71-ded7f12cf7d8)

![image](https://github.com/user-attachments/assets/5eb4a590-e1d5-45e5-8557-793e024d0896)

![Screenshot 2025-06-03 010334](https://github.com/user-attachments/assets/0c4447e6-643f-4140-bf42-d58472585a8d)


* The attached document in both the case does not inherit the access rights and can be printed:

![image](https://github.com/user-attachments/assets/376127bc-d772-42a5-8237-231fba673bdf)

