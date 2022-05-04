***
### Network Design
***
![Group 3 Final Project Network Map](https://user-images.githubusercontent.com/70597465/166162794-9f38fd50-c778-49b5-bb0b-c65e1f58a39d.png)

***
### Firewall Interface Assignments
***
|  Hostname  |  Interface  |  IP Address  |  Subnet Mask  |  Network Segmentation  |
|  --------  |  ---------  |  ----------  |  -----------  |  --------------------  |
|  mainfw-final  |  eth0  |  10.0.17.103  |  /24  |  WAN  |
|  mainfw-final  |  eth1  |  172.16.50.2  |  /29  |  DMZ  |
|  mainfw-final  |  eth2  |  172.16.150.2  |  /24  |  LAN  |
|  ------------  |  ----  |  ------------  |  ---  |  ----  |
|  mgmtfw-final  |  eth0  |  172.16.150.3  |  /24  |  LAN  |
|  mgmtfw-final  |  eth1  |  172.16.200.2  |  /28  |  MGMT  |

***
### Network Configuration Assignments
***
|  Hostname  |  IP Address  |  Subnet Mask  |  Network Segmentation  |
|  --------  |  ----------  |  -----------  |  --------------------  |
|  traveler-final  |  10.0.17.53  |  /24  |  WAN  |
| jump-final  | 172.16.50.4  |  /29  |  DMZ  |
|  web-final  |  172.16.50.2  |  /29  |  DMZ  |
| wks-final  | DHCP  |  /24  |  LAN  |
|  dhcp-final  | 172.16.150.4  |  /24  |  LAN  |
|  log-final  |  172.16.200.10  |  /28  |  MGMT  |
| mgmt-final  | 172.16.200.11  |  /28  |  MGMT  |