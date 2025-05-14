```
function Test-TlsConnection {
    param (
        [string]$Server,
        [int]$Port = 443
    )

    $protocols = @("tls", "tls11", "tls12", "tls13")
    $results = @()

    foreach ($protocol in $protocols) {
        try {
            $tcpClient = New-Object Net.Sockets.TcpClient
            $tcpClient.Connect($Server, $Port)
            $sslStream = New-Object Net.Security.SslStream($tcpClient.GetStream(), $true, ([System.Net.Security.RemoteCertificateValidationCallback]{ $true }))
            $sslStream.AuthenticateAsClient($Server, $null, [System.Security.Authentication.SslProtocols]::$protocol, $false)
            $results += [pscustomobject]@{
                Protocol = $protocol
                Supported = $true
            }
        } catch {
            $results += [pscustomobject]@{
                Protocol = $protocol
                Supported = $false
            }
        } finally {
            $tcpClient.Close()
        }
    }

    return $results
}

# Example usage:
Test-TlsConnection -Server "www.example.com"
```