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

I then swapped to my new account. Here I adjusted my internet settings by running the `sudo nano /etc/netplan/01-network-manager-all.yaml` to edit my netplan.

![{D8C11151-7F15-40AE-84A6-727693901286}](https://github.com/user-attachments/assets/3333b186-c24c-4681-b3a0-cc5e319f524d)

After this I ran the following commands to apply and restart my netplan:

```
# Apply the netplan
sudo netplan apply

# Restart network manager
sudo systemctl restart NetworkManager
```


## Deliverables