# Milestone 3: Vcenter


### Installing Vcenter
In order to set up Vcenter, we need to set up the VCSA Installer on our ubuntu machine. Devon gave us the iso, so we're using that to install. Attach it to your cdrom, and access `/media/*username*/Vcenter VCSA/vcsa-ui-installer/lin64`. Then run `./installer`. You should be fine using the defaults for everything. Note that the hostname of your VCSA should be "vcenter" so as to match the DNS record established in milestone 2. Obviously, configure it with the proper settings for default gateway and DNS server. Once the installer is finished, proceed to setup.

### Setting up Vcenter
Stage two of the installer is the setup. For time sync, we decided to go with using pool.ntp.org for time synchronization. The next screen asks us to either create or join a domain. For now, we create a domain name using the default naming convention (vsphere.local). Create an admin password for that. Finally, opt out of the CEIP. Your final screen should look something like this:
