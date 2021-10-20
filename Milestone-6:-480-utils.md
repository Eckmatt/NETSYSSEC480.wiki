#Milestone 6: 480-utils

### Part 1: connect_server
This Milestone can be broken down into a series of functions that we needed to create for the PowerShell script, so that's exactly what I did. The first function of my 480-utils is "connect_server". This is pretty straight forward - a series of commands prompts the user for the name or IP of their Vcenter server, and then will prompt them for their login credentials, and will finish when the user connects to the Vcenter installation. If an error occurs (either the user entering a Vcenter installation that doesn't exist or entering bad credentials), the function throws an error message and terminates the program.

### Part 2: select_vm
This function prompts the user for the name of one of their VM's to clone and then returns the data object of that VM. It is useful in the cloner function later to allow the user to select a VM to clone. Again, if the user submits a VM name that doesn't exist, the function will throw an error message and terminate the program.

### Part 3: pick_snapshot
This function takes in the parameter of a VM data object, and then prompts the user to name a snapshot taken from that VM. If the user submits a Snapshot name that doesn't exist, the function will throw an error message and terminate the program.

### Part 4: pick_hostname
This function asks the user to name the host name of the esxi server they want to store their clone on. If the user were to enter a host that doesn't exist under Vcenter, the function will throw an error message and terminate the program.


###Part 5: pick_datastore
This function asks the user for what datastore they want to store their clone on. If the user were to enter a datastore that doesn't exist under that esxi host, the function will throw an error message and terminate the program.

### Part 6: cloner
This function brings everything together. It calls all the previous functions to build up the data values it needs from the user, and then prompts them to create either a linked or full clone. If the user asks to create a full clone, the script will go through the process of doing that, creating a linked clone, prompt the user for a name for the new VM, then create a full clone off of the linked clone, and finally deleting the linked clone. If the user asks to create a linked clone, the script will create a linked clone off of the snapshot they selected and save the linked clone as "[NAME_OF_BASE_VM].linked". If the user enters an option that is not either Full or Linked Clone, the script will through an exception and terminate.


### Conclusion
This assignment was a lot of fun - I really like using PowerShell, and I enjoyed that it was mostly up to us how to go about making the script. I ended up making mine a little more clunky than I might have liked, but considering I did it all in a day, I'm pretty proud with the results. With that, I've got to get to installing Windows 11!
