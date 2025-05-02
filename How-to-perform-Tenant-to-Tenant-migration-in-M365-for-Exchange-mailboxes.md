During mergers or divestitures, you might need the ability to move your users' Exchange Online mailboxes into a new tenant. Cross-tenant mailbox migration allows tenant administrators to use well-known interfaces like Exchange Online PowerShell and MRS to transition users to their new organization.

### Considerations:

1. Users migrating must be present in the target tenant Exchange Online system as a **MailUser**

2. After the migration is complete, the source UserMailbox is converted to a MailUser, and the ExternalEmailAddress is stamped with the destination email address. This helps the converted MailUser in the source tenant for coexistence and mail routing. When business processes allow, the source tenant can remove the source MailUser or convert them to a mail contact.

3. When a mailbox is migrated, only user-visible content in the mailbox (email, contacts, calendar, tasks, and notes) is migrated to the target (destination tenant). Teams chat data is NOT migrated

4. Cross-Tenant migrations require a per user license (one-time fee) and can be assigned **_either on the source or target user object_**. 

5. Cross Tenant User Data Migration license is available as an add-on to the following Microsoft 365 subscription plans: Microsoft 365 Business Basic, Standard, and Premium; Microsoft 365 F1/F3/E3/E5/; Office 365 F3/E1/E3/E5; Exchange Online; SharePoint Online; OneDrive for Business and EDU.

6. A mail-enabled security group in the source tenant is required. This group is used to scope the list of mailboxes that need to be migrated from source tenant to the target tenant preventing unintended users from being migrated.


## Step 1: Purchase the Cross Tenant user data migration Add-on:

* Navigate to the M365 Admin portal. Go to Marketplace, search for the add-on and purchase the number of licenses you need (equal to the number of users you want to migrate):

![image](https://github.com/user-attachments/assets/6252cb4a-9e4b-4a96-b580-cd6883291773)

## Step 2: Setup the Target tenant:

* Login to Microsoft Entra ID https://entra.microsoft.com/ 

* Select App registrations > New registration

* Give the application a name. Select "Accounts in any organizational directory (Any Microsoft Entra directory - Multi-tenant)". Then, under Redirect URI (optional), select Web, and then type https://office.com. Then, select Register

* Note the Application (client ID)


![image](https://github.com/user-attachments/assets/cce43453-af6c-4ad1-96af-fd3b4399e916)


![image](https://github.com/user-attachments/assets/51fe43f7-abbf-4a54-958c-208b27c9516f)


![image](https://github.com/user-attachments/assets/2de56355-ef89-43dd-aa2b-25ebf3705fdc)

* Go to API permissions > Add Permission > select APIs my organization uses, search for Office 365 Exchange Online, and then select it.

* Select Application permissions. Under Select permissions, expand Mailbox and select Mailbox.Migration, and then select Add permissions at the bottom on the screen

* Select Grant admin consent for [your tenant]. In the Grant admin consent confirmation, select Yes.

* Create a Client Secret for you App and copy the value immediately as it would no longer be visible once you move away from this window:

![image](https://github.com/user-attachments/assets/83024a88-87f8-4b79-bdfa-90784b46a151)

![image](https://github.com/user-attachments/assets/f0538532-e9f9-4fbf-8b77-e73b20034e49)

![image](https://github.com/user-attachments/assets/85f4f335-3e55-4bc9-95e8-e01723e98dda)

![image](https://github.com/user-attachments/assets/2035fd19-5d0d-4c2d-ad2e-03b7fff9eae3)

![image](https://github.com/user-attachments/assets/1a55df63-ade5-4d87-ad65-309a2ce153b1)

![image](https://github.com/user-attachments/assets/838bf781-2ce9-4c13-bbcb-8925fcfcd515)

* Formulate the URL in the below format to send to the source tenant administrator so that they can accept the application to enable mailbox migration.

```
https://login.microsoftonline.com/SOURCETENANTDOMAIN.ONMICROSOFT.com/adminconsent?client_id=[APPLICATION ID]&redirect_uri=https://office.com
```

* Client ID is the one we noted first. You can find it in the Application Overview page as "Application ID"

Example:  _https://login.microsoftonline.com/aaqwan.onmicrosoft.com/adminconsent?client_id=6d7424b6-3d4c-457b-xxxx-xxxxxxxxxb6e&redirect_uri=https://office.com_

* Login to the source tenant and open the above formulated URL. It will ask you to accept the requested permissions. Click 'Accept':

![image](https://github.com/user-attachments/assets/57d8ca4d-bb29-4938-8b1c-110e689565e2)

* Now, we need to login to target tenant Exchange Online PowerShell. If you have not used or installed EXO PowerShell, please follow **link**:

* Copy the below script and populate the fields and paste it in EXO PowerShell. This will create the migration endpoint on the target tenant:

```
$AppId = "[Guid copied from the migrations app]"
$name = "[the name of your new migration endpoint]"
$remote = "<source>.onmicrosoft.com"
$secret = "[this is your secret password you saved in the previous steps]"
$dehydrated = Get-OrganizationConfig | select isdehydrated
if ($dehydrated.isdehydrated -eq $true) {Enable-OrganizationCustomization}
$Credential = New-Object -TypeName System.Management.Automation.PSCredential -ArgumentList $AppId, (ConvertTo-SecureString -String $secret -AsPlainText -Force)
New-MigrationEndpoint -RemoteServer outlook.office.com -RemoteTenant $remote -Credentials $Credential -ExchangeRemoteMove:$true -Name $name -ApplicationId $AppId
```

![image](https://github.com/user-attachments/assets/100c8e35-a1e6-41c4-9dad-f6c3b90bf006)

* Next, copy the below script in Notepad and populate the fields. Then paste and run in the same EXO PowerShell window (target). This will create the Organization Relationship on the target tenant. To find the Tenant ID, go to https://entra.microsoft.com/ > Overview.

```
$sourceTenantId = "[tenant ID of your trusted partner, where the source mailboxes are]"
$orgrelname = "[name of your new organization relationship]"
$orgrels = Get-OrganizationRelationship
$existingOrgRel = $orgrels | ?{$_.DomainNames -like $sourceTenantId}
If ($null -ne $existingOrgRel)
{
    Set-OrganizationRelationship $existingOrgRel.Name -Enabled:$true -MailboxMoveEnabled:$true -MailboxMoveCapability Inbound
}
If ($null -eq $existingOrgRel)
{
    New-OrganizationRelationship $orgrelname -Enabled:$true -MailboxMoveEnabled:$true -MailboxMoveCapability Inbound -DomainNames $sourceTenantId
}
```

![image](https://github.com/user-attachments/assets/0597f9f3-2240-4729-9776-acc96d14ac78)

# Step 3: Setup the source tenant:

* Go to Exchange Admin Portal and create a mail enabled security group and add the mailboxes as members that need to be migrated:

![image](https://github.com/user-attachments/assets/145c84d9-701f-4641-8787-92880298c0f8)

![image](https://github.com/user-attachments/assets/c0962967-1d6d-4d8c-aeb8-d6f3dadbc5f9)


* Connect to EXO PowerShell in the Source tenant. Copy the below script and populate the fields and paste it in source EXO PowerShell:

```
$targetTenantId = "[tenant ID of target tenant where the mailboxes are being moved to]"
$appId = "[application ID of the mailbox migration app you consented to]"
$scope = "[name of the mail enabled security group that contains the list of users who are allowed to migrate]"
$orgrelname = "[name of your new organization relationship]"
$dehydrated = Get-OrganizationConfig | select isdehydrated
if ($dehydrated.isdehydrated -eq $true) {Enable-OrganizationCustomization}
if (!(New-DistributionGroup -Type Security -Name $scope)) { Write-Host "Group already exists." }
$orgrels=Get-OrganizationRelationship
$existingOrgRel = $orgrels | ?{$_.DomainNames -like $targetTenantId}
If ($null -ne $existingOrgRel)
{
    Set-OrganizationRelationship $existingOrgRel.Name -Enabled:$true -MailboxMoveEnabled:$true -MailboxMoveCapability RemoteOutbound -OAuthApplicationId $appId -MailboxMovePublishedScopes $scope
}
If ($null -eq $existingOrgRel)
{
    New-OrganizationRelationship $orgrelname -Enabled:$true -MailboxMoveEnabled:$true -MailboxMoveCapability RemoteOutbound -DomainNames $targetTenantId -OAuthApplicationId $appId -MailboxMovePublishedScopes $scope
}
```

![image](https://github.com/user-attachments/assets/11920bda-8ff8-476a-a39d-5e6556d5edfe)

![image](https://github.com/user-attachments/assets/9313f780-9729-4392-b57b-e6dd23d37c4a)

You can ignore the error I received:

![image](https://github.com/user-attachments/assets/c26d7a29-36ab-4cd2-8def-4c363d497c0f)

