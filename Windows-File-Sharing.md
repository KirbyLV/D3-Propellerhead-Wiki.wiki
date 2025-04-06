# Network File Sharing
1. Ensure all IPs and subnets are net correctly and machines can ping each other
2. Ensure shared folders are created and permissions are properly granted
3. You can use `net share` to view shared folders within your PC  
   a. open powershell or command line  
   b. type in `net share` and a list of shared directories will populate, with their share names and targeted directory  
   c. If you want to remove old share volumes, you can use `net share {sharename} /DELETE`  
4. I like to disable password protected file sharing for use in closed production networks and media servers  
   a. In Windows, open "Advanced Sharing Settings" either be searching it, or navigate through Network Settings - Advance networkd settings - Advanced sharing settings  
   b. Under "All Networks" turn off password protected sharing  

# Group Policy for Guest Logons
