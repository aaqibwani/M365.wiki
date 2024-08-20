SPF, DKIM, and DMARC are email authentication methods used to help prevent email spoofing and phishing attacks. Here’s a basic overview of each:

1. **SPF (Sender Policy Framework):**
   - **What It Is:** A protocol that allows domain owners to specify which mail servers and IPs are permitted to send emails on behalf of their domain.
   - **How It Works:** When an email is received, the recipient's mail server checks the SPF record for the domain in the MailFrom address in the DNS to see if the sending server IP matches the connecting IP. If it does, the email passes the SPF check; if not, it may be flagged as suspicious.

2. **DKIM (DomainKeys Identified Mail):**
   - **What It Is:** A method that adds a digital signature to emails, allowing the recipient to verify that the email was indeed sent by the domain it claims to be from and that it hasn't been altered in transit.
   - **How It Works:** The sender's mail server adds a DKIM signature to the email header. The recipient’s mail server uses the public key published in the DNS of the domain in the From address to verify the signature. If the signature matches, it confirms the email's authenticity and DKIM passes.

3. **DMARC (Domain-based Message Authentication, Reporting & Conformance):**
   - **What It Is:** A protocol that builds on SPF and DKIM to provide a way for domain owners to specify how their email should be handled if it fails authentication checks. DMARC also authenticates the emails by checking if (SPF passes AND the “From” address matches the smtp.MailFrom address) OR if (DKIM passes and the From address matches the signing domain header.d). If either of these is TRUE, then DMARC passes. It also provides a mechanism for receiving reports on email authentication results.
   - **How It Works:** Domain owners publish a DMARC policy in their DNS that tells receiving mail servers how to handle emails that fail SPF and/or DKIM checks (e.g., reject or quarantine them). DMARC also allows for reporting, so domain owners can receive feedback on authentication issues.

Together, SPF, DKIM, and DMARC help protect against email fraud and ensure that emails are legitimate and secure.