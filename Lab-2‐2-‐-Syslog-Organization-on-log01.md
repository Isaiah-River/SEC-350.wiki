# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Configuring mgmt01](#part-01---configuring-mgmt01)
    * [Part 02 - Configuring fw01 for NAT and DNS forwarding from the LAN to the WAN](#part-02---configuring-fw01-for-nat-and-dns-forwarding-from-the-lan-to-the-wan)
    * [Part 03 - Installing Chrome Remote Desktop](#part-03---installing-chrome-remote-desktop)
    * [Part 04 - Log organization](#part-04---log-organization)
    * [Part 05 - Logging authorization events](#part-05---logging-authorization-events)
    * [Part 06 - Logging Authorization Events on fw01](#part-06---logging-authorization-events-on-fw01)
    * [Part 07 - Setting up key-based authentication between mgmt01 and rw01](#part-07---setting-up-key-based-authentication-between-mgmt01-and-rw01)
* [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/files/18673251/SEC-350.Lab.2.2.-.Syslog.Organization.on.log01.pdf), I worked to set up better log organization on log01, so that I would be able to view various types of logs in separate folders for each individual VM. 

## Objectives
* Configure Network on mgmt01
* Set Up NAT and DNS Forwarding on fw01
* Install Chrome Remote Desktop
* Organize Logs on log01
* Configure Logging for Authorization Events
* Troubleshoot and Resolve Yum Repository Issues
* Set Up Key-Based Authentication

## Completing the lab
### Part 01 - Configuring mgmt01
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

### Part 05 - Logging authorization events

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

![image](https://github.com/user-attachments/assets/d45250a2-ce85-4e86-8ab0-a5ec3c858c0b)

### Part 06 - Logging Authorization Events on fw01

For this next part I started by changing my vyos password, to do this first SSH'd into fw01 from mgmt01. I then used the following format within the configuration terminal:

```
# Enter the configuration terminal
configuration

# Change a user's password
set system login user [username] authentication plaintext-password [password]`

# Commit the changes
commit

# Save the configuration
save
```

After this I went to adjust the vyos configuration to send authentication messages from fw01 to log01. To do this I ran the following commands:

```
# Enter the configuration terminal
configuration

# Configure fw01 to send authentication messages to log01
set system syslog host 172.16.50.5 facility authpriv level info

# Commit the changes
commit

# Save the configuration
save
```

I then logged out of my vyos account and made sure to create some failed attempts before logging back in. This should of sent some logs over to log01. 

Next up I just needed to show the file tree from remote-syslog on log01, and the contents of my failed login attempts. To do this I had to resolve an issue caused by centOS reaching its EOL. As per [this guide](https://www.tecmint.com/fix-cannot-find-a-valid-baseurl-for-repo/), I ran the command `vi /etc/yum.repos.d/CentOS-Base.repo` to open the yum base settings for centOS. I then looked for the [base] section and uncommented the lines starting with baseurl by removing the leading # from the baseurl line. I then updated all instances of `http://mirrorlist.centos.org` to `http://vault.centos.org`, and updated `http://mirror.centos.org` to `http://vault.centos.org`

The file should look as follows:

```
# CentOS-Base.repo
#
# The mirror system uses the connecting IP address of the client and the
# update status of each mirror to pick mirrors that are updated to and
# geographically close to the client.  You should use this for CentOS updates
# unless you are manually picking other mirrors.
#
# If the mirrorlist= does not work for you, as a fall back you can try the 
# remarked out baseurl= line instead.
#
#

[base]
name=CentOS-$releasever - Base
mirrorlist=http://vault.centos.org/?release=$releasever&arch=$basearch&repo=os&infra=$infra
baseurl=http://vault.centos.org/centos/$releasever/os/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#released updates 
[updates]
name=CentOS-$releasever - Updates
mirrorlist=http://vault.centos.org/?release=$releasever&arch=$basearch&repo=updates&infra=$infra
baseurl=http://vault.centos.org/centos/$releasever/updates/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#additional packages that may be useful
[extras]
name=CentOS-$releasever - Extras
mirrorlist=http://vault.centos.org/?release=$releasever&arch=$basearch&repo=extras&infra=$infra
baseurl=http://vault.centos.org/centos/$releasever/extras/$basearch/
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

#additional packages that extend functionality of existing packages
[centosplus]
name=CentOS-$releasever - Plus
mirrorlist=http://vault.centos.org/?release=$releasever&arch=$basearch&repo=centosplus&infra=$infra
baseurl=http://vault.centos.org/centos/$releasever/centosplus/$basearch/
gpgcheck=1
enabled=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
```

I then ran the command `sudo yum install tree` to install the service, and then ran the following commands:

```
# Elevate to root
sudo -i 

# Navigate to the remote-syslog folder
cd /var/log/remote-syslog

# View the file tree
tree

# Read the contents of the SSH log
cat /var/log/remote-syslog/fw01-isaiah/2025.02.02.sshd.log
```

I took a screenshot of these for my fourth deliverable:

![image](https://github.com/user-attachments/assets/834de1ef-1367-47b0-9e8c-a53f81b8a923)

### Part 07 - Setting up key-based authentication between mgmt01 and rw01

This last bit was just setting up a key pair between mgmt01 and rw01. I went to mgmt01, and ran the following commands to create and copy over my key before remoting into it without a password:

```
# Generate a key
ssh-keygen -t ed25519 -C "web01-isaiah"

# Copy the key to web01
ssh-copy-id -i ~/.ssh/id_ed25519.pub 172.16.50.5

# Remote into web01 without a password
ssh 172.16.50.5
```

![image](https://github.com/user-attachments/assets/9fc210c4-bf1f-4369-91c3-3cfc949b9cf3)

## Deliverables
My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18871002/Lab.2-2.-.Syslog.Organization.on.log01.pdf).

#### Deliverable 01: Using a Chrome remote desktop session on mgmt01, ssh into your log01's named user account.
> Below is a screenshot of me using Chrome remote desktop to access mgmt01, and then SSHing into log01.
> 
> ![image](https://github.com/user-attachments/assets/34d79499-30c3-457a-976e-539254b69eac)

#### Deliverable 02:  Provide a screenshot that shows steps 3 and 4 from above.
> This screenshot shows me viewing the contents of the /var/log/remote-syslog/ directory to show that the web01-isaiah folder exists, as well as viewing the contents of the SEC350 log within that folder.
> 
> ![image](https://github.com/user-attachments/assets/122c6820-ad18-4618-9c73-0d4753598103)

#### Deliverable 03: Login to log01 via mgmt01, Take a screenshot showing the failed login from your mgmt01 linux system.
> This screenshot shows me remoting into log01 via mgmt01, and reading the log file showing my failed SSH attempts.
> 
> ![image](https://github.com/user-attachments/assets/6a4f2ecf-789a-4185-b40f-c4a1a906a426)

#### Deliverable 04: Submit a screenshot showing the tree structure of log01 /var/log/remote-syslog directory as well as the contents of a failed login message from fw01.
> This screenshot shows the tree structure of the log01 /var/log/remote-syslog directory after setting up the logging of authorization events on fw01, as well as me viewing the content of fw01’s SSH log to show my failed/successful SSH attempts.
> 
> ![image](https://github.com/user-attachments/assets/6d2822cb-6e5f-4ed9-a556-47c74a3decb5)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>