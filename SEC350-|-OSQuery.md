## OSQuery Research and Demonstration Project
### Open Firewall to Allow Installation on web01
On the DMZ-to-WAN firewall, add rule 999:  
![image](https://user-images.githubusercontent.com/71033480/221436004-184942dc-47a4-4b50-a900-ac0211880038.png)  
*Make sure to delete this after the installation is complete!  
### Install OSQuery
Use CRD to SSH into web01 from mgmt01  
1. Install yum-utils: `sudo yum install yum-utils`  
2. Install dependencies and packages:  
```
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
sudo yum-config-manager --enable osquery-s3-rpm-repo
sudo yum install osquery
```
3. Copy example file: `cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf`  
4. Navigate to `Wazuh GUI > Management > Groups > [GROUP] > Files > agent.conf` and add following config:  
![image](https://user-images.githubusercontent.com/71033480/221437987-6a3efe47-ef36-4af8-8745-a13eeae7dcbb.png)
5. Restart Wazuh service: `sudo systemctl restart wazuh-manager`  