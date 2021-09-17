Now that we have the baseline of the DC taken we can start to customize the the DC to fit our needs. This page will cover the following.
* Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway pointing to vyos:10.0.17.2 initially

* Complete configuration using powershell/ssh from xubuntu-wan

* install adds (yourname.local)

* install dns

* create A and PTR entries for vcenter.yourname.local at 10.0.17.3

* enable remote desktop via powershell

* install dhcp services

* create a dhcp scope from 10.0.17.101-150
       router should be 10.0.17.2
       dns server should be 10.0.17.4

* create a named domain admin (yourname-adm.yourlastname.local)


The First step will be to change the network adapter in vmware from the VM network to the 480 wan.

Now that we are on the 480 network we need to change the networking and IP configurations and rename the host.

 Boot up the VM once it powers on it will ask for Admin creds. Since we have already created a base we can add a password now. 

To change the IP Address, Subnet, Default Gateway and Host name using powershell and ``` sconfig ``` Do it in this order because the server will restart when you change the name.

Now that this is complete we will switch over to doing this remote from our Ubuntu vm using SSH and the deployer account we previously created. 





  