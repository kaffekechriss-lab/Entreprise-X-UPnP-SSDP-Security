\# Entreprise X – UPnP/SSDP Security \& Cisco Access Control



\## Project Overview

This project demonstrates how Cisco IOS access control lists (ACLs) can restrict SSDP traffic in an enterprise network.



\## Objectives

\- Generate SSDP discovery traffic from Windows 7.

\- Identify SSDP traffic over UDP port 1900.

\- Configure an extended ACL on Cisco R2.

\- Block SSDP traffic from VLAN 40.

\- Verify that other IP traffic remains permitted.



\## Lab Environment

\- GNS3

\- Cisco 3725 – IOS 12.4(15)T14

\- Windows 7: 192.168.40.21

\- R2 gateway: 192.168.40.1

\- VLAN 40: 192.168.40.0/24



\## Cisco Security Configuration



```cisco

access-list 140 deny udp 192.168.40.0 0.0.0.255 any eq 1900

access-list 140 permit ip any any

interface FastEthernet0/0.40

&#x20;ip access-group 140 in

```



\## Results

\- SSDP traffic blocked: 1 match.

\- Other IP traffic permitted: 43 matches.



\## Conclusion

The demonstration validates Cisco IOS extended ACL filtering of SSDP traffic at the VLAN boundary.



\*\*Note:\*\* This project demonstrates SSDP traffic filtering, not a Cisco UPnP server implementation.



