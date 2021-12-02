# Milestone 10: BLUE Domain Controller

### Introduction
For this Milestone, we will be configuring a domain controller for our BlueX-local network. We need to sysprep an installation of Windows Server 2019 Core so that we can clone it later. We'll create a deployer account that we can use to utilize ansible on our new box to set hostname and configure networking, as well as install AD forest and domain controller services.

### Part 1: Sysprep Windows Core
The steps to Sysprep the windows core is more or less identical to the steps we used to sysprep the main AD server during Milestone 2. Use `New-LocalUser` and `Add-LocalGroupMember` to set up deployer and add it as a local admin. Install SSH to the box using `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` and set up the service to work on startup using the following commands:
* `Start-Service sshd`
* `Set-Service -Name sshd -StartupType Automatic`
* `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
* `New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

Once this is performed, first, make sure your box is set to the foster network (the outside network), and then exit out of powershell and run `WMIC USERACCOUNT WHERE Name='deployer' SET PasswordExpires=FALSE`. Next, use `sconfig` to:

* Update date and time to EST
* Set Update settings to Manual
* Download and install all available updates

Once the computer has finished installing updates, be sure to go back and make sure that it has totally installed all updates by going back into sconfig and selecting download and install updates again. Once this reveals no more updates to install, you can wget the unattend.xml file from Devin's 480share. The URL is **http://raw.githubusercontent.com/gmcyber/480share/master.unattend.xml**. Grab this unattend file and sysprep the box by navigating to the root of the c:\ drive and use `C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:c:\unattend.xml`. Once this is done, the box should shut down. Create a base snapshot and, you're ready to clone the machine and get on with the next section.

### Part 2: Configure Temporary Static Address
After you deploy the new dc-bluex by cloning the core server, we need to configure the firewall to give the new box a specific IP address. Utilizing the same vyos yaml [file](https://github.com/Eckmatt/NETSYSSEC480/blob/00c3953c74b5752df5640e243b46ca1089abeddd/480-utils/ansible/blue1-fw/vyos2.yaml) that was used in Milestone 8. Before we can do this, we need to edit our getIP command from 480-utils to now also return the mac address, which can be accomplished by using the command `<VM-Object> | Get-NetworkAdapter[0].MacAddress`. Once you have the Mac Address of dc-bluex, use [this](https://github.com/Eckmatt/NETSYSSEC480/blob/c3d784ddf95c456d4c3520904ae8a9d01a1f6f05/480-utils/ansible/milestone10utils/vyos-utils.yml) playbook along with the vyos inventory to have vyos map an IP to the Mac Address. This will give dc-bluex a temporary static address which we can use to ansible with in a moment. Run this playbook and boot updc-bluex. You should be able to ssh into the box as the deployer user at the IP Address you provided the ansible playbook.

### Part 3: Ansible on Windows
Next, we need to make an ansible playbook. Create a new inventory for dc-bluex - [windows.yaml](https://github.com/Eckmatt/NETSYSSEC480/blob/c3d784ddf95c456d4c3520904ae8a9d01a1f6f05/480-utils/ansible/milestone10utils/windows.yaml). Windows.yaml will contain all the necessary configuration data that we need to set up working networking on dc-bluex - a hostname, a permanent static IP address, netmask, gateway, name server, and domain name. After that, we can create the following playbook that performs a couple tasks - it sets the local Administrator password, changes the timezone, sets the new hostname, creates and loads a new deploy directory and deploy script, and runs the script. The [script](https://github.com/Eckmatt/NETSYSSEC480/blob/c3d784ddf95c456d4c3520904ae8a9d01a1f6f05/480-utils/ansible/milestone10utils/dhcp-to-static.ps1.j2) is a Powershell script that sets the static IP and DNS information using the netsh command, and then reboots the machine.

### Part 4: Installing AD Forest and Domain Controls via Ansible
This last part will require the setup of AD Forest and Domain Controls via Ansible. This is actually a very easy process from a programming standpoint. Create another ansible playbook. (I called mine [windowsAD.yml](https://github.com/Eckmatt/NETSYSSEC480/blob/b0f053c398f6f67d4d2bc01e2e18e7656a7914ca/480-utils/ansible/milestone10utils/windowsAD.yml)) This playbook needs to target your dc-bluex box (which should be set to 10.0.5.5) and prompt the user for a safe mode password at the beginning. See my example for details. The tasks of this playbook include creating a new forest, via the `win_domain` command in ansible. `win_domain` requires a domain name as well as a safe mode password, and creates a new domain for you, which is really convenient. Register that as `domain_install`. After that, create a task that reboots the box after creation of the domain using the `when` tag. The `win_reboot` command can reboot the device, and use the `test_command` tag to test for when the box is online and operational. After that, invoke `win_shell` and create a DNS forwarding address. 
![windowsAD](https://github.com/Eckmatt/NETSYSSEC480/blob/70f94125c5797e1ba18e8af03b28b2a6a09d7cba/resources/windowsAD.png)

Once this playbook is done running, your domain should be fully configured, and you should be able to ssh into the dc-bluex box as Administrator@bluex.local@10.0.5.5.

### Part 4: Reflection
This Milestone took me a lot of time to complete, mainly because I was super busy with other classes and this assignment got put on the back burner. Then thanksgiving break happened and I didn't have time to sit down and look at this until this week, in which I finally got it done. Over all, this was a super interesting lab, and I really enjoyed it. win_domain seems really powerful, and makes me curious as to what else I can automate using ansible.