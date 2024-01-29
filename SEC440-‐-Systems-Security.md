## Exporting VyOS Configs
1. Save [this](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC350-Rolling-Config/config-command.sh) file as config-command.sh  
2. Run: `sudo chmod +x config-command.sh`
3. Run: `./config-command.sh`  
  
**! Important to note that you need to add the sections for every family of configs that you want**  
For example, if we want high-availability we need to add `high-availability` to the sections line in the script  
## Project 1 - Network Redundancy
For most of the VMs there was nothing new that I have not already configured in my tech journal. Outlined below are the new topics introduced in this project.
***
### Vyos & VRRP
Attached [here](https://github.com/cdbizzle/Tech-Journal/tree/master/SEC440) are my vyos1 and vyos2 complete configs for this project. These were the commands needed to complete this project. The new topic was `high-availability` or VRRP. To do this I followed [this](https://docs.vyos.io/en/latest/configuration/highavailability/index.html) guide from the official Vyos documentation page. It is important to note that most of the configurations for vyos1 and vyos2 are the same, but there are a few key differences.  

**To set up VRRP on vyos1:**  
```
set high-availability vrrp group LAN address 10.0.5.1/24
set high-availability vrrp group LAN interface 'eth1'
set high-availability vrrp group LAN priority '200'
set high-availability vrrp group LAN vrid '10'
set high-availability vrrp group wangroup3 address 10.0.17.103/24
set high-availability vrrp group wangroup3 interface 'eth0'
set high-availability vrrp group wangroup3 priority '200'
set high-availability vrrp group wangroup3 vrid '153'
```
**To set up VRRP on vyos2:**  
Everything is identical except for setting priority, this is because vyos1 is taking priority.
```
set high-availability vrrp group LAN address 10.0.5.1/24
set high-availability vrrp group LAN interface 'eth1'
set high-availability vrrp group LAN vrid '10'
set high-availability vrrp group wangroup3 address 10.0.17.103/24
set high-availability vrrp group wangroup3 interface 'eth0'
set high-availability vrrp group wangroup3 vrid '153'
```
## SSH with MFA
During this project I set up SSH with MFA for one of my boxes for added security. I followed [this](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7) guide for how to add MFA using Google Authenticator.
***
Add the EPEL repo: `sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`  
Install the PAM: `sudo yum install google-authenticator`  
Run the app: `google-authenticator`  
**Make sure to take note of your secrete key and add it to Google Authenticator at this step!**
- Say `yes` to time based authentication tokens
- Say `yes` to update your "/home/sammy/.google_authenticator" file  
- Say `yes` to "Do you want to disallow multiple uses of the same authentication token?"  
- Say `no` to increasing valid codes and moving window  
- Say `yes` to rate limiting
Edit sshd config file: `sudo vim /etc/pam.d/sshd`  
 
Add the line starting with "auth" to the bottom of the file:  
```
. . .
# Used with polkit to reauthorize users in remote sessions
-session   optional     pam_reauthorize.so prepare
auth required pam_google_authenticator.so nullok
```
Edit /etc/ssh/sshd_config: `sudo vim /etc/ssh/sshd_config`  
Comment out the `no` line and uncomment the `yes` line:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4183f310-a1e3-407d-aa17-bc6bd7316d40)  
Restart sshd service: `sudo systemctl restart sshd`  
SSH attempts should how require a password and a verification code.

**Reflection:**  
This lab was a lot of stuff I have already done, which was a great way to start the course. It was a great refresher on the basic networking that is so important for these types of projects. It was also a great refresher for vyos commands. The most important thing I learned during this lab is to get basic networking working perfectly before adding any bells and whistles.  
## Project 2 - Web and Proxy Redundancy
In this project I added redundancy and load balancing to ensure that if one web server or router goes down, I will still be able to route to a web server. This required installing haproxy, and keepalived, along with configuring the OPT network with VRRP.  
  
Configs for [vyos1](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC440/vyos1proj2.txt) and [vyos2](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC440/vyos2proj2.txt) after completing this project.
***
**Configure OPT Network**  
  
Start by adding interfaces to vyos1 and vyos2  
vyos1:  
```
set interfaces ethernet eth2 address '10.0.6.2/24'
set interfaces ethernet eth2 description 'OPT'
```
vyos2:  
```
set interfaces ethernet eth2 address '10.0.6.3/24'
set interfaces ethernet eth2 description 'OPT'
```
Configure VRRP  
vyos1:
```
set high-availability vrrp group OPTGroup vrid 20
set high-availability vrrp group OPTGroup interface eth2
set high-availability vrrp group OPTGroup address 10.0.6.1/24
set high-availability vrrp group OPTGroup priority 200
```
vyos2:  
```
set high-availability vrrp group OPTGroup vrid 20
set high-availability vrrp group OPTGroup interface eth2
set high-availability vrrp group OPTGroup address 10.0.6.1/24
```
Add NAT source rule to both vyos1 and vyos2   
```
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
```
Add DNS forwarding allow-from rule and listen-address on both vyos1 and vyos2  
`set service dns forwarding allow-from 10.0.6.0/24`  
`set service dns forwarding listen-address 10.0.6.1`  
  
Turn on both HAProxy machines and configure netplan:  
`sudo vim /etc/netplan/00-installer-config.yaml`  
Ha1 should look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d1eb655c-cc8c-4e97-b8ea-38ceb3db7f17)  
Ha2 should look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c325acbe-43e2-4319-8996-50517ff149bc)  
  
On both HAProxy machines install haproxy:  
`sudo apt-get install haproxy -y`  
  
Start and enable haproxy:  
`sudo systemctl start haproxy`  
`sudo systemctl enable haproxy`  
  
Configure haproxy:  
`sudo vim /etc/haproxy/haproxy.cfg`  
Add the following to the bottom of `haproxy.cfg`. Config should look this this on both ha1 and ha2:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/62f8116b-c55f-4fcc-9c5b-a476666f45e5)  
  
Restart haproxy:  
`sudo systemctl restart haproxy`  

On both HAProxy machines install keepalived:  
`sudo apt-get install keepalived -y`  
  
Start and enable keepalived:  
`sudo systemctl start keepalived`  
`sudo systemctl enable keepalived`  
  
Configure keepalived:    
Edit `/etc/keepalived/keepalived.conf` to look like this on ha1 (left) and ha2 (right):  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4146a25f-16eb-4da8-9c6b-6efac71f8e9e)
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9e50998a-151a-42b6-9f0a-91365b84f9eb)  
  
Restart keepalived:  
`sudo systemctl restart keepalived`  
  
Update NAT destination rule 30 to reflect these latest changes:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9140ec3e-8859-466e-b4a2-409f05c9559f)  
  
**Reflection:**  
This lab was relatively straight forward. It was a very satisfying process to set up both haproxy and keepalived because I was able to instantly see their importance when I tested my network after.  
## Project 3 - Web Application and Database Redundancy
For this lab I had to configure MariaDB and Galera.
### MariaDB Install & Galera Cluster Configurations
Install on u1, u2, u3: `sudo apt install mariadb-server`  
On u1, u2, and u3 edit Galera conf file: `sudo vim /etc/mysql/mariadb.conf.d/60-galera.cnf`  
Edit `60-galera.cnf` to look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/0c586dd0-30db-4290-ab98-12e6b68119ea)  
Make sure to change the IP and hostname for each machine!  
Also comment out this line in `/etc/mysql/mariadb.conf.d/50-server.cnf`:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/3243397e-382f-404e-bf00-2b247f03904e)   
On u1, stop MariaDB: `sudo systemctl stop mariadb`  
On u1, create the new cluster: `sudo galera_new_cluster`  
On u1, check cluster size:  
`mysql -u root -p`  
Inside the mysql prompt:  
`show status like 'wsrep_cluster_size';`  
Should show a cluster size of 1:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/39c669ff-3df3-4e8e-9d10-11149dff2cee)  
On u2 & u3 restart MariaDB: `sudo systemctl restart mariadb`  
Because the config file (60-galera.cnf) was already updated to point at the cluster, restarting the service will activate those changes.  
On u1, check cluster size again:  
`mysql -u root -p`  
Inside the mysql prompt:  
`show status like 'wsrep_cluster_size';`  
Should now show a cluster size of 3:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/527cbe72-83c5-4c30-80e5-705a45e38382)  
Run the security script on u1: `sudo mysql_secure_installation`  
### HaProxy for Load Balancing
Now configure HaProxy machines to work as load balancers for the databases.    
Edit haproxy config file on both ha1 & ha2: `sudo vim /etc/haproxy/haproxy.cfg`  
Add following configs:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9b137e81-2776-4b6d-b80b-3c1a5f113ed4)  
Restart haproxy on both ha1 & ha2: `sudo systemctl restart haproxy`  
Load balancing should now be configured for the databases.  
### Simple PHP Web App with MySQL
**Install PHP and MySQL support on Web01 & Web02**  
`sudo yum install php php-mysql -y`  
`sudo systemctl resetart httpd`  

**Create a MySQL/MariaDB Database**  
Login to MySQL server: `mysql -u root -p`  
To show databases: `SHOW DATABASES;`   
Create database: `CREATE DATABASE [db_name];`  
To select database: `USE [db_name]`  
To create a basic table:  
```
CREATE TABLE [table_name] (
name VARCHAR(255) NOT NULL,
age VARCHAR(255) NOT NULL,
dob VARCHAR(255) NOT NULL);
```  
To show table list: `SHOW TABLES;`  
To show table content: `DESCRIBE [table_name];`  
Insert values into table:  
```
INSERT INTO [table_name] (name, age, dob) VALUES
( 'name1', 'age1', 'dob1' ),  
( 'name2', 'age2', 'dob2` ),  
( 'name3', 'age3', 'dob3' );
```   
  
**PHP and MySQL Integration**  
Create new MySQL user: `CREATE USER ‘[user]’@’%' IDENTIFIED BY ‘[password]’;`  
Grant user permissions: `GRANT ALL PRIVILEGES ON [db_name].* To '[user]'@'%' IDENTIFIED BY '[password]';`   
On web01 & web02 create front end: `sudo vim /var/www/html/food.html`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/96317a47-850a-41b4-befd-c826cc99f836)  
On web01 & web02 create backend: `sudo vim /var/www/html/food.php`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/820309c5-f053-4c21-9704-e4512c1a9933)  
  
**Extra Configs Needed**  
Allow Apache HTTP Server to connect to databases via SELinux: `sudo setsebool -P httpd_can_network_connect_db on`  
On ha1 & ha2 edit `/etc/haproxy/haproxy.cfg`:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6469743e-d316-4492-a24e-d88293169b18)  
### Reflection
This lab was tricky! There were some very new concepts that took some serious digging and troubleshooting. Overall a very interesting one that was very satisfying once it finally worked. Big shoutout to all the classmates that I chatted with to help troubleshoot issues. Special shoutout to Oliver for showing me the command to allow my web server to connect to databases via SELinux.  
### Availability and Redundancy Security Reflection
**Problem 1: Insufficient SSH Hardening**    
Solution 1: In previous classes, we successfully implemented SSH hardening through asymmetric encryption. Regrettably, this security measure has not yet been implemented in our current environment. By implementing SSH hardening, we can swiftly enhance the security of our environment, adding an additional layer of protection.  
  
**Problem 2: Inadequate Firewall Rules**  
Solution 2: Presently, our network operates without specific firewall rules governing communication between various systems and networks. This lack of defined rules leaves our network vulnerable. By establishing precise firewall rules that allow communication only among necessary systems, we can significantly bolster the security of our environment.  
  
**Problem 3: Absence of Traffic Encryption**    
Solution 3: Currently, we do not employ encryption for data in transit between our web browsers and web servers. Incorporating HTTPS would introduce a crucial layer of security, safeguarding our data from potential eavesdroppers. While our current network may not handle sensitive data, in a production environment, data confidentiality becomes paramount. Therefore, it is advisable to implement encryption wherever feasible.  
## Lab 7-1 Wireguard VPN using AWS
Start by launching a t2 micro instance of Ubuntu 22.04 within AWS, this will be one side of the VPN.  
On both machines (aws-ubuntu & xubuntu-lan):  
```
sudo apt-get update
sudo apt-get install wireguard
```  
Then on both machines create a wireguard keypair:  
It is good practice to specify in the name which machine it goes to  
```
wg genkey | sudo tee /etc/wireguard/private.key
sudo chmod go= /etc/wireguard/private.key
sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key
```
  
On both machines from root, create a wg0 interface for wiregaurd:
Do this from within the `/etc/wireguard` directory  
On aws-ubuntu:  
```
ip link add wg0 type wireguard
ip address add 10.0.101.1/24 dev wg0
wg set wg0 private-key [private key file]
wg set wg0 listen-port 51900
ip link set wg0 up
```
On xubuntu-lan:  
```
ip link add wg0 type wireguard
ip address add 10.0.101.2/24 dev wg0
wg set wg0 private-key [private key file]
wg set wg0 listen-port 51900
ip link set wg0 up
```
  
Configure each other as peers:  
Copy public key from xubuntu-lan to clipboard   
On aws-ubuntu run this command pasting the public key from xubuntu-lan in  
`wg set wg0 peer [xubuntu-lan pub key] allowed-ips 10.0.101.2/32 endpoint [xubuntu-lan IP]51900`  
Now do the same thing on xubuntu-lan but copy aws-ubuntu's public key  
`wg set wg0 peer [aws-ubuntu pub key] allowed-ips 10.0.101.1/32 endpoint [aws-ubuntu IP]:51900 `  
  
Set inbound rules on AWS:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/27a80b29-1253-4724-b122-0597e4f72a9e)  
  
Save configurations on both machines:  
`wg showconf wg0 | tee /etc/wireguard/wg0.conf`  
 
Edit `wg0.conf` on xubuntu-lan to look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/2de85e42-f17e-4277-9e47-cc5bc5e6a85c)  
  
Edit `wg0.conf` on aws-ubuntu to look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5a9a8939-310b-493b-9c5d-c207c4053403)  

Turn on forwarding on both machines:  
`sysctl -w net.ipv4.ip_forward=1`  
`sysctl -p`  
   
Starting/stopping wireguard:  
Start: `wg-quick up wg0`  
Stop: `wg-quick down wg0`  
Status: `wg show`  
## Federated Identity Lab
This week I learned to use Github OAuth Apps  
***
Example config:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/59a81130-d31a-41eb-b0e2-78bee9e7bfa8)  
  
Create a python3 Flask web app:  
- Update: `sudo apt-get update`  
- Install necessary packages: 
```
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev -y
sudo apt install python3.10-venv
```  
- Use pip to install python package virtualenv: `pip3 install virtualenvwrapper`  
- Create creds.json file on xubuntu-wan:  
```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```
Replace "potato" with client ID from Github OAuth App page, and "carrot" with client secret.  
- Also on xubuntu-wan create webapp.py:  
Use this file [here](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC440/OAuth-Lab/webapp.py)  
- Create virtual environment: `python3 -m venv venv` & `source venv/bin/activate`  
- Install wheel using pip: `pip3 install wheel`  
- Install requirements:  
```
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oauthlib
```  
- Run the app: `python3 webapp.py`  
### Reflection
This week I learned some useful skills for creating OAuth Apps in Github. The guide can be replicated on all ubuntu machines. Luckily I did not run into any major issues. The only issue I has was when I created my app for an AWS EC2 box I used the wrong IP to navigate to it.
## Windows Admin Center
![wac-5](https://github.com/cdbizzle/Tech-Journal/assets/71033480/fa2f7b0f-23a7-4453-96be-b680dccd0f06)  
WAC installation and initial configuration was very straight forward. After following the link in the screenshot above, navigating to the hostname of the device hosting WAC was all it took to start adding machines.  
  
Initially, I was able to add all three boxes to WAC. But making connections to the boxes was a different story. I was able to connect to AD01 and FS01 without issue. WKS1 did not allow me to connect.
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e77f40f0-3625-405c-a4d1-c0fe4fbdd79a)  
  
Thanks to a peer (Thanks Adam and Parker) for sharing [this very helpful guide](https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation) on GPO that allowed me to configure WKS1 on WAC and allow connections to it.
  
Additionally this command, `winrm quickconfig` on WKS1 can allow WAC to connect to it without doing the GPO set up. But this process is not as scalable and visible from an AD perspective. 
## Project 4 - Ransomware and Mitigation
This tech journal entry specifies the configurations needed to properly install SolarWinds Security Event Manager and deploy and agent to monitor. This was all done specifically to create a mitigation technique for the ransomware that I built as a step in this project.  
  
The ransomware used in this project can be found here: [github.com/cdbizzle/Tech-Journal/blob/master/SEC440/DeezCrypt/deezcrypt.py](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC440/DeezCrypt/deezcrypt.py)  
  
Cole Davis-Brand & Jacob Mayotte
***
### Installing SolarWinds SEM on a Management Box
This step outlines the process I took to install our solution on a management box. I followed this official documentation: [documentation.solarwinds.com/en/success_center/sem/content/sem_administrator_guide.htm](https://documentation.solarwinds.com/en/success_center/sem/content/sem_administrator_guide.htm)  
  
Using a HyperV environment, I installed the SolarWinds SEM management console. This provides a Web GUI that we can access from a browser.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9c8aace3-1737-49fe-9f30-dd0917c95b42)  
  
This process was very quick and the documentation was clear. The Web GUI looks like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c8381815-eb5d-4dea-afa7-305e87ce9e39)  
### Deploying the Agent
This step was also very straight forward. Using the "Add Agent Node" feature of SolarWinds SEM I was able to get the downloads necessary to quickly install the agent on the Windows 10 VM.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/deb5b1f0-f41e-4578-9d09-0761aa3b647e)
  
The last step was to run the agent. This process was simply a click through. The only prompt was for the IP of the management box. This is shown in the following screenshot:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/08091a3f-4832-481c-8956-3b0a39f933c5)  
### Adding File Integrity Monitoring Feature
1. Navigate to "Configure" > "Nodes"  
2. Check the box next to the node you wish to add a feature (connector)  
3. Click "Manage node connectors"  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4f0c2f9e-5c96-4ec1-b94c-af815b30802a)
4. Search for "FIM File and Directory" and check the box  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e7a78297-cbb8-40c8-bc52-9269b1bc2050)  
5. Click "Add Connector" at the top  
### Configuring Custom Rules & Responses
The custom rule implemented here was a rule that would trigger any time a file with the ".deez" extension was detected. The ".deez" extension is used in the DeezCrypt ransomware that was used to module this mitigation.   
1. Navigate to "Rules" > "Create New Rule"  
2. Choose a "Rule Value", this is the field that SolarWinds SEM is going to look for in logs to decide if a rule hits or not. In this example case "FileCreate.FileName" was used   
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5bb9f41e-b970-4557-87b2-6544452b59c5)   
  
3. As shown in the screenshot above, the use of an "*" (wildcard) is possible within SolarWinds SEM to specify "any value"  
4. Give the rule a name and description  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b53fa84f-f305-454f-86f3-61d832212d94)
  
5. Add actions, in this case, a popup message is sent, and the device is shutdown to stop the chance of further damage  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/1fa1a7cf-627d-4953-a27e-f179ab811d98)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a7d52c2a-5d88-4ad7-b297-1974afaefdbd)  








