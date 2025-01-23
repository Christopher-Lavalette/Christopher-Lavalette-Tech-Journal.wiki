# [[SYS-255-In-class-Notes]]
## 1/16/2025 - 1/22/2025 (Week 1 LAB 01)
This week I set up a Windows VM to a Pfsense firewall VM. 
# Pfsense setup
For this assignment I started by adding interfaces to the Pfsense firewall VM, and adding a new network interface connection, while taking note of the MAC address that the WAN interface has which is important to keep note of. Next I entered onto the Pfsense VM and assigned the two interfaces to either be the LAN or WAN, which is done by looking for the WAN MAC address from before. Next I entered an IP for the WAN, and entered the given upstream gateway IP for connection to the outside. I then entered in the IP for the LAN interface. 
# Pfsense setup on Windows in GUI