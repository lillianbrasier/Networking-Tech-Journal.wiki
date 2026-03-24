For this lab I got experience configuring routers with OSPF. I had to use the CLI to configure OSPF. I had to specify the area and in this case I used area 0. After I configured each router I looked through the routing tables. I could see the different paths and how costly they are for each router to get to a network. I never had any issues with this lab. Here are some relevant commands:

* router ospf 1
* network 192.168.30.0 0.0.0.255 area 0
* network 10.10.20.0 0.0.0.255 area 0


* show ip ospf neighbor
* show ip route ospf
* show ip ospf 1

