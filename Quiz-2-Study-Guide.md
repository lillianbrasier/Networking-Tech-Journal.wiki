Routing

* Broadcast Domains and the Need for Routing
  * Broadcast Domains: The area in which a single broadcast message reaches. Usually devices connected to the same switch or VLAN. 
  * The need for routing: Divides large computer segments into smaller segments. Routers block broadcast traffic to help improve security and prevent the network from slowing down. 


* Difference between switching and routing tables
  * Switching tables: Operates at Layer 2 and is used to map MAC addresses to physical ports within a LAN.
  * Routing tables: Operates at Layer 3 and is used to determine the best path to send data packets between different networks, using IP addresses. Lists associated metrics (distances) with some routes. 

* Contents of a routing table
  * Destination Network Addresses: Where packet is going.
  * Next Hop/Gateway: The next router's IP address the packet gets forwarded too. 
  * Interface: The outgoing interface used to send the packet. (eth0)
  * Metric/Cost: The value assigned to each route to indicate a preferred path. Lower values are higher priority. 
  * Routing protocols: OSPF, EIGRP, BGP, RIP

* Static vs Dynamic Routing
  * Static: Manually configured.
  * Dynamic: Learn and update routes automatically
  

General config steps for static routing (do not need to memorize commands)

Benefits of Dynamic Routing

Routing Protocols as a Protocol

IGP vs EGP

Distance Vector vs. Link State

RIPv2 general description of how it works

RIPv2 general description of how to configure

VLANs

Definition of VLAN

Benefits of VLANs

VLANs and layer 3

Access vs Trunk Ports

Wireless Networking

Benefits of Wireless Networks

802.11 Wireless Standards

Access Point

SSID

WI-FI Channels

WI-FI Security (WPA2)