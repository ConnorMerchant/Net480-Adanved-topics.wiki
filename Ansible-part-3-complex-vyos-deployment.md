# Intro
The point of this project is to create a playbook that would essentially have completed the firewall portion of  sec350 midterm.

## 480-FW 

You need to set next hop for this firewall like we did with the last one. If we wanted it to be on the blue network we would need to set that as well

```
set protocols static route 10.0.12.0/24 next-hop 10.0.17.201
commit
save
```

## Config

We created a config playbook located [here]() that will push the intial settings over to our box. Once it is ran the IP needs to be changed in the inventory to the new IP of the firewall.

## Firewall rules 

The rules can be found in the playbook located [here](). This covers zone,rules,firewalls and initial services needed. This playbook can be adjusted as needed for more complex or less complex rule sets.

# Reflections

This was a really interesting lab and it really hammered home how much easier things are with automation. Copy and past with playbooks lets you create rules and policies quickly and cleanly. I created a throwaway firewall to test all the rules on and once I had them down I could copy them into the file and use them almost as a template. Nuking boxes is my new favorite method of trouble shooting deliverables and it makes sure that my solution will run consistently and not just one time.
Relearning and refreshing myself with vyos was a good challenge and im happy to have looked back on what I learned previously. A big take away I have from this is that my documentation needs to be better. This class has been really helpful in forcing me to make decent documentation. I liked how this project came out and Im happy that I accomplished something that would have made my life 6 months ago much easier. 