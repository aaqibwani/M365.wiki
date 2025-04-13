1. Identify the certificate and copy its thumbprint:

```
Get-ExchangeCertificate
```

2. Run:

```
$cert = Get-ExchangeCertificate -Thumbprint <paste the thumbprint here>

$tlscertificatename = "<I>" + $($cert.Issuer) + "<S>" + $($cert.Subject)

Set-SendConnector "Outbound to Office 365" -TlsCertificateName $tlscertificatename

Set-ReceiveConnector "Default Frontend" -TlsCertificateName $tlscertificatename
```

3. Restart the Transport service