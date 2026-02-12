In this lab me, Derek Aquino, Laura Thomas-Roy, Nilufer Gungor, and Mila Delmas built a small enterprise-hardware network. Here is the network diagram that we used to build the network. We only built one of the three network segments.<br>
<img width="633" height="404" alt="temp" src="https://github.com/user-attachments/assets/b5cc9827-a024-4c22-ba1b-9d57bb941471" />

# Deliverable
A screenshot showing the West-Clinic PC pinging the West-Admin PC:<br>
<img width="504" height="251" alt="{99DC034E-25C6-4FEF-BCBD-F98545409CAC}" src="https://github.com/user-attachments/assets/a1c64325-2739-4833-a721-ce4b3eedec26" />

# Steps
## Configuring hostnames:
West Multi-Layer Switch
```
> en
# conf t
(config)# hostname west-mls
```

North West Wing Switch
```
> en
# conf t
(config)# hostname north-west-wing-sw
```

South West Wing Switch
```
> en
# conf t
(config)# hostname south-west-wing-sw
```
## Configuring VLAN IPs for routing 
West Multi-Layer Switch
```
west-mls(config)# ip routing
west-mls(config)# interface vlan 100
west-mls(config-if)# ip address 192.168.10.1 255.255.255.0
west-mls(config)# interface vlan 110
west-mls(config-if)# ip address 192.168.11.1 255.255.255.0
```
## Configuring VLAN Access and Trunking Ports
West Multi-Layer Switch
```
west-mls(config)# interface gi 2/0/1
west-mls(config-int)# switchport mode dynamic desirable 
west-mls(config)# interface gi 2/0/2
west-mls(config-int)# switchport mode dynamic desirable 
```

North West Wing Switch
```
north-west-wing-sw(config)# interface gi 2/0/1
north-west-wing-sw(config-int)# switchport mode dynamic desirable 
north-west-wing-sw(config)# interface gi 2/0/2
north-west-wing-sw(config-int)# switchport mode access vlan 100
```

South West Wing Switch
```
south-west-wing-sw(config)# interface gi 2/0/1
south-west-wing-sw(config-int)# switchport mode dynamic desirable 
south-west-wing-sw(config)# interface gi 2/0/2
south-west-wing-sw(config-int)# switchport mode access vlan 110
```
## Saving The Configuration
West Multi-Layer Switch
```
west-mls# copy run start
```

North West Wing Switch
```
north-west-wing-sw# copy run start
```

South West Wing Switch
```
south-west-wing-sw# copy run start
```
## Host IP Configuration
### West-Clinic PC:
IP (CIDR): 192.168.10.10/24<br>
Default Gateway: 192.168.10.1<br>
### West-Admin PC
IP (CIDR): 192.168.11.2/24<br>
Default Gateway: 192.168.11.1
