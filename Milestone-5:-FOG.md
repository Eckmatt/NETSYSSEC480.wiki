# Milestone 5: Fog


### Part 1: Installing Fog
Last time, we made a link clone of our CentOS computer called "Fog". Today, we're going to be working with our "Fog" machine. First things first is that we need to set up a proper IP address for Fog, as well as DNS records for it. I gave it IP address 10.0.17.5. Use `nmtui`, change the network adapter to a manual IP address, and then configure it as well as the default gateway and the DNS server address. It should look something like this when your done.
![nmtui](https://github.com/Eckmatt/NETSYSSEC480/blob/14eb24d32ea5e08be2a6cc0756c581963c86efeb/nmtui.PNG)

After that, go ahead and change the host name to "fog" if you haven't already. Now you can reboot the fog machine and update DNS with a new A and PTR record for fog. We're going to make some changes to the second disk on fog. Use `fdisk -l` to observe the disk partitions present. You should see two disks present - most likely named sda and sdb.

![fdisk](https://github.com/Eckmatt/NETSYSSEC480/blob/14eb24d32ea5e08be2a6cc0756c581963c86efeb/fdisk.PNG)

We're going to be using the bigger disk of the two. Use `fdisk /dev/sdb` to make changes to that disk. fdisk will now prompt you for another command. Use `n` to create a new partition. After that, you can just hit enter several times to use the default settings for all additional queries. Once the partition is set, use `w` to write the partition to the disk. Now if you enter `fdisk -l` again, you should see a partition has been set there.

![newpartition](https://github.com/Eckmatt/NETSYSSEC480/blob/14eb24d32ea5e08be2a6cc0756c581963c86efeb/newpartition.PNG)

This is a raw partition, so use `mkfs.ext4 /dev/sdb1` to format this partition into something we can actually use. Once we've done that, we need to make a new directory called images under root using `mkdir /images`. In order to have this directory mount the way we want it to, we have to first edit a file called fstab. Use `nano /etc/fstab` to open the file. It might be wise to take a snapshot of the machine before you edit this file - making a mistake might make your system unbootable. On the _last_ line of the file, write "/dev/sdb1 `TAB` /images `TAB` ext4 `TAB` defaults `TAB` 0 0". It should look something like this when you're done:

![fstab](https://github.com/Eckmatt/NETSYSSEC480/blob/14eb24d32ea5e08be2a6cc0756c581963c86efeb/fstab.PNG)

Now, save and close the file and use `mount -a` to test the configuration. If nothing appears, it means everything should be in order. If the directory /images contains a subdirectory called "lost+found", you should be safe to reboot the machine. Before we install fog, we need to make some changes to the firewall. you need to use the following command to allow several key services through the firewall so fog can function properly. Use `firewall-cmd --permanent --zone=public --add-service=https` to allow https. Now, repeat that step for the following services:
* ftp
* mountd
* mysql
* nfs
* proxy-dhcp
* rpc-bind
* tftp

After everything is said and done, perform a `firewall-cmd --reload`. The `firewall-cmd --list-all` should look like this if you've done it correctly:

![firewall](https://github.com/Eckmatt/NETSYSSEC480/blob/14eb24d32ea5e08be2a6cc0756c581963c86efeb/firewalllistall.PNG)

Now, use `cd /fogproject/bin` to access the bin folder and run the installer using `./installfog.sh`. Disable SELinux, but keep the firewall on when fog asks you to disable it. Use choice 1 when prompted for CentOS, choice N for normal server, don't change the network adapter or use DHCP options for anything (enter "n" for no), and enable HTTPS for fog. Before saying yes to continue, it would be wise to copy or otherwise take note of the two option lines listed, as these will be important in our configuration process later. 

![options](https://github.com/Eckmatt/NETSYSSEC480/blob/14eb24d32ea5e08be2a6cc0756c581963c86efeb/options.PNG)

Create a root password when prompted, and finally, when it asks you to, access your fog management console via a web browser at `10.0.17.5/fog/management`. Hit "Update/Install Now" on the web GUI, wait for it to complete, and then hit enter on your fog machine to continue the install. This will probably take a while.

### Part 2: Capture and Deploy
Now that fog has been successfully installed, we need to update DHCP with the two options that fog requested of us. If you're keeping track, it was option 066 and 067. Go to your Domain Controller, and access the DHCP Manager via "Tools --> DHCP" in the Server Manager. Navigate to the folder of your main scope (10.0.17.0) and open the "Scope Options" Folder. Right click this folder and select "Configure Options". This will open a window of available options - we need to enable 066 and 067. Go ahead and check both of those boxes off, and in the "String value:" box, enter the IP address of fog for option 066, and the binary "undionly.kpxe" for option 67. Click "Apply" and "OK". It should look like this when you're done:
![dhcp](https://github.com/Eckmatt/NETSYSSEC480/blob/966173261f6c22aaa5c1b7ee8e741465af90ad55/resources/dhcp.PNG)

Now, on your xubuntu machine, we need to run some PowerCLI commands.

* `$vserver="vcenter.eckhardt.local"`
* `Connect-VIServer($vserver)`
* `$vm=Get-VM -Name xubuntu-wan`
* `$snapshot = Get-Snapshot -VM $vm -Name "Base-xubuntu"`
* `$vmhost = Get-VMHost -Name "192.168.x.xx"`
* `$dstore = Get-DataStore datastore1`
* `$linkedname = "{0}.linked" -f $vm.name`
* `$linkedvm = New-VM -Name $linkedname -VM $vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore`
* `$newvm = New-VM -Name "xubuntu-20.04-base" -VM $linkedvm -VMHost $vmhost -Datastore $dstore `
* `$newvm | new-snapshot -Name "Base"`
* `$linkedvm | Remove-VM`
* `Move-VM -VM $newvm -Destination "BASE-VMS"`


Next, we will need to perform the same tasks for the Vyos and Windows Server VMs. This can be accomplished very simply by performing the same tasks and swapping out the values of the "$vm" variable and the "$snapshot" variable. I have created powershell scripts for both of these VMs, which you can find [here](https://github.com/Eckmatt/NETSYSSEC480/tree/main/clone-scripts). Now, to create a capture target for fog, we need to create a new linked clone called "capture-target". I've included the commands below - its the same commands used to make the fog machine in the last Milestone.

* `$base_vm = Get-VM -Name "xubuntu-20.04-base"`
* `$snapshot = Get-Snapshot -VM $base_vm -Name "Base"`
* `$capture_target = New-VM -Name "xubuntu-capture-target" -VM $base_vm  -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore`

_NOTE: If the capture-target VM is allowed to boot to the hard drive, the VM will become unusable to FOG. If this occurs, delete the capture-target from vSphere and create a new one using the same process listed above._ 

Once this is completed, go to the web GUI for your fog machine. For username, enter "fog" and enter the password you created. We need to set up an environment that will allow us to capture an image. On the FOG dashboard, go to the top and select the icon for "Images". Select "Create New Image", and fill out the information for the xubuntu machine. Your entries should look like this when you're done:
![newimage](https://github.com/Eckmatt/NETSYSSEC480/blob/966173261f6c22aaa5c1b7ee8e741465af90ad55/resources/newimage.PNG)

Now that this is completed, turn the capture-target on and get to the BIOS. Don't let it actually boot from the hard drive. Have it perform a network boot by navigating the BIOS to the boot priority, then put Network Boot as the highest. Now, exit the BIOS. The machine should go to a FOG screen where you should navigate down and select "Quick Registration and Inventory". Wait for this to finish and for the machine to restart, once you see it attempt to boot from the network again, shut the machine down. Go back to the FOG web client and click the "Hosts" button on the top of the screen, a single host should be listed under all hosts. Click the orange up arrow representing the "Capture" option, and look at the capture screen. Leave this as the defaults, except change the "Host Image" option to the Xubuntu Image you made previously and click "Update". Next navigate to the "Tasks" page, select "List All Hosts" and click "Capture" again. Navigate back to vSphere and turn the capture-target on again to the BIOS. (Hint: you can force the VM to enter the BIOS on startup in the settings under "VM Settings --> Boot Options"). Make sure it will boot from the network again, allow fog to complete the lengthy process of capturing the VM. Once this is done, the machine will reboot and attempt to network boot again. Shut the machine off and delete the machine from vSphere. If you check the Images window, it should list an xubuntu-20.04 image with the capture date, like so:
![xubuntuimage](https://github.com/Eckmatt/NETSYSSEC480/blob/e99e7359fd53370729ec007033108ea982dd1ece/resources/xubuntuimage.PNG)

Next, we will repeat this process for a windows machine. Acquire a Windows 10 iso and go through the process of sysprepping that machine. Unlike for the Windows Server, this is a pretty easy process. Create a new VM through vSphere and use the defaults. Name the machine "Windows10Base" and attach the Windows 10 iso. Go through the windows installation process and finally, once you arrive on the desktop of your new windows 10 machine, go to the command line as an administrator and run `cd sysprep` followed by `Sysprep /generalize /oobe /mode:vm`. Wait for this to complete, which should turn the machine off. Create a snapshot for the shutdown VM and you should be ready to clone this machine. Perform the same process of creating a new Image and capturing the host in FOG as you performed above, this time for your Windows machine. Create a new Image, Network Boot through the BIOS, run a Quick Registration and Inventory, assign the host to the new Image in FOG, create a new task to capture the Host, and then Network Boot the capture-target again. Allow the capture process complete like you did before, and turn the machine off once everything is done. The process of capturing the windows machine will most likely take a while.

Next, its time to test the deployment feature. Create a new VM called "xubuntu-deploy", put it on your main datacenter and your super hypervisor. Set the operating system to "Ubuntu Linux (64-bit), and configure the hardware with 1 CPU, 2 GB of RAM, a thin provision disk of around 32 GB of space. Make sure you go into VM Options and force the machine to boot to BIOS on next startup. Turn the machine on and and get to the FOG screen. Select "Deploy Image" and select the appropriate image that is available through FOG. You will need to give a fog username and password. Then, allow partclone to work and your machine should deploy next time it boots to the hard drive. You should see this screen during the deployment process:
![xubuntudeploy](https://github.com/Eckmatt/NETSYSSEC480/blob/1375dc5c9dc8847da2a376b911a7b0e2ada11327/resources/xubuntudeploy.PNG)

Congrats, you have successfully captured and deployed a machine using FOG!

### Conclusion
This was a doozy of a lab - took me approximately 7 or so hours to complete on 10/6. I had some trouble with the xubuntu machine because I had accidentally booted from the hard drive once, which lead to me spending a great deal of time trying to troubleshoot why I could not capture the VM. Other than that, I followed the instructions to a T and the whole lab turned out great. I was able to repurpose Devon's instructions into creating a VM cloning script for the 3 machines that were discussed in lab, which I've saved on the repo.

