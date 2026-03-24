For this lab I configured my router to be able to allow VLANs to ping each other. First I had to turn a gigabit port to trunk mode. After, I added each VLAN to the router like I did for the switches in the previous lab. Here are some relevant commands:

* interface FastEthernet0/0.10
* encapsulation dot1Q 10  native
* ip address 192.168.10.1 255.255.255.0
* config t
* interface FastEthernet0/0.10
* no encapsulation dot1Q 10 native
* encapsulation dot1Q 10
* ip address 192.168.10.1 255.255.255.0

