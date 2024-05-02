# Week 1 - Accessing the AWS Sandbox in Cloud Foundations Course
### Using the Sandbox
1. Via the Canvas shell access and load the "Sandbox" module:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/91810771-ee9d-4f31-8dc8-01998f696952)
  
2. Access the Sandbox terminal once the lab has loaded:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/52cb06ab-cd3f-41e4-bcd7-9b6344fcc777)
  
### SSH into Instance
1. After creating a instance, use PuTTY to SSH into the instance  
2. In PuTTY, use the public IPv4 address of the instance as the IP, leave port 22  
3. In the AWS Sandbox lab window navigate to Details > AWS > SSH Key and download the PPK. This will be used to authenticate during the SSH connection. 
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d0806d25-d9c4-4e56-9db7-d394976684ef)  
 
4. Navigate to Connection > SSH > Auth > Private key file for authentication, browse to the PPK file that was downloaded previously.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6ccbd65f-069b-4f31-abe6-0cf96a5d3cd3)  
5. Click open and enter "ec2-user" for the login name  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6f50d0ea-dcf9-47d0-8000-da40dd51623a)  
6. Authentication should succeed and the SSH connection will start  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/27c2c914-43fe-4dd2-a60c-0dd8d99eee4c)  
# Final Project
This final project is to build the following infrastructure  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b94d87f7-6226-461d-8d7f-9ab56caff08d)  
### Creating VPC
IPv4 CIDR: 10.10.0.0/16  
- Refer to the following configurations to create the VPC:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f16988cb-9d7f-4ff7-90a3-1407da682d64)
### Creating Subnets
- Create two new subnets on different availability zones, put them both on the VPC that you just created. See the following screenshot:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4b7ae8bd-3701-414d-88a2-569301b70ddc)  
### Creating Internet Gateway
- Start by creating the gateway:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/476471bf-2ddb-4926-8b31-ee2bc83b0df9)  
- Attach the gateway to VPC:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e4520b2a-eac7-4f20-9c3d-be828629317f)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f54d3798-35cb-449e-84e8-8da7e97bb700)  
### Create NAT Gateway
- Make sure to assign an elastic IP for the public IP
- Use the following configurations to create the NAT gateway:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f148e9ff-1871-46ce-b870-0ffece31aeef)  
### Create Routing Table
- Create the public routing table  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c1aac155-1100-4db5-9e86-df13e6673106)  
- Create the private routing table  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e5cc711a-ba9a-4033-a87d-76fb37ee9ffe)
- Add Subnet Associates for both public and private:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/136f5d42-6371-4582-853c-42723ee6c71b)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f5379fb3-ecb4-4696-a3a7-904d05ccef60)  
- Add route to allow internet traffic to the VPC:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4f0237ea-572a-4a4f-80f4-3039fef0f8d6)
- Add route to NAT gateway on private route table:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/68dba4de-a092-4629-9be3-cec964137a5f)  
### Create Security Groups
- Public security group:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a4e59cd1-bbd6-4be0-8a76-fb00642e0c5f)
- Private security group:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b4fcccb4-26bd-426d-9d78-2bfb61da78c6)  
### Launch Instances
- Launch jump box:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4bb8aca5-4c7d-442e-ac17-d10d2458d112)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a9cdf56b-4dc5-4b0d-b005-0a415d41bcce)  
- Launch web box:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d916392f-4bb1-41af-b661-2f78316b96f9)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6d9a6aed-3e5b-4d3a-ba33-13cffe27ffe5)  
- Launch MySQL box:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f8b63669-6103-47c5-a045-177789792db7)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f2eb5f61-5bb7-4b8b-b728-22e6a76bc605)  
### Configure LAMP Stack
- Start out by connecting via SSH to your finalMYSQL and finalWEB boxes
- Install updates/upgrades on MYSQL and WEB:  
```
sudo apt update -y
sudo apt upgrade -y
```
- On MYSQL install MySQL: `sudo apt install mysql-server`  
- Set root password:
```
sudo -i
passwd
```
- Log into MySQL: `sudo mysql -u root -p`
- Run following commands then `exit`:
```
CREATE DATABASE wordpress;
CREATE USER wordpressUser@[WEB PRIVATE IP] IDENTIFIED BY '[PASSWORD]';
GRANT ALL PRIVILEGES ON wordpress TO wordpressUser@[WEB PRIVATE IP];
FLUSH PRIVILEGES;
```
- Edit `/etc/mysql/mysql.conf.d/mysqld.cnf`: 
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6c8af9e7-4d1e-49ee-b113-687e99a4c10b)  
- Switch to finalWEB box now and run the following commands:
```
sudo apt install apache2
sudo apt install php
sudo apt install php-mysqlnd
sudo apt install php-gd
sudo apt install mariadb-client
```
- Install Wordpress using the following guide: [here](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7#step-two-install-wordpress). Make sure to use the following command instead of this command shown in the guide: `sudo chown -R www-data:www-data /var/www/html/*`.  
- Make the following adjustments to `wp-config.php`: 
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/81656f0f-ef68-4141-837c-f74527877974)
- Clean up `/var/www/html` by deleting `index.html`: `sudo rm index.html`
- On WEB: `sudo systemctl restart apache2`
- On MYSQL: `sudo systemctl restart mysql`
- Navigate to WEB public IP and fill out the GUI Wordpress install and log in
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/03147a2b-f7bf-410a-b7bf-cb9349304dbf)  
- Once the install in done, the public page will look like this:
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d9b8bbf2-f6ba-405a-aeb3-bd15016a3477)  
## Part 2 - Configuring CloudWatch Monitoring
WEB and MySQL boxes will have detailed monitoring configured. Jumpbox will only have basic monitoring. 
### Configuring Detailed Monitoring 
- Select instance of choice, select "Actions->Monitor and troubleshoot->Manage detailed monitoring", check "enable"  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/bf289f2f-b097-4cab-886d-6261a0643ce7)  
### Configuring Basic Monitoring
There is nothing needed here, if a box does not have detailed monitoring enabled, it will have basic monitoring enabled by default.
### Configuring CloudWatch Alarms
- Select instance of choice, select "Actions->Monitor and troubleshoot->Manage CloudWatch alarms"
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9913c2f3-af02-49fb-83e7-174b6b9a177b)  
- Fill out details as needed, in this case I created an alarm anytime CPU Usage is greater than or equal to 80% for more than 5 minutes
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/bf9239fa-2cb4-44aa-a24b-baa7d3ca4738)  
### Configuring CloudTrail for AWS Auditing
- Navigate to CloudTrail main page, select "Create trail"
- Use following configurations:
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b27d3143-a498-4404-9fce-92c02aa10762)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c4666f73-2e90-4569-9b35-e811adce8f5d)  



















