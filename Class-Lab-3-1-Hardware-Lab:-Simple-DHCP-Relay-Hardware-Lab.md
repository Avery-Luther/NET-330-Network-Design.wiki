In this lab I worked with Riley Bashaw, KCMalinda Hlordsz, Mila Delmas, Nilufer Gungor, and Laura Thomas-Roy to rebuild the same network that we did in the last hardware lab, but with the Skiff server as a DHCP server. Here is the network diagram that we were asked to recreate: <br>
<img width="795" height="557" alt="image" src="https://github.com/user-attachments/assets/591aef21-5daf-4b5e-b64f-320b53178863" /><br>
# Deliverables
## A screenshot of `ip addr` on the Foster machine
<img width="622" height="436" alt="{3334BD4D-68DF-4BC7-905C-20B4BD9E757F}" src="https://github.com/user-attachments/assets/23c6cf38-1180-4906-a80d-a610af842346" />
## A screenshot of /var/lib/dhcp/dhcpd.leases on the Skiff server 
<img width="683" height="362" alt="{6F740ECE-E9C5-4D89-95AA-3D83A4D0D5C6}" src="https://github.com/user-attachments/assets/28cca147-061d-434b-a980-d866fc1c364c" />


# Steps
1. Configure the router over the console port<br>
    a. Connect using PuTTY over the console port<br>
    b. Ensure that the router has the appropriate IP addresses for each interface <br>
2. Boot Kali Linux on two of the lab computers<br>
    a. Shutdown the computer<br> 
    b. Turn on the computer and enter the boot menu by selecting f10 when prompted <br>
    c. Select the last option to boot into Kali <br>
3. On the Skiff Kali machine, install the dhcp server
    a. Fix the keyring and NTP settings (reference [this page](Fixing-an-Ancient-Kali-Live-Boot-Stick))<br>
    b. Run `sudo apt update`<br>
    c. Run `sudo apt install isc-dhcp-server`<br>
4. Wire the full network as shown in the diagram. Do this now before DHCP is configured to avoid annoying cyber admin.<br>
5. Configure DHCP<br>
    a. Edit /etc/default/isc-dhcp-server to read `update line to INTERFACESv4="eth0"`<br>
    b. Edit /etc/dhcp/dhcpd.conf to reflect these subnets:<br>

```
subnet 192.168.1.0 netmask 255.255.255.0 {
range 192.168.1.200 192.168.1.205;
option routers 192.168.1.1;
}
subnet 192.168.3.0 netmask 255.255.255.0 {
range 192.168.3.200 192.168.3.205;
option routers 192.168.3.1;
}

``` 
<br>
    c. Restart DHCPD: sudo systemctl restart isc-dhcp-server <br>
    d. Check the status of DHCPD: systemctl startus isc-dhcp-server. You should see active (running) in the output.<br>
5. Configure the DHCP relay on the router<br>
<br>

```
router> en
router# conf t
router(config)# interface fa 0/0
router(config-if)# ip helper-address 192.168.1.12
router(config-if)# exit
router(config)# exit
router(config)# exit
router# copy run start
```

6. Test DHCP on the Foster system
    a. Make sure you are getting an automatic address and restart the interface<br>
    b. Try pinging the dhcp server<br>

<img width="580" height="387" alt="net330DHCPLabPing" src="https://github.com/user-attachments/assets/d0d7bb9d-caa0-475f-b1b9-31ec97fe2572" />





