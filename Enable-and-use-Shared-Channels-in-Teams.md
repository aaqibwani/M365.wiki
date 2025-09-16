# Enable and use Shared Channels in Teams

A Shared Channel in Microsoft Teams is a special type of channel that allows you to collaborate with people inside and outside your organization without needing to switch tenants or add them as guests.


## Prerequisites:

* Enable M365 Groups Sharing from M365 Admin Center on the tenant where the shared channel is to be created:

<img width="1800" height="500" alt="image" src="https://github.com/user-attachments/assets/26064845-5094-4be5-a801-7cea5d64f3e5" />


* Enabled Guest access from the Teams Admin portal where the shared channel is to be created:

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/0f995744-a1aa-4147-a5e3-d4ca16aaef30" />


* SharePoint organization level and site level sharing settings must allow guests. The domains you're sharing with must not be blocked.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/5897d5d6-a55d-47a0-970e-d339611c68ec" />


* Enable B2B Direct Connect from Entra ID. B2B Connect needs to be enabled in both the tenants. Inbound access settings need to be enabled on the tenant where the Shared channel will be created, and outbound access settings need to be enabled on the external tenant whose users will be added to the shared channel. B2B direct connect is disabled by default. To enable collaboration in shared channels with people from other organizations, you must:

1. Add an organization.
2. Configure inbound settings for the organization to allow users from the organization to be invited to your shared channels.
3. Configure outbound settings for the organization to allow your users to be invited to the other organization's shared channels.

### [Source & Target Tenant] Add an organization

* Sign in to the Microsoft Entra admin center using a Security administrator account.
* Select External Identities, and then select Cross-tenant access settings.
* Select Organizational settings.
* Select Add organization.
* On the Add organization pane, type the full domain name (or tenant ID) for the organization and press Enter.
* Select Add.
* The organization appears in the organizations list. At this point, all access settings for this organization are inherited from your default settings.

<img width="1800" height="600" alt="image" src="https://github.com/user-attachments/assets/5d030565-0690-4a46-b94e-a6acfc9624ba" />

<img width="1800" height="600" alt="image" src="https://github.com/user-attachments/assets/0b7ff00d-c588-4b94-b064-7b67293aa506" />


### [Source Tenant] Configure inbound settings for the organization to allow users from the organization to be invited to your shared channels



### [Target Tenant] Configure outbound settings for the organization to allow your users to be invited to the other organization's shared channels

