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

### Part 2: Ansible on Windows
After you deploy the new dc-bluex by cloning the core server, we need to configure the firewall to give the new box a specific IP address.