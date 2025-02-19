# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Configure wks01](#part-01---configure-wks01)
    * [Part 02 - Update fw01 - LAN Configuration](#part-02---update-fw01---lan-configuration)
    * [Part 03 - Configure fw-mgmt](#part-03---configure-fw-mgmt)
    * [Part 04 - Configuring mgmt02](#part-04---configuring-mgmt02)
    * [Part 05 - Configure RIP on fw01 and fw-mgmt](#part-05---configure-rip-on-fw01-and-fw-mgmt)
    * [Part 06 - Configuring wazuh](#part-06---configuring-wazuh)
    * [Part 07 - Update client logging configurations](#part-07---update-client-logging-configurations)
    * [Part 08 - Uploading FW configs to GitHub](#part-08---uploading-fw-configs-to-github)
* [Deliverables](#deliverables)
## Overview
In this [lab](https://github.com/user-attachments/files/18869693/SEC-350.Lab.3.1.Segmentation.pdf), I worked to set up the MGMT segmentation on my LAN network. This involved setting up a new firewall that will be used between the LAN and MGMT segments. Below is a brief diagram displaying what my infrastructure will look like at this point:
![image](https://github.com/user-attachments/assets/9e1b440d-605c-43e6-8a69-97a5a19a2791)

## Objectives
* Set Up LAN Workstation
* Configure LAN Firewall (fw01)
* Deploy Management Firewall (fw-mgmt)
* Set Up Management Workstation (mgmt02)
* Implement RIP Routing
* Configuring wazuh VM 
* Uploading Firewall Configurations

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

![{ADDD0EE5-8853-4CF2-B957-9997E24433D2}](https://github.com/user-attachments/assets/70d28ba0-fcf1-43e7-b518-ccdde76685f3)

I then opened a web browser, and navigated to `http://172.16.50.3` to view my web server's homepage. I took a screenshot of this for my second deliverable.

![{BD38AF42-C3AC-4C7F-A16A-8D636DD536D0}](https://github.com/user-attachments/assets/8fd93884-9885-4a4f-813c-87e8b0d3fe51)

I then could move on and start configuring my MGMT firewall.

### Part 03 - Configure fw-mgmt

I began by cabling fw-mgmt, ensuring that network adapter 1 was on the LAN network, and that network adapter 2 was on the MGMT network.

![{79F1CF49-A0B8-455B-AE09-BCDF23CE1781}](https://github.com/user-attachments/assets/26a85526-f489-403c-b630-e45719f0f151)

I then booted up the VM. After a brief bootup, I ran the following commands to configure my interfaces:

```
# Enter the configuration terminal
configure

# Set the hostname
set system host-name fw-mgmt-isaiah

# Set the description for eth0
set interfaces ethernet eth0 description SEC350-LAN

# Set the description for eth1
set interfaces ethernet eth1 description SEC350-MGMT

# Set the IP address for the LAN
set interfaces ethernet eth0 address 172.16.150.3/24

# Set the IP address for the MGMT
set interfaces ethernet eth1 address 172.16.200.2/28

# Change a user's password
set system login user [username] authentication plaintext-password [password]

# Commit and save the changes
commit
save

# Exit the configuration terminal
exit
```

I backed out, and logged back in and ran the `show interfaces` command to make sure my configuration looked right.

![{3E8FD0AF-A7F2-4CF5-A925-176911D7CD14}](https://github.com/user-attachments/assets/ab5654b7-38c8-4e7f-a817-fbbbaa36a00e)

```
# Enter the configuration terminal
configure

# Set the default gateway
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

# Set the name server
set system name-server 172.16.150.2

# Configure DNS forwarding on the MGMT network
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system

# Commit and save the changes
commit
save

# Exit the configuration terminal
exit
```

With this done I started on setting up mgmt02.

### Part 04 - Configuring mgmt02

To start I went to mgmt02, and ensured it was wired to the MGMT network. After this I booted up mgmt02. I then changed the hostname, added a user, and adjusted the IPv4 settings with the following content:

```
IP Address: 172.16.200.11
Netmask: 255.255.255.240
Gateway: 172.16.200.2
DNS: 172.16.200.2
```

### Part 05 - Configure RIP on fw01 and fw-mgmt

In order to set up RIP between fw01 and fw-mgmt, I ran the following commands:

On fw01:
```
set protocols rip interface eth2
# Share routes to the DMZ
set protocols rip network 172.16.50.0/29

# Commit and save the changes
commit
save
```

On fw-mgmt:
```
set protocols rip interface eth0
# Share routes to the management network
set protocols rip network 172.16.200.0/28

# Commit and save the changes
commit
save
```

After this I went to mgmt02, and I ran the following commands

```
# View user
whoami

# View hostname
hostname

# Ping champlain.edu
ping -n 1 champlain.edu
```

I took a screenshot of this for my third deliverable. 

![{258AD288-3EAF-4FE7-B996-917D25B0A69E}](https://github.com/user-attachments/assets/cd4e5547-37fc-42d2-92a6-704eacb1711e)

### Part 06 - Configuring wazuh

I started by booting up my jump01 VM, ensuring it was wired to the MGMT network. I started by running through the basic steps for setting up a new VM with the following commands:

```
# Create the user named "isaiah"
sudo adduser Isaiah sudo

# Set the password for the account
passwd isaiah

# Set the user to the sudoers
sudo adduser Isaiah sudo

# Set hostname
hostnamectl set-hostname wazuh-isaiah
```

I then exited and logged in with my new account. I then went to adjust my netplan. To do so I ran the command `sudo vi /etc/netplan/00-installer-config.yaml`, and edited it as follows:

```
network:
  ethernets:
    ens160:
     dhcp4: false
     addresses:
     - 172.16.200.10/28
     nameservers:
       addresses: [172.16.200.2]
     routes:
       - to: default
       - via: 172.16.200.2
  version: 2
```

![image](https://github.com/user-attachments/assets/85317eef-1db2-46b0-9a05-8390eaf013ce)

I then save and quit the Vi editor, and ran the command `sudo netplan apply` to apply my netplan. I then ran the following commands:

```
# Ping google.com
ping -c 1 google.com

# Curl the webserver and pull the first 10 lines 
curl http://172.16.50.3 | head -n 10
```

I took a screenshot for my fourth deliverable:

![image](https://github.com/user-attachments/assets/71fa3fda-7670-44ce-b48c-1e24ee50d658)

### Part 07 - Update client logging configurations

Going back to web01, I went to remove the rsyslog drop-in configuration from /etc/rsyslog.d. I did this by running the following commands:

```
# Navigate to the /etc/rsyslog.d directory
cd /etc/rsyslog.d

# Move the files with an ".old" extension so they won't be used.
sudo mv sec350.conf sec350.conf.old
sudo mv sec350-client.conf sec350-client.conf.old
```

I then booted up fw01, and went to remove the logging configuration by running the following commands:

```
# Enter the configuration terminal
configuration

# Delete log01 from being the syslog host
delete system syslog host 172.16.50.5 facility authpriv level info

# Commit the changes
commit

# Save the configuration
save
```

I then went to mgmt01, opened up a terminal, and ran the following commands:

```
# Remote into wazuh
ssh 172.16.200.10

# Ping google.com
ping -c 1 google.com

# Trace the route to champlain.edu
tracepath -m4 champlain.edu
```

I took a screenshot of this for my fifth deliverable:

![image](https://github.com/user-attachments/assets/eb956c36-3135-49cb-acf5-1d37ed6d5795)

I then remoted into web01, and pinged wazuh with the following commands:

```
# ssh into web01
ssh 172.16.50.3

# Ping wazuh
ping 172.16.200.10
```

I took a screenshot of this for my sixth deliverable:

![image](https://github.com/user-attachments/assets/36224aa6-fb95-4a2d-ba67-18ae0bcfe28c)

### Part 08 - Uploading FW configs to GitHub

For this final part, I just needed to upload my configs to GitHub. To do so, I remoted into fw-mgmt, and ran the command `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"`, copied the content, and pasted into my GitHub (I would have done this through installing Git, but I am sick and my head is hazy). I took screenshots of these for my seventh deliverable:

![image](https://github.com/user-attachments/assets/0982fc15-c4a1-4c90-9a52-bb002f551538)

![image](https://github.com/user-attachments/assets/dcbdfc53-b67c-4217-bf22-0de170b44928)


## Deliverables
My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18871020/_Lab.3-1.-.Segmentation.pdf).

#### Deliverable 1:  Validate LAN access (you will test MGMT later) from WKS01:
* **show results of the whoami command**
* **hostname command**
* **ping champlain.edu**
> Below is a screenshot of me running the ping and whoami commands from WKS01 before a successful ping to champlain.edu.
> 
> ![image](https://github.com/user-attachments/assets/7d840e86-d446-4647-b119-333b80b4a404)

#### Deliverable 2:  Provide a screenshot of access to your DMZ based web server from WKS01.
> This screenshot shows wks01 successfully accessing the DMZ based web server.
> 
> ![image](https://github.com/user-attachments/assets/521f27ce-5257-43e0-b8a8-dd3528e1ffef)

#### Deliverable 3:  On mgmt02, provide a screenshot show its connectivity as well as your user and hostname.
> This screenshot shows me running the hostname and whoami command on mgmt02 before successfully pinging champlain.edu.
> 
> ![image](https://github.com/user-attachments/assets/264c9c15-efe1-4df9-802f-68591e3e2a58)

#### Deliverable 4:  On Wazuh, provide a screenshot that shows your correct hostname, named administrative (sudo) user logged in and able to ping google.com and curl your web server.
> This screenshot shows my wazuh server, which has a correct sudo account name and hostname, successfully pinging google.com, and curling my webserver.
> 
> ![image](https://github.com/user-attachments/assets/b2d64661-accb-402a-be0d-e7e8a7d4429d)

#### Deliverable 5:  On mgmt1, provide a screenshot similar to the one below showing:
* **ssh from mgmt1 on LAN to wazuh on MGMT**
* **another ping to google**
* **traceroute to champlain.edu with 4 hops**
> This screenshot shows me successfully remoting into wazuh from mgmt01, and then successfully pinging google.com. I then run a traceroute to champlain.edu, only following for four hops.
> 
> ![image](https://github.com/user-attachments/assets/c1b2fe5c-ac56-4905-8abc-a36d11398f57)

#### Deliverable 6:  A screenshot that shows a ping from web01 to wazuh.
> This screenshot shows me successfully SSHing into web01 from mgmt01, and then successfully pinging wazuh.
> 
> ![image](https://github.com/user-attachments/assets/07d1b4a3-904c-4d8c-b824-5e032a584ed4)

#### Deliverable 7:  export the firewall configurations at the end of week 3 for fw-mgmt and fw1. Provide screenshots or links to your firewall configurations in GitHub.
> Below are links and screenshots of my firewall configuration files which I have pushed to my GitHub repository for the course:
>
> * https://github.com/Isaiah-River/SEC-350/blob/main/VM%20Configs/fw-mgmt/Config
> * https://github.com/Isaiah-River/SEC-350/blob/main/VM%20Configs/fw01/config
> 
> ![image](https://github.com/user-attachments/assets/1d2504c0-2f54-4f40-add8-5537a264786c)
> ![image](https://github.com/user-attachments/assets/98659da3-4fc9-4a58-9c3b-63bcc055b38d)


<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>