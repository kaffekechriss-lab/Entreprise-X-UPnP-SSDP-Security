\# Technical Report – UPnP/SSDP Security Assessment



\## 1. Introduction

This project evaluates SSDP discovery traffic and demonstrates how Cisco IOS ACLs can restrict unwanted discovery traffic within an enterprise network.



\## 2. Lab Environment

\- GNS3 network simulator

\- Cisco 3725 routers

\- Cisco IOS 12.4(15)T14

\- Windows 7 client: 192.168.40.21

\- VLAN 40: 192.168.40.0/24

\- R2 gateway: 192.168.40.1



\## 3. Test Scenario

A Windows 7 client generated an SSDP M-SEARCH discovery request using UDP port 1900.



\## 4. Security Configuration

An extended ACL was configured on Cisco R2:



```cisco

access-list 140 deny udp 192.168.40.0 0.0.0.255 any eq 1900

access-list 140 permit ip any any

```



The ACL was applied inbound on FastEthernet0/0.40.



\## 5. Test Results

Observed ACL counters:



\- Denied UDP/1900 packets: 1 match.

\- Permitted IP packets: 43 matches.



The results confirm that the ACL matched and denied the SSDP test traffic while other IP traffic was permitted.



\## 6. Security Analysis

SSDP discovery can expose information about network devices and services. Blocking UDP port 1900 where discovery is unnecessary reduces unwanted discovery traffic.



\## 7. Limitations

This experiment demonstrates SSDP filtering. It does not demonstrate a Cisco UPnP Internet Gateway Device or dynamic UPnP port mapping.



\## 8. Conclusion

The lab demonstrates how an extended Cisco IOS ACL can enforce traffic restrictions at a VLAN boundary and reduce unnecessary SSDP discovery within an enterprise network.



