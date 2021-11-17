# Milestone 10: BLUE Domain Controller

### Introduction
For this Milestone, we will be configuring a domain controller for our BlueX-local network. We need to sysprep an installation of Windows Server 2019 Core so that we can clone it later. We'll create a deployer account that we can use to utilize ansible on our new box to set hostname and configure networking, as well as install AD forest and domain controller services.

### Part 1: Sysprep Windows Core
The steps to Sysprep the windows core is more or less identical to the steps we used to sysprep the main AD server during Milestone 2. Use `New-LocalUser` and `Add-LocalGroupMember` to set up deployer and add it as a local admin. Install SSH to the box using `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0` and start the service with 