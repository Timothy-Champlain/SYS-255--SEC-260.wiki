# The Lab itself

## Nmtui
In Linux, you can use nmtui to set up the network information. The attached link is a great instructional video https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing To summarize, enter nmtui, edit a connection, (name of the connection you want to edit), IPv4 configuration, manual, show (next to ipv4). Add your ip address (be sure to include the subnet mask), DNS, and search domains. Select ok at the bottom, then back. Set system hostname, then select ok twice. Run systemctl restart network, then ifconfig to make sure it worked. Don't forget to add the network to your AD box as described in [[SYS255 Lab02]], but don't bother with the reverse lookup part

## Make a new user and login to them as superuser
For example (do not include #, I use it to differentiate the commands): # useradd (name) # password (name) # (enter your password) # usermod -aG wheel (name) # exit # (name) # (password) # sudo -i # (password)

## SSH
You can use command ssh name@dhcp01-name to login to your linux machine from powershell

# Exploration

## New Linux commands