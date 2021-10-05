First step is to add 2 scope options in the AD. we need to add option 66 and 67 as seen bellow.

image 6

Now we are going to make full clones out of the snapshots we took earlier. To do this go into terminal and use powershell termal use pwsh to get powershell and then follow the commands.

```
$server="vcenter.connor.local"
Connect-VIServer($vcenter)
$vmGet-VM -Name xubuntu-wan
$snapshot = Get-Snapshot -VM $vm -Name "Base"
```
image 7

```
$vmhost
```