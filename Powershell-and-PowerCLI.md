We need to install powershell on ubuntu before we can do anything else.once its install run powershell with the second command

```
sudo snap install powershell --classic
pwsh
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%208.PNG)

Now in powershell we can install powerscli using the following.

```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable

```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%209.PNG)

we also will ignore invalid certs because we dont have a CA

```
Set-PowerCLIConfiguration -InvalidCetificateAction Ignore 

```

Now to connect powershell to vcenter 

```
Connect-VIserver -Server vcenter.connor.local
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%2010.PNG)

Now go back to vsphere and we are going to create a new folder for base vms and we are going to drag the base vm into it. Creating the fould is just right clicking and creating a new folder for vms and templates.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%2011.PNG)


now in powershell on our ubuntu box we are going to use the base vm to create clones using powershell

```
$base_vm = Get-VM -Name Centos7.2009.base

$snapshot = Get-Snapshot -VM $base_vm - Name "Base"

$vmhost = Get-VMHost -Name 192.168.3.12

$dstore = Get-DataStore datastore2-super2

$newvm = New-VM -Name "fog" -VM $base_vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmstore -Datastore $dstore

```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%2012.PNG)

Now the VM is created we can set its network adapter 

```
$newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false
```

Now we can start the VM 

```
$newvm | Start-VM
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%2013.PNG)
