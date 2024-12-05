When setting up Directory Synchronization from scratch with no existing users in the cloud, Azure AD Connect is quite straightforward. It synchronizes on-premises objects (and passwords, if you choose) to the cloud.

However, if you already have cloud-only user accounts that correspond to existing on-premises user objects, and Directory Synchronization hasn't been configured yet, the process is a bit different. 

This situation might arise if your organization previously migrated mailboxes to Office 365 using the cutover method or a third-party tool, or if users were provisioned for another Microsoft Online Service like CRM before attempting mailbox migration.

In such cases, you need to establish a matching mechanism between the on-premises accounts and the cloud ones so that Azure AD Connect recognizes them as the same user. There are two primary methods for this matching:

1. **Soft match (SMTP matching)**
2. **Hard match (by immutableID)**

First, you need to ensure that the UPN suffixes match between your on-premises and cloud accounts. This means that your users' sign-ins should be linked to the domain of their primary email address in both the local Active Directory (AD) and Azure AD.

When you open the properties of a user account object in AD, check the email address (the primary SMTP address for the user) and under the Account tab, the user logon name.
 The logon name for the user should be in the format username@domain.com rather than username@domain.local. 

If you do not have the option to drop down your suffix or the suffix is missing, you can add the suffix using Active Directory Domains & Trusts. Right-click Active Directory Domains and Trusts and select Properties. Under Alternative UPN Suffixes, enter your email domain name and click Add. Click OK.

In M365, you also need to make sure the sign-in name is the same as in on-premises AD.  So, the user should have username@domain.com in AAD as well, and not username@tenant.onmicrosoft.com.

Now, assuming the UPN and email addresses are matching, you can download & install Azure AD Connect. Upon running the first synchronization, SMTP matching should kick in and figure out that the on-premises accounts already have cloud counterparts existing.  When you login to the portal and view your active users again, you should see a field describing the synchronization status, and each account from the on-premises directory should read “Synced with Active Directory.”


