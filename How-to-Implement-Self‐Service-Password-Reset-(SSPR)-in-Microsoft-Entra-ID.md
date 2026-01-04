Managing password reset requests is one of the biggest burdens on IT helpdesks. **Self-Service Password Reset (SSPR)** allows users to reset or unlock their own passwords securely without calling IT.

When SSPR is not enabled:

* User clicks on **Forgot Password**
* User is prompted with verification 
* An error is displayed that the user cannot reset his password and needs to contact helpdesk/administrator
* User contacts helpdesk
* Helpdesk verifies the user and resets the passwords either in Entra (Cloud Only) or on-prem AD (Hybrid) and sets the option require the user to change the password after signing in)

When SSPR is enabled:

* User goes to the password reset portal (or clicks Forgot password).
* User verifies identity using configured methods (MFA, phone, authenticator, etc.)
* User resets password
* Password is updated in Entra ID (Cloud only), and password is written back to on-prem Active Directory (in case of hybrid and when password writeback is enabled).


## Prerequisites for Enabling SSPR

### 1. Licensing Requirements

| Scenario                         | License Needed                  |
| -------------------------------- | ------------------------------- |
| Cloud-only users                 | **Microsoft Entra ID Free**     |
| Hybrid users (on-prem AD synced) | **Microsoft Entra ID P1 or P2** |
| Writeback to on-prem AD          | **Entra ID P1 or P2**           |

Note: **Password writeback** is required if users have accounts in **on-premises Active Directory**.


### 2. User Authentication Data

Before users can reset passwords, they must register:

* Mobile phone number
* Alternate email
* Microsoft Authenticator app

Note: You can **force registration** (recommended).


## How to Enable SSPR


1. Go to **[https://entra.microsoft.com](https://entra.microsoft.com)**
2. Sign in using an account with at least Authentication Policy Administrator role 
3. Protection > Password reset > Properties
4. Enable SSPR and choose a Pilot group to use SSPR:

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/266dcd72-ae0a-4d9c-afc9-6750f6779f71" />


Note: **Best Practice:** Start with a **pilot group**


## Step 3: Configure Authentication Methods

When users need to unlock their account or reset their password, they're prompted for an authentication method to verify themselves. You can choose which authentication methods to allow in the authentication methods policy. If the user has updated the authentication method in his profile and if the authentication method is supported for SSPR, then he can use that method to reset his password.

* Password Reset > Authentication Methods
* Set the number to 2

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/342e8531-639c-4a50-8daf-7c56cb844c7a" />


* To select which methods to use for authentication go to **Authentication Methods** > Policies


<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/9784bbc2-2c35-49fb-b69e-ae05064f44ba" />


As you can see, I have **Authenticator**, **SMS** and **Email OTP** enabled for all users, hence the user if enabled for SSPR will be able to use these methods to reset his password. 

Note: Avoid security questions unless absolutely required. Security questions for now can only be enabled for SSPR from Password Reset > Authentication Methods and not from the converged authentication methods policy. 


<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/db1082e8-bd11-4644-9ca0-a4f8d00ee82b" />


Important: If you have setup the number of required methods for SSPR to 2 and the user has not registered for another authentication method, he will be unable to reset his password (see below). This can be avoided by requiring the users to register when signing in using the **Registration** policy under Password reset.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a3ba77d0-cbfd-4b80-ae36-720dfe0f91bf" />


## Step 4: Configure Registration Settings

Force users to register authentication info.

Recommended:

* ✅ Require registration at sign-in
* ⏱ Registration reminder: **7–14 days**
* ⏳ Reconfirm info every **180 days**

This ensures users are always ready to reset passwords.

---

## Step 5: Enable Notifications

Enable alerts for:

* Users when password is reset
* Admins when admin passwords are reset

This helps detect **unauthorized activity**.

---

## Step 6: Enable Password Writeback (Hybrid Only)

If users exist in **on-prem AD**, enable password writeback.

![Image](https://docs.microsoft.com/en-us/azure/active-directory/authentication/media/howto-sspr-deployment/solutions-architecture.png)

![Image](https://oxfordcomputertraining.com/wp-content/uploads/what-is-password-writeback-1024x545.png)

### Requirements:

* Entra ID P1 or P2
* Azure AD Connect
* Service account permissions

Path:

* Azure AD Connect → Customize → Enable **Password Writeback**

---

## Step 7: Customize User Experience

You can:

* Add **helpdesk contact**
* Customize **branding**
* Provide **SSPR help links**

Reset portal:
👉 [https://passwordreset.microsoftonline.com](https://passwordreset.microsoftonline.com)

---

## Step 8: Test the Configuration

Always test before rollout:

1. Use a test user
2. Forget password
3. Reset via portal
4. Confirm sign-in works
5. (Hybrid) Confirm AD password updated

---

## Security Considerations (Very Important)

### 1. Strong Authentication Methods

* Prefer **Authenticator app**
* Require **2 methods**
* Avoid email-only setups

### 2. Combine SSPR with MFA

SSPR works best when paired with **Multi-Factor Authentication (MFA)**.

### 3. Conditional Access

* Block risky locations
* Require MFA for password reset
* Restrict legacy authentication

### 4. Logging and Auditing

Monitor:

* Audit Logs → Password reset events
* Sign-in logs → Suspicious activity

---

## Common Mistakes to Avoid

❌ Enabling SSPR without user training
❌ Allowing only 1 authentication method
❌ Forgetting password writeback
❌ Enabling for all users without pilot testing
❌ Using weak methods like security questions only

---

## Best Practices Summary

✔ Start with a pilot group
✔ Require 2 authentication methods
✔ Prefer Authenticator app
✔ Enable notifications
✔ Pair with MFA and Conditional Access
✔ Educate users with screenshots or short guides

---

## Final Thoughts

SSPR significantly:

* Reduces helpdesk workload
* Improves user experience
* Strengthens security when configured correctly

When combined with **MFA**, **Conditional Access**, and **monitoring**, SSPR becomes a **secure, enterprise-ready solution**.
