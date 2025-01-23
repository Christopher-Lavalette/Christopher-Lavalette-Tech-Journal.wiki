
## 1/16/2025 - 1/22/2025 (Week 1 LAB 01)
This week I set up a Windows VM to a Pfsense firewall VM. 
# Pfsense setup
For this assignment I started by adding interfaces to the Pfsense firewall VM, and adding a new network interface connection, while taking note of the MAC address that the WAN interface has which is important to keep note of. Next I entered onto the Pfsense VM and assigned the two interfaces to either be the LAN or WAN, which is done by looking for the WAN MAC address from before. Next I entered an IP for the WAN, and entered the given upstream gateway IP for connection to the outside. I then entered in the IP for the LAN interface allowing for the Windows VM to eventually connect to the firewall VM. 
# Pfsense setup on Windows in GUI
Before I could access the Pfsense GUI on Windows in a chrome tab, I had to manage the IPV4 connection in settings, entering the IP that the Windows VM uses, along with the default gateway which was the LAN IP address I assigned in the Pfsense VM. Now that the network addresses were properly assigned I could now enter the default gateway into a web explorer which allows for the connection to the Pfsense GUI. Going through the Pfsense setup process is straight forward, and once completed allows for the connection onto the internet. 
# Tech Terms I found Interesting
1. Upstream gateway address

An upstream Gateway is the next-hop address used to route traffic past the current network, often in multi-layered networks (Deciso).

2. DHCP6

DHCP6 Is similar to DHCP  where it assigns addresses automatically to hosts but for IPv6 IP addresses instead (IBM).

3. Pfsense 


[[Lab01-References]]