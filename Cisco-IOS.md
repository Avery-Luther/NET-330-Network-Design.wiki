Cisco Internetworking Operating System (IOS) is what Cisco routers and managed switches run for their operating system. It is accessed by interfacing over either a console port on network device or over SSH.

# Interfacing Over a Console Port
First find a console cable that is compatible with your system. Older systems used an RS232 serial port but newer cables will use USB A or C. The console cable with have one end with an RJ45 port (an "Ethernet" port but not really). Do not plug this cable into an RJ45 Ethernet port as it may damage the port, cable, your computer or all three. 

Once the cable is connected, figure out what "COM" port it is on your Windows system by checking the device manager for serial devices. If you are running Linux there should be a new ttyUSB device in your /dev directory. Open PuTTY and set your connection type to serial then enter in your COM number. Leave the baud rate at 9600. If your router is on, hit enter a few times, enter your password and configure away! <br>

<img width="453" height="449" alt="{A88A9A13-57ED-414C-A4BE-B7AAE7EFFEE3}" src="https://github.com/user-attachments/assets/a5ea5557-3c55-4b33-b55f-e0797d3edeae" />


# Changing IP addresses
First, enable, then enter the configuration terminal.<br>

```
> en
# conf t
```

Now enter your interface that your would like to configure. <br>

```
(config)# int fa0/0
```

Now assign its IP address. Don't forget the subnet mask

```
(config-if)#ip address 192.168.1.250 255.255.255.0
```

If this is a fresh factory reset of the router, don't forget to initialize the interface.

```
(config-if)#no shutdown
```

# Saving Your Configuration
Use the following command to copy the running configuration into the startup configuration

```
# copy run start 
```

# Factory Resetting and Changing The Password 

Because our hardware is not assigned currently, I will have to reset the router's passwords a lot in this course. In order to do this, you have to have console access (not SSH) because you have to modify settings in the boot loader. Start by making a console connection the router, then powering it off. When you power it on, hit control break until you reach the ROMMON mode. Enter `confreg 0x2142` then `reset`. This will make the router always boot with the default settings. On the following boot answer no to all of the questions. Once in enter enable mode then `copy run start`. Your system is now at factory settings but continue with this section.

To change the password, enter the configuration terminal and run `enable secret password123` (imagine password123 is a super secure password). 

Finaly, we have to tell the router to boot from the startup configuration again. In the configuration terminal run `config-register 0x2102`. Then run `exit` to leave then finally `copy run start` one last time. Now your router is fully factory reset with a new password!

# NAT
## Setting NAT Interfaces

The way you set NAT interfaces is by setting physical interfaces to "inside" and "outside" networks for your LAN and WAN respectively. 

```
Router(config)#int fa 0/0
Router(config-if)#ip nat inside
Router(config-if)#exit
Router(config)#int fa 0/1
Router(config-if)#ip nat outside
```

## Setting Static NAT
For static routes, you need to set the NAT interface, specify a static route, then the translated address for the local server, then the address that will be accessible from the outside network. This is the example from Lab 6-1 where a server on the local network at 10.0.0.2, needed to be accessible from other networks as 50.0.0.1. 

```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```

## How to Configure PAT
As a pre-requisite, you need to define some sort of routing rule, so in lab 6-2, I used just a wild card of sending anything to 30.0.0.2 or Router 2.

```
ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

To configure port address translation start by assigning NAT interfaces just like a static route.

```
router1(config)#int fa 0/0
router1(config-if)#ip nat inside
router1(config-if)#exit
router1(config)#int se 0/0/0
router1(config-if)#ip nat outside
```

Next, create an IP pool to be NAT'ed. For lab 6-2, I used a pool of just a single IP address 30.0.0.120/8. If I had a range of IP addresses to work with I would use a larger address in the second position.

```
router 1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```

Next I defined access-list number 1, to permit any IP with the prefix 192.168.0 to do something. 

```
router1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```

Finally we can define the NAT rule. This command sets the inside translation rule to use access-list 1, the pool test, then overload specifies that it can use all of the ports. 

```
router1(config)#ip nat inside source list 1 pool test overload
```

Once hosts start using the translation, we can see the translations by running this command.

```
router1#show ip nat translations
```
# OSPF
To configure IOS on your router, start by entering the OSPF instance.
```
Router(config)# router ospf 1
Router(config-router)#
```
Now enter in all of the attached networks that you want to be advertised.
```
Router(config-router)# network NETWORK_ADDRESS WILDCARD_ADDRESS area AREA NUMBER
Router(config-router)# network 10.24.40.0 0.0.0.255 area 0
```
# BGP 
First go into bgp configuration mode with a specified AS number.
```
router(config)#router bgp AS_NUMBER
router(config)#router bgp 1010
router(config-router)#
```
Next specify any neighboring routers with their IP address and as numbers.
```
router(config-router)#neighbor REMOTE_RT_IP remote-as REMOTE_RT_AS
router(config-router)#neighbor 192.168.2.1 remote-as 3033
router(config-router)#neighbor 192.168.3.2 remote-as 2054
```
Finally add any networks that you might want to advertise to those neighbors.
```
router(config-router)#network NETWORK_ADDR mask NET_MASK
router(config-router)#network 192.168.2.0 mask 255.255.255.252
router(config-router)#network 192.168.3.0 mask 255.255.255.252
```