To your vsphere to your domain go up to menu, select administaration and scroll down to single sign on and select configuration then Active directory domain.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M4%201.PNG)

then join AD and enter information for you network. I used connor.local and connor-adm and left the OU blank

once you have joing restart vshpere. You can access this by going to your vsphere adress through port 5480 then do action reboot. This will take some time about 10 minutes.


Once this reboot is finished we need to add an Identity source that is our AD it is in the same configuration area as joining a domain. it auto populated for our needs set this to default. 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M4%202.PNG)

Now we need to add group perms so that domain admins also have adm controls on vsphere go to the single sign on and then users and groups. From here go to groups and select administrators and then add members.

From here add members from connor.local and search Domain admins and add them to the group.

Log out as administrator and log in as your domain adm account.

## Licensing

To license you need to right click on the vcenter and assign license and then do the same for vSphere When completed it will looks like this.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M4%204.PNG)
