## How to SSH into the CentOS Server
Use the command `ssh alexia@dhcp01-alexia` and select "yes" to make the connection. 

## Exiting vi
You may have to <ESC> sometimes so use that you enter command mode then type <:wq:> and press enter to exit and save the file. 

## Deliverable #5 
### Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.

**General Information**

DHCP allows for network admins to manage the devices in a network (in both LAN and WAN). The downside to DHCP is the fact that it can be susceptible to vulnerabilities like man-in-the-middle attacks. 

Before a client can get a new DHCP address, it must terminate its lease with the previous DHCP server/last address. 

**DORA - DHCP Handshake**

Discover (CLIENT SIDE) - client sends out a DHCP discover message to identify DHCP servers. 

Offer (SERVER SIDE) - DHCP server responds with available IP addresses for the client and options to select. 

Request (CLIENT SIDE) - Client requests an IP address from the server

Acknowledge (SERVER SIDE) - The server acknowledges the IP request and completes the initiation cycle. 