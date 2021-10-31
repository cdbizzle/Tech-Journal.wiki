## Lab 1 - Environment Setup
In this lab I set up the basic small enterprise network to serve as a foundation for my labs in the future.
- It is crucial to set up the network adapters properly in the VM settings.
- You must be on an admin account to set up the new users and add them to the administrators group.
- A shortcut to Local Users and Groups is lusrmgr.msc.
- Double-check the IP addresses to not make a simple mistake.
- To limit ICMP packets sent through command prompt or Windows Powershell use "-n 1", this will limit the packets sent to 1. That number can be changed.
## Lab 2 - DNS + ADDS Role
In this lab I set up a domain name server (DNS) so that you do not need to manually associate IP addresses with hostnames. Additionally, I configured the active directory service with the DNS for the 10.0.5.0/24 network.
- A quick way to test connectivity is with CMD or Powershell, and running a ping command. To check if the DNS is working, try to ping a URL.
- Make sure to check the names used across different VMs. Can run into issues here!
- Every time a new system needs to join the domain, it needs to refer to the domain's DNS server.
- Use nslookup to find the mapping between domain name and the IP address. In short, query your DNS service.
## Lab 3 - Linux
In this lab I set the dhcp01 virtual machine in my environment. This involved using Linux and remotely accessing the Linux OS through ssh. I luckily did not run into any issues with this lab, I have some prior experience using the terminal in Linux which greatly helped. 
During the lab I used the NetworkManager TUI to set a hostname and IP address. This text user interface made this process quite easy. I used the arrow keys to navigate to the boxes that I needed to fill in, and I filled them in accordingly.

Here are some useful commands when using Linux.
- _cd_: change directory
- _clear_: clear the terminal screen
- _history -c_: clears the bash history
- _ls_: list information about files
- _usermod_: modify user account
- _useradd_: create new user account
- _userdel_: delete a user account
- _users_: lists users that are currently logged in
## Lab 4 - DHCP
In this lab the objective was to install and configure Linux DHCP services on dhc01.cole.local. I only ran into one issue with this lab, and that was when I was editing my dhcpd.conf file and I accidentally deleted one of the semicolons at the end of a line. When I later went to start the service it returned an error message and failed to start. Thankfully my first idea of where things went wrong was the correct spot.

SSH was an important contributor to this lab. Being able to remotely control a machine from your host machine allows for making changes efficiently and securely from a single physical device.

### Week 4 Linux File Permissions
- _groupadd [group_name]_: make new group
- _usermod -aG [group] [user]_: add user to group
- _chown [user] [group]_: change owner of group
- _chmod g+r [filename]_: add read to group permission, use + to add, use - to remove, use g for group, use o for other
### Week 4 Securing SSH in Linux
- _sudo vi /etc/ssh/sshd_config_: edit the sshd_config file

Once inside this file, navigate to _#PermitRootLogin yes_ and change to _#PermitRootLogin no_.
## Lab 5 - ADDS and Group Policy
To prepare for the assessment, I plan on review each lab we have done so far. My thinking is that if review the labs while looking at my environment, I will be able to recognize what changes were made. I also think that if I just start with the first lab and run through each step, I should be able to check all the boxes and find every spot that has been changed. Ideally, by the time I am done with the 5th lab, I will have my environment back to normal.
## Lab Server Core & Remote Administrator Tools
The process of creating a group policy to map the S:\ drive to the \\FS01-cole\Sales directory was not easy. It took some research to find out how to complete this step. [This](https://activedirectorypro.com/map-network-drives-with-group-policy/) was the guide that I followed to complete this process. I started by creating a new GPO linked to the location, "SYS255", where the group was for the policy. From there in Drive Maps I configured the drive mapping properties and created a map for the S:\ drive. After this was complete and I rebooted the computer, I ran some commands on the workstation. These commands were gpupdate /force, and gpresult /r. At this point the S:\ drive appeared in the File Explorer on the workstation.
## DHCP is Down!
In this assignment I was given the task of configuring a Windows DHCP server. Because my DHCP box was stolen, I had to configure the new DHCP using Server Manager on my AD box. The DHCP was configured on the FS box. To complete this task I followed an online guide (linked [here](https://activedirectorypro.com/configure-dhcp-server/)) to help me through the process. I used the information from the assessment to configure the DHCP and make sure that all the IPs were correct. To test connectivity in the end I opened up my workstation and ran _ipconfig /release_ and then _ipconfig /renew_ and then pinging _www.google.com_ and _8.8.8.8_. I also ran _ipconfig /all_ and confirmed that the DHCP was now hosted on FS.
## Apache Lab
### Linux Domain Join
To join the domain we used _realmd_. This started by installing _realmd_. After installation I used the command _realm join --user=cole.db-adm@cole.local cole.local_. To check to make sure that everything was configured properly I then used the command _realm list_ to display the domain information.
### Apache installation and firewall-cmd configuration
To install _Apache_ I used the command _sudo yum install httpd_. After the installation was complete I ran the command _sudo firewall-cmd --permanent --add-service=http_ and _sudo firewall-cmd --permanent --add-service=https_. Then I reloaded the firewall by using _sudo firewall-cmd --reload_.
