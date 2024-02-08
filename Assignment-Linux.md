The process for creating a static IP address on CentOS Linux goes as follows:
1. Choose the network interface you want to configure
2. Use the nmuti command then press the "Enter the connection" section
3. Use the IPv4 address and change that to manual so you can edit the current configuration
4. Type in your IP address, the default gateway, etc. into the fields. You have to use CIDR notation for the subnet mask in the IP space (ex. 192.168.1.1/24)
5. Select a host name then restart the system to see the changes made. 
