# Milestone 9: Automating a Complex Linux Service


### Introduction
For this lab, I decided to configure a freshly created CentOS instance to function as a basic nginx server using Ansible. Like before, we will be using a fresh new CentOS box that has been properly cloned off of our base CentOS machine. No configuration is needed to be performed on our box before we run our playbook. 

### Necessary Components
This Ansible Playbook requires 4 components - a playbook file, an inventory file, and two different config files. These two config files are subsituted in as jinja templates (.j2 file extension). One template ([nginx.j2](https://github.com/Eckmatt/NETSYSSEC480/blob/cccb3cc4036ba013ab2e0adf9a191f6fde7c7b6b/480-utils/ansible/nginx/nginx.j2)) is a yum repository file. We need this file to tell yum where to install nginx from. The other file ([milestone9.j2](https://github.com/Eckmatt/NETSYSSEC480/blob/cccb3cc4036ba013ab2e0adf9a191f6fde7c7b6b/480-utils/ansible/nginx/milestone9.j2)) is a nginx configuration file. This file tells nginx how to function. Our config file is a very basic configuration that tells nginx to function as a basic load balancer for my vCenter web address (10.0.17.3:80). Other than that, we have our playbook file and inventory file

### Inventory File ([here](https://github.com/Eckmatt/NETSYSSEC480/blob/cccb3cc4036ba013ab2e0adf9a191f6fde7c7b6b/480-utils/ansible/nginx/milestone9.j2))
This file is pulled pretty neatly from my centos inventory file, with a few changes - we made changes to differentiate this from our original inventory. We've included a new IP Address and new hostname, as well as two new variables: os and os_release. We need these for the yum repository file. 

### Playbook File ([here] (https://github.com/Eckmatt/NETSYSSEC480/blob/cccb3cc4036ba013ab2e0adf9a191f6fde7c7b6b/480-utils/ansible/nginx/nginx-playbook.yml))
Again, we pull a lot of elements from our CentOS playbook - the manipulating of the .ssh directory and the sudoers directory is pulled directly from there, as is changing the hostname and networking. After these reprised scripts, we have a few new scripts, the "push over nginx repo" script pushes over the repo file mentioned earlier. The following script updates the new repository into yum's repository list. After that, we use the yum script to install nginx, making sure we do so as root. Then, we push our alternate nginx configuration to the nginx directories. The default nginx configuration file (called nginx.conf) makes accommodation for any additional configuration files you decide to include in its directory. The final script is a shell command that restarts nginx and restarts the network to take the new networking and nginx configuration


### Reflection
This lab was fun, I had a good time messing around with nginx. I still feel like I probably have a lot to learn about it, but it felt appropriately challenging for this lab. I spent most of the day on saturday (the 13th) and sunday (the 14th) working on this thing. It was an interesting weekend project to say the least.