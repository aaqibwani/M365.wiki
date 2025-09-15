# Enable and use Shared Channels in Teams

## Prerequisites:

* Enable M365 Groups Sharing from M365 Admin Center on the tenant where the shared channel is to be created:

<img width="1800" height="500" alt="image" src="https://github.com/user-attachments/assets/26064845-5094-4be5-a801-7cea5d64f3e5" />


* Enabled Guest access from the Teams Admin portal where the shared channel is to be created:

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/0f995744-a1aa-4147-a5e3-d4ca16aaef30" />


* SharePoint organization level and site level sharing settings must allow guests. The domains you're sharing with must not be blocked.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/5897d5d6-a55d-47a0-970e-d339611c68ec" />


* Enable B2B Direct Connect from Entra ID. B2B Connect needs to be enabled in both the tenants. Inbound access settings need to be enabled on the tenant where the Shared channel will be created, and outbound access settings need to be enabled on the external tenant whose users will be added to the shared channel.

* Source Tenant (where the Shared Channel is to be created):
