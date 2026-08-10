# Inter-VLAN Routing via Router-on-a-Stick (ROAS) Architecture
## 
�

 Project Overview
This project demonstrates the implementation of an Inter-VLAN routing network 
using the **Router-on-a-Stick (ROAS)** approach inside Cisco Packet Tracer. 
The objective was to segment a corporate network into distinct broadcast 
domains (VLANs) to optimize traffic control, enhance security, and scale 
network infrastructure efficiently using a single physical router interface.
## 

 Technical Specifications & Tools
* **Software:** Cisco Packet Tracer v8.x
* **Hardware Simulated:** Cisco ISR 4331 Router, Cisco Catalyst 2960 Switch
* **Protocols:** IEEE 802.1Q Encapsulation, VTP (VLAN Trunking Protocol), 
DHCP, ICMP
## 
�
�
 Topology Diagram
![alt text](<Screenshot 2026-08-04 170039.png>)
## 
�
�
 Network Design Details
| VLAN ID | Department Name    | IP Subnet Allocation | Default Gateway |
|---------|-----------------   |----------------------|-----------------|
| VLAN 10 | upstream           | 172.16.1.1/24        | 172.16.1.1       |
| VLAN 20 | downstream         | 172.16.1.65/24       | 172.16.1.65     |
| VLAN 30 | corporate operator | 172.16.1.129/24      | 172.16.1.129     |
## 
�
�
 Key Implementation Steps
1. **VLAN Creation & Access Assignment:** Structured VLANs 10, 20, and 30 on 
the Catalyst Switch and assigned access ports to designated host devices.
2. **Trunking Configuration:** Configured the uplink switch-to-router port as 
an 802.1Q trunk link to carry multi-VLAN traffic.
3. **Subinterface Routing:** Configured logical subinterfaces 
(`GigabitEthernet0/0/0.10`, `.20`, `.30`) on the router, applying dot1q 
encapsulation matching each VLAN ID.
4. **DHCP Services:** Implemented localized router DHCP pools to dynamically 
allocate IP ranges per subnet.
## 

 Verification & Testing
* **Ping Tests:** Successful end-to-end ICMP verification showing cross-VLAN 
communication.
*![alt text](docs/router.png) I configured and verified a Cisco Layer 3 router using *Router-on-a-Stick* to enable inter-VLAN routing. I created subinterfaces for VLANs 10, 20, and 30, assigned appropriate IP addresses using subnetting, and configured *802.1Q encapsulation. I then used the show ip route command to verify that the VLAN networks were directly connected and correctly installed in the routing table. This project demonstrates my practical knowledge of **Cisco routing, VLANs, subnetting, inter-VLAN communication, and network troubleshooting*.
![alt text](docs/switch_1.png) I configured and verified a Cisco switch by creating and organizing *VLANs 10, 20, and 30* for different network functions. VLAN 10 was assigned to *Upstream, VLAN 20 to **Downstream, and VLAN 30 to **Corporate_Service, with the appropriate switch ports assigned to each VLAN. I also used the show vlan brief command to verify the VLAN configuration and confirm that the VLANs were active and correctly associated with their respective ports. This project demonstrates my practical knowledge of **Cisco switching, VLAN configuration, port assignment, and network segmentation*.
![alt text](docs/switch_2.png) I configured and verified a second Cisco switch by creating and assigning *VLANs 20 and 30* for different network functions. VLAN 20 was configured for *Downstream, while VLAN 30 was configured for **Corporate_Service, with the appropriate switch ports assigned to each VLAN. I used the show vlan brief command to verify that the VLANs were active and correctly associated with their respective ports. This project demonstrates my practical knowledge of **Cisco switching, VLAN configuration, port assignment, and network segmentation*.