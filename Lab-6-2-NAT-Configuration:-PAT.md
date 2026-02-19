In this lab, I had to configure a router to use Port Address Translation (PAT) to allow multiple computers to access a web server with a single IP address.

# Deliverables
## The NAT translation table on Router 1
<img width="1251" height="1088" alt="{B780595A-DFC2-482D-B891-900F3E4581F5}" src="https://github.com/user-attachments/assets/7db647e7-1080-4a3b-9b7a-4cd36cde4bb5" /> <br>
## Mandatory Tech Journal Entries
### How to Configure PAT
As a pre-requisite, you need to define some sort of routing rule, so in this lab, I used just a wild card of sending anything to 30.0.0.2 or Router 2.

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

Next, create an IP pool to be NAT'ed. For this lab, I used a pool of just a single IP address 30.0.0.120/8. If I had a range of IP addresses to work with I would use a larger address in the second position.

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

# Relevant Pages
* [[Cisco IOS]]