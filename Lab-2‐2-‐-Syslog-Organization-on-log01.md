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

I then swapped to my new account. Here I adjusted my internet settings by running the `sudo nano /etc/netplan/01-network-manager-all.yaml` to edit my netplan, giving mgmt01 an address of `172.16.150.10/24`, and a default gateway of `172.16.150.2`. 

![{D8C11151-7F15-40AE-84A6-727693901286}](https://github.com/user-attachments/assets/3333b186-c24c-4681-b3a0-cc5e319f524d)

After this I ran the following commands to apply and restart my netplan:

```
# Apply the netplan
sudo netplan apply

# Restart network manager
sudo systemctl restart NetworkManager
```

After this I confirmed I could ping my default gateway at the address `172.16.150.2`.

### Part 02 - Configuring fw01 for NAT and DNS forwarding from the LAN to the WAN

In this next part I had to configure fw01 so that mgmt01 would be able to access the internet. In order to do this I used the command to `ssh vyos@172.16.150.2` to remote into fw01. Here I ran the following commands to create a new translation rule:

```
# Enter the configuration terminal
configure

# Create a NAT rule for LAN to WAN
set nat source rule 20 description "NAT from LAN to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade

# Configure DNS forwarding on the DMZ network
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24

# Commit and save the changes
commit
save
```

With my NAT and DNS forwarding set up, I was able to now navigate to champlain.edu from MGMT01:

![{2E80BAD2-9CB7-448B-BAC4-05968C6366B0}](https://github.com/user-attachments/assets/4ae36cf4-7fe4-46f1-b5f8-74da85b19985)

### Part 03 - Installing Chrome Remote Desktop

I then had to install Chrome's remote desktop on mgmt01. To do this, I went to remotedesktop.google.com on mgmt01, and signed in with my account. Here I went under set up via SSH, and downloaded the Debian distribution. I then navigated to the folder it was downloaded to and ran the command `sudo apt install ./chrome-remote-desktop_current_amd64.deb` to install the package. After this I tried remoting into mgmt01 from my workstation. This gave me issues until I found that I needed to log out of my session within vCenter (only one account can be logged in at a time). I then just ran the command `ssh 172.16.50.5` to remote into log01, and took a screenshot of my successful connection for my first deliverable:

![{84BB630F-60AF-448A-9BB8-0FF3DF9B676C}](https://github.com/user-attachments/assets/85e88400-b613-4ee7-bcdb-d2d9c596cfc9)

### Part 04 - Log organization

Now that I was remoted into log01, I went into my rsyslog.conf file by running the command `sudo vi /etc/rsyslog.conf`. Here I then commented in the lines I had changed from last lab:

![{9CC34327-E0DF-4B4B-B44B-56004396E492}](https://github.com/user-attachments/assets/be3332cc-c46d-4b5b-a9e7-3dc32a098d12)

After saving, I created a new configuration file by running the command `sudo vi /etc/rsyslog.d/03-sec350.conf` and filling it with the following content:

```
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}
```

After this I ran the command `sudo systemctl restart rsyslog` to restart rsyslog. I then went to web01, and ran the command `logger -t SEC350 Testing web01->log01 custom rsyslog configuration` to send another log. I then went back to log01, and ran the following commands:

```
# Show the contents of the custom /var/log/remote-syslog directory
ls -lR --color /var/log/remote-syslog

# Read the contents of the log I created
cat /var/log/remote-syslog/web01-isaiah/2025.02.02.SEC350-log
```

I then took a screenshot of these for my second deliverable:

![image](https://github.com/user-attachments/assets/c22d5e21-fdec-40f9-b6d7-ef16d5e7c97e)

### Part 04 - Logging authorization events

I then went to modify the rsyslog client configuration on web01 so that authentication events are forwarded to my log server. To do this I ran the command `sudo I /etc/rsyslog.d/sec350-client.conf`. I then adjusted the file accordingly:

![image](https://github.com/user-attachments/assets/0a1bd8e5-e15c-404b-9ef1-b874e2394a62)

I then restarted rsyslog with the command `sudo systemctl restart rsyslog` I then exited out of my SSH connection into web01, and reconnected, making sure to put some failed login attempts to generate logs. I then remoted into log01 from mgmt01, and ran the following commands to view the SSH log:

```
# Elevate to root
sudo -i 

# Read the SSH log
cat /var/log/remote-syslog/web01-isaiah/2025.02.02.sshd.log
```

I took a screenshot of my failed attempts for my third deliverable:

![image](https://github.com/user-attachments/assets/73babac5-6dae-4ea1-9189-b329cdf05a1c)


## Deliverables