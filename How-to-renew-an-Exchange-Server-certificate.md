Renewing an Exchange certificate involves a few steps:

- Identify the Certificate using EAC or EMS
- Create CSR using PowerShell
- Submit to Certificate Authority (CA)
- Download the New Certificate
- Import the new certificate into Exchange
- Bind the certificate to Exchange services (IIS, SMTP, etc.).
- Remove the Old Certificate
- Re-Run HCW (for Hybrid) or maunally update the Send/Receive connectors


### Identifying the certificate:

In EMS, run:

```
Get-ExchangeCertificate | Where-Object {$_.IsSelfSigned -eq $false} | Format-List FriendlyName, CertificateDomains, Thumbprint, NotAfter
```
![image](https://github.com/user-attachments/assets/a00f3ba8-5dfc-4fdc-abb1-25b65eaa0733)

![image](https://github.com/user-attachments/assets/e915ad4a-53f4-4824-b82f-7d9951b3aebe)

### Generating the CSR:

If you need to renew the certificate without any changes or modifications, run:

```
$certrequest = Get-ExchangeCertificate -Thumbprint <YourThumbprint> | New-ExchangeCertificate -GenerateRequest -PrivateKeyExportable:$true
[System.IO.File]::WriteAllBytes('\\MS01\C$\temp\CertRenewal.req', [System.Text.Encoding]::Unicode.GetBytes($certrequest))
```
![image](https://github.com/user-attachments/assets/4f4aa8db-aee4-41dc-9356-a68e61b4d444)

![image](https://github.com/user-attachments/assets/d23227fd-b0c3-4f89-873a-380418b34105)

![image](https://github.com/user-attachments/assets/0bf60957-7377-471d-8e34-0d564c9d9ff0)

However, if you need to change any parameter example, add more domains, you can create a new CSR by running (Exchange 2016 and above):

```
$txtrequest = New-ExchangeCertificate -GenerateRequest -SubjectName "c=US,o=Woodgrove Bank,cn=mail.woodgrovebank.com" -DomainName autodiscover.woodgrovebank.com,mail.fabrikam.com,autodiscover.fabrikam.com

[System.IO.File]::WriteAllBytes('\\FileServer01\Data\woodgrovebank.req', [System.Text.Encoding]::Unicode.GetBytes($txtrequest))
```

### Submit the CSR and download the certificate:

Open the CSR .req file and copy the contents and paste as below. The process may differ based on the CA (I'm using zeroSSL for a free 90 day certificate):

![image](https://github.com/user-attachments/assets/ee1682c0-076d-4f9d-bf51-9ff964d4b634)

![image](https://github.com/user-attachments/assets/2d8dd5e7-5418-4828-971e-242c81d8b82b)

### Import the certificate in Exchange


```
Import-ExchangeCertificate -FileData ([System.IO.File]::ReadAllBytes('\\MS01\C$\temp\certificat
e.crt')) -PrivateKeyExportable:$true -Password (ConvertTo-SecureString -String 'mypassword' -AsPlainText -Force)
```

![image](https://github.com/user-attachments/assets/ed4b2725-4708-4298-acf8-6bcc75cb22b3)

![image](https://github.com/user-attachments/assets/7c6b7113-982f-4916-8ed7-0795ef5a584e)

### Bind the certificate to the IIS and SMTP services

```
Enable-ExchangeCertificate -Thumbprint <NewThumbprint> -Services IIS,SMTP
```
![image](https://github.com/user-attachments/assets/ed1b7941-1ff1-415a-9d68-469831063b09)

![image](https://github.com/user-attachments/assets/f9ad5280-4c62-4876-b10f-a94ded5849c6)


