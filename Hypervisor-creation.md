# Creating an esxi on Super-ipmi

Go to https://super-ipmi2.cyber.local and log in 

once logged in navigate to virtual media and select cd-ROM image then fill out the information to path to the ISO that you need. 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%201.PNG)

once you have the ISO on super impi go to remote control and select iKVM/HTNL5 and select the button to launch the server manager. 

Once in there power on the machine and enter the boot menu. On the boot menu select vefi and hit enter.

When you are able to select a disk to install onto select the Micron drive that is smaller than the Samsung drive.

Follow along with the install wizard  and once it is complete allow it to install and reboot. This process took a while.

Once the server boots up again press f2 and begin configurations. Since the password was already set in the creation process that can be skipped. The main thing is to configure the network properly.

In the network configuration select ipv4 and set address to static and enter proper address.

Then Set DNS in the same area changing the name to super 2 and finally check the DNS suffix which should be cyber.local


![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%202.PNG)

Once this is configured save changes and go back using esc.

