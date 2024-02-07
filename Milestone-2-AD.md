![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/79bf3451-4d92-453f-a7fb-70d7fb9d0d67)
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/ff186e73-d885-49d8-9415-bd94aed1ba7f)
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/91dfa4bc-e7b5-4c0c-a382-6b93e10d764b)
![image](https://github.com/max-gallagher/SEC-480-Tech-Journal/assets/70865313/707d1fd9-d6a5-4439-b930-9ec5e3ec0dd2)

## Setting Up AD

Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "max.local"

New-ADUser -Name max-adm -AccountPassword(Read-Host -AsSecureString "Password") | Enable-ADAccount
Add-ADGroupMember -Identity "Domain Admins" -Members max-adm
Add-ADGroupMember -Identity "Domain Admins" -Members max-adm

## DNS Install and Setup

Install-WindowsFeature DNS

Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ZoneFile "10.0.17.4.in-addr.arpa.dns"

### DNS Records

Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “10.0.17.4.in-addr.arpa.dns”

Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "max.local" -AllowUpdateAny -IPv4Address "10.0.17.3" 

Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "max.local"

Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "max.local" -AllowUpdateAny -IPv4Address "10.0.17.2" 

Add-DnsServerResourceRecordPtr -Name "480-fw" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "max.local"

Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "max.local" -AllowUpdateAny -IPv4Address "10.0.17.100" 

Add-DnsServerResourceRecordPtr -Name "xubuntu-wan" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "max.local"

Add-DnsServerResourceRecordPtr -Name "dc1" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -PtrDomainName "max.local"

Get-DnsServerResourceRecord -ZoneName max.local -RRType A | Format-Table

Get-DnsServerResourceRecord -ZoneName 17.0.10.in-addr.arpa -RRType PTR | Format-Table

Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "max.local"


## Remote Desktop Setup

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0 

Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

## DHCP Setup

Install-WindowsFeature DHCP -IncludeManagementTools

netsh dhcp add securitygroups

Add-DHCPServerv4Scope -Name “Scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active

Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain max.local -DnsServer 10.0.17.4 -Router 10.0.17.2

Add-DhcpServerInDC -DnsName max.local -IPAddress 10.0.17.4
