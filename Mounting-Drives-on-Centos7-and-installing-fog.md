For our Fog box we need to get some things out of the way before we work on the mounting and installing fog.

* new user
* DNS records for fog 10.0.17.5
* change network settings
* install git

All of these tasks have been covered already and now we can mount the drive and install fog.

to mount the drive use the following commands

```
sudo -i
fdisk -l
fdisk /dev/sdb
n
p
1
w
```
It will look like this.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%201.PNG)

to make the file system and partion it use the following cmds

```
mkfs.ext4 /dev/sdb1
mkdir /images
vi /etc/fstab
```
add the following lines in fstab

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%202.PNG)

```
mount -a
cd /images
ls -l
```
you want to be able to see lost+found like in the image above. Now we are going to se the firewall so that it works with fog. This can be done using the following command but make sure to add all the services in the image bellow.Make sure to reload your firewall once all your setting are applied.

```
firewall-cmd --zone=public --permanent --add-service=ssh
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%204.PNG)


Now we can install Fog onto the box. We are pulling it down from github this can be done as normal user.

```
git clone https://github.com/FOGProject/fogproject.git
cd fogproject/bin
./installfog.sh
```
For the setup wizard you want to disable SE linux, Dont disable firewall , its redhat linux, use normal install, do not set up anything to do with dhcp or dns and not to use dhcp, dont install language packs and use https and leave host name alone.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%203.PNG)

Before pressing install we need to ad fogproject to the images directory.

```
chgrp fogproject /images/
```
Now follow the installation and go to the fog project website and then back to your terminal to finish it.

first thing we need to do now is change the password for fog this is found under users and user change password.

the Dashboard should show all green now and fog is good to go.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/m5%205.PNG)



