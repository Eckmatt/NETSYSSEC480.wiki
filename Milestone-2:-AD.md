# Milestone 2: AD Setup

With my new ESXi machine up and running, it was time to setup an Active Directory Server. I created a new virtual machine on ESXi called "server19-gui" and attached a windows server installer. I would recommend giving the machine 2 cpus and 4 GB of RAM, as well as 2 40 GB hard disks - AD is not actually that resource intensive and therefore we can get away with creating an underpowered VM.

### Sysprepping Server
Continuing the trend with my last two machines, I set out to create an easily deployable snapshot - a sort of "baseline" if you will. There is a very clean and efficient way to do this via a tool called "Sysprep". However, it takes a bit of work to set it up. First things first, when we install windows server (Desktop Experience - so we can use the GUI) we need to bypass giving the administrator a password - use the shortcut `CTRL+SHIFT+F3` to go into "audit" mode. This will allow us to setup some things on our server before we Sysprep it. I made sure to download all the latest updates for windows server, set the correct timezone (EST) and created a new Administrator called "deployer". This "deployer" will be used by Sysprep - it needs to have a password that does not expire. This can be accomplished by the `New-LocalUser` and `Add-LocalGroupMember` commands in Powershell. Next, we need to download an SSH service so we can remote manage this system. Use `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` If this works, you should be able to use the command `Start-Service sshd`. If this command fails, it probably means you got the name of the install wrong. We have more SSH setup to preform before we Sysprep, so bear with me.

###
![](https://github.com/Eckmatt/NETSYSSEC480/blob/e4d2d437e5714a21eeaf9b576e67201af7ccb210/image_2021-09-22_145157.png)
###
You're going to want to perform these commands. Make sure it matches to the letter. (In between "Powershell" and "ShellIds" in that filepath is a "1") After this has been completed, go to the start menu and open up the "Disk Cleanup" tool. Select everything possible in the tool, select "OK", and delete the files. After that, we are going to wget a file from Devon's 480share.
![](https://github.com/Eckmatt/NETSYSSEC480/blob/4b6e9ebe24de427088154490d16f7901332b139a/image_2021-09-22_150125.png)
###
After this, you'll probably want to restart the machine. Close the Sysprep tool that starts on startup. Open the command line, move to the c:\ directory, and enter `dir`. Then, use Sysprep by entering `C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:c:\unattend.xml`. Now, let your computer work, it should shutdown automatically. After that, disconnect your CDROM drive from the VM. Create your snapshot, and you have successfully sysprepped the machine!

### AD Setup
Now, log in and setup your local administrator password. Change your network segment to "480WAN" and go into the network adapter settings and set a static IP of 10.0.17.4/24, and point your default gateway and DNS to 10.0.17.2. Best to change your hostname now to "dc1" and restart the computer. Devon has asked us to perform these setup tasks remotely, so we're going to be using powershell to set up our domain. First, we need to add the AD feature. Use `Add-WindowsFeature AD-Domain-Services` to install AD tools. Once thats created, you need to create a new forest using `Install-ADDSForest -DomainName yourname.local -InstallDNS`. This will create a new domain as well as install DNS services on your DC. To check this was created correctly, run `Get-DnsServerZone -ComputerName yourDC`.

### DNS Config
In order to set up DNS, we need to run a series of commands that creates a new zone, as well as records for each of our machines. To setup our zone, we need to run the following commands:
* `Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile "10.0.17.in-addr.arpa.dns"`
* `Add-DnsServerForwarder -IpAddress 8.8.8.8 -PassThru`
* `Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "eckhardt.local" -AllowUpdateAny -IPv4Address "10.0.17.3" -CreatePtr`
Perform the final command an additional time for each of the devices you want to record in DNS. (For this lab, that would be dc1, ubuntu, and vyos) Be sure to update the network settings in ubuntu to look for DNS at dc1.

### DHCP Config
Once DNS is set up, next on the list is DHCP. Luckily, setting up DHCP is as easy as running another series of commands via Powershell.

* `Install-WindowsFeature DHCP -IncludeManagementTools`
* `netsh dhcp add securitygroups`
* `Restart-service dhcpserver`
* `Add-DHCPServerv4Scope -Name "Main Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active`
* `Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -LeaseDuration 1.00:00:00`
* `Set-DHCPServerv4OptionValue -ScopeId 10.0.17.0 -DnsDomain eckhardt.local -DnsServer 10.0.17.4 -Router 10.0.17.2`
* `Add-DhcpServerInDC -DnsName eckhardt.local -IPAddress 10.0.17.4`



### Install Remmina
After setting up Active Directory, DNS and DHCP, we need to install Remmina to remote desktop into our AD server. In order to install Remmina on xubuntu, first add the repository using 
* `sudo apt-add-repository ppa:remmina-ppa-team/remmina-next`
* `sudo apt update`
* `sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret`

Once all this is done, you can run remmina and access your dc by giving the correct address, username/password, and domain information.

### Reflection
This lab was a doozy, especially after I completed it all in one day (9/22). I spent that day doing Milestone 3 as well, if memory serves me right, it took about 6 or so hours to do this lab, with taking regular breaks to eat and perform other tasks throughout the day. I would say the most challenging thing about this was configuring DNS. I had initially configured DNS incorrectly and it lead to a lot of headaches, including me missing PTR records and trying to make A records before I had even created a zone. I ended up going into the windows server gui to delete the records and start over.