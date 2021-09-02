# Milestone 1: ESXi Setup

In this section I go through the process of installing/setting up ESXi on my supermicro server, and configuring a virtual management network.

### Mounting Installer
First things first I needed an installer. Devon provided us with the cyber.local rackstation to use for this purpose. We used the CD-ROM feature on supermicro to access the iso, and then start the machine up, and boot it through the iso.
(filepath)
#
Once this is done, you should see this screen
(installer)
#
Hit enter a couple times, and then select a drive to write to. It is recommended you overwrite the data on said drive.
(drives)
#
(overwrite)
#
Set a root password, then you should be good to go. Let ESXi install and then restart the machine. Once the machine has restarted and you are at the homepage, go into system settings with F2, then change the network settings to the static ip that you've been assigned.
