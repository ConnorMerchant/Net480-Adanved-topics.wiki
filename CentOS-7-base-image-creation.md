to create a base image for CentOS7 we need to get the centOS 7 iso from rackstation making sure to get the 2009 one. Once you have the ISO create a base VM in vcenter that has meets the same specs as the image bellow. Both hard drives need to be thin provisions as well. 

image 5

Now boot up the machine and work through the CentOS install process making sure to set the proper timezone, install location and for software selection we went with infrastructure server.  Give root a password and make a deployer user with a password as well. Restart when prompted.

image 6

once you log in as root use nmtui to set up auto connect.

image 7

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




