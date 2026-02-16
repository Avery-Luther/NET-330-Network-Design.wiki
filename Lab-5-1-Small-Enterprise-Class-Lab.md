In this lab I created a small enterprise network for a hospital.

# Deliverables
## Subnet Table
| Name       | # of Hosts | Network   | CIDR | Host Range            | VLAN | Default Gateway | DHCP Pool Range         |
|------------|------------|-----------|------|-----------------------|------|-----------------|-------------------------|
| Clinic     | 300        | 10.24.0.0 | 23   | 10.24.0.1-10.24.1.254 | 100  | 10.24.0.1       | 10.24.0.100-10.24.1.254 |
| Visitor    | 300        | 10.24.2.0 | 23   | 10.24.2.1-10.24.3.254 | 110  | 10.24.2.1       | 10.24.2.100-10.24.3.254 |
| Office     | 300        | 10.24.4.0 | 23   | 10.24.4.1-10.24.5.254 | 120  | 10.24.4.1       | 10.24.4.100-10.24.5.254 |
| Counseling | 150        | 10.24.6.0 | 24   | 10.24.6.1-10.24.6.254 | 130  | 10.24.6.1       | 10.24.6.100-10.24.6.254 |
| Management | 150        | 10.24.7.0 | 24   | 10.24.7.1-10.24.7.254 | 1    | 10.24.7.1       | 10.24.7.100-10.24.7.254 |
## Packet Tracer Workspace Prior to Configuration
<img width="1179" height="653" alt="{395CA99A-6D06-43F4-A6C2-B7F5E81DB152}" src="https://github.com/user-attachments/assets/fb49d792-abab-496b-a497-e0364f4cc40a" />

## PC With a DHCP Address
<img width="1570" height="841" alt="{9265678F-5962-4118-8174-F92090977373}" src="https://github.com/user-attachments/assets/c4a42948-cfce-41a9-920c-23b6d20da89f" />

## PCs on Different Subnets Pinging Each Other
<img width="2528" height="1011" alt="{2E158BB5-2A7B-4B9C-A254-5BDEFDC70591}" src="https://github.com/user-attachments/assets/bd5c5ccf-df29-4108-ba58-645dd21915d8" />

## North PC Pinging South PC
<img width="2511" height="971" alt="{099EE617-9F7C-4E1C-8EC1-F1BE179D9963}" src="https://github.com/user-attachments/assets/5cd716eb-7369-4831-9a77-2d0e6abd86d7" />

## Successful DNS resolution
<img width="701" height="685" alt="{0920C4EA-BFEC-473B-B440-4600EBD0F42A}" src="https://github.com/user-attachments/assets/4f2b6a25-075c-43ae-a8aa-f46e72de6ef3" />

## Additional configuration
### Finish The South Wing
The South Wing was already finished
### Configure the Counseling Center 
Counseling Center Edge Switch Config:<br>
<img width="697" height="683" alt="{24E28F39-A31A-46A7-B200-10B043D21490}" src="https://github.com/user-attachments/assets/a2a30f82-6a8c-4bc4-a4a5-8c03228c8133" /><br>
Counseling Center Clients:<br>
<img width="2329" height="868" alt="{3C21E9C6-F5EA-4864-BA80-854856A9BD41}" src="https://github.com/user-attachments/assets/e58de4c5-9e52-4d2f-9442-db6a8a181613" />
### Additional Service: HTTP
Server IP Configuration:<br>
<img width="706" height="685" alt="{96B752C0-F469-4538-AB3B-0109CC130AAC}" src="https://github.com/user-attachments/assets/c8928fa2-9cfa-4c6c-af4e-3aa834228f63" /><br>
<img width="703" height="684" alt="{4EF44175-6146-4A5B-B133-6133396A798B}" src="https://github.com/user-attachments/assets/d12cf181-e6ef-49e5-95c0-57a6721dd7ee" /><br>
DNS Configuration:<br>
<img width="708" height="688" alt="{47CD6036-D8B4-4748-8AE5-5411D637384C}" src="https://github.com/user-attachments/assets/28b7be58-b449-4dc0-8483-77789675e351" /><br>
Website Access:<br>
<img width="715" height="696" alt="{BDDBACC5-893E-4843-A6B5-1C624C3A1023}" src="https://github.com/user-attachments/assets/7ebb4290-d05a-40bd-9ad8-a20c3e20c0e8" />

## Notes
Step 4.2 in the lab instructions is intentionally incorrect stating that a trunk port is not needed between the two switches when it is. Otherwise this lab was relatively simple with nothing new from previous labs other than DNS. One issue I had was that I mistyped the ip helper-address for every vlan typing 10.24.1.3 instead of 10.24.7.3. I figured out what I was doing wrong by utilizing the simulation mode while filtering only for DHCP to narrow it down to the MLS. From there I checked my configuration and noticed my mistake.