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

After this I had to assign RW01 an IP address from our IP distribution:

## Deliverables
