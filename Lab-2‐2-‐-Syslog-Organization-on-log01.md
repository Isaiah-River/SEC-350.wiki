# Navigation
## Overview
In this lab, 
## Objectives
## Completing the lab
### Part 01 - Configuring MGMT01
To start this lab, I began by setting mgmt01's network to use the LAN interface:

![{A0F76C6E-36EC-4AB0-B652-EBAF0CB8166C}](https://github.com/user-attachments/assets/50294418-97a8-4fcf-9c5a-ea15a65225d4)

I then booted up mgmt01 and renamed it and created a new user:

```
# Elevate to root
sudo -i

# Change champuser default password
passwd

# Create the "isaiah" user
adduser isaiah

# Add the "isaiah" user to the sudo group
usermod -aG sudo isaiah

# Change the hostname
hostnamectl set-hostname mgmt01-isaiah
```

I then swapped to my new account.
## Deliverables