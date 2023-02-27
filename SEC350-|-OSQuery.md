## OSQuery Research and Demonstration Project
[Video Demonstration](https://drive.google.com/file/d/1yUTYmowhXWvBFPbAAoa__gF8Z_5aCatU/view)  
### Open Firewall to Allow Installation on web01
On the DMZ-to-WAN firewall, add rule 999:  
![image](https://user-images.githubusercontent.com/71033480/221436004-184942dc-47a4-4b50-a900-ac0211880038.png)  
*Make sure to delete this after the installation is complete!  
### Install OSQuery
Use CRD to SSH into web01 from mgmt01  
1. Install yum-utils: `sudo yum install yum-utils`  
2. Install dependencies and packages:  
```
$ curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
$ sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
$ sudo yum-config-manager --enable osquery-s3-rpm-repo
$ sudo yum install osquery
```
3. Navigate to `Wazuh GUI > Settings > Modules > Threat Detection and Response > Turn On OSQuery`:  
![image](https://user-images.githubusercontent.com/71033480/221445668-e101f0ff-6197-4823-b099-8785f078d248.png)  
4. Create a new file in `/etc/osquery/` called `osquery.conf`:  
This configuration will send system info and user info in 60 second intervals  
```
{
    "options": {
        "config_plugin": "filesystem",
        "logger_plugin": "filesystem",
        "utc": "true"
    },
    "schedule": {
        "system_info": {
        "query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
        "interval": 60
        },
        "user_info": {
        "query": "SELECT * FROM users;",
        "interval": 60
        }
    }
}
```
5. Navigate to `Wazuh GUI > Management > Groups > [GROUP] > Files > agent.conf` and add following config:  
![image](https://user-images.githubusercontent.com/71033480/221444248-70e6260b-e2e8-413a-b350-448664c66259.png)  
6. Restart Wazuh service (wazuh): `sudo systemctl restart wazuh-manager`  
7. Restart Wazuh agent service (web01): `sudo systemctl restart wazuh-agent`  

### Resources
https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html
https://www.osquery.io/downloads/official/5.7.0