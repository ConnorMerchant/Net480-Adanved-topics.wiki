## Setting up the DC from an image

Create this vm using the windows server ISO SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO this can be found at \rackstation.cyber.local\ISOS and further instructions can be found on the ISO and networking page. when creating this vm add on additional hard drive and ensure that both drives are thin provisioned. The rest of the requirements need to match the screenshot bellow.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Milestone2%20Capture%201.PNG)

Once the vm is created power it on and follow the installation wizard. Be sure to select the 2019 standard (Desktop experience). Then do custom install and put it on drive 0 . When the admin password pportion shows up you need to press ctrl shift f3. This will put you in audit mode and reboot your machine and allow you to bipass setting a password which is good if you are going to create a snapshot of it.

Once the window machine has booted back up allow it to connect to the network and then open up powershell as an admin 

use the command ``` sconfig ``` to open up the config menu. once here switch updates to Manuel and then install updates. The date and time will also need to be set to the desired zone for this I used eastern time.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/Milestone%202%20Capture%202.PNG)

This process takes a large amount of time and the server will need to restart multiple times most likely.

After updates are done you need to create a User using power shell. This will be our deployer user.

```
$Password = Read-Host -AsSecureString

# Enter your password

New-LocalUser "deployer" -Password $Password -Description "Deployer"

```

You can check that the user has been created and is in the proper group by using the command

```
Get-LocalGroupMember -Group Administrators 
```

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%202.PNG)

Next thing we need is to install SSH onto the server for remote access and management.Use the following command to do that.

``` 
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0 

Start-Service sshd

Set-Service -Name sshd -StartupType Automatic

Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "c:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force


```

Once SSH has been set up go back into VMware and install VMwaretools onto the DC this can be found by right clicking the VM and then look under guestOS

Next step is to go back into the VM and use the Disk Cleanup tool to get rid of unnecessary files 

Once that is complete we can uses Sysprep in the cli to finish prepping the machine. We need to first grab a script for it. The script can be retrieved with this command

```

wget http://raw.githubusercontent.com/gmcyber/4809share/master/unattend.xml -Outfile C:\unattend.xml 

```

Once you have this open up CMD and run the command 

```
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml

```

If this error occurs reboot your system and try again

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%203.PNG)

if it was successful it will show this.

![](https://github.com/ConnorMerchant/Net480-Adanved-topics/blob/main/M2%204.PNG)

Once this goes through your machine will power down.

Change the the CD drive to host and then snapshot this as a baseline. 









