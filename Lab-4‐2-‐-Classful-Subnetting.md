For this lab I subnetted a network in packet tracer. I has to connect 6 pc's to 3 separate switches and routers. I learned how to configure IP addresses and I configured the devices to have addresses within their own portion of the network. For example the pc's connected to the router 192.168.1.32/27 has the ip addresses of 192.168.1.33 and 192.168.1.62. I didn't run into any issues for this lab.

Some configurations to remember for the terminal:
Router>enable
Router# 
Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface GigabitEthernet0/0/0
Router(config-if)#no shutdown
Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0/0, changed state to up

Router>enable
Router#
Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface Serial0/1/0
Router(config-if)#clock rate 64000
Router(config-if)#ip address 192.168.1.129 255.255.255.224
Router(config-if)#ip address 192.168.1.129 255.255.255.224
Router(config-if)#no shutdown
Router(config-if)#
Router(config-if)#exit
Router(config)#router rip
Router(config-router)#network 192.168.1.0
Router(config-router)#
Router(config-router)#
Router(config-router)#end
Router#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#interface Serial0/1/1
Router(config-if)#
%SYS-5-CONFIG_I: Configured from console by console

Router(config-if)#exit
Router(config)#interface Serial0/1/0
Router(config-if)#
%LINK-5-CHANGED: Interface Serial0/1/0, changed state to up

