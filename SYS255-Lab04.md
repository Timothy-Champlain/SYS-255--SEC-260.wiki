Internet Explorer Enhanced Security Configuration is in AD01 under local server in server manager. Because I couldn't get putty to download, I used SSH as described in [[SYS255 Lab03]]. Run sudo yum install dhcp while SSHed into dhcp box. Edit the config file with "vi /etc/dhcp/dhcpd.conf" (will need sudo). Should look like the following (the stuff with the # is already there and is more of a reference point) remember i to insert and escape followed by :x and enter to save and leave:
* `# see dhcpdconf(5) man page`
* `#`
* `subnet 10.0.5.0 netmask 255.255.255.0 {`
* `(tab here)option routers 10.0.5.2;`
* `(tab here)option subnet-mask 255.255.255.0;`
* `(tab here)option domain-name "(your name).local";`
* `(tab here)option domain-name-servers 10.0.5.5;`
* `(tab here)range 10.0.5.100 10.0.5.150;`
* `}`

Run systemctl start dhcpd, then systemctl status dhcpd to make sure it's working. If everything is in order, run systemctl enable dhcpd. This will allow the service to start at boot. Next, we will need to allow DHCP requests through the firewall. Input firewall-cmd --list-all. Next, enter the following: `firewall-cmd --add-service=dhcp --permanent` `firewall-cmd --reload` `firewall-cmd --list-all` this adds dhcp permanently, reloads the firewall to enact the change, and checks to make sure everything is working. If dhcp is added, then exit twice to leave the ssh. 

Finally, we will go to our wks-01 vm. As a privileged user, go into ethernet properties, ipv4 properties, and switch to obtain an IP address and DNS server address automatically. 

A few other things...
* If you want to look up the dhcp requests in your dhcp box, enter `sudo cat /var/log/messages | grep (name of the workstation that made the request)`
* In order to set a lease expiration, edit your dhcpd file (put this above the subnet stuff):
* `default-lease-time (time in seconds);`
* `max-lease-time (time in seconds;`
* ` `
* `ddns-update-style none;`
* `authoritative;`
* ` `
* Don't forget to restart dhcpd with systemctl
* [[SSH and Root]]
* [[File Permissions]]