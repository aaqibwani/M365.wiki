You need to create a new folder and place you .crt and key files in it. Rename both files to have the same name (but different extension):

{{sitename}}.crt
{{siteName}}.key
In case your key file is a regular txt - just change extension to .key.

After that open cmd in that folder and run certutil -mergepfx [INPUTFILE] [OUTPUTFILE]

Example:

certificate file: mySite.crt

key file: mySite.key

certutil command: certutil -mergepfx mySite.crt mySite.pfx

Note: you will be asked to provide password for newly created .pfx file - don't forget to memorise/store it - as it will be required during certificate import on the target system.

![Screenshot 2024-09-08 021252](https://github.com/user-attachments/assets/0ed1fb7c-561c-4cc8-a482-d8a98f99e890)

Import-ExchangeCertificate -Server MS01 -FileData ([System.IO.File]::ReadAllBytes('\\ms01\c$\users\administrator.idiotbox\downloads\mail.pfx')) -Password (Get-Credential).password
![Screenshot 2024-09-08 022133](https://github.com/user-attachments/assets/d813e7af-f7f8-41c9-aa99-c98809bf3c3f)
![Screenshot 2024-09-08 022356](https://github.com/user-attachments/assets/6b3e7d8e-c05d-4bbd-8bff-4469c8b13d21)

Enable-ExchangeCertificate -Thumbprint 8470DC4875E15EC0838013BCA14172FCEF9B0501 -Services SMTP,IIS
![Screenshot 2024-09-08 022528](https://github.com/user-attachments/assets/98556073-a894-44f8-bbb8-b28443799f3d)




