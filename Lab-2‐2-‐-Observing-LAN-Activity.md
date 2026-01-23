What is the MAC address of your workstation's NIC? - 1c:69:7a:a6:48:d9
What is the MAC address of the Default Gateway Router interface (NIC)? - 0c:59:9c:f7:de:30

Compare the source/destination MAC address with the MAC addresses captured above.  Are they the same or different? Discuss why they are the same or different. - The MAC address 1c:69:7a:a6:48:d9 which is that of the workstation's NIC is the same both times just swapped around as the destination or source MAC address depending upon if the packets a request or reply packet. The other MAC address changes because wireshark is capturing the immediate receiver of these packets until it arrives at its destination. 

What is a MAC address and what are its components? - A MAC address is a 48-bit identifier assigned permanently to a NIC. ITs how devices can be distinguished individually on a network. 

How to get a MAC address. - The manufacturer assigns a device a MAC address

What is Wireshark and how to use it. - Wireshark is a network protocol analyzer that is used network capture traffic. You can capture different types of packets depending on how you set it up.

How to find a protocol in Whireshark. - you can filter out packets by typing the protocol in the top search bar. 
