## Lab 1-1 - Network Connectivity Testing
In this lab, I used command prompt to analyze network connectivity using simple commands. I did not run into any issues during this lab.
- ipconfig & ipconfig /all - Displays local network information.
- ping - Used to ping an address. This command displays the address you are pinging, how much data is in each packet, and then each of the 4 replies from the address. It will also display the statistics from the ping.
- tracert - Used to display the path between two addresses, and measure any delays along the way. This command displays the number of hops between you and the address you are routing, and it displays the address of each hop.
- nslookup - Used to query the DNS. This command displays the server for the web address you are looking up and the IP address of the web address.
For each of the commands above, you type in the command followed by a space, and then your chosen web address, or IP address.
To open a command prompt on windows, click the search bar (or press the Windows key) and type in CMD. 
## Lab 2-1 - Intro to Packet Tracer and Deploying/Pinging Devices
In this lab, I used Cisco Packet Tracer to deploy network devices and cable the devices together. Luckily, I did not run into any issues with this lab and it went very smoothly.
- To deploy a network device select it from the "Device-Type Selection Box" and drag it out into the workspace.
- To connect devices within the workspace you must start by selecting "Connections". From there, select the cable/connection of choice, and click on the device in the workspace you want to connect. Once clicked, you must select the interface, and then finally select the second device that you want the first to be connected to and select an interface for that device.
- To access the command prompt from a Packet Tracer PC, start by clicking on the PC, then select "Desktop", and then click on "Command Prompt".
## Lab 2-2 - Observing LAN Activity
In this lab, I used Wireshark to observe the network traffic, and analyze packets. In the beginning, I had trouble finding the MAC address of the source and destination. But upon further investigation, I was able to find everything that I needed.
- To find the Ethernet interface I started the lab by opening a command prompt and using the command "ipconfig /all". This command gives all the network information associated with my machine.
- Once in Wireshark, to quickly find the packets that I was looking for, I up "ICMP" in the filter bar. This told Wireshark to only display ICMP packets.
- Within the network packets I found the MAC address by looking within the layers. In the "Ethernet II" layer I found "Source" and "Destination".
## Lab 3-1 - ARP Observation
In this lab, I observed Address Resolution Protocol (ARP) operations and learned about how MAC and IP Addresses interoperate. This lab was very straight forward, and it was very interesting to see the data packets that I was creating show up in the feed on Wireshark. During this lab I only ran into one issue, the first time I tried to use Wireshark I did not see any ARP packets. But after clearing my arpcache and restarting Wireshark, my issue was fixed.
- To open an Admin Command Prompt, hit the Windows key and type "CMD", from there right-click on the Command Prompt application, and select "Run as Administrator".
- Once running an Admin Command Prompt to clear the ARP cache, use the command "netsh interface IP delete arpcache".
- In Wireshark to filter the packets to only see what you want, use the filter box and type "arp".
## Lab 3-2 - Observing ARP in Packet Tracer
In this lab, I used Cisco Packet Tracer to simulate a small network of 4 computers and 1 switch. This lab was very straight forward and I did not run into any issues.
- To assign IP addresses and subnet masks to PCs in Packet Tracer, click on the "PC", click "Config", then select the interface (in this case it was "FastEthernet0"). From here you can fill in the box of choice (either IPv4 or IPv6) to assign the IP to the PC.
- To get into the root CLI prompt you must click on the switch, then click "CLI". At this point click in the space underneath the text in the CLI, and press enter. To be in root (admin mode) you want the interface to say Switch#. If it says Switch>, then type "enable" to enter admin mode. If it says Switch(config)#, type "exit" to get back to basic mode.
- Once in the CLI to view the MAC address table, use the command "show mac-address-table"
## Lab 4-1 - Simple Routing (Packet Tracer)
In this lab, I used Cisco Packet Tracer to configure and observe a simple routed network. I did not have any issues during this lab, and I was able to understand what I was doing, and how it was working.
- To set the gateway address on a workstation in Packet Tracer you start by clicking on the workstation, then click "Config", then select "Settings" in the left-hand menu, then fill out the box titled "Gateway".
- To set the IP and subnet mask on different interfaces of a multilayer switch start by clicking on the switch, then click "Config", and click the interface you want in the left-hand menu, there will be a platter titled "IP Configuration" with a box for "IP Address" and "Subnet Mask" to fill out.
- To enter simulation mode in Packet Tracer click the box in the bottom right-hand corner titled "Simulation".
- To set what types of packets you want to see in simulation mode click "Show All/None", then click "Edit Filters", from here you can select the filters you want.
## Lab 5-1 - IP/Subnet Mask Exercises
In this lab, I completed a quiz in Canvas that asked me all about subnetting. I ran into a major issue during this lab, on my first submission of the lab I did not use all 8 digits required for subnetting. I answered with binary, but I didn't but zeros in front when the binary number wasn't 8 digits long.
- To convert a single octet within an IP address to binary remember that each digit in binary is represented by 2^0 increasing by 1 reading right to left. So the first digit on the right-hand side represents 2^0, the digit to the left represents 2^1, and so on. If there is a 1 in that digit's place then you add 2^x, if there is a 0 then you move on to the next digit. Remember to add zeros to the left of the final digit to add up to 8 digits, if the final number already has 8 digits then do nothing.
- To find the network ID and host ID you must look at the subnet mask, and then an IP address on that network. For example if the subnet mask is 255.255.255.0 and the IP address is 192.168.16.9 then you can see that the network ID will be the XXX.XXX.XXX, in this case, 192.168.16, and the host ID will be X, or in this case, 9. 
- To create a new subnet ID for a network you can borrow a bit and create a second subnet ID.
## Lab 5-2 - Subnetting Charts
In this lab, I practiced subnetting a network. I ran into some trouble on my first attempt with this lab because I used a /26 style of subnetting. But I was happy to see that I was able to do everything correctly even though I used the wrong type of subnetting.
- To subnet a network you must first decide how many subnets you want. Once this is established, you must set up broadcast addresses, and subnet addresses. Once you have the subnets you can identify the host address range for each subnet.
-  The broadcast address for a subnet is always the highest IP on that subnet. This means it is one IP higher than the highest useable host address, and it is one below the subnet address for the next subnet.
- The range of usable IP addresses is simple, it starts at one above the subnet address, and ends at one below the broadcast address.
## Lab 6-1 - Simple Subnet Design
In this lab, I practiced creating equally sized subnets on a /24 network. This lab was satisfying and helped me to better understand subnetting.
- To support _X_ equal-sized subnets, you need _X_/2 bits. For example, if you want to subnet a network into 4 equal-sized subnets, you neet two bits in your subnet ID.
## Lab 6-2 - Subnetting in Packet Tracer
In this lab, I used Packet Tracer to build, and subnet a virtual network. I liked this lab a lot because I learn best by doing, and using Packet Tracer allows me to better visualize how subnetting works. 
- Everything about this lab was very straightforward, except I ran into one major goof. I set everything up properly but I could not ping the default gateway or computers on different subnets. I triple-checked but found no mistakes. Turns out that I forgot to turn on the port within the router configuration. Good mistake to make, because now I will never forget to check if the ports are turned on.
## Lab 7-1 - Tracing Routes
In this lab, I used the Windows command prompt to ping IP addresses, and use the tracert command to trace the route to the IP address. I did not run into any issues during this lab.
## Lab 9-1 - Packet Tracer: Static Routing
In this lab, I used Packet Tracer to connect multiple routers on a network statically. I learned why static routes are inefficient to set up, and how they work once they are established.
- To enter "config mode" on a router in Packet Tracer, click on the router, then go to "CLI". Once in the CLI, type "enable", and then "config terminal".
- To enter a static route through the command-line interface, you use the command "ip route". Start by typing in "ip route", then follow that with the IP route for the destination, followed by a space. Then type in the subnet mask for that destination IP, followed by a space. Lastly, type in the ip address of the next hop.
## Lab 9-2 - Packet Tracer: Static Routing II
In this lab, I used Packet Tracer to configure two routers, and multiple subnets using static routes. I ran into an issue during this lab where I could not ping across subnets. I realized that my mistake was because I forgot to configure the default gateways for all of the PCs.
- When a router receives a packet it looks to the routing table to find the next place to send the packet. If the router can find the destination in the routing table it will forward that packet to the destination. If the router cannot find the destination in the routing table it will fail to deliver the packet.
## Lab 10-1 - Packet Tracer RIP
In this lab, I used Packet Tracer to understand how RIP works. I reviewed basic router and switch configuration and configured RIPv2 on the router.
- To enable RIPv2 on a router you must first be in the CLI and in config mode, from there type "router rip", then type "version 2".
- A RIP-enabled router should advertise any networks that it wants to be able to receive traffic from. 
- To advertise a network, use the command "network" followed by the IP address of the network you want. Example: "network 192.168.30.42"
- To view the PDU details of a packet in simulation mode, start by entering simulation mode, from here click "show all/none", then click "edit filters" and chose RIP. At this point when you fast forward the simulation you will see all the RIP packets moving throughout the network. To see the details click on a packet in the "event list" box and then click "info", lastly, click "Inbound PDU Details".
## Lab 10-2 - RIP Routing Packet Tracer
In this lab, I used Packet Tracer to configure two routers and multiple subnets using RIP.
- To view the routes in a router's routing table enter the CLI. From here it is very simple, make sure you are not in config mode, then use the command "show IP route".
## Lab 11-1 - VLANs in Packet Tracer Part 1
In this lab, I configured simple routing of VLANs in Packet Tracer.
- To configure a VLAN on a switch, click the switch you want to configure. Next, click the "Config/VLAN Database" tab. From there you can enter the number and name you want for the VLAN.
- To configure an access port for a switch, click "access" in the drop-down menu when configuring the VLAN.
- To configure a trunk port for a switch, click "trunk" in the drop-down menu when configuring the VLAN.
## Lab 11-2 - VLANs in Packet Tracer Part 2
In this lab, I demonstrated my understanding of VLAN uses and limitations, and configurations of simple routing between VLANs.
- A router is required for devices on different VLANs to ping eachother.
