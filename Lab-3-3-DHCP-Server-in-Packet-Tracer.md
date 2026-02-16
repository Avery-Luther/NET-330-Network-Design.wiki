In this lab I added a DHCP server to the network from [[Lab-2-1-Subnet-Design]]. 
# Steps for completion
1. Install the DHCP server<br>
Simply drag the server end device onto the network. I connected the server to the east core switch through the fa 0/3 interface. Change the server settings to only be a DHCP server by selecting `off` for all services that are not DHCP in the server settings. Set DHCP to on. Finally assign an IP address to the DHCP server, and set fa0/3 to the appropriate access port setting for VLAN 1 if it is not already. 
2. Set up pools on the DHCP server<br>
To set up a pool on the DHCP server, go to the services tab and select DHCP. From here start by editing the default pool `serverPool` to be the management pool because it cannot be removed. Enter the settings that you wish to use then remember to click add for each pool and save once complete. 
Here are the pool settings that I used:<br>
<img width="799" height="235" alt="{E35CE3A1-8287-40D4-91CC-044DF34B4381}" src="https://github.com/user-attachments/assets/87154223-6a50-4f19-a9dc-a8d67e21d532" /><br>
3. Set up DHCP relays on the East-Core-Switch<br>
Run the following commands for each user VLAN. This will set up a DHCP relay for each VLAN. Because DHCP broadcasts are only layer 2, they need a router to help them out. The east core switch will listen for DHCP packets and forward them to the server.
```
switch> en
switch# conf t
switch(config)# interface vlan 100
switch(config-if)# ip helper-address 10.24.10.2

```
4. Enable DHCP on all of the clients<br>
Go to each of the clients and set both the IP address and default gateway settings to DHCP.
