## Overview
## Objectives
## Completing the lab
### Part 01 - Installing Active Directory on mgmt02

To start this lab, I went to mgmt02, and opened Server Manager. Here I went to "Add roles and features", and added Active Directory services to mgmt02.

![image](https://github.com/user-attachments/assets/21c2a347-7324-4b47-b814-722299de7579)

I then installed the service, and then promoted the server, completing my configuration. I selected to create a new forest, which I named "isaiah.local", setting a DSRM password, and keeping my other settings the defaults.

After this, I went to "Active Directory Users & Computers", and I created a new user within my domain. I made sure to add them to the Administrators group. After this I ran the following commands to set up my DNS services and create a PTR record.

```
# Setup DNS and make records
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkID 172.16.200.0/24 -ReplicationScope “Domain”
Add-DnsServerPrimaryZone -NetworkID 172.16.150.0/24 -ReplicationScope “Domain”
Add-DnsServerResourceRecordPtr -Name "11" -ZoneName “200.16.172.in-addr.arpa” -AllowUpdateAny -AgeRecord -PtrDomainName "mgmt02-isaiah.isaiah.local."
```

### Part 02 - Adjusting configuration to allow wks to communicate with mgmt02

fw-mgmt:

```
configure
set firewall name MGMT-to-LAN rule 40 action 'accept'
set firewall name MGMT-to-LAN rule 40 description 'Windows AD'
set firewall name MGMT-to-LAN rule 40 source address '172.16.200.11'
set firewall name MGMT-to-LAN rule 40 source port '53,88,135,137-138,389,445,464,636,3268-3269,1024-65535'
set firewall name MGMT-to-LAN rule 40 protocol 'tcp_udp'
set firewall name LAN-to-MGMT rule 41 action 'accept'
set firewall name LAN-to-MGMT rule 41 description 'Windows AD'
set firewall name LAN-to-MGMT rule 41 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 41 destination port '53,88,135,137-138,389,445,464,636,3268-3269,1024-65535'
set firewall name LAN-to-MGMT rule 41 protocol 'tcp_udp'
commit
save
```

dhcp01:
```
sudo vi /etc/dhcp/dhcpd.conf
```
![image](https://github.com/user-attachments/assets/7b604175-7381-482f-8fed-960cac42b118)

```
sudo systemctl restart isc-dhcp-server
```

wks01:
I then went and adjusted my IPv4 settings, setting my DNS to `172.16.200.11`. I then ran the command `Add-Computer -Domain “isaiah.local” -restart`

![image](https://github.com/user-attachments/assets/6d9e29c4-8593-4769-beda-f5e7195668ac)

After a restart, I logged into my domain account. I then started a PowerShell terminal and ran the following commands:

```
whoami
ipconfig /all
```

I then took a screenshot for my first deliverable:

![image](https://github.com/user-attachments/assets/14a7d2ae-355d-42ef-9818-bf14b4a4a51f)

### Part 03 - Installing Wazuh Agents on wks and mgmt02

For this part, I started by creating a new Wazuh Group by going to my Wazuh dashboard, and navigating to "Management" and then to "Groups". Here I added a new group named "Windows".

After this I went to fw-mgmt01 and edge01, and I ran the following commands to temporarily allow mgmt02 to reach the web. 

fw-mgmt:
```
set firewall name MGMT-to-LAN rule 40 action 'accept'
set firewall name MGMT-to-LAN rule 40 description 'Allow mgmt02 to reach the internet'
set firewall name MGMT-to-LAN rule 40 protocol 'tcp'
set firewall name MGMT-to-LAN rule 40 destination port '80,443'
set firewall name MGMT-to-LAN rule 40 source address '172.16.200.11'
```
edge01:

```
configure
set firewall name WAN-to-LAN default-action accept

commit
save
```

I then went to my Wazuh dashboard, and deployed a new agent, setting the IP and group as necessary. I copied the command it provided and ran it on mgmt02.

![image](https://github.com/user-attachments/assets/aebf2286-2d58-4796-a4b6-1219c604f6a0)

After this, I navigated to `C:/Program Files (x86)\ossec-agent`. Here I adjusted my `ossec.conf` file, setting my address for my Wazuh manager:

![image](https://github.com/user-attachments/assets/f694cfdf-f3f0-443a-af50-c8890c2b4c24)

I then ran the file win32ui.exe to enter my authentication key. To get my authentication key, I SSHed into my Wazuh manager, and ran the command `sudo /var/ossec/bin/manage_agents`. I deployed an agent for my mgmt02 VM, and then extracted the key. I pasted this into the field for the key, and ran the following commands to restart my Wazuh agent:

```
NET STOP WazuhSvc
NET START WazuhSvc
```

After this, I went back to my Wazuh dashboard, and refreshed to see my new agent connected. 

![image](https://github.com/user-attachments/assets/893f80c2-33e2-4872-92a6-807cbcc11edc)

I then repeated these steps for wks01, and took a screenshot for my second deliverable:

![image](https://github.com/user-attachments/assets/8f494d39-983b-45fd-a9ca-6d3234762209)

### Part 04 - Testing Wazuh





