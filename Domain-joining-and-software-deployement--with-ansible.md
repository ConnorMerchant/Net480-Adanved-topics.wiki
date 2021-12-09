# FSO2

The file share was easy and was pretty much the same as the other server setup. 

# Domain Joining with Ansible

My playbook for domain joining can be found [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/domain-joiner.yml) and covers my servers and work stations. I also added in some commands  using ``` ansible-galaxy collection install ansible.windows ```

# Workstation Configs

First we needed to create a base windows box and ran updates as well as prepped it using the same technique from milestone 2.
Once this is create make the two clones and then run the domain joiner script

After that we ran a config playbook located [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/windows-rdp.yml) that adjusts power settings and enables rdp

# Software Install

The software installer playbook is [here](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/ansible/windows-Software.yml) and ran very smooth all I needed to do was point to the correct files after downloading msi installers.

# Issues

My major issue was not setting up my wks base properly at first. This took some time to realize but after some troubleshooting I realized that my issue came about from ansible sshing into cmd instead of powershell.In the future I will make sure to keep that in mind.

not as much of an issue but vcenter tools is something I need to put on all of my base images
