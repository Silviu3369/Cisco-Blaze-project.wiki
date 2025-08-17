 Blaze Network 
**1. **Introduction****

This documentation describes the architecture and configuration of the Blaze network — an enterprise-grade infrastructure designed to support two locations (Office 1 and Office 2). The network is built to provide VLAN segmentation, advanced security, redundancy, and WAN connectivity. Devices include routers (R1-EDGE, R2-EDGE), a firewall (ASA), distribution switches (MS1, MS2, MS3), access switches (S1–S7, SW), and essential infrastructure servers.

**2. **Network Architecture****

Office 1: Includes R1-EDGE, ASA, MS1, MS2, S1–S5, and SW, organized in hierarchical layers (access, distribution, core).
Office 2: Includes R2-EDGE, MS3, S6, and S7, with VLANs for Sales and Marketing.

2.1 **General Topology**

Edge Layer: R1-EDGE and R2-EDGE connect to the ISP (203.0.113.1/30 and 203.0.113.5/30), managing NAT and VPN.

ASA Firewall: Controls LAN↔WAN traffic using security levels (inside1: 100, inside2: 50, outside: 0).

Distribution Layer: MS1, MS2 (Office 1) and MS3 (Office 2) manage VLANs and internal routing. MS1 & MS2 use HSRP.

Access Layer: S1–S5 and SW (Office 1), S6–S7 (Office 2) connect end-user devices (PCs, printers, servers, etc.).

**2.2 **VLANs and Subnets****

**Office 1:**

VLAN 10 (Guest): 192.168.1.0/27

VLAN 20 (Office): 192.168.1.32/27

VLAN 30 (IT): 192.168.1.64/27

VLAN 40 (HR): 192.168.1.96/27

VLAN 50 (Servers): 192.168.1.128/27 (static addressing, no DHCP)

VLAN 60 (Managers): 192.168.1.160/27

**Office 2:**

VLAN 70 (Sales): 172.16.1.0/27

VLAN 80 (Marketing): 172.16.1.32/27

Each VLAN is configured with an SVI on the corresponding MS switch. VLANs 10–60 are redundant using HSRP.

**2.3 **Connectivity****

**Office 1:**

R1-EDGE ↔ ASA (10.0.1.10/30)

ASA ↔ MS1 (10.0.1.1/30), ASA ↔ MS2 (10.0.1.6/30)

MS1 ↔ MS2: EtherChannel Po1

S1–S5, SW ↔ MS1/MS2: trunk links for VLANs 10–60 + VLAN 99

**Office 2:**

R2-EDGE ↔ MS3 (OSPF P2P: 10.0.2.1/30)

MS3 ↔ S6 (Po1), MS3 ↔ S7 (Po2): trunk for VLANs 50, 70, 80, 99

**3.** Device Configuration****

**3.1 **Routers****

R1-EDGE: WAN: 203.0.113.1/30, LAN: 10.0.1.10/30

R2-EDGE: WAN: 203.0.113.5/30, LAN: 10.0.2.2/30

**3.2 **ASA Firewall****

Gi1/1: 10.0.1.2/30 → MS1 (inside1, lvl 100)

Gi1/2: 10.0.1.5/30 → MS2 (inside2, lvl 50)

Gi1/3: 10.0.1.9/30 → R1-EDGE (outside, lvl 0)

ACLs, OSPF, SSH, inspection rules, and access-groups applied

**3.3 **Distribution Switches****

MS1/MS2: VLANs 10–60, HSRP, SVIs, OSPF routing, EtherChannel

MS3: VLAN 70 (172.16.1.1/27), VLAN 80 (172.16.1.33/27), DHCP, trunks to S6/S7

**3.4 **Access Switches****

S1–S5, SW: access ports for PCs, APs, IP Phones, printers; SVI for management

S6–S7: EtherChannel uplinks to MS3, port security, management VLAN

**3.5 **Servers****

DNS/DHCP Server: 192.168.1.133 (VLAN 50) – DHCP for Office 1, DNS for both sites

Web Server: 192.168.1.134 – public NAT via 203.0.113.1 for HTTP/HTTPS

Syslog Server: 192.168.1.137 – logs traffic and events

Email Server: 192.168.1.135 (static)

File Server: 192.168.1.136 (static)

**4. **Security****

ASA: security-level-based zone policies (0/50/100)

Port Security: active on all access ports

DHCP Snooping: enabled on trunks

BPDU Guard: enabled

DHCP Limit: max 10 clients per port

**5. **Redundancy & Performance****

HSRP: MS1–MS2 on VLANs 10–60

EtherChannel: between MS1–MS2 and MS3–S6/S7

OSPF: between R2-EDGE and MS3 (area 0)

**6. **Recommendations****

Integrate and monitor via Syslog

Schedule regular configuration backups

Add additional ACLs on ASA to isolate sensitive VLANs

**7. **Conclusion****

The Blaze network is scalable, redundant, and secure — designed to offer optimal performance and departmental isolation. Continuous monitoring and periodic security audits are recommended to maintain operational integrity.

