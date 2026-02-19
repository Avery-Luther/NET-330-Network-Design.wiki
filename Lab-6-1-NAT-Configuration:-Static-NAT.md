# Deliverables
## A Screenshot of a PC accessing the site at 50.0.0.1
<img width="1229" height="1034" alt="{71C64FEA-DADF-468D-A372-15F15AE362D3}" src="https://github.com/user-attachments/assets/a93a76c2-5025-4d2d-9e09-4dbe0e3e0178" /><br>
## Required Tech Journal Entries
### Setting NAT Interfaces

The way you set NAT interfaces is by setting physical interfaces to "inside" and "outside" networks for your LAN and WAN respectively. 

```
Router(config)#int fa 0/0
Router(config-if)#ip nat inside
Router(config-if)#exit
Router(config)#int fa 0/1
Router(config-if)#ip nat outside
```

### Setting Static NAT
For static routes, you need to set the NAT interface, specify a static route, then the translated address for the local server, then the address that will be accessible from the outside network. This is the example from this lab where a server on the local network at 10.0.0.2, needed to be accessible from other networks as 50.0.0.1. 

```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```

# Relevant Pages
* [[CISCO IOS]]
