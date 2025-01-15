# Navigation
## Overview
![lab 1-1 overview](https://github.com/user-attachments/assets/1acc3858-41cb-446c-b7f5-ebc7a467e0c5)


## Objectives
## Completing the lab
### Part 01 - Configuring FW01
To start this lab, I first had to configure RW01. I began by double checking my VM settings to ensure that it was connected on the SEC-350 WAN.

![{BAAF7B95-4901-42B2-821A-661577FB637B}](https://github.com/user-attachments/assets/64d2c886-35da-4b88-ae82-3d4661af1827)

After this, I powered on the VM, I logged into the VM, and launched a terminal. Here I ran the following commands to change the champuser default password, add an account with my own name, and change the hostname:

```
# Elevate to root
sudo -i

# Change champuser default password
passwd

# Create the "isaiah" user
adduser isaiah

# Add the "isaiah" user to the sudo group
usermod -aG sudo isaiah
```

After this I had to assign RW01 an IP address from our IP distribution. I did this by going to my connection settings, and adding a new manual connection with an IP address of `10.0.17.42`, a subnet mask of `255.255.255.0`, and a default gateway of `10.0.17.2`. I then went into my terminal and ran the command `ip a` to display my active IP address.

![{E9F729D2-0BF9-47F4-8F3D-811A85CB14CE}](https://github.com/user-attachments/assets/19d132a8-e4a4-47f9-8379-0cd4c0723838)


## Deliverables
