# DHCP + SSH + Linux Permissions

DHCP is a server responsible for assigning IP addresses to computers

IPs are unique to a specific computer on a network

An IP conflict occurs when 2 computers have the same IP address on a network

Static IPs are to define an IP address for the computer. We define these IPS. These do not change

When we do this we have scopes (ex. 10.0.2.X and 10.0.10.X)

10.0.2.X = faculty 10.0.10.X = students. we can exclude certain IPs so that we can avoid IP conflict and not assign the same IP to anyone else

Lease time = on a DHCP server, we can set a time to which the IP on a computer will expire. If the computer is not active, the IP will be given to someone else. For new computers once its active.

DHCP has a handshake to fulfil this process

We use static IPs so that the computer can be reachable by this address always. DHCP is different because it is always changing.

REGSRV will be static IPs

DNS = IP to name name to IP. 

If we were to change the IP of the server, the DNS will be responsible for changing the record of the server the computers can connect to it.

## Life Without DHCP

We would need to manually set up all IPs on the network 

We would have a lot of IP conflicts and admin would need to stay on top of managing whose IP is whose

Every time the DHCP assigns a new IP, the user would have to constantly change the IP

If DHCP goes down, the computers that have an IP address already will still have an IP address and work smoothly, but the new computers that want an IP will not be able to get one

## How It Works

DORA

1. Discovery: The client sends a broadcast message into the network, searching for a DHCP server
2. Offer: DHCP servers on the network respond to the clients broadcast with a DHCP/offer message
3. Request. After receiving DHCP/OFFER messages the client will select one offer and responds to that DHCP server  REQUEST message
4. ACK: The DHCP server finalizes the allocation of the IP address to the client by sending a DHCP/ACK message confirming the IP address and configuration details