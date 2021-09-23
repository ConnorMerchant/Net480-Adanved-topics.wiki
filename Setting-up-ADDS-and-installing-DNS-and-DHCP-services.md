Now that we have the baseline of the DC taken we can start to customize the the DC to fit our needs. This page will cover the following.
* Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially

* Complete configuration using powershell/ssh from xubuntu-wan

* install adds (yourname.local)

* install dns

* create A and PTR entries for vcenter.yourname.local at 10.0.17.3

* enable remote desktop via powershell

* install dhcp services

* create a dhcp scope from 10.0.17.101-150
       router should be 10.0.17.2
       dns server should be 10.0.17.4

* create a named domain admin (yourname-adm.yourlastname.local)


The First step will be to change the network adapter in vmware from the VM network to the 480 wan.

Now that we are on the 480 network we need to change the networking and IP configurations and rename the host.

 Boot up the VM once it powers on it will ask for Admin creds. Since we have already created a base we can add a password now. 

To change the IP Address, Subnet, Default Gateway and Host name using powershell and ``` sconfig ``` Do it in this order because the server will restart when you change the name.

Now that this is complete we will switch over to doing this remote from our Ubuntu vm using SSH and the deployer account we previously created. 


## ADDS

We need to install and set up AD first use the following commands to do so

```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

Get-Command -Module ADDSDeployment

Install-ADDSForest -DomainName “yourname.local”

```

It will then prompt you for a password and will need to restart 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%205.PNG)


Give your server time to restart and connect in again using ssh

Check if your forest has been created

```
GET-ADDomain
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%206.PNG)

You can see next to forest that it reflects what you set it to

To add new users to the AD using the following command

```
New-ADUser -Name Connor-adm -AccountPassword(Read-Host -AsSecureString AccountPassword) -PassThru | Enable-ADAccount

Add-ADGroupMember -Identity "Domain Admins" -Members Connor-adm

Get-ADGroupMember "Domain Admins" 


```


![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%208.PNG)

## DNS

Next DNS needs to be created This is done with the following set of commands

```
Install-WindowsFeature DNS -IncludeManagementTools
```

Check that it is installed using the following cmd

```
Get-WindowsFeature | where {($_.name -like “DNS”)}
```
![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%207.PNG)

once we know that it has been sucessfully installed we can make the DNS primary zone and DNS forwarder

```
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “17.0.10.in-addr.arpa.dns”

Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
```
to test your DNS use

```
Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "connor.local"
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%209.PNG)

Now we are going to create an A Record and a PTR record for our vcenter.

```
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "connor.local" -IPv4Address "10.0.17.3" 

Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.connor.local"
```

## RDP

RDP needs to be enabled as well and this is done with the following cmd

```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
```


## DHCP

DHCP is set using the following commands this will also create a scope for 10.0.17.101-150


```
Install-WindowsFeature DHCP -IncludeManagementTools

Add-DHCPServerv4Scope -Name “WKS Scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active

Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain connor.local -DnsServer 10.0.17.4 -Router 10.0.17.2

Add-DhcpServerInDC -DnsName dc1.connor.local -IpAddress 10.0.17.4
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%2010.PNG)


To get deliverables you need to ensure that xubuntu is set with DNS for dc1 and the search domain is connor.local

