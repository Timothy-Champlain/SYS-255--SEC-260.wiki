# The Lab itself
## 

## Making an admin account
Search for the microsoft common console document, "lusrmgr.msc". Right click users, new user, and fill out the information for the user. Right click the newly created user and select properties, member of, add. The object name will be "(workstation name)\Administrators". Log out and then log back in with the new user. To make sure everything is working, in command prompt do whoami and hostname.
## Connect to the internet
Go to settings > network and internet > ethernet > change adapter properties... next right click Ethernet0, properties. Select the option for IPv4 and properties. Select use the following IP Address, and change the info (in this case 10.0.5.100, 255.255.255.0, 10.0.5.2, 10.0.5.2, leave blank). Next, navigate to the Firewall LAN IP (10.0.5.2). Login to PFSense with your provided information. NOT THE SAME AS THE ADMIN USER INFO. Go through the setup process. Should be complete now. Test by pinging from firewall