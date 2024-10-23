Implementation Steps
Installed DHCP Services on FS01-Henzly

Utilized Active Directory Domain Services (ADDS) for installation.
Confirmed installation completion and service status.
Authorized the DHCP Server

Accessed PowerShell with administrative privileges.
Executed the command to authorize the DHCP server:
powershell
Copy code
Add-DhcpServerInDC -DnsName "FS01-Henzly" -IpAddress "192.168.1.10"
Verified the server was successfully authorized in ADDS.
Refreshed the DHCP Server

Restarted the DHCP service to ensure all configurations were applied.
Remote Access to ADDS

Established a remote PowerShell session to the ADDS environment:
powershell
Copy code
Enter-PSSession -ComputerName "ADDS-Server" -Credential (Get-Credential)
Retrieved DHCP Leases

Executed the Get-DhcpServerv4Lease cmdlet to fetch active leases:
powershell
Copy code
Get-DhcpServerv4Lease -ScopeId "192.168.1.0"
Analyzed the output to monitor IP address distribution and lease expiration.