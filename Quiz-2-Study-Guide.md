# Routing

* Broadcast Domains and the Need for Routing
  * Broadcast Domains: The area in which a single broadcast message reaches. Usually devices connected to the same switch or VLAN. 
  * The need for routing: Divides large computer segments into smaller segments. Routers block broadcast traffic to help improve security and prevent the network from slowing down. 


* Difference between switching and routing tables
  * Switching tables: Operates at Layer 2 and is used to map MAC addresses to physical ports within a LAN.
  * Routing tables: Operates at Layer 3 and is used to determine the best path to send data packets between different networks, using IP addresses. Lists associated metrics (distances) with some routes. 

* Contents of a routing table
  *  Subnet Mask: The subnet mask for that network – so it knows how many bits are in the Net ID
  * Next Hop: IP address of a neighboring router it can send the packet it to to reach the network
  *  Interface: Which of the routers own physical interfaces it can send the packet out of to reach the Next Hop (eth0)
  * Metric/Cost: The value assigned to each route to indicate a preferred path. Lower values are higher priority. 
  * Routing protocols: OSPF, EIGRP, BGP, RIP

* Static vs Dynamic Routing
  * Static: Manually configured.
  * Dynamic: Learn and update routes automatically

* General config steps for static routing (do not need to memorize commands)
  * ip route 192.168.30.0 (network your trying to route to) 255.255.255.0 (subnet of network your trying to route to) 10.10.20.2 (Next hop)

* Benefits of Dynamic Routing
  * Adaptability: Automatically adapts to changes whereas static routing needs new manual ip routes on all routers.
  * Configuration: Easier to set up and maintain.

* Routing Protocols as a Protocol
  * Routing protocols: A set of rules routers use to exchange information and dynamically choose the best paths to transmit data. 

* IGP vs EGP
  * Interior Gateway Protocols (IGP): A networking protocol used to refer to the process running on routers inside an organization’s network.
    * (OSPF, EIGRP, RIP)
  * Exterior Gateway Protocol (EGP): A routing protocol used to refer to the process running between routers bordering directly connected ISP networks.
    * BGP (Border Gateway Protocol)

* Distance Vector vs. Link State
  * Distance Vector: A protocol used for routers to determine the best path for packets based on distance (how many hops away) and vector (which direction/next hop router to take). Routers will share there routing tables with only their direct neighbors periodically. 
  * Link State: A routing method where routers will act as a mapmaker, building a complete map of a networks topology. Instead of just asking for directions from neighbors, every router shares its local connection status (links) with all others. 

* RIPv2 general description of how it works
  * RIPv2: A routing protocol used to determine the best network path for packets based on hop count (maximum 15). 


* RIPv2 general description of how to configure
  * enable
  * configure terminal
  * router rip
  * version 2
  * network (network address)

# VLANs

* Definition of VLAN
  * VLAN: Operates at Layer 2. A VLAN is the segmentation of a physical network where devices are grouped into distinct broadcast domains. 

* Benefits of VLANs
  * Security: Only devices connected to a single VLAN can communicate with each other

* VLANs and layer 3
  * Switch: A single interface on a switch acts as a default gateway for a specific VLAN, enabling IP routing between VLANs.

* Access vs Trunk Ports
  * Access Ports: Connects end devices (PC, Laptop, Printer) to a single VLAN.
  * Trunk Ports: Connects switches and or routers to carry traffic for VLANs.

# Wireless Networking

* Benefits of Wireless Networks
  * Mobility: Users can move more freely without physical connections
  * Flexibility: Businesses can expand their offices without worrying about cables.
  * Cost: Reduced infrastructure costs

* 802.11 Wireless Standards

<img width="916" height="243" alt="image" src="https://github.com/user-attachments/assets/40244a8e-7426-4133-a5dc-ffe773a37333" />

<img width="912" height="511" alt="image" src="https://github.com/user-attachments/assets/b84a1d64-32db-4b3d-a999-ca69579dc994" />

* Access Point (transceiver)
  * A networking device that acts as a bridge between a wired and wireless network, creating a wireless local area network (WLAN).

* SSID (Service Set Identifier)
  * The unique name of a Wi-Fi network that is used to connect devices to the correct wireless access point.

* WI-FI Channels
  * sub-bands within the 2.4 GHz, 5 GHz, or 6 GHz frequencies that routers use to transmit data. (1, 6, 11 for 2.4 GHz)

* WI-FI Security (WPA2)
  * A security protocol for wireless networks that mandates Advanced Encryption Standard (AES) encryption. Securely confirms the client and Access Point (AP) hold the correct key without sending the password itself.
