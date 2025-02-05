# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Configure wks01
To start this lab, I booted up wks01, and ensured it was wired to the LAN network. I then needed to create a new local user, and add them to the administrator group. I did this by going to Windows settings, and then accounts. After this I went to "This PC", and right-clicked, and selected properties. I then changed the hostname to "wks01-isaiah". Finally I went to my network settings, and adjusted my ethernet connection's IPv4 settings as follows:
```
IP Address: 172.16.150.50
Netmask: 255.255.255.0
Gateway: 172.16.150.2
DNS: 172.16.150.2
```

![{D0899902-90B3-4154-BB82-CCB9D8694118}](https://github.com/user-attachments/assets/5e25e3e2-68cd-4d4f-a349-b0ccc2e9e02c)

After this I moved on to adjusting the LAN configuration on fw01.

### Part 02 - Update fw01 - LAN Configuration

At this point I needed to create a NAT rule on fw01 for a NAT between the MGMT to the WAN network. To do this I ran the following commands:

```
# Enter the configuration terminal
configure

# Create a NAT rule for MGMT to WAN
set nat source rule 30 description "NAT from MGMT to WAN"
set nat source rule 30 outbound-interface eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade

# Commit and save the changes
commit
save
``` 

After this I ensured my web server was up and running, and I went to wks01. I then ran the following commands:

```
# View user
whoami

# View hostname
hostname

# Ping champlain.edu
ping -n 1 champlain.edu
```

I took a screenshot of this for my first deliverable. 

![{BE2B3E70-6BC8-40AB-9566-50F4E6793528}](https://github.com/user-attachments/assets/0fa4d5ba-34e3-4e71-8657-ea8fcfed89a3)

I then opened a web browser, and navigated to `http://172.16.50.3` to view my web server's homepage. I took a screenshot of this for my second deliverable.

![{BD38AF42-C3AC-4C7F-A16A-8D636DD536D0}](https://github.com/user-attachments/assets/8fd93884-9885-4a4f-813c-87e8b0d3fe51)
