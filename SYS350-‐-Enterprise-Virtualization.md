## Google Chrome Installation from Powershell
1. Open Powershell as administrator  
2. Run the following command:  
```
$LocalTempDir = $env:TEMP; $ChromeInstaller = "ChromeInstaller.exe"; (new-object    System.Net.WebClient).DownloadFile('http://dl.google.com/chrome/install/375.126/chrome_installer.exe', "$LocalTempDir\$ChromeInstaller"); & "$LocalTempDir\$ChromeInstaller" /silent /install; $Process2Monitor =  "ChromeInstaller"; Do { $ProcessesFound = Get-Process | ?{$Process2Monitor -contains $_.Name} | Select-Object -ExpandProperty Name; If ($ProcessesFound) { "Still running: $($ProcessesFound -join ', ')" | Write-Host; Start-Sleep -Seconds 2 } else { rm "$LocalTempDir\$ChromeInstaller" -ErrorAction SilentlyContinue -Verbose } } Until (!$ProcessesFound)
```
3. Google Chrome should now be installed
## Milestone 1 - Hypervisor Setup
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
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/570d6367-473d-45aa-998e-ea03270b3d9a)  
9. Install pfSense VM and assign interfaces  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/aa0f1578-14b7-4e05-97d6-3c06372e94ae)
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/50ad8131-be03-47d1-bc1f-153d8bfcec98)  
10. Install xubuntu-wan VM and configure network  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9d1536d3-804e-4060-8bfd-0c395179f629)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/32889335-26f9-4074-92af-eeed0c0d8ff7)
11. Complete pfSense web based setup wizard  
`Hostname: pf5`  
`Domain: cole.local`  
`Primary DNS: 1.1.1.1`  
`Uncheck "Block RFC1918 Private Networks"`  
`Add secure admin password`  
   
### Reflection  
This week was totally new content for me. Other than networking my boxes, I was totally out of my comfort zone. The lab was not too challenging, but it was incredibly helpful to go slow and make sure that I was truly understanding each step that I took.
## Milestone 2 - AD, vCenter, and SSO Integration 
1. SSH into ESXi host and wget isos from webserver, make sure to add them to the ISO directory    
`wget [URL]`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/427ed1a0-b5a1-4a6a-8465-ac5fde060ded)  
2. Building AD-350
Use the settings in the first screenshot for the initial config, second screenshot after all is done.
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9bfadb24-d4bc-4d32-b723-dca1aaae5805)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/aae54d89-ca20-437d-aa94-fdea5b72a0c9)  
Use sysprep to prepare the VM for future cloning: Press CTRL+SHFT+F3 at admin password screen  
Use `sconfig` to fully update the system, set updates to manual, set EST time zone  
Use [this ](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1)script to install SSH and sysprep the system.  
Install VMWare Tools: In ESXi -> Actions -> GuestOS -> Install VMWare Tools  
Power Off then, change network to 350-internal, change CDROM to Host device, take snapshot called "base"  
Set IP to 10.0.17.4/24, gateway to 10.0.17.2, DNS to 10.0.17.2, hostname to ad350, domain name to cole.local.  
Install ADDS/DNS with Management Tools  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/725edad0-4218-4c87-bb42-97c332d6f502)  
Add a named user to Domain Admins and Enterprise Admins Group  
Configure A and PTR records  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/0e23c9d3-ad50-41fc-96b8-300e2e6d6fd3)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/de67ab1a-12a5-4b26-9ff0-484efd0cb2db)  
3. Install vCenter 
On mgmt1 make sure that IPv4 settings reflect new changes: DNS 10.0.17.4, add new search domain.  
Add the VMWare .iso to the CDROM drive of mgmt1.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d9ceab97-9487-4eb0-a830-d3b92ce259e1)  
Open CD: `cd /media/cole/VMWare VCSA/vcsa-ui-installer`  
Run installer: `./installer`  
Use [this](https://drive.google.com/file/d/1IjURvaxPwUdoBzInhBUXNPHzI1FZfX9q/view) video for configurations. This video will walk through all the settings needed to finish the install and update along with setting up licensing.  
4. Set up SSO Integration  
Follow [this](https://drive.google.com/file/d/1U6K_qh0PrJK0_MNB2AscefFKta5SD6uF/view) video to do the following: join vCenter to domain, add SSO provider, reboot the vCenter server, add Domain Admins to the vCenter Administrators group.  
After this point, it will now be possible to sign into vCenter with a named domain admin.  
## Milestone 3 - Nested Virtualization and Templates
Outlined here are parts of this lab that I have never done before, or haven't documented here.
***

Add DNS records for nested1, nested2, and nested3:
This is done using DNS Manager on AD350, make sure to check "Create associated pointer (PTR) record" during creation.
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/212c7c57-7f5c-4c99-b380-260fcef19591)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a5c10878-6c1d-4b83-846f-e22b31bec1ff)  
  
Configure ESXi Auto-Start:
- Under "actions", enable "Auto-Start"
Make sure to configure the order:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/250dd607-0828-42ed-98c7-edd0b4e021cf)  

Configuring DHCP using AD:
1. Start by adding the DHCP from "Add Roles and Features"
2. Access DHCP Manager from AD350  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/dc1529d5-ba53-462c-9b19-234c60c5d5a2)  
3. Create scope  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/1318899d-1307-46cd-9871-227fb70239e7)  
4. Point other boxes on network to AD350 for DHCP services  
### Reflection
This was a very time consuming lab. Luckily I did not run into any major issues. Most of this lab was spent in the vCenter GUI which is luckily pretty straight forward. I imagine without the GUI this would have been significantly harder, but being and to point and click made these complicated tasks much more manageable.
## Milestone 4 - Automation with pyVmomi
Install pyVmomi and VSCode on mgmt01:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c972afd3-8079-4d87-bf99-dfeed8a9115d)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/784ff0ce-4f1b-40f0-82bd-436a68e761bd)  
  
Interactive session with vCenter via pyVmomi:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9d667f88-5464-4a3e-bac5-a9dd0bb3738e)  

Link to script: [inventory.py](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS350/inventory.py) and [data.json](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS350/data.json)   
Script contains comments outlining what each piece of code does for easy replication  
### Reflection
I enjoyed this lab a lot. Coding is not normally my strong suit, but in this project I had a good time. I enjoyed looking at the web interface that shows all the different variables that I could pull into my script, I learned a lot from that. Overall, a solid week, and didn't run into any major issues.

## Milestone 6 - Storage and Roles
Creating a new NFS datastore:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/7364fbd6-2806-43c0-a90b-bbc75d883acb)  
  
To add permissions to folders:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/3a27e5e7-646f-4352-a819-64ff162e993f)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/2bb8eebd-66f1-47d6-a788-1f6d6fd4f5e4)  
  
To edit roles and customize them:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/76b47c03-49ca-4dbc-839f-f265b380311d)  
## Milestone 8 - OpenStack Deploy
Installing OpenStack:
Install MicroStack from beta channel:  
```
sudo snap install microstack --devmode --beta
```
  
Initialize MicroStack (this can take some time:  
```
sudo microstack init --auto --control
```
  
Accessing OpenStack:  
Find the admin password here (username `admin`):  
```
sudo snap get microstack config.credentials.keystone-password
```
  
Navigate to `https://10.20.20.1` within the browser. Use `admin` and the password from the previous command.  
You should see a landing page that says "Overview" at the top.  
  
Launch a test instance:  
- On the top left, under "Compute", click "Images", here you can see that an image of CirrOS has been added to the build
- To launch the test instance: `microstack launch cirros --name [INSTANCE NAME]`  
  
Access the test instance:  
```
ssh -i /home/ubuntu/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.123
```
_The default password for cirros is `gocubsgo` if your normal creds do not work_
## Milestone 9 - OpenStack Tutorials
### Tutorial 3
To create an temporary alias: `alias openstack=“microstack.openstack”`  
List OpenStack services: `openstack catalog list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/31c05c90-4bb5-4f5c-9759-d4b3cacc755a)  

Keystone is the OpenStack identity service. It manages domains, projects (which can be used to enable multi-tenancy in OpenStack) and user accounts. Moreover, Keystone provides authentication and authorization functions.  
  
List all users created by Keystone: `openstack user list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/108c24ea-9b5d-4f6a-9f88-efa72713a4f0)  
  
Glance is the OpenStack image service. It manages the catalogue of cloud images that are used as templates for instance provisioning purposes.
  
To list all images uploaded to Glance: `openstack image list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/db5efbd2-0deb-42db-8d63-67bc284079ad)  
  
Neutron is the OpenStack network service. It manages virtual networks, subnets, and routers, as well as security groups and other resources. Neutron provides a programmable layer above common software-defined networking (SDN) solutions, seamlessly integrating with other OpenStack services.  
  
To list all virtual networks created by Neutron: `openstack network list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a279feb5-5d90-4d5e-ba0e-8b893e9e56c4)
  
Nova is the OpenStack compute service. It is responsible for instance scheduling, provisioning and termination. Nova provides a programmable layer above common hypervisors, seamlessly integrating with other OpenStack services.  
  
To list all hypervisors managed by Nova: `openstack hypervisor list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6c9c310a-10cd-4d8d-b4d4-facf013fb999)  
  
### Tutorial 4
To change theme:  
- Hover over drop down menu in top right corner  
- Choose between theme options  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6db92eb5-9f9c-4bb2-8af1-2c4c428636d3)  
  
To add new admin user:  
- Click on "Settings" from top right corner drop down menu  
- Navigate to "Identity">"Users">"Create User"  
- Make sure to add user to the "admin" role
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/7ee7f540-1106-4bfb-9591-8f58e55dd3a1)    
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e75375ff-2128-4f82-8fd0-627b8a4b685c)  
  
Project Menu:  
This menu includes the following sections  
- API Access
- Compute
- Instances
- Images
- Key Pairs
- Server Groups
- Volumes drop down menu
- Network drop down menu
  
Admin Menu:  
This menu includes the following sections  
- Overview
- Compute drop down menu
- Volume drop down menu
- Network drop down menu
- System drop down menu
  
Identity Menu:
This menu include the following sections  
- Projects
- Users
- Groups
- Roles
- Application Credentials
### Tutorial 5
To upload an image to Glance:  
```
openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal
```
  
To list all images: `openstack image list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/db5efbd2-0deb-42db-8d63-67bc284079ad)   
  
To manage images from the OpenStack dashboard:  
- Navigate to "Admin">"Compute">"Images"  
- Click "Create Image"  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f4f333ec-9609-49d6-85c7-712d52e3f7a7)  

Manage flavors through OpenStack client:  
To create the flavor: `openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/34631145-8d65-4fb6-a49b-8f550edab5ec)  

To list all flavors: `openstack flavor list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5cc90ce2-835f-4e12-933c-bed3b2f2a0f4)  
  
Manage flavors through OpenStack dashboard:  
- Navigate to "Admin">"Compute">"Flavors"  
- Click "Create Flavor"  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/79776c1e-e14a-4c63-aa83-4b18dfb8a250)  
### Tutorial 6
To create a new domain: `openstack domain create [DOMAIN NAME]`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/620a8469-3042-4549-816d-926456868238)
  
To list all domains: `openstack domain list`   
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/abc4a4e0-6175-4cea-abb6-6e37810b8b12)
  
To create a new user within a domain: `openstack user create --domain [DOMAIN NAME] --password [PASSWORD] [USERNAME]`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/7d428922-ae0c-4e28-8d7b-731eee921617)  
  
To add admin role: `openstack role add --domain [DOMAIN NAME] --user-domain [DOMAIN NAME] --user admin admin`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/21754fdb-4755-441d-955c-645f9a2ae41e)
  
Create a member role: `oepnstack role create _member_` 
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5e926f69-f3ba-4c8c-a2a2-115b35726e90)
  
To list all roles: `openstack role list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/dedb4c46-7f4d-4a70-8f0f-8f7d8e480c21)
  
To create a project: `openstack project create --domain [DOMAIN NAME] [PROJECT NAME]`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f70b2244-9411-4cd1-ace2-0788e7e02185)
  
To list all projects: `openstack project list --domain [DOMAIN NAME]`    
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/539e5e22-e646-474c-b411-579e4c46c138)
  
Manage projects through the OpenStack dashboard:  
- Navigate to "Identity">"Projects"
- Click "Create Project"
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/999da2f6-66d1-4a13-9727-60196d90f039)
  
To create a group within a domain: `openstack group create --domain [DOMAIN NAME] [GROUP NAME]`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d72276f4-d8b7-4a80-af57-2bdc3260d819)
  
To list all groups within a domain: `openstack group list --domain [DOMAIN NAME]`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d540c05d-c60a-4b7d-8c01-f7c506410b3a)  

Manage users and groups through OpenStack dashboard:  
- Navigate to "Identity">"Users" or "Groups"
- Click "Create User" or "Create Group"  
  
Add a user to a group: `openstack group add user --group-domain [DOMAIN NAME] --user-domain [DOMAIN NAME] [GROUP NAME] [USERNAME]`  
  
To assign the member role to a group within a project: 
```
openstack role add --project [PROJECT NAME] --project-domain [DOMAIN NAME] --group [GROUP NAME] --group-domain [DOMAIN NAME] member
```  
    
Manage membership and assignments through OpenStack dashboard:  
- Navigate to "Identity">"Groups"
- Under "Actions" next to the group name, click "Manage Members"
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/cdf48db4-e4d6-494f-9c31-581b276cff4d)
- Click "Add User" to add a user to a group
The same process can be followed for adding users to a project. Navigate to "Identity">"Projects" to do that.  
### Tutorial 7
Switch to the User Account:  
- Sign into OpenStack > Top Right click “OpenStack RC File”. This will download OpenStack RC File to edit the configuration to setup the User Account.
- Make sure you are signed with the credentials:
- Domain: mydomain
- User: myuser
- Password mypassword
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4080bda6-be8d-4fa2-9a3e-2c8bcea9a2c5)  
  
From there, go into your terminal and type the command: `source ~/Downloads/myproject-openrc.sh`  

Type in _myuser_ password and OpenStack client can now interact with the OpenStack cloud as _myuser_  

Managing Global Resources:  
- This is to manage global resources within OpenStack such as:
- Public Instances
- Images and Flavors 
- External Networks,
- Roles

Within terminal as _myuser_ type the command: `microstack.openstack image list`  
The output should look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5ab250ff-7db0-49e6-af93-5f8631b5b89d)  
  
Within the OpenStack dashboard, it can also be located in the left menu > Images
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/7800a86b-0255-47cd-90fb-51eb11611682)  
  
Managing Tenant Resources:  

Within the OpenStack Client terminal, type the following command to create a new SSH private key pair:  
`microstack.openstack keypair create --private-key ./mykeypair.pem --type ssh mykeypair`

In the “--type ssh” it did not recognize the argument so I opted out of it.

Then you can view the keypair list via this command and get a similar output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/2f7fa58d-3d84-4be1-a0da-9d53c5d27d39)  
  
Through the OpenStack dashboard, the keypair can also be generated, to do that:    
On the left side of the menu > Project > Computer > Key Pairs  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b3ee88e4-1dd9-4418-8ee1-e451b9872b4c)  
  
“Create Key Pair” and set the Key Pair and Key Type similar to below:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6e1805a4-14ce-47bc-938f-2168825f1224)  
  
Create the Key Pair and the Public Key should be created for the “mykeypair”:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/00d94572-86c9-470b-b007-176d1cd49809)  
### Tutorial 8
First log in to either the OpenStack Client via Terminal using the _myuser_ creds.  
Or  
The OpenStack dashboard using Domain, username, and password for _myuser_  

The network will have several resource types that can be explored to have the instances function. Within the dashboard, you can see the network topology via Projects > Network > Network Topology:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/93f14d2d-bcb8-41bc-a73f-bc51472bab8a)  
  
Manage Networks and Subnets:  
In the OpenStack client via the terminal, to create a new network type the command: `microstack.openstack network create mynetwork`   
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/7a224019-1808-488b-a7f3-30199fdf40e1)  
  
Then to see a list of networks created, type the command: `microstack.openstack network list`  
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/77b4d9cb-2d01-4961-a36b-e3d712283649)  
  
To create the subnet, type out the command and replace the addresses with addresses relevant to your network:  
```
microstack.openstack subnet create –network mynetwork -subnet-range 192.168.0.0/24 –allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet
```
  
The output will be similar looking to the network command, except with your subnet:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a5f6e6fd-a82c-4d01-b718-2c9d0c8118c4)  
  
You can also see the list of subnets with this command: `microstack.openstack subnet list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/411bbce4-bfd8-4b19-b7e7-bf5b508d040e)  
  
Within the OpenStack dashboard, go to Projects > Network > Networks and “Create a New Network”  
Name your network and make sure “Create Subnet” is checked:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6ec2edab-fea8-4614-b8a0-54233e0b8745)  
  
Setup the Subnet similar to below:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/09660bbd-4db0-43f3-b3c6-7db5ce93c643)  
  
Set within the “Subnet Details” give the “Allocation Pools” and DNS Servers:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/37ed5165-7482-4f67-b1cc-1c1b52b0096c)  
  
Once configured, click “Create” and the network will be created:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/2d8f89e2-493c-4db7-be99-1e2d27057dea)  
  
Manage Routers:  
To create a router in the OpenStack Client, type the command: `microstack.openstack router create myrouter`  
Change _myrouter_ to the name of the router you want it to be  
  
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6a716108-1ebe-4c77-ba06-f14d1ec4bb96)  
  
To view the router list, type the command: `microstack.openstack router list`  
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/cdaddf7c-afe5-4ea0-aeee-b4c2dea5faac)  
  
You can set the external gateway for the network with the command: `microstack.openstack router set --external-gateway external-network myrouter`  
Then you can assign the subnet for your router with the command:  `microstack.openstack router add subnet myrouter mysubnet`  
In the OpenStack dashboard, go to Project > Network > Routers and “Create Router”  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b297e829-8835-4b40-b96e-de2a2709f154)  
  
Similar to the setup via terminal, set the Router Name to whatever you desire, select an external network, and then click “Create Router” once you’re done.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/99d1575b-12aa-4b16-9661-1ff9de9f8047)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/53c89be4-4402-412b-bfd6-205b861a3fe9)  
  
From here, you need to set the interfaces. Click on the name of the router > Go over to the Interfaces tab, and click “Add Interface”  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f4e653a7-2cc1-4518-84e1-459ed894b731)  
  
Select your subnet and then submit:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c66b77c5-b0cc-4099-8898-5ef18c5bcad7)  
  
Manage Floating IPs:  
To manage floating IPS within OpenStack Client, type the command: `microstack.openstack floating ip create external-network`  
Replace external-network with your external network  
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/3ee71cba-da08-45e1-8184-68d501f24342)  
  
To see a list of the floating IPs, type the command: `microstack.openstack floating up list`  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/39e698d2-2159-4c71-8b76-aec127c19963)  
  
Within OpenStack dashboard, go to Projects > Network > Floating IPs and click “Allocate IP to Project”:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/0841e179-b0da-41c6-8314-f8b41628838b)  
  
Then, allocate the IP for your external network:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/dd3ec08b-a999-4ef1-84f3-df6459cc8082)  
  
Managing Security Groups:  
To create Security Group via OpenStack Client, type the command: `microstack.openstack security group create mysecuritygroup`  
Replace _mysecuritygroup_ with the name of your security group  
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/baf0bbc9-66ef-45ec-8df7-041bc71b4ab0)  
  
To view the security groups, type the command: `microstack.openstack security group list`  
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e72230a1-342f-4118-8318-e8a844c02990)  
  
To then add a rule to the security group type the following command, and change rule to suite your needs:  
```
microstack.openstack security group rule create –remote-ip 0.0.0.0/0 –dst-port 22:22 –protocol tcp –ingress mysecuritygroup
```
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9e390e35-1366-4c01-8cec-4447c7e43dda)  
  
To view all the security group rules, type the command: `microstack.openstack security group rule list mysecuritygroup`  
And the output should be similar to this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/096bf448-c32c-4302-a58b-e6654429bd29)  
  
Within the OpenStack dashboard, go to Projects > Network > Security Groups and “Create a Security Group”:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/474f642d-b007-4d66-a251-23105a42079d)  
  
Name your security group and click “Create Security Group”  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/8d5f4e6a-a7d8-481a-a15c-9eefb4f03344)  
  
Within the “Manage Rules” choose the rule named “SSH” and then click “Add”  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/3d9fe633-8e71-47fb-a20c-34d8bdc9978f)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/50494e06-029a-4f76-a6c7-1da3b8d9f077)  
### Tutorial 9
Launch Instances:  
You can launch multiple instances simultaneously within OpenStack. Type the command:  
```
microstack.openstack server create –flavor myflavor –image cirros –network mynetwork –key-pair mykeypair –min 2 –max 2 myinstances
```  
You change the arguments to your environment such as the cirros being ubuntu or network being something else  
Output:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/0eb87146-ad8c-4b02-b5aa-4535d411c5b4)  
  
You can see the list of instances with the command:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c760435a-7852-44a7-a28c-ed24428db5f4)  
  
Within the OpenStack dashboard, go to projects > Computer > Instances  and Click “Launch Instance”   
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/321fd45d-0d2f-4c01-84e7-a7febeff31a4)  
  
Name the Instance and set the count to “2”:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f635f25f-956b-46ae-80d1-e8ee643c7227)  
  
Source should be set similar to this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/93d7c1ac-d608-4687-8c7a-209cd64d0ba8)  
  
Select UP for “myflavor” within Flavor:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/07a187f7-d351-4098-99ad-bd7779991aa4)  
  
Select UP on “mynetwork” within Network:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4b623dda-6a5e-4220-8001-7e61256ffe3c)  
  
Finally click “Launch Instance,” the rest can be configured, though the defaults should work fine:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/915d6082-8dca-465c-bfa0-5678be7679ec)  
  
Associate Floating IP:  
To associate floating IP with OpenStack Client, type the commands:  
`IP=$(microstack.openstack floating ip list | tail -n 2 | head -n 1 | awk ‘{print $4}’)`  
`microstack.openstack server add floating ip myinstance-1 $IP`  
  
Within the OpenStack dashboard, go to project > Computer > Instances and click the arrow in the actions section for the Instance. Within the Actions, choose Associate Floating IP.  
  
Select the IP Address for the Floating IP and click “Associate”:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/254fda31-dad5-430b-b195-7a369c8420a9)  
  
Attach Security Group:  
To attach a security group via OpenStack Client, type the command:  
```
microstack.openstack server add security group myinstance-1 mysecuritygroup
```  
Replace with appropriate instance and security group
  
To edit the security group within the OpenStack dashboard, go to Project > Computer > Instances and go over to Actions. Click the arrow and select “Edit Security Groups”.  
From here, Add or Subtract the Security Groups you want for each Instance:  
  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e023eb7d-3721-4022-9ef7-e31aed0109ce)  
  
To SSH into an instance:  
`IP=$(openstack floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`  
`ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP`  
  
To delete an instance: `microstack.openstack server delete [INSTANCE NAME]`  
  
To delete an instance in the dashboard: 
- Navigate to "Project">"Compute">"Instances"
- Under the "Actions" column selected "Delete Instance"
- Lastly, click "Confirm Delete Instance"  
## Milestone 10 - OpenStack and Windows
Sean Barrick and I worked on this project together. Our writeup is on his Github page, linked [here](https://github.com/seabar24/SYS-350/wiki/Milestone-10)
## Milestone 11 - HyperV
### Installing HyperV
1. Within Server Manager, navigate to Manage > Add Roles and Features
2. Add HyperV role  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b9afb472-cd24-42fb-a367-17bce0031bf5)
### Configuring Virtual Switches within HyperV
Add two virtual switches, one WAN and one LAN. These will be used for the VMs to connect to the internet.  
WAN Configuration:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/673a313e-b12c-4e7f-9a4f-25c7102e340d)  
  
LAN Configuration:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9d7c9d33-0e4f-4175-aac3-d4cf5bfbbc6f)  
### Installing WAC
On our Windows 2019 server machine:  
1. Navigate to https://aka.ms/WACDownload
2. Use default settings and complete installation
### Windows 11 HyperV Host Configuration
1. Download file from Windows official documentation: https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/
2. Unzip download
3. Create New Virtual Machine through HyperV Manager
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9a5a9f7e-f536-4376-a018-720ad7a2b1b9)  
Give it a name:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/eb8bcfab-aba2-4262-9ca3-847e5fb4c4cf)  
Specify "Generation 2":  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/19d7c4da-c996-45f4-82df-0d352c06e4c6)  
Give 8GB of RAM:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/37260bcd-b23e-4b0e-910a-dc52a8c727d2)  
Specify network interface:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/fd7c5161-ed15-423c-ad1c-ca653d56e463)  
Select "Use existing VHD" and point to the VHD downloaded from Microsoft:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b6806606-cbd8-442a-ae2f-7771a45d3da9)   
Summary should look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/48b12a18-c573-4997-b326-f719da81f1b3)  
### Configuring pfSense Firewall VM
1. Download pfSense ISO file
2. Use same process as before to create this VM, use below properties
Name: fw-super5  
Generation: 2  
Startup Memory: 1024MB  
Networking: WAN (LAN interface will be added after creation)  
Connect VHD: Create (use default settings, just press "Next")  
Installation Options: Use bootable image file (browse for the pfSense ISO)  
Summary should look like this:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/1def5c1c-d385-4b07-aeec-3a20e3aad6f7)  
  
4. Right click on VM and navigate to settings
5. Click "Add Hardware" and add a second network adapter for LAN  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/af4efd0b-d71a-4bd6-b3ed-7034e5d200fc)  
6. Boot VM and use all default installation settings
7. Assign IPs to interfaces, WAN will be assigned from class sheet, LAN is chosen  
Make sure to assign the class upstream gateway: 192.168.7.250  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6f7308a8-6827-47a7-949a-b4b87f7d8dfc)  
8. Navigate to pfSense Web GUI to complete setup wizard
9. Only make changes specified here
Hostname: fw-super5  
Domain: cole.local  
Primary DNS: 192.168.4.4  
Secondary DNS: 192.168.4.5  
Uncheck "Block bogon networks"  
Reload Firewall via GUI  
10. Configure pfSense DHCP Server with following settings
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/fcdf9df0-0cfb-4d98-96d5-0dbd6ee5bde9)  
Add DNS server pointing to firewall  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/74483d3f-f784-4d63-881f-7d589baac049)  
Click "Save"
Reload Firewall via GUI  
11. Configuration is complete, machine on LAN will now be able to receive a DHCP address and route through the gateway
## Milestone 12 - HyperV Linked Clones and Automation
The following PowerShell commands were used to complete this milestone:  
Shut off a VM: `Stop-VM -Name "[VM NAME]" -TurnOff`  
Start a VM: `Start-VM -Name "[VM NAME]"`  
Create a checkpoint (snapshot): `Checkpoint-VM -Name "[VM NAME]" -SnapshotName "[SNAPSHOT NAME]"`  
Switch a VM to a different network adapter: `Get-VM -Name "[VM NAME]" | Get-VMNetworkAdapter | Connect-VMNetworkAdapter -SwitchName "[ADAPTER NAME]"`  
  
Script to create a linked clone [here](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS350/HyperVLinkedClone.ps1). Special thanks to [this](https://www.batorfi.nl/2017/02/linked-clones-in-hyper-v.html) person for their work creating linked clones in HyperV using PowerShell.




