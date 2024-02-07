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

### A Records

Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "max.local" -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "max.local" -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "max.local" -IPv4Address "10.0.17.100"

### PTR Records

Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.max.local"
Add-DnsServerResourceRecordPtr -Name "480-fw" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.max.local"
Add-DnsServerResourceRecordPtr -Name "xubuntu-wan" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.max.local"

## Remote Desktop Setup

Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0 

Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

## DHCP Setup

Install-WindowsFeature DHCP -IncludeManagementTools

netsh dhcp add securitygroups

Add-DhcpServerv4Scope -Name "max.local" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active

Add-DhcpServerInDC -DnsName "max.local" -IpAddress 10.0.17.4

Set-DhcpServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain "max.local" -DnsServer 10.0.17.4 -Router 10.0.17.2