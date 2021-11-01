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
