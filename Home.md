***
## Project Introduction
***
Group3 will use Wazuh as the SIEM of choice. Our VyOS firewall will be used as our main firewall between the WAN interface and our other interfaces within our segmented network(LAN and DMZ) while vyos will be used as our internal firewall between our LAN segment and our MGMT segment. The web server will host apache. 

***
### Milestones
***
|  ##  |  Milestones  |  Points  |  Description  |  Related Pages  |  Complete?  |
|  --  |  ----------  |  ------  |  -----------  |  -------------  |  ---------  |
|  01  |  Segmentation  |  3 pts |  You've got LAN, DMZ, MGMT networks separated by a firewall with rules and it works.  |  [[ Network Architecture ]]  |  Yes  |
|  02  |  Management  |  1 pts  |  You have a means to securely manage your network from the WAN.  |  [[ WAN Network Management ]]  |  Yes  |
|  03  |  DNS, Hostname, users  |  1 pts  |  You are leveraging DNS on the inside, your hosts are appropriately named and you are using named users.  |  [[ Individual System Information ]]  | Yes  |
|  04  |  Group Feeds  |  9 pts  |  Feed event generation transport to SIEM dashboard.  |    |  Yes  |
|  05a  |  Nile(Threat Intel) Log Feed  |  3 pts  |  Situational criteria for the individual feed must be met.  |    |  Yes  |
|  05b  |  Sarah(Integrity Monitoring) Log Feed |  3 pts  |  Situational criteria for the individual feed must be met.  |    |  Yes  |
|  05c  |  Cam(Security Events) Log Feed  |  3 pts  |  Situational criteria for the individual feed must be met.  |    |  Yes  |
|  06a  |  Demo  |  10 pts  |  10-15 minute technical video with . . . <br /> - an in-depth explanation of network architecture <br /> - a display of an overall architecture design <br /> - workload division between group members <br /> - a detailed explanation of the SIEM and its functionality <br /> - a demonstration of log generation, log transportation, and log display for each log feed <br /> - a conclusive statement that included lessons learned during the project.  |    |    |
|  06b  |  Documentation  |  5 pts  |  - Network Diagram <br /> - SIEM documentation <br /> - installation of feed-related systems, applications, and configuration information on how event data is generated, transported, and displayed.  |    |    |


