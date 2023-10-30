Install the DHCP remote administration tools on AD-02 through manage and add roles and features. 

## Installing DHCP on your box
* `Install-WindowsFeature DHCP -IncludeManagementTools` This installs DHCP onto the box
* `Add-DhcpServerInDC -DnsName fs01-timothy -IPAddress 10.0.5.8` This lets you add the DHCP server and authorizes it
* `Get-DhcpServerInDC` Checks to make sure it worked
* `Add-DhcpServerv4Scope -Name "TIMOTHY02.LOCAL" -StartRange 10.10.5.100 -EndRange 10.10.5.175 -SubnetMask 255.255.255.0' 


Source: https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=powershell 