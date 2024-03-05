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
## Week 2 - vCenter
Configuring vsphere this week was very straight forward. Below are my screenshots outlining this process.  
  
I will only specify fields that need to be changed in the setup wizard. Assume defaults if nothing is specified.  

1. Mount the VMware-VCSA ISO to mgmt:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/1d4ca153-1e4d-43e7-9088-2748e51656b1)
  
2. Run the installer:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f6fa6ef1-a319-4a2b-ab56-94c9a92339ec)  
  
3. Click Install and agree to end user license agreement
4. Server deployment target  
ESXi host: 192.168.7.16 (your ESXi host)  
HTTPS Port: 443  
User: root  
Pass: _______  
  
5. Set up vCenter Server VM  
VM name: vcenter  
Root password: ________  
  
6. Select deployment size  
Leave default  
  
7. Select datastore  
Select the larger datastore  
  
8. Configure network settings  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/45f6106a-8fee-455f-acf5-4e9805211822)  
  
9. Run Installer  
  
10. Stage 2: Set Up vCenter Server  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/5194be35-8429-4c17-a55f-ee87d51806ad)  
  
11. SSO Configuration  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4cd2d410-3d73-48c0-9bd3-436791d9ced1)  
  
12. Configure CEIP
Uncheck box to opt out  
  
13. Click finish and let run

14. Access GUI  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/507032cc-6e32-4347-8f4e-23ab15f45041)  
  
15. Right click on vcenter.cole.local -> New Datacenter  
16. IP: 192.168.7.16 (ESXi host)  
17. Enter root login  
18. Virtual machines should auto populate, this is a sign it was done properly  
19. Review and finish
20. VMs should now show up in the vSphere Client home page  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/95347c53-29c0-46ec-b453-37326889465b)
## Week 4 - Center AD Integration, PowerCLI and Linked Clones
Install ADCS-Cert-Authority:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/37b73cd3-5efe-439a-b0a6-5706060d80f1)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/cf35ff21-d4bc-480f-8d19-c981e46c2324)  
  
Create following OU structure:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/bd467735-034c-4697-8f5b-743c6a068842)  
  
Join vCenter to domain:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e902e226-aac3-41ea-ad95-2d2ebd5fc712)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/46ddfb14-aeda-4cc7-ba6e-5126fe9d4cd2)  
  
Reboot the node:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/4bb3d368-3253-413d-bc83-75753d40bdd9)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/dafe45e4-283a-4754-bf9d-0dd05c6dc194)  
Rebooting can take up to 15 minutes  
  
Use the following command to view the cert:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/951c581f-43b6-44ea-9cd8-2bb711267d60)  
  
Copy the cert to a file named ldap.cert:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/cdaa69eb-6108-40cc-b02a-62fc358aad3a)  

Back in the vSphere Client, add Identity source:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/3479b53d-efa7-4e78-8ea2-eec3909d50cb)  
  
Edit Administrators group in Single Sign On:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/97a31771-7b33-4a0d-80e7-6c64e93fd981)  
  
Log in with Domain user:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/f0205ae5-88f7-4879-b69b-4ea7b8d6910b)  

### Installing Ansible and dependencies  
This is done on mgmt  
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
### Installing PowerCLI and dependencies 
```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/9d847b08-2750-4d49-8d10-8aa4a6941862)  
  
Add PowerCLI libraries:  
```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```
Other useful software:  
```
sudo apt install remmina onboard
sudo snap install code --classic
```
### Script to Create Base VMs and Linked Clones
Thanks to help from [Green Mountain Cyber](https://greenmountaincyber.com/) for the inspiration on these scripts.  
I wrote and used [this script](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/cloner.ps1) to create base VMs.  
I wrote and used [this script](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/linkedcloner.ps1) to create a linked clone.  

### Reflection
This week I dove deeper into the automation side of the course. I am really enjoying scripting in Powershell and I feel that I am getting more competent with writing my own scripts very quickly. I look forward to editing the scripts I am writing to make them more efficient and powerful as I learn more.
## Week 5 and 6 - 480-utils.psm1
### Building the Module
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/bee26933-499a-43b7-b551-4a7bddd9ef7a)
  
From the VSCode powershell terminal run: `code $profile`  
This will open this file shown in the screenshot below  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/6be85737-792e-4acf-8553-4254870e60ca)  
Use the following code inside the above file to point to the location of your module: 
```
$env:PSModulePath = $env:PSModulePath + ":/path_to_module"
```
  
Use the following code to "refresh the modules":  
```
Import-Module 'name_of_module' -Force
```
Code for this week is stored in this repository and linked below  
Driver: [here](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/480driver.ps1)  
.psm1: [here](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/modules/480-utils/480-utils.psm1)  
.psd1: [here](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/modules/480-utils/480-utils.psd1)  
JSON: [here](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/480.json)  
## Milestone 6 - Blue Network and VyOS Provisioning with Ansible
### 6.1 - Blue Networking
The first function I created is for adding a new Virtual Switch and Port Group. This code is linked [here](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/modules/480-utils/480-utils.psm1) and outlined below.
```
function 480newNet()
{
    # Prompt the user if they want to create a new network
    $promptNewNetwork = Read-Host "Would you like to create a new network? (Y/n)"

    if ([string]::IsNullOrEmpty($promptNewNetwork) -or $promptNewNetwork -eq "Y") {
        # Create a new network (virtual switch and portgroup
        $newNetwork = Read-Host "Enter the name of the new network"
        New-VirtualSwitch -Name $newNetwork -VMHost $conf.esxiHost
        New-VirtualPortGroup -VirtualSwitch $newNetwork -Name $newNetwork

        # Print success report
        Write-Host "`nNew network named $newNetwork has successfully been created, review details above" -ForegroundColor Green

    } elseif ($promptNewNetwork -eq "n" -or $promptNewNetwork -eq "N") {
        # Print exit message and exit the script
        Write-Host "Exiting..." -ForegroundColor Yellow
        Exit

    } else {
        Write-Host "Invalid input. Please enter 'Y' to create a new network or 'N' to skip." -ForegroundColor Yellow
        480newNet  # Call the 480newNet function to allow the user to try again
    }
}
```
  
The second function is for displaying networking information about either an individual VM or all of them:  
```
function 480getIP()
{
# Thanks users "mcity" and "LucD" on the forum linked below for helping with this function
# https://communities.vmware.com/t5/VMware-PowerCLI-Discussions/Get-List-of-IP-addresses-for-each-VM/td-p/2238590

    # Prompt the user if they want to see networking details
    $promptDetails = Read-Host "Would you like to see networking details of a certain machine? (Y/n)"

    if ([string]::IsNullOrEmpty($promptDetails) -or $promptDetails -eq "Y") {
        # Prompt the user to select a VM
        $getName = Read-Host "Enter a VM name to see details (ENTER for all)"

            # If $getName is empty or null, retrieve networking details for all VMs
            if([string]::IsNullOrEmpty($getName)) {
                $outputDetails = foreach($vm in Get-VM){
                    $obj = [ordered]@{
                        Name = $vm.Name
                        "MAC Address" = (Get-NetworkAdapter -VM $vm | Select-Object -ExpandProperty MacAddress -First 1)
                        "IP Address" = $vm.Guest.IPAddress[0]
                    }              
                    New-Object PSObject -Property $obj                           
                }
                $outputDetails
            }

            else {
                #Return the networking details of the selected VM
                Get-VM -Name $getName | Select-Object Name, @{N="MAC Address";E={@(Get-NetworkAdapter -VM $getName | Select-Object -ExpandProperty MacAddress -First 1)}}, @{N="IP Address";E={@($_.guest.IPAddress[0])}}
            }

        } elseif ($promptDetails -eq "n" -or $promptDetails -eq "N") {
            Write-Host "Exiting..." -ForegroundColor Yellow
            Exit

        } else {
            Write-Host "Invalid input. Please enter 'Y' to see details or 'N' to skip." -ForegroundColor Yellow
            480getIP  # Call the 480newNet function to allow the user to try again
        }
}
```
### 6.2 - fw-blue and more utility functions
I started by cloning my base VyOS firewall and creating a new linked clone called fw-blue. The output of my script is shown in the following screenshots.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a72f69f0-1ec4-42c1-a707-612f40bbab07)  
  
**Deliverable 3: I created a function that will stop or start a chosen VM**
```
function 480startStop()
{
    # Prompt the user if they want to start or stop a VM
    Write-Host "`nThis is the current powerstate of the VMs"
    Get-VM

    $promptStartStop = Read-Host "`nWould you like to start or stop a VM? (Y/n)"

    if ([string]::IsNullOrEmpty($promptStartStop) -or $promptStartStop -eq "Y") {
        # Prompt the user to select a VM
        $vmName = Read-Host "Enter the name of the VM you would like to start or stop"

        # Prompt the user to select an action
        $action = Read-Host "Would you like to start or stop the VM? (start/stop)"

        # Start or stop the selected VM based on user input
        if ($action -eq "start") {
            Start-VM -VM $vmName
            Write-Host "`n$vmName has been started" -ForegroundColor Green

        } elseif ($action -eq "stop") {
            Stop-VM -VM $vmName
            Write-Host "`n$vmName has been stopped" -ForegroundColor Green

        } else {
            Write-Host "Invalid input. Please enter 'start' or 'stop'." -ForegroundColor Yellow
            480startStop  # Call the 480startStop function to allow the user to try again
        }

    } elseif ($promptStartStop -eq "n" -or $promptStartStop -eq "N") {
        Write-Host "Exiting..." -ForegroundColor Yellow
        Exit

    } else {
        Write-Host "Invalid input. Please enter 'Y' to start or stop a VM or 'N' to skip." -ForegroundColor Yellow
        480startStop  # Call the 480startStop function to allow the user to try again
    }
}
```
  
**Deliverable 4: I created this function that will change the network adapter on a chosen VM**
```
function 480setNetwork()
{
    # Prompt the user if they want to change the network of a VM
    $promptChangeNetwork = Read-Host "Would you like to change the network of a VM? (Y/n)"

    if ([string]::IsNullOrEmpty($promptChangeNetwork) -or $promptChangeNetwork -eq "Y") {
        # Prompt the user to select a VM
        $vmName = Read-Host "Enter the name of the VM you would like to change the network for"
        Write-Host "`nThe current network adapter(s) for $vmName"
        Get-NetworkAdapter -VM $vmName
        $networkAdapters = Get-NetworkAdapter -VM $vmName

        # Prompt the user to select a network adapter
        $adapterIndex = Read-Host "`nEnter the index of the network adapter you would like to change (1 to $($networkAdapters.Count))"

        if ($adapterIndex -ge 1 -and $adapterIndex -le $networkAdapters.Count) {
            $selectedAdapter = $networkAdapters[$adapterIndex - 1]

            # Prompt the user to select a network
            $networkName = Read-Host "`nEnter the name of the network you would like to change to"

            # Change the network of the selected network adapter
            $selectedAdapter | Set-NetworkAdapter -NetworkName $networkName
            Write-Host "`n$vmName network adapter $($adapterIndex) has been set to $networkName" -ForegroundColor Green
        } else {
            Write-Host "Invalid input. Please enter a valid index." -ForegroundColor Yellow
        }

    } elseif ($promptChangeNetwork -eq "n" -or $promptChangeNetwork -eq "N") {
        Write-Host "Exiting..." -ForegroundColor Yellow
        Exit

    } else {
        Write-Host "Invalid input. Please enter 'Y' to change the network or 'N' to skip." -ForegroundColor Yellow
        480setNetwork  # Call the 480setNetwork function to allow the user to try again
    }
}
```
### 6.3 Ansible Ping
I started by install Ansible on my mgmt machine:  
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
I ran into an issue where I needed to disable host key checking within Ansible to allow SSH connections with a password. In a production environment it would be better to use keys here, but for the sake of this lab I am going to disable host key checking.  
  
Add the following to `/etc/ansible/ansible.cfg`:  
```
[defaults]
host_key_checking=False
```
  
Now run the following commands:  
`ansible_ssh_extra_args='-o StrictHostKeyChecking=no'`  
and  
`ansible_ssh_common_args='-o StrictHostKeyChecking=no'`  
  
Test with an ansible ping:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/3d7924fe-960b-49f7-aa14-991e2ed66cf7)




