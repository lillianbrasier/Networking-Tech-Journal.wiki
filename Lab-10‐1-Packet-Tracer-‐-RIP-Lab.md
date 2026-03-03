For this lab I got to practice using the RIP protocol for dynamic routing. I was able to configure each routers to broadcast their routing tables without much issue. After I got to experience the simulation mode and see how the RIP packets were forwarded. I also got to take a look at the packets themselves and needed to describe the different sections inside the RIP packets. I didn't run into any issues for this lab.

The RIP configuration:
* router rip
* version 2
* network xxx.xxx.xxx.xxx (should be the network the router your configuring is **connected** to)

RIP packet: 

* Address family: Tells the receiving router which network layer protocol the corresponding information that follows belongs to. This ensures the proper routing and handling of the information. 
* Route tag: Provides extra information about the route. It is mainly used to differentiate external routes and internal RIP routes. 
* Network address: The destination IP.
* Subnet mask: The number that's sent alongside the IP address to determine the size of the network. 
* Next hop: The ip address of the next router the packet should be forwarded to. 
* Metric: This represents the hop count, but can be other things like packet loss, network delay, bandwidth, and speed of the path. 

IGP is used to refer to the process running on routers inside an organization’s network. Uses RIPv2, OSPF, ISIS.

EGP is used to refer to the process running between routers bordering directly connected ISP networks. Used to convey routing information between Organizations. Uses BGP (Border Gateway Protocol).

<img width="556" height="477" alt="image" src="https://github.com/user-attachments/assets/170fa56a-f21f-4341-92ae-4334b20dab62" />

