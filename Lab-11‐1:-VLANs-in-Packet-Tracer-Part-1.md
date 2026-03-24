For this lab I got to configure 3 VLANs on a network. Each switch needed to be configured. First I went to 'VLAN Database' on the switch and added a VLAN number and name. After, I configured each PC to have IP addresses on the VLAN network. At the end of the lab each PC on its VLAN could communicate with the other PCs on different floors with the same VLAN. PCs on different VLANs could not communicate with the other PCs connected to the same switch. This is because VLANs are a logical form of addressing where isolated broadcast domains are created. In other words VLANs are basically separate networks on the same switch as other separate networks, each with a VLAN. I had no issues with this lab. Here are some relevant commands: 


* Switch(config)#vlan 10
* Switch(config-vlan)# name ENG
* Switch(config-vlan)#vlan 20
* Switch(config-vlan)# name MKT
* Switch(config-vlan)#vlan 30
* Switch(config-vlan)# name ACT

Diagram of network: 

<img width="712" height="392" alt="image" src="https://github.com/user-attachments/assets/d904972f-8b02-4689-98fa-c5722b827418" />
