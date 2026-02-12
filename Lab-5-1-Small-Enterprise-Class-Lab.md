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
## PC With a DHCP Address
## PCs on Different Subnets Pinging Each Other
## North PC Pinging South PC
## Successful DNS resolution
## Additional configuration

# Steps
