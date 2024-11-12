# [[Net-150-Notes]]
# 9/6/24 - Lab 1-1 - Testing simple networking commands in CMD.
## Stuff I found useful:
* ping - Pinging an IP or an address will result in 4 packets being sent to the destination to see if there is a response. Ping will list the time it took to get each response along with any failure of response.

* tracert - tracert is a command used to visualize the path between two devices on a network. tracert will show any hops encountered on its path and the time it took to reach each hop as well.

* nslookup- nslookup is a command used for DNS related issues. nslookup can be done to look for an IP address for a domain name or a domain name for an IP address.
### Issues encountered during the lab:
The biggest issue for the lab was getting the VMware to work for the lab, and as soon as the software was added to the lab computers, I was able to finish the lab with no more issues.

# 9/3/24 - Lab 2-1 - Exploring the packet tracer application and some of its implementations - such as connecting computers to switches.
## Stuff I found useful:
* straight trough cable - A straight through cable is a copper cable used in networking for connecting devices of different types

* crossover cable - A crossover cable is a copper cable used in networking for connecting devices of the same type.

### Issues encountered during the lab:
The biggest issue of this lab was that the packet tracer application was not on the computer in the lab I was using. Luckily I had my laptop with me and I was able to download packet tracer, and then from there the lab was simply following the instructions.

## Questions to answer:
### How do you deploy workstations and switches in Packet Tracer?

In the bottom left of packet tracer, click end devices, and then end devices again to select a PC you want to add. For switches, click network devices and then switches and pick the switch you want.  

### How do connect these devices with cables?

For a PC to Switch, click connections in the bottom left, and select copper straight through. For a switch to switch, select copper crossover cable instead.

### How do you access the command-line terminal on a Packet Tracer PC?

To access CMD in packet tracer on a PC:
1. Click on the PC you want to access
2. Click Desktop
3. Select Command Prompt

# 9/6/24 - Lab 2-2 - Using Wireshark to observe network traffic.
## Stuff I found useful:
* ICMP - Internet Control Protocol is a protocol which is used for troubleshooting networking processes.

* ipconfig /all - Using ipconfig /all will show all useful networking identification for the device being used. 

* default gateway - A default gateway is the device that connects local devices to other networks, such as the internet.

### Issues encountered during the lab:
There were no serious issues during this lab for me, finding the packet was absolutely no issue with the ICMP filter on in Wireshark.

## Questions to answer:
### What is a MAC address and what are its components?

A MAC address is a device identifier which is assigned by the manufacture and written on the NIC of the computer. A MAC address is comprised of 6, 2 digit hexadecimal numbers. the first three represent the OUI which is the label for the manufacture of the device. The last three are unique to the device made by that manufacture.

### How to get a MAC address.

In CMD, the command "ipconfig /all" will show the MAC address for the computer being used. 

### What is Wireshark and how to use it. 

Wireshark is an software application used for protocol analyzation over a network. After opening Wireshark click the network you want to record and then click the blue shark fin to record. 

### How to find a protocol in Wireshark.

If you are looking for a specific protocol in Wireshark filters at the top of the screen can be used to search for specific protocols that were recorded.

# 9/10/24 - Lab 3-1 - Observing ARP in Packet tracer.
## Stuff I found useful:
* sudo - The Sudo command in Linux allows for higher account privileges allowing for commands to be done that need more authority of the system.

* arp -d / ip -s -s neigh flush all - Commands used for clearing the ARP cache. 

* ip route - A command used for finding the deafult gateway in Linux

### Issues encountered during the lab:
One issue encountered during the lab was finding the default gateway, luckily I was able to find the command from the Linux CMD help section which showed the ip route command which is useful for finding the default gateway. 

## Questions to answer:
### Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well.
The command for dumping an ARP cache in linux is arp -d / ip -s -s neigh flush all, which I was able to use along with the sudo prefix for the commands which allowed for admin access.

### Optional, If you have administrator access to a Windows 10 system, can you figure out how to install Wireshark, dump your ARP cache, and capture the associated ARP traffic to and from your default gateway?  You will likely need to do this in follow on networking classes or in the likely event that you get a Windows VM in near future.

I was able to install and run Wireshark on the Windows 10 VM. Wireshark is downloadable from googling Wireshark and installing it from the download link. In Windows CMD the command ARP -a will dump the ARP cache. I was also then able to ping the default gateway and in combination with using Wirehark to capture the packets just as I did in the lab steps above.

# 9/13/24 - Lab 3-2 - Exploring broadcast domains in Wireshark.
## Stuff I found useful:
* Wireshark ICMP filter - Used for viewing any ping related traffic

* Wireshark ARP filter - Used for viewing ARP packets in a capture

### Issues encountered during the lab:
An issue encountered in the lab was switching from one OS to the other half way through doing the lab because it made it so I had to restart the work I had already done. 

## Questions to answer:
### Make sure you understand ARP
ARP or Address Resolution Protocol is used for mapping IP addresses to their MAC addresses on a local network. All devices on a network are located and marked by their IP address but because NICs only have MAC addresses, ARP gets used for network traffic. Typically a device will store the ARP address of a device in an ARP table which will allow for a device to not constantly broadcast ARP requests to a device that it regularly contacts.

### Make sure you know how to capture a packet and how to look through network traffic. 
I know how to capture network traffic using Wireshark and I know how to apply filters to search for specific protocols like ARP or ICMP.

# 9/17/24 - Lab 4-1 - Observing ARP in Packet Tracer.
## Stuff I found useful:
* show mac-address-table -shows the switches MAC address table when entering it in it's CLI.

* fast forward time button in Packet Tracer - Allows the simulation in Packet Tracer to be sped up instead of having to wait for connections to be established.

### Issues encountered during the lab:
I had to restart the LAB because I forgot to add the static IP address by clicking eth0, instead I was changing the default gateway and DNS server for each computer. It is always important to make sure what you change is what you need to change before you do it. 

# 9/17/24 - Lab 4-2 - Setting up a network through changing IP and default gateway settings in Packet Tracer.
## Stuff I found useful:
* simulation mode - simulation mode in packet tracer allows you to see what is currently happening in a simulation one step at a time. 


### Issues encountered during the lab:
A simple issue I encountered during the lab was that I accidently entered the wrong IP for PC0 which prevented me from pinging any other devices on the network. 

## Questions to answer:
### How do you set the gateway address on a workstation in Packet Tracer?
In Packet Tracer the steps to set a gateway address on a workstation are as follows: Click on the workstation you want to set a default gateway for, then click config, click settings, and then from there you can enter the gateway address you want to set.

### How do you set the IP and subnet mask on different interfaces of a multilayer switch?
To change the IP and subnet mask for any interface on a multilayer switch, first click on the multilayer switch, click Config, then pick the ethernet interface that you want to set an IP or subnet mask for. 

### How do you enter simulation mode in Packet Tracer?
To enter simulation mode in Packet Tracer, click on the simulation button on the bottom right of the Packet Tracer tab to enter simulation mode. You then also have the ability to set a filter for what simulation mode shows, as well as the ability to start what you want an in-depth view of by clicking the play button, forward button, or past button. 

### How do you set which types of packets you want to see in Simulation Mode?
To turn on or off filters in Packet Tracers simulation mode, you first have to be in simulation mode, then you must click the edit filters button in the simulation mode tab. From there you are able to enable or disable filters based on what type of packets you want to see in simulation mode.

# 9/17/24 - Lab 4-3 - Connecting two networks with a router in Packet Tracer.
## Stuff I found useful:
* save NVRAM - On a network device such as on a router, saving the NVRAM allows for the device to store its network configuration information including its tables the device has built which it will maintain even after turned off and then back on. 

### Issues encountered during the lab:
An issue I had with this lab was when I connected a router to a switch it would not actually register and the lights would stay red on the cable. To fix this I had to go into the router and enable the port manually, which I now know to do.  

## Questions to answer:
### Document the use of "Simulation Mode"
Simulation mode in Packet Tracer allows for the view of packet flow along with the view of specific protocols such as ICMP or ARP. To enter simulation mode in Packet Tracer, click on the simulation mode button in the bottom right of the Packet Tracer tab screen.   

### Document how to save configurations on routers
To save a router's configuration in Packet Tracer, click on the router you want to have saved, click config, and then click NVRAM. The configurations are now saved in the event of the router being unplugged.  

### Enter useful Packet Tracer Tips/Tricks you pick up
Using the fast forward button in simulation mode allows for much faster response time while waiting for each step in the simulation to take place.
Holding the control button while selecting a device will allow for multiple devices to be placed without having to reselect which device you want to be added to the Packet Tracer scenario. 

# 9/24/24 - Lab 5-1 - Routing and pinging across networks with basic network devices.

## Stuff I found useful:
* default gateway IP address convention - Default Gateway IPs should be either the first or last possible IP address for conventional purposes.

### Issues encountered during the lab:
The hub did not give a different GUI input in the sniffer, when it probably should have, I messed around with it but I kept getting the same result, when I probably should have seen the sniffer show request and reply packets from both Ping Me and PC6.

## Questions to answer:
### How did you connect to a router?
For a computer to router connection I used a copper cross-over cable, while for the connection of the router to the switch/hub, I used a normal straight-through cable. I then turned each interface to "on" in the router, and give each ethernet interface a different IP such as IPv4 address 192.168.1.1 for eth/0 and 192.168.2.1 for eth/1.

# 10/04/24 - Lab 6-1 - Creating Subnets Charts.
## Stuff I found useful:
Subnet Table

[SpreadSheet Link](https://docs.google.com/spreadsheets/d/1vU6Ju875bm08mGokzm9XKOCTqJOwRTtTbnivhV04aJ8/edit?usp=sharing)

### Issues encountered during the lab:
No issues were encountered, it did take a while to get used to how each network gets sub-netted.


# 10/06/24 - Lab 6-2 - Creating Subnet Networks in Packet Tracer.
## Stuff I found useful:
* serial connector router terminal interface - For some of the routers in Packet Tracer will need to to add the physical serial connector inside the router, this can be done by clicking on a router and viewing the physical configuration for the router, the serial interface will be the bottom right rectangle with ports, which can be dragged into an open slot in the router.

* rip settings - In order for a router to reach another network behind a router, its RIP settings need to include the network ID IP address for a successful connection between devices behind a router.

* pdu - Instead of having to go into a devices CMD to ping, the closed envelope icon in Packet Tracer called PDU can be clicked, and then by clicking on a source then destination, you can see if the connection between devices is successful.

### Issues encountered during the lab:
When I first went through this lab I tried doing it without watching the sample video, which made it very hard to link the routers together using the serial cable needed to connect them. I was also unable to make a connection to any of the computers outside of a subnet because I did not know you needed to change their RIP settings for the routers to "advertise" the network. After watching through the video I was able to successfully complete the lab. I did not play around with any IOS settings.

# 10/13/24 - Lab 7-1 - Creating a cross-site network using subnetting.
## Stuff I found useful:
rip 2 - rip 2 can be applied to a Packet Tracer router by entering it's command line and typing "router rip" (enter/newline) "version 2".

[Route Table for Lab 7-1 LINK](https://docs.google.com/document/d/1b3GyQzmahqMPqGyPdzKD3KrF-0eZGvUcGs42tvZHb8I/edit?usp=sharing)

### Issues encountered during the lab:
A large issue I had was that I kept reloading the lab from a save, and then a connection that was working before would stop working, and I spent a lot of time trying to fix the issue, but I turned the router on and off and it was fixed. 
Another thing with Packet Tracer is if issues are being had with a device, reopen all of its windows such as all of a routers connections, and the issue may be fixed. 

## Questions to answer:
### What gave you the most difficulty and what lessons learned do you wish to carry forward? It can be a continuation of deliverable 1 if you wish. 
Technical issues kept happening for me, and I had to restart the Packet Tracer simulation a few times. If possible, do the labs in one sitting to limit possible issues from reopening the Packet Tracer simulation, especially if switching desktops you are using for Packet Tracer.

# 10/26/24 - Lab 9-1 - Static Routing in Packet Tracer.
## Stuff I found useful:
Next hop - the next hop tells the networking device, typically a router, where to send data packets to for a network it is not aware of the network existing.

### Issues encountered during the lab:
No issues where encountered during this lab.

# 11/3/24 - Lab 10-1 - Static Routing in Packet Tracer.
## Stuff I found useful:
show ip route- a command you can enter into CISCO routers to show the IP table the device has.

### Issues encountered during the lab:
After using the provided Packet Tracer file instead of the file I created in a previous Lab I had no problems. Packet Tracer is not without it's problems and when switching between devices while working in a Packet Tracer file issues can occur.

## Questions to answer:
### Add an entry for configuring RIPv2 on Cisco
For a router you want RIPv2 on in Packet Tracer: Click on the router, enter its CLI, type:

router rip

version 2

This will set the router to use RIPv2 which allows for the routers to mange IPs of differing subnets at the same time.
To add a network after this, which is better then using the router RIP GUI, type:

Network ---.---.---.---


### Include any troubleshooting steps you had to take
(Listed above in the issues encountered during lab section of this lab's journal.)

# 11/3/24 - Lab 10-2 - Static Routing with VLANs in Packet Tracer.
## Stuff I found useful:
VLANs - To set a VLAN in packet tracer click on the switch you have connecting devices you want the VLAN to cover, enter config, VLAN Database, and add a number which is not already being used for the VLAN, and give the VLAN a name. Go to each interface you want to be part of the VLAN and change the VLAN to match the number you want for the VLAN you want.

### Issues encountered during the lab:
No serious issues were encountered during this Lab. 

# 11/5/24 - Lab 11-1 - Creating VLANs in Packet Tracer
## Stuff I found useful:
VLANs - To create VLANs on a Network Switch in Packet Tracer, Click on the switch you want to be configured, enter the switch's config tab, click on VLAN Database, add a number not already being used by another VLAN with a name as well. Go to each interface you want to be changed, such as FastEthernet0/1, and change the VLAN number to change the VLAN that interface is part of.

Switch Trunk - To change a switch interface to trunk: enter the switch's config tab, click an interface such as FastEthernet0/1, click access and change the setting to trunk.

Switch Access -  To change a switch interface type to access: enter the switch's config tab, click an interface such as FastEthernet0/1, click trunk and change the setting to access.

### Issues encountered during the lab:
No issues were encountered during this lab.

## Questions to answer:
### RESEARCH ROUTER ON A STICK AND KNOW HOW TO IMPLEMENT IT!
Routing on a stick involves multiple VLANS being given to a router through a single cable. This is done by changing a switches' interface going to the router to a trunk interface type.

### Why can't PC's on different VLANs ping one another?
PCs would be put on different VLANs in order to not allow them to communicate with each by design, this means each VLAN is isolated from the others at the layer 2 level, and without a layer 3 device such as a router to bridge the gaps, the PCs on VLAN 30 will not be able to ping the PC on VLAN 45 without a router.

# 11/5/24 - Lab 11-2 - Creating VLANs in Packet Tracer with a Router
## Stuff I found useful:
Router VLANs - VLANs are also able to be set and created on a router, to do this, click on a router enter it's VLAN Database, and add a unique VLAN name and VLAN number that matches a VLAN that is set with different PCs.

### Issues encountered during the lab:
Multiple pings were required to make a connection appear in packet tracer between different VLAN's PCs.

# 11/12/24 - Lab 12-1 - Configuring a wireless router in Packet Tracer
## Stuff I found useful:
how to get to configuration settings in a wireless router in packet tracer - Click on the router you want to configure, then click to enter the wireless router's GUI tab. Inside the GUI tab you are able to manage different settings for the router and it's security, such as if it is broadcasting its SSID in the basic wireless settings, or if you are changing the IP for the Wireless router, or the channel the router is operating off of.

how to change the configuration settings for a laptop in packet tracer - click on the laptop click on the desktop, then click profiles, and click new profiles to create a profile, or click on a pre existing profile to manage it. Inside of create a new profile, you are able to make a name for the profile, and then you are able to pick a wireless router if it is broadcasting or you are able to click on advance settings, were you can then manually enter the wireless routers SSID and Password as well as what security it is using for connections.

### Issues encountered during the lab:
No issues were encountered during this lab.