## Remote Access Research and Integration Project
For this project I chose Wireguard because of the easy integration with VyOS. Thanks to David Thomsen for the help!  
[Video Demonstration](https://drive.google.com/file/d/1CzL-z7-PzbPoMhVfBXw4zxvdQjuCU1uz/view?usp=sharing)
### Install and Configure Wireguard on Traveler
1. On traveler-cole: Navigate to www.wireguard.com/install/  
2. Follow Windows installation prompts  
3. Add empty tunnel  
![image](https://user-images.githubusercontent.com/71033480/229660493-d663ab35-8db7-4c63-bc9f-83857b5b503e.png)  
4. Copy client public key for use in script (this comes later, but it is important to remember that this public key changes and it must also be changed in the script for future use)    
### Edge Configurations
For this step I organized all the edge01 firewall commands into one script. For future use, it is important to make sure the public key and IPs are accurate.  
1. Pull [edgeWG.sh script](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC350-Rolling-Config/edgeWG.sh) down: `wget https://raw.githubusercontent.com/cdbizzle/Tech-Journal/master/SEC350-Rolling-Config/edgeWG.sh`  
2. Allow script to be executed: `sudo chmod +x edgeWG.sh`  
3. Run script: `./edgeWG.sh`
4. Show and copy server public key: `sudo wg show wg0 public-key`  
### Traveler Client Configurations Cont.
1. Right click on named tunnel in Wireguard GUI  
2. Making following changes: Add [Interface] Address and [Peer] PublicKey, AllowedIPs, and Endpoint  
_Remember, the [Peer] PublicKey is the server public key we copied earlier. Additionally, the IPs used here must be the same as what was used in the script._  
![image](https://user-images.githubusercontent.com/71033480/229663143-3ba9aee2-ceed-42c7-890a-5437a46fffc7.png)
3. Save changes  
### FW-MGMT Firewall Configurations
1. Pull [fw-mgmtWG.sh script](https://github.com/cdbizzle/Tech-Journal/blob/master/SEC350-Rolling-Config/fw-mgmtWG.sh) down: `wget https://raw.githubusercontent.com/cdbizzle/Tech-Journal/master/SEC350-Rolling-Config/fw-mgmtWG.sh`  
2. Allow script to be executed: `sudo chmod +x fw-mgmtWG.sh`  
3. Run script: `./fw-mgmtWG.sh`  
### Start Wireguard Tunnel on Traveler
Now that all the firewall configurations have been made to edge01 and fw-mgmt, we can start the tunnel.  
1. Click 'Activate' to start the tunnel  
![image](https://user-images.githubusercontent.com/71033480/229665042-9749c9fa-2a43-41ae-b00c-21b8ca8eb2a1.png)  
2. Review the logs to make sure there are no errors: Click 'Log' at the top  
If all is well, it should look like this after activation:  
![image](https://user-images.githubusercontent.com/71033480/229665245-20503724-8ab9-4ee2-97d2-622fd65ca050.png)
_Following RDP connection, there will be handshakes visible in the log_
### Test RDP Functionality
1. On traveler, open RDP  
2. Connect to mgmt02: 172.16.200.11  
If everything is configured correctly, there will be a prompt for credentials followed by a successful login/connection
### Resources
https://docs.vyos.io/en/latest/configuration/interfaces/wireguard.html?highlight=wireguard#site-to-site-vpn  
https://www.wireguard.com/#conceptual-overview  
https://www.wireguard.com/install/  
https://www.wireguard.com/quickstart/  


