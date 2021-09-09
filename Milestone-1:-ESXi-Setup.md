# Milestone 1: ESXi Setup

In this section I go through the process of installing/setting up ESXi on my supermicro server, and configuring a virtual management network.

### Mounting Installer
First things first I needed an installer. Devon provided us with the cyber.local rackstation to use for this purpose. We used the CD-ROM feature on supermicro to access the iso, and then start the machine up, and boot it through the iso.
(filepath)
###
Once this is done, you should see this screen
(installer)
###
Hit enter a couple times, and then select a drive to write to. It is recommended you overwrite the data on said drive.
(drives)
###
(overwrite)
###
Set a root password, then you should be good to go. Let ESXi install and then restart the machine. Once the machine has restarted and you are at the homepage, go into system settings with F2, then change the network settings to the static ip that you've been assigned. Access the web client for ESXi and create a new virtual switch (with no uplink) and port group.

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
