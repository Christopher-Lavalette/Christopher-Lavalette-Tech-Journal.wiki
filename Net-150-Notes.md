OSI = 7 layers

Sending Down

L7 - Application - Software

L6 - Presentation - Sets up/breaks down to send 

L5 - Session - DNS, MAC,  etc. 

L4 - Transport - Ports

L3 - Network - IP

L2 - Data Link - Collision detection

L1 - Physical - Cable / wireless

Receiving Up

Data Ports
HTTPS 443
HTTP 80
FTP 21
SSH 22

Public IP
Google’s IP

Private IP
Home device’s IP

LAN = Local access Network - Small Pc to Pc connections.

WAN = Wide Access Network - Huge connection, LARGER than a MAN. 

PAN = Personal Access Network Bluetooth devices, smartwatch to phone, etc.

MAN = Metropolitan Access Network - City Wide Connections.

Ethernet - Wired connections
Wifi - Wireless connections

Network Topologies

Bus Topology - Coaxial cable links all computer to each other, if the cable fails, the network is down

Ring Topology - All packets rotate in a ring to the destination computer, 

Mesh Topology - All devices are connected to each other, Highly redundant which takes a lot of cables and connections.

Star Topology - All devices are connected to a central device, such as a router, hub, or a switch. Highly used, used in the Networking Class lab.

Star-Mesh Topology - Mix of both star and mesh connections for less cable use while still providing the redundancy the mesh topology has.

MAC address uses Hexadecimal which is base 16 meaning it goes from 0 to 9 and then it would go a for 10, b for 11, c for 12, d for 13, e for 14, and f for 15.

A MAC address is 48 bits. First 6 are manufacturer and the last 6 are the specific device ID. MAC provides the physical address for the NIC.

Network ID first part of an IP address depending on the class of the IP 
Host ID last part of the IP address.
MAC Address 

128 64 32 16 8 4 2 1 

255.255.255.255

11111111.11111111.11111111.111111111.


Devices on a LAN can only connect NIC-to-NIC

LANs have went from using linear bus topologies and converted to star topologies

Hubs are outdated and have been mostly replaced by switches. Hubs are known as “dumb” layer 1 devices because of their lacking features.

Most modern LAN topologies are “switched stars” which are computer devices all connected to a star in the center. 

Switches store tables known as lookup tables. The Lookup table is filled with Mac addresses and port information for the switch to properly do its job at transporting data.

If a switch knows the location it needs to send info to, it will send the packet directly to the destination source. If the switch does not know what the destination address is, it will send it to all devices and give it to the device that matched the destination, learning its address in the process.

Ethernet Hubs - level 1 device. Hubs have half duplex interfaces which means it can only have one device sending without causing a collision. Sends to all interfaces when it receives data (except the interface which sent the data.)

Ethernet Switches - Level 2 device. Switches can send and receive at the same time without collisions. Can learn destination addresses through its lookup table. 

ARP - Address resolution protocol 
Sends a message to all devices, every device except the one that is supposed to receive the data, drops the data. Turns MAC into IP.

ARP cache - OSs will store MAC addresses of recently received IP addresses resolutions.

When a packet needs to be sent across networks, ARP requests are used and get sent to the default gateway in the destination network. 

As packets go across networks, the layer 3 header (IP) stays the same but the layer 2 header (MAC) is re-written as it crosses routers. 

Routers are devices that transfer packets between networks. Routers inspect the packet 3 layer headers. 

IP networks use the IP network address which for a class c IP would be [255.255.255].0

Network switches are layer 2
Look at layer 2 headers to monitor MAC addresses, they will also keep track of this information. 

Routing tables need to have the network address, a subnet mask, the next hop of a neighboring router, and the interface that it needs to send data through for the router. 

Default route/ Gateway of Last Resort. 
Routers may have a default route which will be used if the network is not in the table.

