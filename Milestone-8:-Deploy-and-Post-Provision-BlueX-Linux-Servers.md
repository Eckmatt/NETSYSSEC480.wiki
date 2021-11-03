# Milestone 8: Deploy and Post Provision BlueX Linux Servers


### Introduction
For this lab, I'll be configuring a series of Machines on the BlueX network configured in the last milestone, this time provisioning things automatically using ansible. 

### Part 1: Configuring DHCP services on Vyos

To do this, we created a static route on our original vyos firewall, which serves as our default gateway. We need to direct everything to the blue network (in my case, 10.0.5.0/24) to the new blue firewall.

* `set protocol static route 10.0.5.0/24 next hop 10.0.17.200`

Once this is done, we then need to extend DHCP services to the blue network. I created two Ansible playbooks for this portion, one called vyos-blue.yml, and the other vyos-2.yaml. The contents of both can be found in the 480-utils directory of this repo. vyos-blue performs the post provisioning on the new vyos box, while vyos-2 serves to point Ansible to vyos-blue. Use both of these files, and then run the Ansible-Playbook command to update blue firewall.

* `ansible-playbook -i <path-to-vyos-2> --user vyos --ask-pass <path-to-vyos-blue>`
Run this command and ansible will write the dhcp service to your vyos box. Access the blue firewall and use `show services` and you should see your dhcp service filled out.
![](url)
