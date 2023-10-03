# The Lab itself
## Starting
Make sure your FW net adapter 1 is set to WAN, and 2 is set to LAN (your name). Open your FW and assign interfaces. Match em0 with your WAN MAC, and em1 with your LAN MAC (the addresses are in vsphere). Do not configure VLANs yet. Your WAN IP will be in the course assignments assigned to you. Set up your IP configuration in the Firewall. For WAN, don't use DHCP, and your mask is /24. Upstream gateway is 10.0.17.2. This is also your name server. We aren't using IPv6 or HTTP for the GUI. The LAN IP is 10.0.5.2, and there is no gateway. Otherwise same as WAN. Next, in wks, under file explorer/this pc/properties, change settings and change the name of the PC to wks01-timothy. 

## Making an admin account
Search for the microsoft common console document, "lusrmgr.msc". Right click users, new user, and fill out the information for the user. Right click the newly created user and select properties, member of, add. The object name will be "(workstation name)\Administrators". Log out and then log back in with the new user. To make sure everything is working, in command prompt do whoami and hostname.

## Connect to the internet
Go to settings > network and internet > ethernet > change adapter properties... next right click Ethernet0, properties. Select the option for IPv4 and properties. Select use the following IP Address, and change the info (in this case 10.0.5.100, 255.255.255.0, 10.0.5.2, 10.0.5.2, leave blank). Next, navigate to the Firewall LAN IP (10.0.5.2). Login to PFSense with your provided information. NOT THE SAME AS THE ADMIN USER INFO. Go through the setup process. 
* System Wizard: General Information
* Hostname: fw1-yourfirstname
* Domain: yourfirstname.local
* Primary DNS: 8.8.8.8
* System Wizard:  Configure WAN Interface
* RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
* System / User Manager:  Set Root Password
* Up to you. If you set it, then you need to remember it!
Should be complete now. Test by pinging from firewall