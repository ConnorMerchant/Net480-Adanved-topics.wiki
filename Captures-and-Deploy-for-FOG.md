First step is to add 2 scope options in the AD. we need to add option 66 and 67 as seen bellow.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%206.PNG)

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

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%208.PNG)

Now we can create a capture target by cloning xubuntu-20.4-base. once it is cloned go into settings then vmoptions and force it to boot into bios settings and ensure firmware is set to BIOS.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%209.PNG)

before booting up the target go into fog and set up space and parameters in fog to create an image. on for click the image icon and select create new image. Adjust the setting to match the image bellow and hit add.


![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%2010.PNG)


Now we need to register the clone as a capture target. to do this go back into vsphere and boot up the clone target. In the Bios go to boot and then set boot to network boot first and use f10 to save and exit.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%2011.PNG)

when it reboots in the pixie menu go down to quick regestration and inventory. Once you select this TURN THE VM off in vsphere once it has gone through the whole inventory.

Now go back to fog and select the host icon and select your host and use the yellow icon to create a capture.in this menu change hot image to xubuntu-20.4-(1). Than go to tasks select hosts and then select the yellow capture button again.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%2012.PNG)

Go back into Vshpere and boot the machine again to bios and it will capture the whole image once its done power off the machine and check in fog if the image was captured the size will be much larger than originally. 
![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%2014.PNG)
Now you can create a new vm and have it deploy using fog. Create a vm with your desired settings it does not need to boot to an ISO because it will go to fog. Make sure it boots to bios. 

Set it to network boot like we did before.Once you get to the fog menu select quick deploy and choose your image. it will pull the image from fog and will look like this 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%2013.PNG)

### Trouble shooting and notes

There was a few times when I just needed to make new base images and clones. I am unsure why and the Professor said it would be easier to create a new base than to fix the one that was already created. 

The second OS I did this for was Centos because I already had a base image for it. 