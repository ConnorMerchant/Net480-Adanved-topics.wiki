First step is to add 2 scope options in the AD. we need to add option 66 and 67 as seen bellow.

image 6

Now we are going to make full clones out of the snapshots we took earlier. To do this go into terminal and use powershell termal use pwsh to get powershell and then follow the commands.

```
$server="vcenter.connor.local"
Connect-VIServer($vcenter)
$vmGet-VM -Name xubuntu-base
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name 192.168.3.12
$ds = Get-Datastore -Name datastore2-super2
$linkedname = "{0}.linked" -f $vm.name
$linkedvm = New-VM - LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM - Name "xubuntu-20.4-base" -VM $linkedvm -VMHost $vmhost -Datastore $ds
$linkedvm| Remove-VM
```

This will create the clone and remove the linked clone from here you should be able to see the base in vSphere. Drag the base into your base vm folder.

image 8

Now we can create a capture target by cloning xubuntu-20.4-base. once it is cloned go into settings then vmoptions and force it to boot into bios settings and ensure firmware is set to BIOS.

image 9

before booting up the target go into fog and set up space and parameters in fog to create an image. on for click the image icon and select create new image. Adjust the setting to match the image bellow and hit add.


image 10


Now we need to register the clone as a capture target. to do this go back into vsphere and boot up the clone target 
