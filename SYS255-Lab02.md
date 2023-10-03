# The Lab
## Struggles (read this first)
FOR THE LOVE OF GOD please change the hostname of the active directory first. You will have to restart the computer as is, don't have to restart it twice- or worse, have to reload the snapshot to restart the lab.

In the reverse lookup folder, my fw entry was present, but not my ad entry. Forgot to do the Reverse DNS step for ad as well as fw.

## To begin...
Configure in server manager: IP 10.0.5.5, mask 255.255.255.0, gateway 10.0.5.2 (fw must be on), DNS 10.0.5.2. Make your computer name ad01-timothy and reboot.

## Making a Domain Admin
In server manager, select manage>add roles and features. Page 5 of the lab has the config. After installation, promote this server to domain controller. Next, create a new forest timothy.local. After the reboot, login as the admin.

## DNS
Check network configuration through Ethernet, same as [[SYS255 Lab01]]. We can ping our firewall by IP but not name. Open the DNS manager (you can just look up DNS in the search lol) and open the forward lookup folder. Right click yourname.local and select new host. Host = fw01-yourname (FQDN should be fw01-yourname.yourname.local, if it's not that, you effed up, go restart the lab and read the struggles section this time), create/update the PTR should be yes. You will get an alert regarding a reverse lookup zone. Do not panic, this is normal.

## Reverse DNS
Right click reverse lookup, select new zone. Keep the defaults other than network ID, 10.0.5. Next, go back to yourname.local and right click fw01-yourname. Deselect and reselect update PTR, and apply. Make sure you do this for the fw and ad. 

## Create Domain Users
Under server manager, select AD DS and right click your server, select active directory users and computers. Open name.local, and users. Right click the folder and choose new, user. For the domain admin user, enter firstname.lastname-adm. Name the user "[your name] (adm)". Uncheck user must change password. Right click the new user and add to a group. Group should be "Domain Admins". Repeat the process without adding to the group for the regular user. 

## Add wks01 to DNS
Go to the wks01 VM and change the ethernet/ipv4 settings: DNS should be changed to 10.0.5.5 now. You now should be able to ping your firewall by name. use nslookup 10.0.5.2 to check the name of the firewall. If you ping firstname.local, you should reach the IP of your AD server. Next, open control panel, system and security, system, change settings, change. Select the domain bubble and enter your first name (should be the name of the server). Login with your admin you made previously. You will be welcomed into the domain and prompted to restart.