##Commands for deliverable videos

Deliverable 1 : Provide a demo of the function that creates the blueX-LAN network.
```
CreateNetwork -name 'Blue2-LAN' -esxi '192.168.3.12'
```

Deliverable 2 : Provide a demo that shows a running of 480-utils.ps1 cloning functionality which extracts the Base snapshot from 480-fw1 and then deploys a linked clone of this new image called blueX-fw, using saved data fields mentioned above.

This needs to have all of the presets put in vars.json
```
Creation
```

Deliverable 3 : Create a utility function within 480-utils.ps1 that will start a VM or VMs with by name.
```
PowerVM -VM Blue2-FW
```

Deliverable 4 : Create a utility function called setNetwork within 480-utils.ps1 that sets a virtual machine's network adapters to the network of your choice.
```
NWadapter -VM Blue2-FW -network 480-LAN
```

Deliverable 5 : Create another utility function called getIP to get the first IP Address of a running VM.  Create output in ansible inventory format.
```
getIP -Name Blue2-FW
```

Deliverable 6 : Install ansible and show your first ansible ping.
```
ansible vyos -m ping -i inventories/vyos1.txt --user vyos --ask-pass
```

Deliverable 7 : Replicate the deployment of the vyos base configuration
```
ansible-playbook -i inventories/vyos1.txt --user vyos --ask-pass vyos-config.yml
```


## Issues

### Copying from windows to kali
This can cause hidden characters to form. This broke my ansible inventory file for vyos1.txt used ``` dos2unix inventories/vyos1.txt ``` to clean the file up. This was only an issue with the one txt file in the future if I copy things down to windows while watching the video do not just write to windows and copy it from there. 

### Network file location can change where ansible is looking to place a file
Make sure to have things commented out when they need to be. Default is spelled default dont misspell it again like a fool.

### Scripting
Get better at scripting. The completed utils script does show a lot of features and baseline techniques. Make sure in the future to plan script with the intention of making it more complicated down the line. That way adding things like reading from a file doesnt break everything. 

### Vyos install and setting it as a base
When setting up a vyos base make sure to install the OS from it being live, delete the interface make addressed with ``` del inter ether eth0 hw-id ``` not the exact command but tab will help ensure its good, set ssh and set address to dhcp as well. 

### Calling functions properly from the script
use ``` . ./ ``` to load the script then you can call functions out of it instead of setting the function to auto call the functions in the script. 