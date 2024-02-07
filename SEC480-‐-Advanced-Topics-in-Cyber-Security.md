## Week 1 | Bare Metal 1 - ESXi Setup
!!! _This tech journal has been reused from SYS350, not all IPs are going to be exactly configured to this week in SEC480_
1. Plug a ESXi installer USB  
2. Login and then use F11 to access the boot menu
3. Once installed, navigate to "Configure Management Network" and set up "IPv4 Configuration"  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6e9c2169-127e-41cd-9f6d-64877176d4cf)  
4. Navigate to "DNS Configuration"  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a8f0fb56-e0c2-4259-8107-ec5153f6f84f)  
5. Once a static IPv4 is set, you can access the box via vSphere  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d2e0a0d1-d5b9-4ac9-941e-239a50d9055c)
6. Create a folder to store ISOs within a datashare by right clicking on the datashare, click "browse", then "create directory"  
7. Upload ISOs by using the "upload" button and adding the ISO to the directory  
8. Add virtual switch and associated port group  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/50cfb5fb-2f36-4820-9d6a-2dbc1fdc42be)  
9. Install pfSense VM and assign interfaces  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/74b54a77-5612-422d-9d08-33a777e0e999)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5f56087c-583f-4506-8f06-235cc326afa2)  
10. Install xubuntu-wan VM and configure network  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/bce27f23-6250-45d9-9790-0e912ca7a50c)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/59a1b6eb-e10d-4026-b52b-0b0ce65e487b)  
11. Complete pfSense web based setup wizard  
`Hostname: fw`  
`Domain: cole.local`  
`Primary DNS: 192.168.4.4`  
`Secondary DNS: 192.168.4.5`  
`Upstream Gateway: 192.168.7.250`  
`Uncheck "Block RFC1918 Private Networks"`  
`Add secure admin password`  
## Week 2 - AD
Installing ADDS using the following command:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/fb0c2320-513b-4de9-9c0b-f8473eba4aea)  
Create a domain:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/59320d9e-743a-4fb3-9f82-a6bc2d039ca0)  
DNS should already be installed, but if not use:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/be1fb546-f533-4e3d-b397-2d3a6dc5d949)  
Add a primary zone:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6f21f827-7eaa-40a8-af56-f2bd820a43ab)  
Create A and PTR records:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/be333ef3-da42-4a1f-84c1-a3e69d52c352)  
Enable Remote Desktop:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/63b028c9-e38f-4888-9d75-9803a2dc970a)  
Install the DHCP server:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a3b03898-3c77-4353-82d8-d32797397d49)  
Use netsh to add security groups:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/22d6b878-c708-4136-b47c-51c19492fa19)  
Add an IPv4 DHCP scope:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/cad2d674-4445-4f0c-83ef-d997dbfbcd42)  
Use the following script to create a domain admin:  
```
$pass= ConvertTo-SecureString –AsPlainText -Force -String [ENTER PASSWORD HERE]
New-ADUser -Name "[USERNAME]" -Description "[DESCRIPTION]" -Enabled $true -AccountPassword $pass
Add-ADGroupMember -Identity "Domain Admins" -Member [USERNAME]
```  
Confirm that the user was added to the Domain Admins group: `Get-ADGroupMember "Domain Admins"`  
  
Add the DHCP server to the Domain Controller:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e8d670f6-a0c0-4a05-8e2f-42aebd383f6d)  

Then restart the dhcp service once all the configurations are complete: `Restart-Service dhcpserver`  
Install Remmina: `sudo snap install remmina`  










