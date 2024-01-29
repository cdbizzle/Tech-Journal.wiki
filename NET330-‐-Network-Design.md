## Lab 2-1 - Subnet Design
In this lab I configured a network that included multiple subnets, VLANs, routers, and switches.
- Here is a screenshot of the different modes that you can be in for a Cisco network device CLI: 
![image](https://user-images.githubusercontent.com/71033480/189424962-0516e89b-c87b-415f-9272-a781484bc980.png)
- To create a VLAN in the CLI start by typing "enable" to enter the config mode. From there type "vlan _____", fill in the blank with the VLAN number. Next type "name ________", fill in the blank with the name of that VLAN.
- On the switch you can change between access and trunk switchports. To do this, open the config tab and click on the switchport that you want to change. There is a drop down menu that lets you change the switchport type.
- To configure interfaces in ranges use the command "interface range FastEthernet 0/x-y", fill in the x and y with the start and end of the switchport range that you wish to configure all at once.
## Lab 3-3 - DHCP Server in Packet Tracer
In this lab I configured a DHCP server in my Packet Tracer network.
- To create DHCP pools, click on a server in your network. From there click on the "Services' tab, then "DHCP". This page allows you to edit, create, and remove DHCP pools.
- Remember, serverPool is the default pool and it cannot be removed. Use this pool as your management VLAN.
- To assign IP helper addresses open the CLI on the switch that your server is wired to. From the CLI specify the VLAN you wish to configure. For example `interface vlan 1`. From here specify the DHCP address, `ip helper-address x.x.x.x`. Make sure to follow this step for every VLAN that needs to reach the DHCP server.
## Lab 4-1 - Console Access
In this lab I configured a small network to practice accessing the console. To start you must configure switch settings. To configure console access, enter the config mode in the CLI. From there type `line con 0`. From here you can start configuring the settings for the console.
## Lab 4-2 - Small Enterprise
In this lab I configured an enterprise network that included DHCP and DNS servers. The only issue I ran into with this lab was forgetting to run `no shutdown` within the VLAN 1 configurations. This caused all DHCP packets to be dropped at the Data Center Core switch resulting in no IPs for the client devices.
## Lab 8-1 - OSPF
In this lab I configured OSPF on a virtual network. To set up OSPF in the future, follow these steps:  
Start by getting into config mode within the Cisco CLI  
Create OSPF instance: `router ospf 1`  
Add all directly connected networks: `network [IP] [WILDCARD MASK] area 0`  
Repeat steps on all routers participating in OSPF  
## Lab 9-2 - BGP
In this lab I configured BGP on a virtual network. To set up OSPF in the future, follow these steps:  
Start by getting into config mode within the Cisco CLI  
Define router instance: ` router bgp [AS NUMBER FOR ROUTER]`  
Identify neighbors: `neighbor [IP] remote-as [AS OF NEIGHBOR]`  
Advertise networks: `network [IP] mask [SUBNET MASK]`  