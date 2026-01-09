## What is a DLP Policy?

In an era where a single misdirected email can lead to a multi-million-dollar compliance fine, **Data Loss Prevention (DLP)** becomes a necessity. 
A DLP policy is an automated "digital compliance officer." It monitors outgoing and incoming emails for sensitive information (like credit card numbers or medical IDs) and takes action based on the rules you define.

### The Anatomy of a Policy


Every policy consists of the following components:


Rule Component | Detail | Strategic Application
-- | -- | --
Conditions | Sensitive Information Types (SITs), Sensitivity Labels, Recipient Domains, Sender Scope | Identifying PII, PHI, or internal-only markings in outbound traffic.
Actions | Block Email, Encrypt Message, Forward for Approval, Add Disclaimer | Preventing unauthorized data egress while allowing for management oversight.
Exceptions | Sender is member of specific group, Recipient domain is trusted partner | Reducing false positives for established business-to-business workflows.
User Notifications | Policy Tips, Email Notifications to Sender | Providing real-time education to users at the moment of data entry.
Alerting | Incident Reports, Admin Alerts | Enabling SOC teams to respond to potential data breaches immediately.


The Exchange Online engine supports advanced mail-flow conditions that are unique to the email workload. These include evaluating the sender's IP address, checking for password-protected attachments, and identifying specific message headers. Furthermore, it also implements a "true file type" detection model, which evaluates the actual content (type/extension) of an attachment rather than relying on potentially misleading file extensions (like filename.exe.txt).


### Licensing Tier Feature Comparison



Feature Category | Microsoft 365 E5 / Purview Suite | Microsoft 365 E3 | Office 365 E5 | Office 365 E3 | Microsoft 365 Business Premium
-- | -- | -- | -- | -- | --
Basic Exchange Online DLP | Supported | Supported | Supported | Supported | Supported
Manual Sensitivity Labeling | Supported | Supported | Supported | Supported | Supported
Automatic Sensitivity Labeling | Supported | Not Supported | Supported | Not Supported | Not Supported
Exact Data Match (EDM) | Supported | Requires Add-on | Supported | Requires Add-on | Not Supported
Endpoint DLP Actions | Supported | Not Supported | Not Supported | Not Supported | Supported
OCR for Image Inspection | Supported | Requires Add-on | Supported | Requires Add-on | Not Supported
Adaptive Protection Scopes | Supported | Not Supported | Not Supported | Not Supported | Not Supported
Trainable Classifiers | Supported | Not Supported | Supported | Not Supported | Not Supported



### Technical Limits, Caveats, and Known Issues


Limit Description | Constraint Value | Administrative Impact
-- | -- | -- 
Max DLP Rules per Tenant | 600 | Requires strategic consolidation of rules to avoid hitting the ceiling.
Max Size of a DLP Policy | 100 KB | Restricts the number of complex regex patterns or large SIT lists in a single policy.
Max Text Scanned from File | 2,000,000 Characters | Extremely large attachments may result in partial scans and a "scanning incomplete" signal.
Max SITs per Rule (EXO/SPO) | 125 | Limits the breadth of detection types in a single rule object.
Max Regex Size (predicted) | 20 KB | High-complexity custom SITs may require optimization to fit within the memory limits.
Policy Name Length | 64 Characters | Demands a concise yet descriptive naming convention for organizational clarity.


Additionally,

* **S/MIME Conflicts**: Because S/MIME encrypts the email on the client device before it reaches the Exchange server, the service-side DLP engine cannot "see" inside the encrypted packet. Consequently, S/MIME effectively bypasses service-side DLP scanning unless the policy is configured to block all S/MIME traffic.
* **Purview Message Encryption (OME)**: This is the preferred method for DLP integration. The service can scan the plaintext message in the transport pipeline and then apply encryption as a DLP action, ensuring both protection and compliance.   
* **Password-Protected Files**: Traditional DLP engines cannot scan the content of password-protected ZIP or Office files. Administrators should consider creating a specific rule to "Block" or "Audit" any attachment where the property Attachment is password protected is true.   
* **Mail Flow Bifurcation**: When a single email is addressed to both internal and external recipients, the DLP engine may "bifurcate" the message. For example, the internal recipients might receive the email immediately, while the external copy is blocked or redirected based on policy actions. Exchange email won't be sent to recipients in the fork matching the rules. Use [NonBifurcatingAccessScope](https://learn.microsoft.com/en-us/powershell/module/exchange/set-dlpcompliancerule?view=exchange-ps#-nonbifurcatingaccessscope) to block all the recipients present in the original message. 


---

## Step 1: Accessing the Purview Portal

To get started, you’ll need **Compliance Administrator** or **Global Admin** permissions.

1. Log in to the **[Microsoft Purview compliance portal](https://www.google.com/search?q=https://compliance.microsoft.com/)**.
2. In the left-hand navigation pane, select **Data loss prevention** > **Policies**.
3. Click **+ Create policy**.

---

## Step 2: Choose Your Template

Microsoft provides dozens of pre-configured templates (GDPR, HIPAA, PCI-DSS) that automatically look for the right data types.

* **For Beginners:** Choose a template like **Financial** > **U.S. Financial Data**.
* **For Advanced Users:** Choose **Custom** to build a policy from scratch.

---

## Step 3: Scoping the Policy to Exchange

On the **Locations** page, you’ll see several toggles (SharePoint, OneDrive, Teams).

* Turn **On** the status for **Exchange email**.
* **Pro Tip:** You can choose to include or exclude specific distribution groups or users if you want to pilot the policy with a small group first.

---

## Step 4: Define Your Rules (The "Brain" of the Policy)

This is where you decide exactly what to look for.

1. **Conditions:** Click "Add condition" and select **Content contains**. Choose **Sensitive info types** and select the data you want to protect (e.g., Credit Card Number).
2. **Actions:** Click "Add action." For Exchange, common actions include:
* **Restrict access:** Block the message from being sent to external recipients.
* **Encrypt:** Automatically apply Office 365 Message Encryption.


3. **User Notifications:** Turn on **Policy Tips**. These are small banners that appear at the top of an Outlook email *while the user is typing*, alerting them to the sensitive content before they even hit "Send."

---

## Step 5: Test Without Risk (Simulation Mode)

One of the biggest mistakes admins make is turning on a policy "Hot" on day one. This can lead to hundreds of blocked legitimate emails (false positives).

**Always choose "Run the policy in simulation mode" first.** > **Why?** This allows you to see what *would* have been blocked in the **Activity Explorer** without actually stopping any mail flow. Run this for 1–2 weeks to fine-tune your rules.

---

## Best Practices 

* **Use "Block with Override":** Instead of a hard block, allow users to provide a business justification to bypass the policy. This empowers users and reduces IT support tickets.
* **Watch the "High Volume" Threshold:** Create two rules within one policy—one for "Low Volume" (1-9 items) that just warns the user, and one for "High Volume" (10+ items) that strictly blocks the email.
* **Monitor Activity Explorer:** Regularly check the **DLP Activity Explorer** to identify "top offenders" or common false positives that require rule adjustments.
* Implementing DLP is an iterative process. Start small, monitor the results, and gradually increase your enforcement.

## Behavior


## Alerts & Monitoring 