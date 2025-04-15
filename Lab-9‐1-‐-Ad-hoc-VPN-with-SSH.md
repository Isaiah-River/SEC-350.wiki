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

```
set firewall name DMZ-to-LAN rule 50 action accept
set firewall name LAN-to-MGMT rule 50 protocol tcp
set firewall name DMZ-to-LAN rule 50 description "RDP to LAN"
set firewall name DMZ-to-LAN rule 50 destination address 172.16.150.3
set firewall name DMZ-to-LAN rule 50 destination port 3389
set nat destination rule 50 inbound-interface eth0
set nat destination rule 50 translation address 172.16.150.3
set nat destination rule 50 protocol tcp
set nat destination rule 50 translation port 3389
set nat destination rule 50 destination port 3389


set firewall name LAN-to-MGMT rule 60 action accept
set firewall name LAN-to-MGMT rule 60 protocol tcp
set firewall name LAN-to-MGMT rule 60 destination port 3389
set firewall name LAN-to-MGMT rule 60 source address 172.16.150.0/24
set firewall name LAN-to-MGMT rule 60 destination address 172.16.200.11
set nat destination rule 60 inbound-interface eth0
set nat destination rule 60 translation address 172.16.200.11
set nat destination rule 60 protocol tcp
set nat destination rule 60 translation port 3389
set nat destination rule 60 destination port 3389
```