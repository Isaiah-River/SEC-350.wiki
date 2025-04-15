# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Enabling remote desktop
To start this lab, I went to mgmt02, and enabled remote desktop services. 

![image](https://github.com/user-attachments/assets/c61c2285-c96e-4178-8bd5-3ebf7a32bced)

I then went to mgmt02's firewall settings, and then to "Advanced settings". Here, I opened up port 3398 TCP/UDP for both my inbound and outbound rules. 

![image](https://github.com/user-attachments/assets/26845797-7b4e-4b25-a0a7-514ca3d3eebe)


### Part 02 - Adjusting edge01

edge 02 
```
set firewall name DMZ-to-LAN rule 15 action 'accept'
set firewall name DMZ-to-LAN rule 15 description 'jump RDP access to Mgmt02'
set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.11'
set firewall name DMZ-to-LAN rule 15 destination port '3389'
set firewall name DMZ-to-LAN rule 15 protocol 'tcp'
set firewall name DMZ-to-LAN rule 15 source address '172.16.50.4'
```
fw-mgmt
```
set firewall name LAN-to-MGMT rule 13 action 'accept'
set firewall name LAN-to-MGMT rule 13 description 'jump RDP access to Mgmt02'
set firewall name LAN-to-MGMT rule 13 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 13 destination port '3389'
set firewall name LAN-to-MGMT rule 13 protocol 'tcp'
set firewall name LAN-to-MGMT rule 13 source address '172.16.50.4'
```

Connecting

ssh -v -N -L 3390:172.16.200.11:3389 isaiah@10.0.17.142
