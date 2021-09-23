# Milestone 3: Vcenter


### Installing Vcenter
In order to set up Vcenter, we need to set up the VCSA Installer on our ubuntu machine. Devon gave us the iso, so we're using that to install. Attach it to your cdrom, and access `/media/*username*/Vcenter VCSA/vcsa-ui-installer/lin64`. Then run `./installer`. You should be fine using the defaults for everything. Note that the hostname of your VCSA should be "vcenter" so as to match the DNS record established in milestone 2. Obviously, configure it with the proper settings for default gateway and DNS server. Once the installer is finished, proceed to setup.

### Setting up Vcenter
Stage two of the installer is the setup. For time sync, we decided to go with using pool.ntp.org for time synchronization. The next screen asks us to either create or join a domain. For now, we create a domain name using the default naming convention (vsphere.local). Create an admin password for that. Finally, opt out of the CEIP. Your final screen should look something like this:
![](https://github.com/Eckmatt/NETSYSSEC480/blob/1b10facc2f0abd75c76052c645e4054c8e3855c2/vcenter.PNG)

###
Let the VCSA installer work, and after its all done, it should open up the web client automatically. Log in to vcenter using the administrator credentials you gave the installer. Then, right click your domain and create a new datacenter, named *yourname.local*. Then, right click this datacenter and select "Add Host". Add your ESXi host to this Vsphere, and give it your ESXi credentials. Using default settings is fine.

### Reflection
This lab was a lot shorter than the last Milestone, it only took me about 2 hours on 9/22 after I had completed Milestone 2. I also appreciated that this lab was pretty plug and play - my previous work with Vsphere left me prepared enough to feel like I knew what I was doing, which I think is why I ended spending the majority of the time waiting for the installer to run. All-in-all, a nice smooth lab, I've had a lot of trouble with Vsphere in the past, so I appreciate it cooperating with me this time.