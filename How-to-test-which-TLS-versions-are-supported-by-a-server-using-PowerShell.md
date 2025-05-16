## Verify the TLS versions supported by a remote server

```
function Test-TlsConnection {
    param (
        [string]$Server,
        [int]$Port = 443
    )

    # Validate server name
    try {
        $serverIp = [System.Net.Dns]::GetHostAddresses($Server)
        if ($serverIp.Length -eq 0) {
            throw "Invalid server name"
        }
    } catch {
        Write-Host "Error: Invalid server name or unable to resolve DNS." -ForegroundColor Red
        return
    }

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


## Verify the TLS versions on a server


```
Function Get-TlsStatus {
    Param (
        [string]$RegPath,
        [string]$RegName
    )
    $regItem = Get-ItemProperty -Path $RegPath -Name $RegName -ErrorAction Ignore
    $value = if ($null -eq $regItem) { "Not Found" } else { $regItem.$RegName }
    return $value
}

$TlsSettings = @()

$protocols = @(
    @{ Name = "TLS 1.3"; Path = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.3" },
    @{ Name = "TLS 1.2"; Path = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2" },
    @{ Name = "TLS 1.1"; Path = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.1" },
    @{ Name = "TLS 1.0"; Path = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0" }
)

foreach ($protocol in $protocols) {
    $enabledServer = Get-TlsStatus "$($protocol.Path)\Server" "Enabled"
    $disabledByDefaultServer = Get-TlsStatus "$($protocol.Path)\Server" "DisabledByDefault"
    $enabledClient = Get-TlsStatus "$($protocol.Path)\Client" "Enabled"
    $disabledByDefaultClient = Get-TlsStatus "$($protocol.Path)\Client" "DisabledByDefault"

    $TlsSettings += [PSCustomObject]@{
        "Protocol Version"      = $protocol.Name
        "Server Enabled"        = if ($enabledServer -eq 1) { "Enabled" } else { "Disabled" }
        "Server Disabled by Default" = if ($disabledByDefaultServer -eq 1) { "Disabled" } else { "Enabled" }
        "Client Enabled"        = if ($enabledClient -eq 1) { "Enabled" } else { "Disabled" }
        "Client Disabled by Default" = if ($disabledByDefaultClient -eq 1) { "Disabled" } else { "Enabled" }
    }
}

# Display TLS settings in a friendly table format
$TlsSettings | Format-Table -AutoSize
```