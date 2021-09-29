# Milestone 4: Vcenter AD integration, among other things...

### Part 1: Vcenter AD integration
This lab has us accomplishing multiple different tasks. The first task is that of integrating Vcenter into AD, which would allow us to use AD credentials to log into Vcenter. In Vcenter, we access the "administration" menu, and go to "Configuration" under "Single Sign On. Here, we tab over to "Active Directory Domain" and select "join AD". Enter in your AD credentials, and after a brief moment, it should confirm. Restart the Vcenter appliance.
###
Now Vcenter is back up, we want to associate "Domain Admins" on our AD domain with the admins in Vcenter. To do this, select "Identity Sources" under the configuration menu, and add your Active Directory (yourname.local) as an identity source. It should be the first thing that pops up after you join Vcenter to the domain. Be sure to set it as the default.
![](https://github.com/Eckmatt/NETSYSSEC480/blob/daefe9b8bddf231af37ea4ccc14a4138b053a5e3/Domain.PNG)
Next, go to "Users and Groups" in "Single Sign On". Select "Groups, and Select "Administrators", and then "Add Member". Search your domain for "Domain Admins", and add that group to Vcenter's Administrators group
