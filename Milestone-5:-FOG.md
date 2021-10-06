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
![dhcp]()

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

Once this is completed, go to the web GUI for your fog machine. For username, enter "fog" and enter the password you created. We need to set up an environment that will allow us to capture an image. On the FOG dashboard, go to the top and select the icon for "Images". Select "Create New Image", and fill out the information for the xubuntu machine. Your entries should look like this when you're done:
![newimage]()

Now that this is completed, turn the network


