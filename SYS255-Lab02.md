# The Lab
## Struggles (read this first)
FOR THE LOVE OF GOD please change the hostname of the active directory first. You will have to restart the computer as is, don't have to restart it twice- or worse, have to reload the snapshot to restart the lab.
***
In the reverse lookup folder, my fw entry was present, but not my ad entry. 

## Making a Domain Admin


## DNS
Check network configuration through Ethernet, same as [[SYS255 Lab01]]. We can ping our firewall by IP but not name. Open the DNS manager (you can just look up DNS in the search lol) and open the forward lookup folder. Right click yourname.local and select new host. Host = fw01-yourname (FQDN should be fw01-yourname.yourname.local, if it's not that, you effed up, go restart the lab and read the struggles section this time), create/update the PTR should be yes. You will get an alert regarding a reverse lookup zone. Do not panic, this is normal.

## Reverse DNS
Right click reverse lookup, select new zone. Keep the defaults other than network ID, 10.0.5. Next, go back to yourname.local and right click fw01-yourname. Deselect and reselect update PTR, and apply. 