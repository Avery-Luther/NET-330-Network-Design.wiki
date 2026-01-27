In this lab I designed a network for a school with variable length subnetting, then implemented it in Cisco Packet Tracer. 

# Network Plan

| **VLAN** | **VLAN_NAME**   | **Hosts Needed** | **Network** | **Netmask** | **Router Address** | **Last Usable Address** |
|----------|-----------------|------------------|-------------|-------------|--------------------|-------------------------|
| 1        | Management      | 250              | 10.24.10.0  | 24          | 10.24.10.1         | 10.24.10.254            |
| 100      | FacStaff        | 200              | 10.24.11.0  | 24          | 10.24.11.1         | 10.24.11.254            |
| 110      | Student         | 450              | 10.24.8.0   | 23          | 10.24.8.1          | 10.24.9.254             |
| 130      | StuLab1         | 35               | 10.24.12.0  | 26          | 10.24.12.1         | 10.24.12.63             |
| 140      | StuLab2         | 35               | 10.24.12.64 | 26          | 10.24.12.65        | 10.24.12.127            |
| 200      | StuWireless     | 900              | 10.24.0.0   | 22          | 10.24.0.1          | 10.24.3.254             |
| 210      | FSWireless      | 650              | 10.24.4.0   | 22          | 10.24.4.1          | 10.24.7.254             |

# Tech Journal Deliverables
## Cisco IOS commands for navigating different modes
Enable mode is the privileged mode in Cisco IOS. You know that you are in the enable mode when you see the `>` change to a `#`. To enter enable mode use the following command. 
```
switch>enable
switch# 
```
You can also use the shortened `en`.<br>

The configuration terminal is where you make configuration changes to the router. To tell if you are in the configuration terminal look for `(config)` before the `#`. To enter the configuration terminal go into enable mode then use the following command.
```
switch#configuration terminal
switch(config)# 
```
Like `enable`, you can also use the shortened `conf t`.<br>
## Cisco IOS commands to create VLANS on a switch
To create a VLAN on a switch, first enter the configuration terminal.
```
switch>en
switch#conf t
switch(config)#
```

Next select the interface or interface range that you want to configure.

```
switch(config)# interface FastEthernet 0/1
```

Then assign the switch ports to the VLAN.

```
switch(config-if)#switchport access vlan 110
```

To name the VLAN, select the VLAN like an interface then use the `name` command.

```
switch(config)# vlan 110
switch(config-vlan)# name student
```
## Cisco IOS commands to set up trunk ports on a switch
To configure an interface for trunking first go into the configuration terminal, then select the interface or interface range that you want to work with. Finally select the switch port mode to be `dynamic desirable`. This will set the switch port to favor trunking while negotiating switch modes.

```
switch#conf t
switch(config)#interface fa 0/1
switch(config-if)#switchport mode dynamic desirable 
```

## Configuring interfaces in ranges
To configure interfaces in a range, add `range` into your command and specify a range with `-`.
```
switch(config)#interface range fastethernet 0/1-20
```

# Relevant Pages
* [[Cisco IOS]]
