This project implements a routed enterprise topology connecting HQ, two branch offices, a partner network, an
HQ workgroup, and a server block. The design uses static routing, OSPF over routed IPsec tunnels, ASA
security zones, NAT policies, and access-control rules.
The private addressing plan is based on 172.16.0.0/16. A /28 subnet is used for the server group because it
provides 14 usable addresses, which is enough for 10 hosts. /27 subnets are used for user groups because each
provides 30 usable addresses, which is enough for 25 users.
# Design an IP addressing scheme and build the physical topology.
# Apply static routing and OSPF so HQ, BR1, BR2, and the partner network can communicate as required.
# Configure ASA-HQ security zones and NAT policies.
# Build an ESP-protected VPN between HQ-GW and BR1.
# Build an AH-protected VPN between HQ-GW and BR2.
# Permit branch users to reach HQ workgroups and the server block, while limiting partner users to the server block only.
# Completed CML topology with network labels and interface connections.


# 2. Physical Network Map
The physical map identifies the devices, cable relationships, and interface connections used in CML. No VLANs
are configured in this project.
Interface / Device Connected To Purpose
HQ-GW G0/0 Internet switch WAN/public segment
HQ-GW G0/1 ASA-HQ G0/0 HQ-to-firewall transit
HQ-GW G0/2 PR-GW G0/0 HQ-to-partner transit
ASA-HQ G0/1 HQ Workgroup E0 HQ user LAN
ASA-HQ G0/2 Server Block E0 Server LAN
BR1 G0/0 Internet switch BR1 WAN
BR1 G0/1 BR1-desktop E0 BR1 user LAN
BR2 G0/0 Internet switch BR2 WAN
BR2 G0/1 BR2-desktop E0 BR2 user LAN
PR-GW G0/1 Partner Users E0 Partner user LAN


# 3. IP Address Scheme and Logical Network Map
DEVICE NAME INTERFACE IP ADDRESS
Router HQ-GW G0/0 198.51.100.1/24
G0/1 172.16.0.1/30
G0/2 172.16.0.5/30
Tunnel10 10.255.1.1/30
Tunnel20 10.255.2.1/30
Firewall ASA-HQ G0/0 (outside) 172.16.0.2/30
G0/1 (inside) 172.16.10.1/27
G0/2 (server) 172.16.20.1/28
Router BR1 G0/0 198.51.100.11/24
G0/1 172.16.30.1/27
Tunnel10 10.255.1.2/30
Router BR2 G0/0 198.51.100.12/24
G0/1 172.16.40.1/27
Tunnel20 10.255.2.2/30
Router PR-GW G0/0 172.16.0.6/30
G0/1 172.16.50.1/27
Desktop HQ Workgroup E0 172.16.10.10/27
Server Server Block E0 172.16.20.10/28
Desktop BR1-desktop E0 172.16.30.10/27
Desktop BR2-desktop E0 172.16.40.10/27
Desktop Partner Users E0 172.16.50.10/27
Switch Internet Unmanaged ports No IP address required
198.51.100.0/24 is used only to simulate the public Internet in CML. The unmanaged Internet switch does not require an IP address.


# Logical Subnets
Network / Link Subnet
Public/WAN 198.51.100.0/24
HQ-GW ↔ ASA-HQ 172.16.0.0/30
HQ-GW ↔ PR-GW 172.16.0.4/30
HQ Workgroup 172.16.10.0/27
Server Block 172.16.20.0/28
BR1 Users 172.16.30.0/27
BR2 Users 172.16.40.0/27
Partner Users 172.16.50.0/27
HQ ↔ BR1 Tunnel 10.255.1.0/30
HQ ↔ BR2 Tunnel 10.255.2.0/30
No VLANs are configured. The logical separation is created by distinct routed subnets, ASA security zones, and
the two routed VPN tunnel networks.


# 4. Interface Configuration and Local Connectivity
The following screenshots verify that the router, firewall, and endpoint interfaces were assigned the planned IP
addresses and brought online. Local gateway pings were used before configuring inter-network routing.
HQ-GW physical interface configuration.
PR-GW interface status and successful ping to HQ-GW.
BR1 WAN connectivity to HQ-GW.
BR2 interface configuration and WAN connectivity.
ASA-HQ inside and server security-zone interface configuration.
ASA-HQ interface status and successful connectivity to HQ-GW.
HQ Workgroup IP address, default route, and successful gateway ping.
Server Block IP address and default gateway configuration.
Server Block successful ping to its ASA-HQ gateway.

# 5. Static Routing
Static routes are used where the next hop is fixed. HQ-GW points the HQ Workgroup and Server Block networks
to ASA-HQ and points the Partner Users network to PR-GW. PR-GW points HQ networks toward HQ-GW. ASA-
HQ contains return routes for the branch and partner networks.
HQ-GW static routes toward ASA-HQ and PR-GW.
HQ-GW static routing table.
PR-GW static routing table toward HQ-GW.
ASA-HQ routing table with connected and static return routes.

# 6. ASA-HQ Security Zones and Access Control
ASA-HQ separates the network into three trust zones: outside (security level 0), inside (security level 100), and
server (security level 50). An inbound ACL named OUTSIDE-IN controls branch and partner traffic entering the
outside interface.
- BR1 and BR2 users are permitted to reach the HQ Workgroup network.-
- BR1, BR2, and Partner Users are permitted to reach the Server Block.
- Partner Users are explicitly denied access to the HQ Workgroup network.
- All other unmatched outside traffic is denied and logged.

OUTSIDE-IN ACL entries configured on ASA-HQ.

OUTSIDE-IN ACL applied inbound on the ASA outside interface.

Partner Users can reach the Server Block but are blocked from the HQ Workgroup.

ASA ACL hit counters verify permitted and denied partner traffic.

# 7. HQ-GW to BR1 IPsec VPN (ESP)
Tunnel10 provides the routed VPN between HQ-GW and BR1. The IPsec transform set uses ESP with AES-256
encryption and SHA-based integrity. The tunnel network is 10.255.1.0/30.
HQ-GW ISAKMP policy, pre-shared key, and ESP transform set for BR1.
HQ-GW Tunnel10 configuration for the BR1 VPN.
HQ-GW shows Tunnel10 configured at 10.255.1.1.
BR1 Tunnel10 configuration.
BR1 Tunnel10 is up/up and can ping HQ-GW Tunnel10.

# 8. OSPF over the BR1 VPN
OSPF process 200 is enabled over Tunnel10. HQ-GW uses router ID 1.1.1.1 and redistributes its static routes.
BR1 uses router ID 2.2.2.2 and advertises the BR1 user LAN. This allows BR1 to learn the HQ Workgroup,
Server Block, and Partner routes through the VPN.
HQ-GW OSPF 200 configuration and static-route redistribution.
BR1 forms a FULL OSPF adjacency with HQ-GW over Tunnel10.
BR1 learns HQ routes through OSPF.
BR1 desktop successfully reaches the HQ Workgroup and Server Block.

# 9. HQ-GW to BR2 IPsec VPN (AH) and OSPF
Tunnel20 provides the routed VPN between HQ-GW and BR2. The project requirement specifies AH protection
for this branch. The tunnel network is 10.255.2.0/30, and OSPF process 200 runs over Tunnel20 with BR2 router
ID 3.3.3.3.
HQ-GW Tunnel20 and BR2 AH-related VPN configuration.
BR2 Tunnel20 and OSPF configuration.
BR2 OSPF routes and successful branch-to-HQ connectivity.
Branch desktop verification of HQ and server access.

# 10. ASA NAT Policy
The ASA NAT policy uses identity NAT for private traffic that must preserve original source and destination
addresses between HQ, the branches, and the partner network. Dynamic PAT is also configured for other
outbound traffic using the ASA outside interface.
The manual identity-NAT rules prevent private routed traffic from being translated when it is destined for BR1,
BR2, or Partner Users. This keeps the routed VPN and ACL logic consistent. The automatic dynamic PAT rules
translate other eligible inside/server traffic to the outside interface address.
- ASA network objects used by the NAT policy.
- Manual identity-NAT rules for HQ Workgroup traffic.
- Manual identity-NAT rules for Server Block traffic.
- Dynamic PAT and NAT verification output.
- Access and NAT verification after policy creation.

# 11. Final Verification
End-to-end testing confirms that the required communication policy is working. Branch users can reach both HQ
Workgroups and the Server Block. Partner Users can reach the Server Block but cannot reach the HQ
Workgroup. OSPF adjacencies over the routed VPN tunnels provide route exchange between HQ and the
branches.
Verification Test Result
BR1 desktop → HQ Workgroup PASS
BR1 desktop → Server Block PASS
BR2 desktop → HQ Workgroup PASS
BR2 desktop → Server Block PASS
Partner Users → Server Block PASS
Partner Users → HQ Workgroup BLOCKED as required
HQ-GW ↔ BR1 Tunnel10 UP / OSPF FULL
HQ-GW ↔ BR2 Tunnel20 UP / OSPF FULL

- Final OSPF neighbor verification showing branch adjacencies.


# 12. Conclusion
The completed CML implementation satisfies the main project requirements. The topology uses the
172.16.0.0/16 private address space with subnet sizes appropriate for the server and user groups. Static routes
connect HQ-GW, ASA-HQ, and PR-GW, while OSPF distributes routes between HQ and the branch offices over
routed IPsec tunnels. ASA-HQ enforces zone separation, NAT policy, and the required access-control rules.
Final tests show that BR1 and BR2 can communicate with the HQ Workgroup and Server Block, while Partner
Users are limited to the Server Block.
The WAN range 198.51.100.0/24
