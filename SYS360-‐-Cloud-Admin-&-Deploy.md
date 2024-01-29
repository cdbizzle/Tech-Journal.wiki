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



