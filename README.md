# Multi-Site Network Infrastructure & Security Analysis

This group project involves the design and configuration of a segmented enterprise network spanning two geographical locations (Stockholm and Göteborg). The focus is on secure inter-site routing via a virtual tunnel, VLAN isolation, and network incident response.

##  Network Topology
The network follows a hub-and-spoke model where Stockholm (STH) and Göteborg (GBG) communicate over a public ISP through a secure virtual GRE tunnel.

* **Sites:** Stockholm (STH) and Göteborg (GBG).
* **Inter-site Communication:** Virtual GRE tunnel used for secure traffic between offices.
* **Segmentation:** VLAN-based zoning to control traffic flow and enhance security.


##  IP Planning & Segmentation
The network is divided into the following subnets to ensure isolation between different departments and services:

| Site | VLAN | Segment | Network/Subnet | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **STH** | 10 | Office | `10.0.1.0/26` | `10.0.1.1` |
| **STH** | 20 | Guest | `10.0.1.64/26` | `10.0.1.65` |
| **STH** | 99 | Admin | `10.0.1.128/26` | `10.0.1.129` |
| **GBG** | 10 | Office | `172.16.2.0/26` | `172.16.2.1` |
| **GBG** | 20 | Guest | `172.16.2.64/26` | `172.16.2.65` |
| **GBG** | 99 | Admin | `172.16.2.128/26` | `172.16.2.129` |
| **Tunnel**| - | P2P | `192.168.255.0/30` | - |

##  Configuration & Key Features
* **Layer 3 Routing:** Router-on-a-stick configuration using subinterfaces for inter-VLAN routing.
* **Network Services:** Integrated DHCP servers for automated IP addressing within each VLAN segment.
* **Inter-site Routing:** Static routing implemented to direct traffic between sites through the virtual tunnel.
* **Management:** Secure SSH access configured for all network devices.

##  Challenges & Technical Implementation
This section outlines the primary technical hurdles encountered during the project and how they were resolved:

* **GRE Tunnel Configuration:** Establishing the virtual tunnel required precise matching of tunnel source and destination IPs across the ISP. Troubleshooting involved verifying that the physical interfaces were up (Layer 1) and that routing tables contained the necessary static "S" routes to reach the tunnel endpoints.
* **Extended ACLs:** Implementing Access Control Lists was a key challenge to ensure that only authorized traffic could pass between specific VLANs and across the tunnel. This required a deep understanding of traffic direction (Inbound vs. Outbound) and port-level security.
 

##  Getting Started
1. Download the `.pkt` file from this repository.
2. Open the file in **Cisco Packet Tracer**.
3. Use the CLI to explore the configuration (e.g., `show ip route` or `show running-config`).
4. Verify the implementation by pinging between endpoints in Stockholm and Göteborg.
