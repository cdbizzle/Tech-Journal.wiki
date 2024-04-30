## Milestone 1 | Bare Metal 1 - ESXi Setup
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
## Milestone 2 - AD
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
## Milestone 3 - vCenter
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
## Milestone 4 - Center AD Integration, PowerCLI and Linked Clones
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
## Milestone 5 - 480-utils.psm1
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
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/557ce0c5-c82a-4e4e-8c3a-27626cfa89bf)
### 6.4 - VyOS Configurations
Last step of this milestone is to fully automate the configurations for the new VyOS firewall.  
First step, build a standard config file on fw-blue to see what the final product should look like. I did this by manually typing in all the VyOS commands needed to set up the machine. With this done, I was able to navigate to `/config/config.boot` copy that file over to my mgmt machine to start to build out the automation. This `config.boot` file looked like this when I was done:  
```
 interfaces {
     ethernet eth0 {
         address 10.0.17.200/24
         hw-id 00:50:56:8f:4e:16
     }
     ethernet eth1 {
         address 10.0.5.2/24
         hw-id 00:50:56:8f:7f:80
     }
     loopback lo {
     }
 }
 nat {
     source {
         rule 10 {
             outbound-interface eth0
             source {
                 address 10.0.5.0/24
             }
             translation {
                 address masquerade
             }
         }
     }
 }
 protocols {
     static {
         route 0.0.0.0/0 {
             next-hop 10.0.17.2 {
             }
         }
     }
 }
 service {
     dns {
     }
     ssh {
         listen-address 0.0.0.0
     }
 }
 system {
     config-management {
         commit-revisions 100
     }
     conntrack {
         modules {
             ftp
             h323
             nfs
             pptp
             sip
             sqlnet
             tftp
         }
     }
     console {
         device ttyS0 {
             speed 115200
         }
     }
     host-name fw-blue
     login {
         user vyos {
             authentication {
                 encrypted-password [REDACTED]
             }
         }
     }
     name-server 10.0.17.4
     ntp {
         server time1.vyos.net {
         }
         server time2.vyos.net {
         }
         server time3.vyos.net {
         }
     }
     syslog {
         global {
             facility all {
                 level info
             }
             facility protocols {
                 level debug
             }
         }
     }
 }
```
  
This screenshot shows my `fw-blue_vars.txt file`. The first IP (in red) is the IP of the target machine:    
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/bfe9ac4d-37d0-4d34-9b69-f58fd5b7a630)

I then replaced all of the relevant values in the `config.boot` file with the variables from my `fw-blue_vars.txt` file. This created my `config.boot.j2` file which is shown below:  
```
interfaces {
    ethernet eth0 {
        address {{ wan_ip }}/24
    }
    ethernet eth1 {
        address {{ lan_ip }}/24
    }
    loopback lo {
    }
}
nat {
    source {
        rule 10 {
            outbound-interface eth0
            source {
                address {{ lan }}
            }
            translation {
                address masquerade
            }
        }
    }
}
protocols {
    static {
        route 0.0.0.0/0 {
            next-hop {{ gateway }} {
            }
        }
    }
}
service {
    dns {
        forwarding {
            allow-from {{ lan }}/24
            listen-address {{ lan_ip }}
            system
        }
    }
    ssh {
        listen-address 0.0.0.0
    }
}
system {
    config-management {
        commit-revisions 100
    }
    conntrack {
        modules {
            ftp
            h323
            nfs
            pptp
            sip
            sqlnet
            tftp
        }
    }
    console {
        device ttyS0 {
            speed 115200
        }
    }
    host-name {{ hostname }}
    login {
        user vyos {
            authentication {
                encrypted-password {{ password_hash }}
            }
        }
    }
    name-server {{ nameserver }}
    ntp {
        server time1.vyos.net {
        }
        server time2.vyos.net {
        }
        server time3.vyos.net {
        }
    }
    syslog {
        global {
            facility all {
                level info
            }
            facility protocols {
                level debug
            }
        }
    }
}


// Warning: Do not remove the following line.
// vyos-config-version: "bgp@3:broadcast-relay@1:cluster@1:config-management@1:conntrack@3:conntrack-sync@2:container@1:dhcp-relay@2:dhcp-server@6:dhcpv6-server@1:dns-forwarding@3:firewall@9:flow-accounting@1:https@4:ids@1:interfaces@26:ipoe-server@1:ipsec@10:isis@2:l2tp@4:lldp@1:mdns@1:monitoring@1:nat@5:nat66@1:ntp@1:openconnect@2:ospf@1:policy@5:pppoe-server@6:pptp@2:qos@1:quagga@10:rpki@1:salt@1:snmp@2:ssh@2:sstp@4:system@25:vrf@3:vrrp@3:vyos-accel-ppp@2:wanloadbalance@3:webproxy@2"
// Release version: 1.4-rolling-202301010411
```
  
Next, I created the `vyos-config.yml` file. This file is used by Ansible to execute the playbook.  
```
- name: vyos network config
  hosts: vyos
  vars_prompt:

  - name: password
    prompt: Enter your new vyos password
    private: true
  tasks:
    - name: Set the password hash fact
      set_fact:
        password_hash: "{{ password | password_hash('sha512') }}"
    - name: load vyos config from template
      become: yes
      template:
        src: config.boot.j2
        dest: /config/config.boot
        mode: "0775"
        owner: root
        group: vyattacfg
    - name: bounce and end
      become: yes
      shell: nohup bash -c "/usr/bin/sleep 10 && /usr/sbin/shutdown -r now" &
```
  
With the three crucial files (config.boot.j2, fw-blue_vars.txt and vyos-config.yml) created, and in the same directory, the Ansible playbook is ready to go. Successful output is shown below along with the command used to achieve it:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/e12a9286-2b33-4f45-bcd2-47e3101cabc9)
## Milestone 7 - Deploying and Post Provisioning of BlueX Linux Servers
### 7.1 - Create a Rocky 9 Base VM
1. To start, I downloaded the Rocky Linux 9.3 x86_64 minimal ISO from [rockylinux.org/download](https://rockylinux.org/download).  
2. After adding this ISO to datastore2, I created a new VM with the following configurations:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/98a70369-ca42-4ff0-aaac-cd02e1a6a2bd)
  
3. Next, I followed the installation prompts making sure to add a new administrator user.  
4. Once installed, I ran the following script (linked [here](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh)) to prepare the VM for it's "Base" snapshot.  
5. The script should complete and shut the machine down when it is complete. At this point I took a snapshot called "Base".  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/64caa125-456d-4ae4-ae78-0294fb619be8)  
### 7.2 - DHCP Services on fw-blue and a static route on fw
First step was creating a static route on _fw_ for 480-WAn traffic destined to the blue network is routed to fw-blue's eth0 interface. For this I needed to create a "gateway" and then a static route within the pfSense web GUI.  
1. Create the gateway using the following configurations:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/06f48d71-6cbf-4969-a681-96745afe5b08)  
  
2. Create the static route using the following configurations:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/66652c0d-fc30-40c9-b1b1-10a285f495f3)  
 
3. Now using ansible I created a DHCP pool on fw-blue. The following files were used for this processes:  
Inventory: [fw-blue_vars.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/fw-blue_vars.yml)  
Playbook: [vyos-blue.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/vyos-blue.yml)  
Configurations on fw-blue should now show:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/b673dd06-722e-43a1-a30f-2ec5caa2e820)  
  
4. At this point I cloned my Rocky base VM 3 times to create 3 new Rocky VMs named rocky01, rocky02 and rocky03. These were all put on the BLUE network and powered on. All 3 new VMs should pick up a DHCP address from the new DHCP pool:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/8575a1f4-70f0-49e0-a232-f1dea42cab39)  
### 7.3 - Post Provisioning Rocky VMs with Ansible
For this step I used the following files with ansible to accomplish a handful of tasks. Add a public key for my named user, create a sudoers drop-in file for no password elevation to root by my named user, change the hostname, change the DHCP IP address to static. This files are linked below.  
  
Inventory: [linux.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/linux.yml)  
Playbook: [rocky-playbook.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/rocky-playbook.yml)  
Command used: `ansible-playbook -i linux.yml --ask-pass rocky-playbook.yml -K`  
### 7.4 - Post Provisioning Ubuntu VMs with Ansible
To accomplish the same tasks from 7.3 but with Ubuntu, not Rocky, I used these two files linked below with ansible.  
Inventory: [linux.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/linux.yml)  
Playbook: [ubuntu-playbook.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/ubuntu-playbook.yml)  
Command used: `ansible-playbook -i linux.yml --ask-pass ubuntu-playbook.yml -K`  
## Milestone 8 - Putting the Sec in DevSecOps
For this milestone I build an Ansible playbook for installing [Impulse XDR](https://github.com/bgenev/impulse-xdr) on a manager box and a different playbook for agent/asset boxes.
### 8.1 - Building the Manager Playbook
Using the [official documentation](https://impulse-xdr.com/docs/get-started/install_manager) I built out each tasks in the playbook to run as efficiently as possible.  
  
Inventory: [impulse.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/impulse-xdr/impulse.yml)  
Playbook: [manager-playbook.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/impulse-xdr/manager-playbook.yml)  
Command used: `ansible-playbook -i impulse.yml --ask-pass manager-playbook.yml -K`  
  
I ran into one main issue while building this playbook. The task called "install impulse xdr manager" was giving me trouble as this involved running a command that spawned three y/n prompts. To solve this, I tried using "except" and [Ansible's build in expect module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/expect_module.html) but had no luck. Using the "expect" function, I was able to get the commands to run successfully and reply to the prompts automatically, but the task would hang and never complete, even if in the background things were going to plan. Ultimately, this required some editing of on of the scripts that ran during this task. I essentially just removed the prompt functionality from the installer script, and this ran perfectly without the need to use "except".  
### 8.2 - Building the Agent Playbook
This playbook was much more straight forward due to the convenient installation functionality of the agent packages for Impulse XDR (thanks devs). 
  
Inventory: [impulse.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/impulse-xdr/impulse.yml)  
Playbook: [agent-playbook.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/impulse-xdr/agent-playbook.yml)  
Command used: `ansible-playbook -i impulse.yml --ask-pass agent-playbook.yml -K`  
  
As shown in the screenshot below, this playbook relies on some unique variables assigned in the `impulse.yml` inventory file. These variables, "asset" and "preshare" are generated within the Impulse XDR web interface and are used in the agent installation process. The second screenshot shows where this originate when you are adding a new agent to the environment.   
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/2b86fb83-6ec2-46f3-9c31-dc034e055541)  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/c5a71def-b3ea-4c84-9c98-e3a0f4eeaef1)  
## Milestone 9 - blue.local
In this milestone I configured a Windows domain controller on my blue network. The following documentation outlines my steps taken.
### 9.1 - Server Core Linked Clone
I started by deploying a linked clone of my Windows Server base image. I named this dc-blue and dropped it on the blue network. The next step was to network this box. By default it picked up a DHCP address, but since it is becoming a domain controller, I statically assigned it. Linked [here](https://github.com/cdbizzle/Tech-Journal/blob/a09dd355746eefda71974f4d0960391914cc8b65/SYS480/modules/480-utils/480-utils.psm1#L371) is my code to the 480setWinIP function that I created to statically assign networking information. This code is also shown in the screenshot below.  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/7e340137-b3fa-414c-8e58-5b540d365058)  
### 9.2 - ADDS Deployment
For this chunk of the milestone I built an Ansible playbook to set a local admin password, set the hostname (and reboot), create a new forest/domain named blue.local and create an OU structure. Linked below are the files needed to run this playbook:  
  
Inventory: [windows.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/windows.yml)  
Playbook: [windows-playbook.yml](https://github.com/cdbizzle/Tech-Journal/blob/master/SYS480/windows-playbook.yml)  
Command used: `ansible-playbook -i windows.yml --ask-pass windows-playbook.yml -K`  
## Milestone X - FOG
In this milestone I configured a Fog server
### Prep
- "Rocky 8 Minimal" VM with 2 CPU, 2GB RAM, add a 2nd hard disk (~40GB thin provisioned each disk)
- Install OpenSSH
- Create a sudo user
- Assign hostname (fog)
- Assign static IP (10.0.17.5 on 480-WAN network)
- Add A and PTR records

Configure the second disk:  
- Elevate to root: `sudo -i`
- Confirm there are 2 disks: `fdisk -l`
- Configure second disk: `fdisk /dev/sdb`
- Select `n` for new partition and select all defaults
- Write the partition: `w`
- Confirm new partition: `fdisk -l` look for "/dev/sdb1"
- Format partition: `mkfs.ext4 /dev/sdb1`
- Create /images directory: `mkdir /images`
- Edit file: `vim /etc/fstab` to append the following line  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/58369936-f0f9-42ef-af99-24e012c5bdb4)  
- Mount: `mount -a`
  
Install FOG:
- Clone project: `https://github.com/FOGProject/fogproject.git`
- Turn SELinux off: [link to guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/using_selinux/changing-selinux-states-and-modes_using-selinux#Enabling_and_Disabling_SELinux-Disabling_SELinux_changing-selinux-states-and-modes)
- Change directory: `cd fogproject/bin`
- Run installer: `sudo ./installfog.sh`
- Select the following configurations:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/a889ad77-44e9-4b8d-a74d-493453a56b46)  
- Once met with "You still need to install/update your database scheme", open a new terminal window, edit /images directory permissions and firewall-cmd services to meet the following screenshot:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/49012b9c-5320-498c-9b08-8e13aff5ec9d)  
- Go back to link in installer script window: navigate to the link shown and run the "Install/Update Now" prompt
- Press "Enter" on install script window
- This can take some time, make sure to enter a root password when prompted
- The server is now reachable through the web GUI
  
Image Capture Tasks:
- Add DHCP Scope Options:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/2a5e7a1c-10ea-4102-a570-02c83056e751)  
- Once you have a VM to capture, shutdown, go into "Edit Settings->VM Options->Boot Options":  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/d76bc4de-5473-4365-8587-82033883a085)  
- Within FOG web GUI:  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/ba5aa138-2f55-4811-a746-f9567d24cbbb)  
- Boot up and select "EFI Network":  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/69344a6e-c950-416b-a916-26b94819f9c4)  
- Select "Quick Registration and Inventory":  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/ab870ed9-9d24-457e-aeb4-fa3d0a48bf11)  
- Once it completes, shut the machine down before it boots up
- Host should now show up in web GUI:   
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/379de053-7b07-4a9b-935c-ae5f1f30cf8f)  
- Click yellow "Capture" button
- Fill out form:
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/8e08964c-4a43-4bc3-9fc6-73f282809b3e)  
- Boot back into EFI Network, and let the capture complete, should show: 
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/cb450153-7ebf-43e9-a7ef-057986a70bed)  
  
Deploy:
- Create a new VM with enough disk space
- Boot Options: check the box  
![image](https://github.com/cdbizzle/Tech-Journal/assets/71033480/53d0ba4f-22b9-4947-9f41-3ca1f8dfc609)  
- Power machine on, select EFI Network
- Select "Deploy Image" and enter credentials
- Patiently wait for deployment








 













