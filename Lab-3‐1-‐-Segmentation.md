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

``` 