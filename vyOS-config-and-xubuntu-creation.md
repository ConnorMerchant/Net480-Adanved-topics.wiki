## VYOS configuration

The first step is to power on the VM and log on using the vyOS default password and user name. 

Once the machine is good to go you need to install the image using the command

``` install image ```

use all of the presets that are offered to you set a strong password when prompted and do not forget it.

Once it is done you need to power off the machine using the command 

``` poweroff ```

Now that the machine is powered off take a snap shot of the FW vm. First you need to adjust the settings of the machine and change the cd to host device and unselect connect at power on once that is save you can take the snap shot. This is done by right clicking on the vm and selecting the take snapshot option.


Now power the machine back on and start the configuring process using the following commands.

``` 
configure

set interface ethernet eth0 address 192.168.3.42/23

set interface ethernet eth0 description FOSTER-CYBER.LOCAL

set interface ethernet eth1 description 480-WAN

set interface ethernet eth1 address 10.0.17.2/24

set protocols static route 0.0.0.0/0 next-hop 192.168.3.250

set system name-server 192.168.4.4

set system name-server 192.168.4.5

set service dns forwarding listen-address 10.0.17.2

set service dns forwarding allow-from 10.0.17.0/24

set service dns forwarding system 

set nat source rule 10 source address 10.017.0/24

set nat source rule 10 outbound-interface eth0

set nat source rule 10 translation address masquerade 

set system host-name 480-fw2

commit

save

```
![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%209.PNG)

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%2010.PNG)

## Ubuntu creation 

create the new vm using the ISO for ubuntu. The setting need to be adjusted to match the ones in the screenshot bellow.Make sure to set the cd drive to the iso and then change it once installation is finished. network adapter needs to be set to vw network for setup then switched to 480wan once the guide says to.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture%208.PNG)

once the machine has been created we need to prep and pull down the 480 repo. This is done with the following commands

``` 
git clone https://github.com/gmcyber/480share

cd 480share/ 

chmod +x ubuntu-sealer.sh
sudo ./ubuntu-sealer.sh
sudo shutdown -h now

```

In vmware change the cd drive to host and select connect at power on. 

Now we need to take a clone of this VM done in the same way that the snapshot was created before.

Once the snapshot has been taken we can adjust the VM more towards our needs. This is done by changing the username and adjusting the network connection. Set the adapter to the 480 wan in Vmware and on the machine manually set the IP address to match the screenshot.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Capture7.PNG)