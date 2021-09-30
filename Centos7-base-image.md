to create a base image for CentOS7 we need to get the centOS 7 iso from rackstation making sure to get the 2009 one. Once you have the ISO create a base VM in vcenter that has meets the same specs as the image bellow. Both hard drives need to be thin provisions as well. 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%205.PNG)

Now boot up the machine and work through the CentOS install process making sure to set the proper timezone, install location and for software selection we went with infrastructure server.  Give root a password and make a deployer user with a password as well. Restart when prompted.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%206.PNG)

once you log in as root use nmtui to set up auto connect.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m4%207.PNG)

Then run the following commands to restart the network and get an address. 
``` 
systemctl restart network
ip a
```
We need to now update everything use the following commands it will take some time

```
yum update -y
yum clean all
```
Now we need to wipe it and make it ready to clone.Use the following cmd. It will powerdown you box.

```
sys-unconfig
```

Now in vcenter change the cd to no longer boot to the ISO and turn off connect on power. Then take a snapshot.




