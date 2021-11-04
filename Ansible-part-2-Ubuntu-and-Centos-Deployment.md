## FW Changes

### 480-FW

We need to set up a static route for the blue wan network for this use the following commands

```
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
commit
save
```

### Blue2-FW

Blue2-FW will serve as DHCP for our new network we pushed this out using ansible with the playbook for that found [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/vyos-blue.yml)

To see that its working on blue2-fw run 
```
Show service
```
## Centos Deployment

We need to create 3 Centos boxes using the script we made and then deploy ansiible to configure them. Switch them to the blue2-WAN and get the IP that was given to them by DHCP so you can enter it into the linux inventory

The linux inventory can be found [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/inventories/linux.yaml) and this eventually will have the info for Ubuntu as well. 

We need to create a playbook found [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/centos-config.yml) and put the shh public key in it. to generate this key run ``` ssh-keygen -t rsa -C "480" ```

The last file we need is a Jinja template that can be found [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/files/ifcfg.j2)

Now run the playbook and ssh into the boxes with the proper IP to check if everything has been updated properly

## Ubuntu Deployment

We need to create a new base box and snapshot for our network. To do this create a new VM using the ubuntu ISO on rack-station. Go thorugh the install selecting defaults and installing openssh when prompted. Run the baseline script as sudo that we are given to ensure the box can be easily cloned. 

These are the presets

image 1

The ubuntu boxes need to be added to the linux inventory and then the playbook needs to be created. This playbook is very similiar to Centos with only a few changes for file paths. the playbook can be found [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/ubuntu-config.yml)

## Reflection


