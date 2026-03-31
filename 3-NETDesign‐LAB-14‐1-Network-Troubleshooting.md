# Challenge 1

**Screenshot of successful ping between Foster Laptop and Skiff Laptop**

<img width="482" height="251" alt="image" src="https://github.com/user-attachments/assets/3f57103f-276a-4096-8333-816f90e268b8" />


**Troubleshooting steps for challenge 1:**
* Step 1: I checked the IP Configuration 

<img width="1020" height="425" alt="image" src="https://github.com/user-attachments/assets/d5af56f0-fc56-4115-b149-beeea4bd65e4" />

**Description of any issues I encountered for challenge 1:**
* The only issue was that the skiff laptop had no default gateway. 

**Mistakes I made for challenge 1:**
* None.

**whether another approach would have been better and/or did you combine methods for challenge 1:**
* I used the spot-the-differences approach to see that the default gateway for the skiff laptop had not been configured so the router dropped its packets. Overall, challenge 1 was easy because I figured the issue was either an IP or router misconfiguration. If this had been a real world scenario there might have been hardware issues which I didn't have to account for. 

# Challenge 2

**Screenshot of successful ping between Foster Laptop and Skiff Laptop**

<img width="482" height="251" alt="image" src="https://github.com/user-attachments/assets/3f57103f-276a-4096-8333-816f90e268b8" />


**Troubleshooting steps for challenge 2:**
* Step 1: I checked the configuration on F0/1 and noticed it hadn't been configured or turned on. 
* Step 2: I configured it and turned it on.

<img width="1030" height="385" alt="image" src="https://github.com/user-attachments/assets/d0970dbc-5bd4-4a2c-939e-0714d69ead9e" />

**Description of any issues I encountered for challenge 2:**
* The only issue was that F0/1 hadn't been turned on or configured for the Skiff LAN.

**Mistakes I made for challenge 2:**
* None.

**whether another approach would have been better and/or did you combine methods for challenge 2:**
* I used the spot-the-differences approach to see the F0/1 for the router had not been configured when comparing it to Fa0/0. overall, challenge 2 was easy enough because packet tracer shows you red triangles when wires can't send information between devices. I didn't need to think to difficultly here as I immediately knew it was an issue with the router. 

# Challenge 3

**Screenshot of successful ping between the 10.10.10.0/24 and 20.20.20.0/24 network PC's**

<img width="663" height="972" alt="image" src="https://github.com/user-attachments/assets/103aeb7a-265b-43e4-b24b-05bfb598c800" />

**Troubleshooting steps for challenge 3:**
* Step 1: I disconnected the switches from the router ports and realized they had been incorrectly swapped
* Step 2: I swapped them back and everything worked.

**Description of any issues I encountered for challenge 3:**
* The only issue was that the switches were connected to the wrong router ports. (Fa0/0 was connected to 20.20.20.1 LAN and not Fa0/1) (Fa0/1 was connected to 10.10.10.1 LAN and not Fa0/0).

**Mistakes I made for challenge 3:**
* None.

**whether another approach would have been better and/or did you combine methods for challenge 2:**
* I used the Bottom-Up Approach which lead me to see the switches were connected to the wrong router ports. I went with this method only because I figured it wouldn't be a IP configuration or router configuration issue as the last challenged incorporated those. I could have used the divide-and-conquer approach as that would have eventually lead me to hardware issues and incorrect connect ports. 


# Challenge 4

**Screenshot of successful ping between PC1 and PC2**

<img width="593" height="407" alt="image" src="https://github.com/user-attachments/assets/32d55ca7-7bee-4a1b-9de4-672f62a8b1cc" />

**Troubleshooting steps for challenge 4:**
* Step 1: I pinged each device with every other device, starting with the routers
* Step 2: I notice the pings would fail with when Router3 or the 192.168.10.192 LAN tried to ping Router1 or the 192.168.10.0 LAN.
* Step 3: I statically routed both routers to the other LAN. Success! 

Router1

<img width="583" height="97" alt="image" src="https://github.com/user-attachments/assets/5f40a878-e9b1-40cd-b283-c1aa4d3eba57" />


Router3

<img width="612" height="65" alt="image" src="https://github.com/user-attachments/assets/f12e0eb7-6bc5-4848-80a9-5354017fb978" />


**Description of any issues I encountered for challenge 4:**
* I had no issues aside from a few syntax errors while trying to static route. 

**Mistakes I made for challenge 4:**
* None. I never made any incorrect static routes.

**whether another approach would have been better and/or did you combine methods for challenge 4:**
* For this challenge I used the The follow-the-path approach. I pinged each device together and by doing this I followed the path and figured out my issue was amongst router1 and router3.

# Challenge 5

**Screenshot of successful ping between Clinic PC 1 and Guest Laptop 2**

<img width="541" height="427" alt="image" src="https://github.com/user-attachments/assets/4cc47289-735c-4b4a-b1d1-339a72870a5b" />

**Troubleshooting steps for challenge 5:**
* Step 1: I checked each device and what interface they were connected to.
* Step 2: I labeled each device with their interface connection to the switch
* Step 3: I made Fa0/15 a switchport access vlan 20 for guest and Fa0/2 switchport access vlan 10 for Clinic

Clinic Fa0/2

<img width="433" height="75" alt="image" src="https://github.com/user-attachments/assets/6831e60e-52b3-49e2-a0c8-ef531e8c4986" />


Guest Fa0/15

<img width="377" height="63" alt="image" src="https://github.com/user-attachments/assets/26031a20-4ddd-43ee-958d-1ec17eccb2ea" />


**Description of any issues I encountered for challenge 5:**
* The switchports for the VLAN needed to be set up so that the devices could communicate. 

**Mistakes I made for challenge 5:**
* None.

**whether another approach would have been better and/or did you combine methods for challenge 5:**
* I used Bottom-Up Approach. The first thing I did was check the interfaces of the switches. I remembered doing the other VLAN lab previously and how important the access ports are when creating a successful VLAN network.  
