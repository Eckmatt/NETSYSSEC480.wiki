# Milestone 8: Deploy and Post Provision BlueX Linux Servers


### Introduction
For this lab, I'll be configuring a series of Machines on the BlueX network configured in the last milestone, this time provisioning things automatically using ansible. 

### Part 1: Configuring DHCP services on Vyos

To do this, we created a static route on our original vyos firewall, which serves as our default gateway. We need to direct everything to the blue network (in my case, 10.0.5.0/24) to the new blue firewall.

* `set protocol static route 10.0.5.0/24 next hop 10.0.17.200`

Once this is done, we then need to extend DHCP services to the blue network. I created two Ansible playbooks for this portion, one called vyos-blue.yml, and the other vyos-2.yaml. The contents of both can be found in the 480-utils directory of this repo. vyos-blue performs the post provisioning on the new vyos box, while vyos-2 serves to point Ansible to vyos-blue. Use both of these files, and then run the Ansible-Playbook command to update blue firewall.

* `ansible-playbook -i <path-to-vyos-2> --user vyos --ask-pass <path-to-vyos-blue>`

Run this command and ansible will write the dhcp service to your vyos box. Access the blue firewall and use `show services` and you should see your dhcp service filled out.
![](https://github.com/Eckmatt/NETSYSSEC480/blob/06682634ed04eb35a97afce522ac76f5dfc3b01a/resources/dhcpvyos.png)

### Part 2: Ansibilizing Cent 1-3
For this part, we need to deploy several CentOS machines via 480-utils and then use ansible to apply some configuration to them. This is pretty straight foreward - we can create 3 CentOS machines using the "cloner" function, basing the new VMs off of our "Base" CentOS machine. I copied Devon's playbooks for the CentOS machines, you can find them in this repository. There is "linux.yaml" and "centos-playbook.yml" respectively. Once I had completed this process, I used the cloner function three times to create the new VMs. After that, I used the "getIP" command to get the DHCP leases given to the new machines. You can also check this on blue-fw by entering the following:

* `show dhcp server leases`

After your 3 new CentOS machines are correctly brought online, run Devon's ansible playbook to configure the new machines using the following:

* `ansible-playbook -i <path-to-inventory-file> --ask-pass <path-to-playbook-file> -K`

It should run through successfully with no failures. After this, you can use getIP on the three centOS boxes again to see if it worked. If they have new IP address, the playbook worked successfully.


### Part 3: Ansibilizing Ubuntu 1-2
For this portion of the lab, I was mostly on my own. I needed to perform a similar sequence of ansible tasks on two ubuntu machines now. Before this could begin however, I needed to create a base, clone ready ubuntu vm. I copied the ISO for ubuntu 20.04.2 live server over from our cyber.local rackstation, and I created a new VM called "ubuntu-base". I started up ubuntu-base and went through the install process. After the install completed, I cloned into Devon's /gmcyber/480share/ repository and set the "ubuntu-server-sealer.sh" to executable and ran it using the following:

* `chmod -x ubuntu-server-sealer.sh`
* `./ubuntu-server-sealer.sh`
After this was done, the script tells you to remove the repository and shutdown:

* `rm -r 480share`
* `shutdown -h`

The machine should shut down after a minute or so. Once this is completed, make a snapshot of the machine's current state and label it base. Once the base has been established, use the cloner script to make 2 linked clones of the ubuntu base. Once your linked clones are up, we need to set up the ansible playbook. This involves a couple changes to the centos-playbook, to edit it to our ubuntu specifications. In the /etc/netplan directory in ubuntu, there is a .yaml file which dictates important network information. This .yaml needs to be updated to our specifications. I have the working version of this yaml as a jinja template in my repository. Copy your centos playbook into a new playbook file called "ubuntu-playbook.yml". In the section "push over the networking script". Change the source filepath to your jinja template, and your destination path to /etc/netplan/whatevernetworking.yaml. Now, we just need to update the inventory file, changing the nomenclature from centos to ubuntu (ps, do this at the top of the playbook as well). Also change the value of ansible_user to a user in the ubuntu machine. Lastly, change the shell command at the end of the playbook to `sudo netplan apply`. Now, test the script by running it using:

* `ansible-playbook -i <path-to-inventory-file> --ask-pass <path-to-playbook-file> -K`

The playbook should run through without any problems. Now, wait for a bit, and check back in your vCenter or use `ip addr` to look at the ubuntu machines. They should have the IP address that you applied in your inventory.


### Reflection:
This lab was pretty cool. I had a hard time wrapping my head around the ansible stuff, but after really working it out, I think I sort of understand some of it. I look forward to using it more going forward, it seems really useful. I completed most of the lab on November 3rd, with the Ubuntu playbook causing some issues such that I met with Devin to try and help fix the problems on the 10th, where I finally fixed and deployed that.