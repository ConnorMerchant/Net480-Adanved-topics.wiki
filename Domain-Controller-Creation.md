## Setting up the DC from an image

Create this vm using the windows server ISO SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO this can be found at \rackstation.cyber.local\ISOS and further instructions can be found on the ISO and networking page. when creating this vm add on additional hard drive and ensure that both drives are thin provisioned. The rest of the requirements need to match the screenshot bellow.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Milestone2%20Capture%201.PNG)

Once the vm is created power it on and follow the installation wizard. Be sure to select the 2019 standard (Desktop experience). Then do custom install and put it on drive 0 . When the admin password pportion shows up you need to press ctrl shift f3. This will put you in audit mode and reboot your machine and allow you to bipass setting a password which is good if you are going to create a snapshot of it.

Once the window machine has booted back up allow it to connect to the network and then open up powershell as an admin 

use the command ``` sconfig ``` to open up the config menu. once here switch updates to Manuel and then install updates.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Milestone%202%20Capture%202.PNG)


