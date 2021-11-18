# Intro
For this milestone we created a server core and pushed out playbooks to it to configure certain elements and create some basic domain services.

## Creating the server Core

Creating the server core is just milestone 2 all over again to get a solid base image to clone.

## Vyos DHCP setting

We created a reservation based on the mac address of the new core. This was done before powering the machine on so that on first boot it would get the IP it needed. The playbook for vyos utils can be found [here](). I also made a small change to my util function so that it could get the Mac address.

## Networking playbook

We ran a network playbook located [here]() that changed ip to static,adjusted hostname, set admin password and reboots the machine
 
## Domain playbook

The Domain playbook located [here]() creates a forest and makes the domain controller. 

## Creating OU

The last playbook we ran was to create the OUs needed for our domain. The playbook is located [here]() creating OUs was something that was well documented and I pulled most of the code from the first website on google.

# Reflections

I need to read my notes better. The issues I did run into were easily fixed by some basic trouble shooting. Ansible is surprisingly good at letting you know exactly where the problem lays. I did have a bit of issue with pathing for one thing but reading the errors pointed me right were I needed to look. This is another lab that really hammers home the importance of ansible and how good it is for creating things. The trick with setting a dhcp reservation was something that was nifty and I would like to use more of in the future. 

small issue with visual code uploading things to github I need to give perms to it. 