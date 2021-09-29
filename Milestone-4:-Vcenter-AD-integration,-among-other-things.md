# Milestone 4: Vcenter AD integration, among other things...

### Part 1: Vcenter AD integration
This lab has us accomplishing multiple different tasks. The first task is that of integrating Vcenter into AD, which would allow us to use AD credentials to log into Vcenter. In Vcenter, we access the "administration" menu, and go to "Configuration" under "Single Sign On. Here, we tab over to "Active Directory Domain" and select "join AD". Enter in your AD credentials, and after a brief moment, it should confirm. Restart the Vcenter appliance.
###
Now Vcenter is back up, we want to associate "Domain Admins" on our AD domain with the admins in Vcenter. To do this, select "Identity Sources" under the configuration menu, and add your Active Directory (yourname.local) as an identity source. It should be the first thing that pops up after you join Vcenter to the domain. Be sure to set it as the default.
![](https://github.com/Eckmatt/NETSYSSEC480/blob/daefe9b8bddf231af37ea4ccc14a4138b053a5e3/Domain.PNG)
Next, go to "Users and Groups" in "Single Sign On". Select "Groups, and Select "Administrators", and then "Add Member". Search your domain for "Domain Admins", and add that group to Vcenter's Administrators group.
![](https://github.com/Eckmatt/NETSYSSEC480/blob/e6ef1af19c7465a22aa6a376f1ad35ab0a2731bc/domainadmin.PNG)
After that, you should be able to log in to Vsphere using your AD credentials.
### Part 2: Licensing Vsphere and ESXi
Next, we have to license Vsphere and ESXi. Right click vsphere in the lefthand window and select "assign license". Click "New License", and fill out the information with what you've been given and call it whatever you want. It should select the new license automatically. Next, you have to perform the same tasks for your ESXi box. With that done, your license has been properly configured, and you won't have to see that "There are expired or expiring licenses in your inventory" message at the top of the window in Vsphere.
### Part 3: CentOS 7 Base Image
Next on the list is creating a CentOS 7 Base Image. Upload a CentOS 7 ISO to your ESXi machine and create a new VM in Vsphere. This follows largely the same process as ESXi, with a couple exceptions. Select your ESXi box as the compute resource, and tell Vsphere what storage it should use and what version of ESXi it should be compatible with it. Select "Linux" and "CentOS 7 (64-Bit) under guest OS, add one extra 30 GB disk to the default (be sure to make your disks "Thin Provision") and put your ISO in the CDROM drive. Once that's all done, turn the machine on.
###
Configuring the CentOS installer is fairly straight-forward - we make sure that date and time are configured, as well as language - then once that is done, set the install destination to be on the 16 GB drive you provisioned, and in the "Software Selection" menu, set it as an "Infrastructure Server". This will install a couple tools at the beginning to make things a little easier. Then, select "Begin Installation",  and configure a root password, as well as a new administrator user called "deployer" in the user creation menu. Once both of those tasks are completed, simply wait for the installation to finish and reboot. After that is completed, you'll want enter `nmtui` to just make sure your network adapter is set to "connect automatically". Then enter `yum update -y` and wait for that update to finish. Then clear the cache using `yum clear all`. Once that's completed, we can run `sys-unconfig`, which will perform a similar operation to sysprep in windows. Once this task is completed, the machine should turn off automatically. Go into Vsphere and disconnect the CDROM, then take a snapshot of the machine.


### Part 4: Pwsh and PowerCLI
Next we're going to do some setup on ubuntu. Install Powershell(or pwsh, in linux terms) using the command `sudo snap install powershell --classic`. Then use command `pwsh` to enter Powershell. Then in Powershell, use `Install-Module VMware.PowerCLI -Scope CurrentUser` to download PowerCLI. Once that's done, use `Get-Module VMware.PowerCLI -ListAvailable` to make sure it was installed correctly. Then, we're going to connect to our VCSA without the use of a certificate using `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore`, then `Connect-VIServer -Server vcenter.yourname.local`, then, you should be able to log in using your credentials for Vsphere. Now, you have successfully logged in to Vsphere! You can use `Get-VM` to show all of your VMs. After you do this, go back to Vsphere GUI and create a new VMs and Templates Folder under your datacenter (right click the datacenter, select "New Folder", then "New VMs and Templates Folder") and call it "BASE VMS". Move your powered off CentOS machine into the folder. Next we have a long command, so you might want to copy the following commands.
* `$base_vm = Get-VM -Name CentOS`
* `$snapshot = Get-Snapshot -VM $base_vm -Name "CentOS Base"`
* `$vmhost = Get-VMHost -Name "192.168.xx.xx"
* `$dstore = Get-DataStore datastore1`
* `$newvm = New-VM -Name "fog" -VM $base_vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore`
Now you should have a new machine named fog on the VM Network. To change it to your personal network, enter `$newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false`, then, use `$newvm | Start-VM` to turn the machine on.


### Reflection
I have a habit of completing these milestones all in a day, but they mesh very well into my schedule if I do them that way I find. I completed this assignment on 9/29, and it was pretty doable, taking me only a handful of hours over the course of the day. It was a lot of keyboard work, and my hands are a little tired now. I really like PowerCLI - I've used it and Powershell in the past, and I can't wait to see all the cool stuff we're gonna use it for down the road.



