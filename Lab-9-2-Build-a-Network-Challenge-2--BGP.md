In this lab I used the network from [Lab 9-1](https://github.com/Avery-Luther/NET-330-Network-Design/wiki/Lab-9-1-Build-a-Network-Challenge-1) with additional network segments to configure a WAN with BGP routing.
<img width="1827" height="857" alt="{50005962-BAAE-43F8-95B9-459F91F8DF48}" src="https://github.com/user-attachments/assets/3ba68f83-b57c-412b-9118-751103ae8b10" />
# Required Tech Journal Entry
## BGP in Cisco IOS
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
# Relevant pages
* [[Cisco IOS]]