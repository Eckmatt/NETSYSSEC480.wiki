# Milestone 1: ESXi Setup

In this section I go through the process of installing/setting up ESXi on my supermicro server, and configuring a virtual management network.

### Mounting Installer
First things first I needed an installer. Devon provided us with the cyber.local rackstation to use for this purpose. We used the CD-ROM feature on supermicro to access the iso, and then start the machine up, and boot it through the iso.
(filepath)
###
Hit enter through the installer a couple times, and then select a drive to write to. It is recommended you overwrite the data on said drive.
###
Set a root password, then you should be good to go. Let ESXi install and then restart the machine. Once the machine has restarted and you are at the homepage, go into system settings with F2, then change the network settings to the static ip that you've been assigned. Access the web client for ESXi and create a new virtual switch (with no uplink) and port group for said switch via the networking tab.

### Vyos Setup
Once your ESXi host is up and running, upload a vyos install image to the host, create a new virtual machine with a linux debain 10 OS, and mount the vyos image in the CD-ROM drive. Give the machine a second network adapter, with one set to the default "VM Network" and the other given to your new port group. Boot up the machine and login to vyos using default username and password (vyos). Enter the command "install image" to begin the vyos install process, just use the defaults for everything. Once that's done, power the machine down, disconnect the CD-ROM drive and then create a snapshot of the machine, in case we need a fresh vyos machine later. Once this is done, I went into configure mode on vyos and started tweaking interfaces.

* set interfaces ethernet eth0 address 192.168.x.x/24
* set interfaces ethernet eth1 address 10.0.17.2/24
* set interfaces ethernet eth0 description FOSTER-CYBER-LOCAL
* set interfaces ethernet eth1 description 480-WAN
* set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
* set system name-server 192.168.4.4
* set system name-server 192.168.4.5
* set service dns forwarding listen-address 10.0.17.2
* set service dns forwarding allow-from 10.0.17.0/24
* set service dns forwarding system
* set nat source rule 10 source address 10.0.17.0/24
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 translation address masquerade
* set system host-name 480-fwxx
* commit
* save


### Xubuntu installation
After creating vyos firewall, the next and last thing to do for the milestone is to setup an xubuntu machine. Configur a new VM with 2 CPUs, 3 GB of RAM, and 2 hard disks - one 30 GB, one 15 GB. Place the machine on the "VM Network" port group momentarily so that you can perform updates and such on install. Put an xubuntu installer ISO into the CD drive, and boot up the machine. After doing most of the same steps as you performed for ESXi (selecting the disk, setting a timezone, etc), set up the hostname and your username and password, and install xubuntu. Restart the machine when its over and disconnect the installation media. Log into the machine and access the terminal.

### Xubuntu Setup
The first thing to do with xubuntu is install git. This can be accomplished by typing the command:
`sudo apt install git`. xubuntu will prompt you for your password. Enter it and let git install. After which, we will need to clone a repo provided to us by Devon. Type the command `git clone https://github.com/gmcyber/480share`. You shouldn't need to enter your github credentials to access this repo. After you clone the repo, if you enter `ls` you should see there is a new "480share" directory. CD into it. Edit the run privledges of the "ubuntu-sealer" script by using `chmod +x ubuntu-sealer.sh`. Once this is done, run the script using `sudo ./ubuntu-sealer.sh`. This script will probably take a couple minutes to run. Once the script is finished, shutdown the machine and create a snapshot of it like how we did with the vyos machine. Then, change the network to 480-WAN and turn on the machine again. I took this opportunity here to configure my IPv4 settings. I set my IP to 10.0.17.100/24 and 10.0.17.2 as my gateway, and set the DNS server to 10.0.17.2. Make sure you set the connection to "Manual" instead of "Automatic (DHCP). After this, I opened the "Users and Groups" app to create a new user. Create a new user with a new password, and set their account as an "admininistrator". After this, log out. Log in as your new administrator, and delete your first user, along with its home folder.