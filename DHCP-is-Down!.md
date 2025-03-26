# DHCP is Down!
For this assignment I had to change the DHCP server because in the hypothetical the DHCP server had been stolen from the server room. 
To setup a DHCP server through Active Directory, first go to all servers in server manager, right click on the server you want to give DHCP capabilities to, in the case of the assignment, FS01, click add roles and features, and make sure that the right server, fs01 is selected. Here you can click on DHCP Server and then install. Before closing the tab, click on complete DHCP configuration and go through the setup wizard. Once done, click on manage, add roles and features, select ad02, go to features, click on the remote server administrator tools tab, then the role administration tools tab, then finally click on and add DHCP server tools. Now you can access DHCP on the right toolbar in server manager as well as in tools.

# Managing a DHCP server in Windows Active Directory. 
To access the DHCP server in Windows Active Directory, either on the right tool bar click DHCP or under tools click DHCP. Inside of DHCP right click DHCP to add a DHCP server. Make the fs01 server a DHCP server as that is the VM set up to run the DHCP server. To add a scope, right click on IPv4 under the domain and click add scope. Follow the wizard and add a scope name, range, exclusions, lease duration, default gateway, and resolve the DNS. The DHCP scope should now be set, right clicking on the newly created scope will allow you to see the DHCP scope stats, as well as being able to click on leased addresses to see devices which are taking IP addresses from the DHCP server.

ipconfig /release
ipconfig /renew 
ipconfig /all

on wks02 shows that the DHCP server was properly set as the DHCP server gets listed as the IP of the fs01 VM, 10.0.5.8. 

