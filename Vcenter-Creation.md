We are going to use xubuntu to create vsphere. We need to first mount mount the drive for Vsphere onto xubuntu from vmware this is done like it has been in ever other lab. Once it is complete it will show up on xubuntu desktop 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M3%204.PNG)

Right click and mount it. To install go into terminal use the following cmds

```
cd /media/VWware\ VCSA/vcsa-ui-installer/lin64

./installer

```

From here you need to follow the installer user the image bellow to ensure you have the correct settings 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M3%202.PNG)

For the second part of the installer use the following image to ensure your settings are correct

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M3%203.PNG)


Now you can use vSphere on your web browser. For the remaining configurations we need to go there.

Once there we need to create a new data store called connor.local and then add a host to it. This host is our vmware.

This is done by right clicking and then adding host. Here you need to enter the IP of super2 and then give it the credentials it requests.

Once completed it will look like this.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M3%205.PNG)

