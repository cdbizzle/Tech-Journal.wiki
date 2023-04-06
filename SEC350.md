## Exporting VyOS Configs
1. Save [this](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC350-Rolling-Config/config-command.sh) file as config-command.sh  
2. Run: `sudo chmod +x config-command.sh`
3. Run: `./config-command.sh`

## VyOS Article
### Updating VyOS
To update VyOS: `add system image https://downloads.vyos.io/rolling/current/amd64/vyos-rolling-latest.iso`.
### Setting a Hostname
1. Start by entering the configuration mode by entering: `configure`.  
2. Enter the command to change the hostname: `set system host-name [HOSTNAME]`.  
3. Commit and save the changes by entering: `commit` followed by `save`.  

### Changing a User Password
1. Start by entering the configuration mode by entering: `configure`.  
2. Change password: `set system login user [USER] authentication plaintext-password [PASSWORD]`  
3. Commit and save the changes by entering: `commit` followed by `save`.  
  
*Reminder! To exit configuration mode enter:* `exit`.
### Interface Configurations
To show all interfaces and their assignments: `show interfaces`.  
Set interface descriptions: From the `configure` mode, `set interfaces ethernet [INTERFACE] description [DESCRIPTION]`.   
Set interface addresses: From the `configure` mode, `set interface ethernet [INTERFACE] address [IP/MASK]`.  
Set a static route: From the `configure` mode, `set protocols static route 0.0.0.0/0 next-hop [GATEWAY]`.  
Set DNS server: From the `configure` mode, `set system name-server [DNS SERVER]`.  
  
### Firewall Rules
Set description: `set nat source rule [NUMBER] description ["DESCRIPTION"]`.  
Set outbound interface: `set nat source rule [NUMBER] outbound-interface [INTERFACE]`.  
Set source address: `set nat source rule [NUMBER] source address [IP/MASK]`.  
Set translation type to masquerade: `set nat source rule [NUMBER] translation address masquerade`.  
Set default rule action to drop: `set firewall rule [NAME2]-to-[NAME1] default-action drop`.  
Set default logging on a firewall: `set firewall rule [NAME2]-to-[NAME1] enable-default-log`.  
Set a rule to accept certain traffic: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] action accept`.  
Set a rule to allow established traffic: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] state established enable`.  
Set a rule description: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] description ["DESCRIPTION"]`.  
Set a rule based on destination address: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] destination address [IP]`.  
Set a rule based on destination port: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] destination port [PORT]`.  
Set a rule based on source address: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] source address [IP]`.  
Set a rule based on source port: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] source port [PORT]`.  
Set a rule protocol: `set firewall rule [NAME2]-to-[NAME1] rule [NUMBER] protocol [PROTOCOL]`.  


### Firewall Zone Creation
From the `configure` mode:  
Create and link firewall zones to interface(s): `set zone-policy zone [NAME] interface [INTERFACE]`.  
Assign firewalls to zones: `set zone-policy zone [NAME1] from [NAME2] firewall name [NAME2]-to-[NAME1]`.


### DNS Forwarding
1. Start by setting a listening address: `set service dns forwarding listen-address [IP]`.  
2. Next, allow an IP/Range: `set service dns forwarding allow-from [IP/MASK]`.  
3. Lastly, set it to the system: `set service dns forwarding system`.  
4. Commit and save the changes by entering: `commit` followed by `save`.  

### Configuring RIP
From the `configure` mode: 
1. Set an interface for RIP: `set protocols rip interface [INTERFACE]`.  
2. Set a network for RIP: `set protocols rip network [IP/MASK]`.  
3. Commit and save the changes by entering: `commit` followed by `save`.  

## Syslog Article
### Configure the Log Machine
1. Install syslog: `sudo yum install rsyslog`.  
2. Allow port 514/udp: `firewall-cmd --permanent --zone=public --add-port=514/udp`.  
3. Allow port 514/tcp: `firewall-cmd --permanent --zone=public --add-port=514/tcp`.  
4. Open and edit rsyslog.conf: `sudo vi /etc/rsyslog.conf`.  
5. Uncomment the following lines:   
![image](https://user-images.githubusercontent.com/71033480/214711114-3720dba9-7b17-4f68-8de9-8588e867f705.png)  
6. Restart the rsyslog service: `sudo systemctl restart rsyslog`.  
7. Enable the rsyslog service: `sudo systemctl enable rsyslog`.  
### Configure the Client Machine
1. Install syslog: `sudo yum install rsyslog`.  
2. Allow port 514/udp: `firewall-cmd --permanent --zone=public --add-port=514/udp`.  
3. Allow port 514/tcp: `firewall-cmd --permanent --zone=public --add-port=514/tcp`.  
4. Create a .conf file in the /etc/rsyslog.d directory: `sudo vi /etc/rsyslog.d/[NAME].conf`.  
5. Edit the file to contain the following: `user.notice @[LOG MACHINE IP]`.  
### Confirm Correct Configuration
On the client machine: `logger -t test [MESSAGE]`.  
On the log machine: `sudo tail -f /var/log/messages`.  
## Lab 2.1 - Standardizing on Timezone
Enhancing rsyslog logs by displaying timestamp information.  
### Ubuntu
1. Open and edit /etc/rsyslog.conf: `sudo vim /etc/rsyslog.conf`.  
2. Comment out the following line:  
![image](https://user-images.githubusercontent.com/71033480/214891185-596eb1fa-2b41-45f2-b511-329e04f07aad.png)  
3. Restart rsyslog: `sudo systemctl restart rsyslog`.  
### Rocky
1. Open and edit /etc/rsyslog.conf: `sudo vim /etc/rsyslog.conf`.  
2. Comment out the following line:  
![image](https://user-images.githubusercontent.com/71033480/214891458-70cb09f9-b914-4428-ad26-535c18cb7bc4.png)
3. Restart rsyslog: `sudo systemctl restart rsyslog`.  
### Confirm Correct Configuration
1. Send a test log: `logger -t test [MESSAGE]`.  
2. Search for that log: `sudo cat /var/log/messages | grep [MESSAGE]`.  
3. Review log to confirm the changed time stamp format.  
## Lab 2.2 - Syslog Organization on Log01
### Changing a User Password
Documentation [here](https://github.com/cdbizzle/Tech-Journal/wiki/SEC350#changing-a-user-password)  
### Log authpriv Messages on Linux Systems
1. On log machine, open and edit /etc/rsyslog.conf: `sudo vim /etc/rsyslog.conf`.  
2. Comment out the following line:  
![image](https://user-images.githubusercontent.com/71033480/216192372-d8789ba3-ce4f-4aa8-947c-c24f5c0683b2.png)  
3. Add a [custom config file](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) to /etc/rsyslog.d/[FILENAME].conf  
4. On client machine, open and edit /etc/rsyslog.d/sec350.conf: `sudo vim /etc/rsyslog.d/sec350.conf`.
5. Add the following line: `authpriv.* @[LOG MACHINE IP]`  
![image](https://user-images.githubusercontent.com/71033480/216193599-6205bfeb-badb-4929-81c4-405298f01650.png)  
6. Restart the rsyslog service: `sudo systemctl restart rsyslog`. 
### Forwarding Authentication Events from Vyos to a Remote syslog Server
1. From the `configure` mode, `set system syslog host [LOG MACHINE IP] facility authpriv level info`.  
2. Commit and save the changes by entering: `commit` followed by `save`.  
## Wazuh
Before installation, clear out old rsyslog configs.  
On fw01: `delete system syslog host`.  
On web01: delete the drop-in file from `/etc/rsyslog.d`. 
### Wazuh Server Installation 
1. Install Wazuh on Wazuh server: `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`. 
2. Wait until admin credentials are given.
3. Wazuh web page will now be accessible at: `https://[IP OF WAZUH SERVER]`.  
### Agent Installation
1. Navigate to the "Agents" page on Wazuh web page.  
2. Click "Deploy new agent", follow steps.  
3. Run commands on box that you are deploying the agent on.  
4. Enable and start the agent:  
   `sudo systemctl daemon-reload`  
   `sudo systemctl enable wazuh agent`  
   `sudo systemctl start wazuh-agent`  
5. Refresh Wazuh agents page.  
### Agent Files
Wazuh agent files are located at: `/var/ossec/`.  
## Lab 6.1 - Port Forwarding and Jump Boxes
### Netplan Configuration
![image](https://user-images.githubusercontent.com/71033480/221009015-342bbf61-c6dd-455d-a6c9-ec189a04ccc0.png)  
### Port Forwarding and Firewall Adjustments for VyoS
Change SSH Listening Address:  
1. Add new address: `set service ssh listen-address 172.16.150.2`  
2. Delete old address: `del service ssh listen-address 0.0.0.0`  

Set up a new NAT destination rule for web01:  
```
set nat destination rule 10 description HTTP to WEB01
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
set nat destination rule 10 protocol tcp
```
Set up a new NAT destination rule for WAN to Jump:  
```
set nat destination rule 20 description WAN to JUMP
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
set nat destination rule 20 protocol tcp
```
Make edits to the WAN-to-DMZ firewall:  
```
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 description SSH from WAN to DMZ
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 20 destination port 22
set firewall name WAN-to-DMZ rule 20 protocol tcp
```
### Creation of Password-less User
1. Add the new user: `adduser [NAME]`  
2. DON'T GIVE THE USER A PASSWORD WHEN PROMPTED  
### Key Based SSH to the Jump Box
1. On rw01 from home directory: `mkdir keys`  
2. From inside new "keys" dir: `ssh-keygen -C ["COMMENT"]`  
3. On jump from home directory: `mkdir .ssh`  
4. Using Chrome Remote Desktop, copy the contents of the rw01 public key to clipboard  
5. On the jump box, create a new file in the ".ssh" directory called "authorized_keys"  
6. Paste the contents of the rw01 public-key to this "authorized_keys" file  
*ssh-copy-id directly to the jump box will not work in this circumstance due to firewall rules*  
7. Test password-less login from rw01 to jump: `ssh -i keys/[PRIVATE-KEY] [PASSWORD-LESS USER]@[IP]`  
### Agent Installation on Jump
Due to the fact that the jump box does not have connection to the internet, we cannot download the agent installation package from itself.  
1. On mgmt01: `curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb`  
2. Now run: `scp wazuh-agent-4.3.10.deb [USER]@172.16.50.4:`  
3. From jump: `sudo WAZUH_MANAGER='[172.16.200.10]' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.10.deb`  
4. Reload daemon: `sudo systemctl daemon-reload`  
5. Enable wazuh service: `sudo systemctl enable wazuh-agent`  
6. Start wazuh service: `sudo systemctl start wazuh-agent`  
## Passwordless SSH using Windows 10
Within an elevated Powershell window:  
1. Install OpenSSH Client: `Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0`  
2. Install OpenSSH Server: `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`  
3. Set default shell to Powershell: `New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`  
4. Create keypair: `ssh-keygen`  
## Lab 10.1 | Windows Logging
For this lab I had to make changes to my firewall and DHCP server to allow Active Directory services to function properly. More specifically, ports needed to be opened to allow a domain join from wks01.  
### Firewall Rules to Allow Active Directory Services to Function
1. Add ports to a port-group: `set firewall group port-group [GROUP NAME] port [PORT NUMBER]`  
This screenshot shows the ports necessary. I had to create two groups, one for TCP and one for UDP and apply them later to different rules.  
![image](https://user-images.githubusercontent.com/71033480/230440499-579b9824-6aa9-4670-8853-9c830f4ae934.png)  
2. Apply port-group to rule: `set firewall name [FIREWALL NAME] rule [RULE NUMBER] destination group port-group [GROUP NAME]`  
Make sure to create two rules, on for TCP and the other for UDP!  
![image](https://user-images.githubusercontent.com/71033480/230441116-a8ed1c81-3957-4c4a-a5b2-75a355ff73f4.png)
### DHCP Changes
1. Open and edit dhcpd.conf, change `domain_name_servers` to the IP of the domain controller.  
2. Add a `domain_name`  
After those steps, dhcpd.conf should look like this:  
![image](https://user-images.githubusercontent.com/71033480/230441719-63947e22-051c-4885-b070-9d43c2519cc1.png)  
At this point, there should be no issues joining the domain from wks01  
### Issues I Ran Into
There is no browser on the mgmt02 Windows Server. This meant I had to type the wazuh agent installation command by hand. In the future it would be worth it to look into installing Chrome to avoid this.
