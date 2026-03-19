In this lab, I configured OSPF on a small network with four routers, five subnets, and one OSPF area in Cisco Packet Tracer.
<img width="848" height="598" alt="{69DDF250-34A8-40FB-A388-5CC578757A85}" src="https://github.com/user-attachments/assets/3c4f3264-f821-4547-b15d-cc51ccfba1d8" />

# Required Tech Journal entry
## Configuring OSPF in Cisco IOS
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
# Relevant Pages
* [[Cisco IOS]]