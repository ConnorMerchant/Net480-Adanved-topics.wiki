Log onto your ESXI that was set up in the hypervisor lab

First step is to create a new data store using the new datastore wizard under the storage tab in VMware. Once in the wizard follow the direction and select the second drive.

Once data store2-super2 has been created select it for storage create a file for ISOs and add the Vyos and xUbuntu ISOs from 
 \\rackstation.cyber.local\ISOS 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%203.PNG)

Next you need to create a vitual switch for creating a 480 Wan for this class. This is done in the networking tab and then under virtual switch.

To create the new switch click the add standard virtual switch and adjust the setting to what is needed. Since this is a virtual WAN it does not need an uplink. 

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%204.PNG)

Now create a matching port group for you WAN set the virtual switch to the 480-wan. This is done in the port group tab using the add port group button.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%205.PNG)

The Vyos Firewall is the next thing that needs to be created. This is going to be done in the virtual machine Tab.

Using the Create/Register VM button follow steps making sure to name the FW and set compatibility to esxi 6.5 The reason for this is to make sure that all machines are compatible on any host in the server cluster. For the guest os use linux and then version is Debian 10 64 bit. For Storage select the larger drive which in this case is datastore2. For custom settings you can slim down the ram to 1024 mb and memory to 8gb make sure to select thin provisioned. While still in the customize portion make sure to add a network adapter then set one network adapter to look outward at the vm network and the other to the 480-wan. Next for the CD drive make sure that it is pointing to the ISO for Vyos that was created in the earlier portion of the lab. 


![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%206.PNG)

The last page should look like this and then hit finish.



