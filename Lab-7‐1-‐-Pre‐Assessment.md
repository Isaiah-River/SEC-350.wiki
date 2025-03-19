# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Saving my firewall configurations
To start this lab I exported my firewall settings for fw01 and fw-mgmt by running the command `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"`. I then copied and pasted the output into my GitHub. I took a screenshot for my first deliverable:

![{64FF639E-106F-4689-B112-7E045AEA6AF7}](https://github.com/user-attachments/assets/08c9cdf6-952a-4c3f-bc02-43e8bf23c10a)

### Part 02 - Installing NginX on wazuh01

```
sudo apt update
sudo apt install nginx
```
### Part 03 - Installing DHCP on wazuh01
### Part 04 - Creating a keypair on mgmt02
