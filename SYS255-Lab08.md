Following the instructions of previous labs, set up the web01 vm and add it to the DNS and shit. Make sure the network is bridged before you even do anything. You will have to install apache (httpd), and open ports 80 and 443 (firewall-cmd --permanent --add-port=80/tcp). Reload the firewall and apache. 

Make sure you reload httpd when you change a php file