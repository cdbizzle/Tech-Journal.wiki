Cole Davis-Brand & Jacob Mayotte
## Threat Actor Introduction
Black Basta, the Russian speaking threat group conducts sophisticated ransomware attacks specifically against English speaking countries for financial gain. The modern aged threat group not only executes ransomware as a service on a victim's network, they as well exfiltrate the data and will post it onto the cybercrime marketplace they host (If the victim refuses/cannot pay said ransom). As stated by the [_Health Sector Cybercrime Coordination Center_](https://www.hhs.gov/sites/default/files/black-basta-threat-profile.pdf), "The level of sophistication by its proficient ransomware operators, and reluctance to recruit or advertise on Dark Web forums, supports why many suspect the nascent Black Basta may even be a rebrand of the Russian-speaking RaaS threat group Conti, or also linked to other Russian-speaking cyber threat groups. Previous HC3 Analyst Notes on Conti and BlackMatter even reinforce the similar tactics, techniques, and procedures (TTPs) shared with Black Basta. (HC3)" 

On March 15th, 2023, Black Basta successfully executed their Ransomware on _Yellow Pages Canada_. _Yellow Pages Canada_ was unaware of the threat groups activity until Black Basta created a post on their newsite, which was reported by the Threat Intelligence Analyst _[Dominic Alvieri](https://twitter.com/AlvieriD/status/1649592743683842048)_: 

![image](https://user-images.githubusercontent.com/71035380/235753961-fc117923-e20d-40a1-8188-9f999055887e.png)

- (Screenshot above is  _[Dominic Alvieri](https://twitter.com/AlvieriD/status/1649592743683842048)_ original tweet)

![image](https://user-images.githubusercontent.com/71035380/235754724-1aae99c6-2a25-4645-afe9-dacb229d8ad7.png)

- (Screenshot above is one of the original photographs' from _[Dominic Alvieri](https://twitter.com/AlvieriD/status/1649592743683842048)_ original tweet)

[BleepingComputer](https://www.bleepingcomputer.com/news/security/yellow-pages-canada-confirms-cyber-attack-as-black-basta-leaks-data/) was motivated to analyze Black Basta's update about their activity on _Yellow Pages Canada_, and concluded: "BleepingComputer analyzed Black Basta's online post and can confirm the ransomware group has leaked a sample of sensitive documents exposing personal information. These include and are not limited to:

- ID documents (such as scans of passports and driver licenses) exposing people's date of birth and address
- Tax documents—exposing Social Insurance Number (SIN)
- Sales and purchase agreements
- 'Accounts Receivable' spreadsheet dated February 28, 2023
- Budget and debt forecast dated December 2022
"Yellow Pages was recently the victim of a cyber attack," Franco Sciannamblo, YP's Senior Vice President Chief Financial Officer confirmed in a statement to BleepingComputer."

This recent incident is a perfect example of Black Basta and how the function as cybercriminals. The group uses a double extortion attack, combining ransomware and data exfiltration to pressure victims into paying ransom, or to sell on dark web marketplaces. They tend to target construction and manufacturing industries, but also has been observed targeting critical infrastructure including public and private health care. The cyber attackers are using sophisticated tactics, techniques, and procedures, and elevate tools like QakBot (A.k.a QBot) & Cobalt Strike to conduct their cybercrime.
## Threat Actor TTPs
Black Basta operators are believed to be distinguished cyber criminals because of the sophistication of the tactics, techniques, and procedures they leverage in their ransomware as a service attacks. The ransomware utilized by Black Basta is coded in C++ and can affect both Windows and Linux operating systems. The attack typically commences with a phishing email and may involve a delay of 2-3 days before progressing further. In some instances, there may be a prolonged period of dormancy following the initial QBot (Qakbot) infection. Once activated, the ransomware encrypts user data using ChaCha20 and RSA-4096 encryption algorithms. It accelerates the encryption process by encrypting data in 64-byte segments and interspersing 128-byte unencrypted segments in between them. The intention is to encrypt as much data as possible before triggering any defense mechanisms. According to [Palo Alto Unit 42](https://www.citationmachine.net/bibliographies/f285f375-3c38-4525-9d24-c6df117bc72c), Black Basta has been known to use QBot (Qakbot) as the initial attack vector, followed by lateral movement through compromised networks (Elsad).

![image](https://user-images.githubusercontent.com/71035380/235764093-a4e46e44-0863-4e23-a3a8-7224b6fab2dd.png)

- (Screenshot above is from [Palo Alto Unit 42](https://www.citationmachine.net/bibliographies/f285f375-3c38-4525-9d24-c6df117bc72c), visualizing Black Bastas' Attack lifecycle)

#### Summary: 
- Originates from a spear phishing email with malicious files
- Uses the SoftPerfect network scanner, netscan.exe
- Ransomware written in C++ that targets both Linux and Windows operating systems
- Encrypts data using ChaCha20 and RSA-4096 encryption
- Encrypts data in chunks, leaving some data unencrypted to speed up process
- Uses QBot (Qakbot) as initial point of entry, moves laterally from there
- QBot (Qakbot) is a Windows malware strain that is used as a malware dropped, Black Basta uses it for both initial access and spreading laterally
- Custom desktop background (shown below) is used to direct victims to a readme.txt file (also shown below)
- Numerous tools and remote access methods used, QBot (Qakbot), SystemBC, Mimikatz, CobaltStrike, and Rclone
- Attack vector TTPs include insecure/vulnerable RDP configurations, phishing campaigns, web injections, malicious downloads, and repackaged/infected -installers
- Files are encrypted with the “.basta” extension
- Uses a custom tool to show a fake Windows Security GUI that shows “healthy” system status even after Windows Defender has been disabled by the malware

We looked at Black Basta's TTP's and constructed IoC's similar to the threat groups known IoC's. We used the following TTP's that were able to be mapped the the same MiTRE Technique's that Black Basta's TTP's were mapped to (Using [Palo Alto Unit 42](https://www.citationmachine.net/bibliographies/f285f375-3c38-4525-9d24-c6df117bc72c)): 

- TA0002 Execution: 
**T1059.001. Command and Scripting Interpreter: PowerShell** | Black Basta has encoded PowerShell scripts to download additional scripts.

- TA0003 Persistence: 
**T1136. Create Account** | Black Basta threat actors created accounts with names such as `temp`, `r`, or `admin`
**T1098. Account Manipulation** | Added newly created accounts to the administrators group to maintain elevated access

We mimicked the above TTPs through a PowerShell script: 

```
# Create new user
$Username = "admin"
$Password = ConvertTo-SecureString "Passwerd!" -AsPlainText -Force
$LocalUser = New-LocalUser -Name $Username -Password $Password -Description "Temporary user account" -PasswordNeverExpires
# Add new user to Administrators group
Add-LocalGroupMember -Group "Administrators" -Member $Username 
```

- TA0006 Credential Access:
**T1555. Credentials from Password Stores** | Black Basta uses Mimikatz to dump passwords.

We downloaded the Mimikatz executable and ran it with PowerShell. 

- TA0007 Discovery
**T1087.002. Account Discovery: Domain Account** | Uses commands such as `net user /domain` and `net group /domain` 

We run this in our simulation in a PowerShell session

- TA0040 Impact: 
**T1490. Inhibit System Recovery** | Black Basta deletes Volume Shadow Copies using vssadmin.

We ran `vssadmin` in PowerShell
## Detection Techniques
For this project we utilized Wazuh to create alerts for specific notorious Black Basta TTPs. Our goal was to make it as easy as possible for a SOC engineer to detect certain types of activity that indicate a breach/attempted breach. We are pretending that wks01 is an HR department workstation. We build 4 custom rules in Wazuh, one to detect certain usernames being created, and then three other rules that pick up on certain executables running.  
#### Rule 200022
![image](https://user-images.githubusercontent.com/71033480/235758892-e57780fe-3c12-4f93-8f28-f41dce7fc513.png)  
This rule is based off of default rule 60109, which is found in `/var/ossec/ruleset/rules/0580-win-security-rules.xml`. The rule looks for certain values of `win.eventdata.targetUserName` in a rule 60109, and then will trigger itself if the value is `temp`, `r`, or `admin`. We chose these names based on [this threat report](https://unit42.paloaltonetworks.com/threat-assessment-black-basta-ransomware/) from Palo Alto Unit 42. As the report says, these three names are commonly used by Black Basta when creating new admin users on a machine. We then gave it a clear description so it was very clear what the rule was, and a level 12 rule profile. We chose 12 because if someone is creating new admin users from an HR"computer, there is clearly an urgent issue.
#### Rule 300000, 300001, 300003, 300004
![image](https://user-images.githubusercontent.com/71033480/235765392-fdca8009-630d-482b-8803-d8ac60f6335f.png)
These rules were all build in the same way. These custom rules were placed in `local_rules.xml`. The purpose of these rules is to trigger whenever a suspicious executable is run from the machine. These executables are hand picked based on the same Palo Alto Unit 42 report that states that each of these executables are used by Black Basta. Powershell may not seem like it would be a dangerous thing to run in isolation, but on an HR workstation, it rings a bell. Mimikatz is malware and clearly an issue, if this software is running on any machine in your environment there is an issue, especially an HR machine. The next rule is for whoami. Again, nobody in HR is likely going to be using Powershell/CMD, so if someone is running whoami from an HR machine, that activity is suspicious. Lastly, vssadmin, which is a command line tool that manages and displays information about volume shadow copies. There is never a reason for someone in HR to be using this tool, so this alert triggers when that executable is run.
## Build Documentation
To complete this project we needed to install and configure Sysmon. To do that we followed these steps:  
  
**wks01**  
1. Download Sysmon from Microsoft: [here](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)  
2. Copy [this](https://wazuh.com/resources/blog/emulation-of-attack-techniques-and-detection-with-wazuh/sysmonconfig.xml) Sysmon configuration to same directory as Sysmon download, save as `sysmonconfig.xml`  
3. From an admin Powershell window in the Sysmon directory: `.\Sysmon.exe -accepteula -i sysmonconfig.xml`
4. Open `C:\Program Files (x86)\ossec-agent\ossec.conf` and add the following 4 lines under `<ossec_config>`  
![image](https://user-images.githubusercontent.com/71033480/235768842-d40b59c4-05fb-4882-a7d8-e30bf26d023b.png)
5. Restart Wazuh agent service using Powershell: `Restart-Service WazuhSvc`  
6. Open Wazuh dashboard and refresh dashboard, Sysmon rules/alerts should be populating.  
  
Here are some screenshots of the rules that we created working in the Wazuh dashboard  
![image](https://user-images.githubusercontent.com/71033480/235770124-a46ec3c7-2538-41ba-b0dc-9e735a220b45.png)
![image](https://user-images.githubusercontent.com/71033480/235769812-515c1c89-f0ed-4b2a-8c30-e4aa438bee9d.png)
![image](https://user-images.githubusercontent.com/71033480/235769825-0d8e5f48-9e35-4176-9b69-e59aa80d6a95.png)

## Sources
- Alvieri, Dominic. “Black Basta Posts Yellow Pages Canada. Pic.twitter.com/rd0knboagr.” Twitter, Twitter, 22 Apr. 2023,   https://twitter.com/AlvieriD/status/1649592743683842048. 

- HC3. “202303151200 Black Basta Threat Profile Tlpclear - Hhs.gov.” https://Www.hhs.gov/about/Agencies/Asa/Ocio/hc3/Index.html, 15 Mar. 2023,   https://www.hhs.gov/sites/default/files/black-basta-threat-profile.pdf. 

- Sharma, Ax. “Yellow Pages Canada Confirms Cyber Attack as Black Basta Leaks Data.” BleepingComputer, BleepingComputer, 25 Apr. 2023,   https://www.bleepingcomputer.com/news/security/yellow-pages-canada-confirms-cyber-attack-as-black-basta-leaks-data/. 

- Elsad, Amer. “Threat Assessment: Black Basta Ransomware.” Unit 42, 29 Aug. 2022,    
https://unit42.paloaltonetworks.com/threat-assessment-black-basta-ransomware/. 
 
## Roles and Responsibilities
Jacob worked on the threat actor introduction, and TTPs. He also was in charge of the "red team" side of this project. Cole worked on the detection techniques and build documentation, as well as the "blue team" aspect.
