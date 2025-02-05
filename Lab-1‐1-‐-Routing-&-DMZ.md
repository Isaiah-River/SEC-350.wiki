# Navigation
* [Overview](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#overview)
* [Objectives](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#objectives)
* [Completing the lab](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#completing-the-lab)
    * [Part 01 - Configuring rw01](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-01---configuring-rw01)
    * [Part 02 - Configuring fw01](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-02---configuring-fw01)
    * [Part 03 - Configuring web01](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-03---configuring-web01)
    * [Part 04 - Configuring fw01 for NAT and DNS Forwarding](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-04---configuring-fw01-for-nat-and-dns-forwarding)
    * [Part 05 - Configuring log01](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-05---configuring-log01)
    * [Part 06 - Further configuration & installing a web server on web01](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-06---further-configuration--installing-a-web-server-on-web01)
    * [Part 07 - Configuring rsyslog services on log01](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-07---configuring-rsyslog-services-on-log01)
    * [Part 08 - Configuring rsyslog client on web01](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-08---configuring-rsyslog-client-on-web01)
    * [Part 09 - Layered SSH](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-09---layered-ssh)
* [Deliverables](https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#deliverables)

## Overview

In this [lab](https://github.com/user-attachments/files/18445539/Lab.1.1.-.Routing.and.DMZ.pdf), we began setting up an infrastructure for an enterprise that we will be building throughout the semester. A brief overview of what our infrastructure will look like after this lab can be seen below:

![lab 1-1 overview](https://github.com/user-attachments/assets/1acc3858-41cb-446c-b7f5-ebc7a467e0c5)

## Objectives

Rw01: This is the “road warrior” linux laptop.  A computer that sits outside your organization's network
* Add sudo user
* Configure IP configuration (ip, mask, gateway etc.)
* Configure IP route to direct certain traffic to the organization’s DMZ

Fw01: This is a vyos router/firewall that connects the SEC-350 (ISP), DMZ, and LAN networks
* Add and set adapters in VSphere
* Configure hostname
* Configure ip address configuration per the 3 interfaces
* Set default routing rules
* Set DNS forwarding and forwarding rules
* Set NAT rules

Web01: This is the organization's CENTOS web server in the DMZ
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration (static) including Gateway and DNS
* Set firewall rules
* Configure as a web server
* Configure as rsyslog client

Log01: This is the organization’s CentOS log server (in DMZ for now)
* Add user, set password, add to sudo (wheel) group
* Set hostname
* Set ip configuration (static) including Gateway and DNS
* Set firewall rules
* Configure as rsyslog server


## Completing the lab
### Part 01 - Configuring rw01
To start this lab, I first had to configure rw01. I began by double-checking my VM settings to ensure that it was connected on the SEC-350 WAN.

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

# Change the hostname
hostnamectl set-hostname rw01-isaiah
```

After this I had to assign rw01 an IP address from our IP distribution. I did this by going to my connection settings, and adding a new manual connection with an IP address of `10.0.17.42`, a subnet mask of `255.255.255.0`, and a default gateway of `10.0.17.2`. I then went into my terminal and ran the command `ip a` to display my active IP address.

![{E9F729D2-0BF9-47F4-8F3D-811A85CB14CE}](https://github.com/user-attachments/assets/19d132a8-e4a4-47f9-8379-0cd4c0723838)

After this I opened up a web browser and navigated to Champlain's homepage. Here I took a screenshot for my first deliverable.

![{0CF95335-1412-4738-A641-8C6D0A56DB91}](https://github.com/user-attachments/assets/9956f957-ab58-4a06-8a5b-85df3d239f0b)

With this done, I moved onto configuring fw01.

### Part 02 - Configuring fw01

To start configuring fw01, I started by going into vCenter, and adjusting network adapter 2 to use my DMZ network, and then added a new connection with my LAN network.

![{756D27A4-C571-4683-BCCC-6CA7C40873CE}](https://github.com/user-attachments/assets/634d3be7-35ff-4a94-a416-242bf5b8776d)

I then booted and logged into fw01, here I ran the following commands to change the hostname:

```
# Enter the configuration terminal
configure

# Set the hostname
set system host-name fw1-yourname

# Commit and save the changes
commit
save

# Exit out of the configuration terminal
exit 
```

After this I checked the active interfaces by running the `show interfaces` command to confirm that all three of my connections were there:

![{7E9A2D87-2B97-4CC5-92FB-6D9DFDBDE053}](https://github.com/user-attachments/assets/c5f95677-26c4-4828-b872-68d2f9b78147)

In the off chance that there was some lingering DHCP addresses I needed to delete, I would be able to do this with the following commands:

```
# Enter the configuration terminal
configure

# Delete the DHCP address from interface eth0
delete interfaces ethernet eth0 address dhcp

# Commit and save the changes
commit
save

# exit the configuration terminal
exit
```

I did not have to do this in my case, so I moved on to setting descriptions for each of my interfaces. I did this by running the following commands:
```
# Enter the configuration terminal
configure

# Set the description for eth0
set interfaces ethernet eth0 description SEC350-WAN

# Set the description for eth1
set interfaces ethernet eth1 description SEC350-DMZ

# Set the description for eth1
set interfaces ethernet eth1 description SEC350-LAN

# Commit and save the changes
commit
save

# Exit the configuration terminal
exit
```

After this I ran the `show interfaces` command again to show my connections with my newly added descriptions:

![{CEC3F2D1-405F-4FF2-A711-90320ADBC9F3}](https://github.com/user-attachments/assets/5ba53b74-dc94-4bd0-87f7-b391270c1eb3)

I then added the corresponding IP addresses to these connections using the following commands:

```
# Enter the configuration terminal
configure

# Set the IP address for the WAN
set interfaces ethernet eth0 address 10.0.17.142/24

# Set the IP address for the DMZ
set interfaces ethernet eth1 address 172.16.50.2/29

# Set the IP address for the LAN
set interfaces ethernet eth2 address 172.16.150.2/24

# Commit and save the changes
commit
save

# Exit the configuration terminal
exit
```

After this, I once again ran the `show interfaces` command to show my configuration:

![{E7CCF03D-0CC3-4B5D-BCE9-2CC871EF96DB}](https://github.com/user-attachments/assets/47ce9df8-9e60-4e21-a297-c00d6e055933)

Next up I needed to set both the default gateway and DNS server to the SEC350-Gateway Firewall at `10.0.17.2`. I did this by running the following commands:

```
# Enter the configuration terminal
configure

# Set the default gateway
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

# Set the name server
set system name-server 10.0.17.2

# Commit and save the changes
commit
save

# Exit the configuration terminal
exit
```

Finally, I confirmed I had connectivity by entering the configuration terminal and pinging google.com. I took a screenshot of this for my second deliverable:

![{EEB1792E-16EA-455C-BB2C-7DE737D8787E}](https://github.com/user-attachments/assets/d5acc5d4-de7d-4b2d-8818-a8492d3c285c)

This wrapped up my configuration on the firewall. I moved on and started configuring web01.

### Part 03 - Configuring web01

I started by confirming that web01 was on my DMZ network.

![{E965DAEF-3ED9-4F47-A1B7-EAC92198A879}](https://github.com/user-attachments/assets/c7eda830-c5f6-4614-a3e7-2d4f34fe8302)

After this, I ran the `nmtui` command, and configured my IP address and hostname. I set the hostname to `web01-isaiah`, and gave it a manual IPv4 address of `172.16.50.3/29`, and a default gateway and nameserver of `172.16.50.2`. I then ensured that I was able to ping the default gateway by running the command `ping -c1 172.16.50.2`:

![{F905CEA7-ECA1-42EF-960E-B61BE5A66E6B}](https://github.com/user-attachments/assets/bc3d4a00-0147-4202-ba10-c398753af4f4)

I then created a new user, set its password, and added the user to the sudoers group through the following commands:

```
# Create the user named "isaiah"
sudo useradd isaiah

# Set the password for the account
passwd isaiah

# Set the user to the wheel group 
usermod -aG wheel isaiah
```

I then attempted to ping google.com, knowing it would fail because fw01 is not configured to translate IP addresses from the DMZ yet, nor is it configured to forward DNS from the DMZ Subnet. I then moved on to configuring fw01 for NAT and DNS forwarding.

### Part 04 - Configuring fw01 for NAT and DNS Forwarding

Remoting back into FW01, I ran the following commands to configure NAT and DNS forwarding:

```
# Enter the configuration terminal
configure

# Create a NAT rule for DMZ to WAN
set nat source rule 10 description "NAT from DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade

# Commit and save the changes
commit
save
```

I now should of been able to ping Google's default gateway on web01, but not resolve the DNS lookup for "google.com". I checked this by running the command `ping -c1 8.8.8.8` on web01, and then `ping google.com`. I took a screenshot of the outputs for my third deliverable:

![{9652AED3-0152-4F45-8057-A6D33B9C3A3E}](https://github.com/user-attachments/assets/4b1f7f44-f81d-47be-baa6-28e429cf24bb)

I then had to configure DNS forwarding on FW01. I did this by running the following commands:

```
# Enter the configuration terminal
configure

# Configure DNS forwarding on the DMZ network
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system

# Commit and save the changes
commit
save
```

With this DNS forwarding configured, I was then able to ping google.com from web01. I took a screenshot of this for my fourth deliverable.

![{F86ACF9D-B5FB-4CAD-84F8-C7472D16ADF0}](https://github.com/user-attachments/assets/2f65ae25-2b1d-4cca-b591-3d56509a4543)

I was then able to move on, and I started to configure log01

### Part 05 - Configuring log01

To start, I booted up log01, and ensured it was on the DMZ network for now. I then used `nmtui` to configure the hostname as well as the IP address. I gave it a manual IPv4 address of `172.16.50.5/29`, and a default gateway and nameserver of `172.16.50.2`. I then created a new user, set its password, and added the user to the sudoers group through the following commands:

```
# Create the user named "isaiah"
sudo useradd isaiah

# Set the password for the account
passwd isaiah

# Set the user to the wheel group 
usermod -aG wheel Isaiah
```

I also changed the password of the root account before swapping users to my new account using the `passwd root` command. After this I ran the `ifconfig` command to show my network configuration, and ran the `ping -c1 google.com` command to successfully ping Google. I then took a screenshot of this for my fifth deliverable:

![image](https://github.com/user-attachments/assets/eec8dc61-0983-4f54-ab5b-b8fe977ca236)

I then went on to host Apache on web01.

### Part 06 - Further configuration & installing a web server on web01

Before I installed Apache, I ran the `sudo yum update` command to update the yum package manager. After a lengthy update, I ran the commands to install and run Apache HTTPd services:

```
# Install HTTPd services
sudo yum install httpd

# Run the service
sudo systemctl start httpd

# Ensure the service is running
sudo systemctl status httpd
```

After this, I needed to open up ports/services on my firewall on web01 to allow connections to my web server. To do this I ran either of the following commands:
```
# To enable via service:
firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=https

# To enable via port:
firewall-cmd --permanent --zone=public --add-port=80/tcp
firewall-cmd --permanent --zone=public --add-port=443/tcp 

# Reload the firewall
firewall-cmd --reload
```

With my web server up, I went on to try to connect to the web server via rw01. To do this, I needed to tell rw01 to route any address within my DMZ to my firewall's WAN interface. I did this by editing my connection, going to my IPv4 settings, clicking routes, and adding the corresponding information:

![image](https://github.com/user-attachments/assets/d75c0ee9-e389-435c-bd06-fb1a2394a6ff)

I clicked "OK" and saved my changes. After this I ran the `sudo systemctl restart NetworkManager` command to restart networking, and tried to navigate to the webserver at `http://172.16.50.3`, but this did not work. I then added the IP route manually through the command `sudo ip route add 172.16.50.3/29 via 10.0.17.142`. After reloading the network manager once more, I was able to connect successfully. I took a screenshot of this for my sixth deliverable:

![image](https://github.com/user-attachments/assets/3ca93675-ae7b-4dab-827d-19e1b67ff1f9)

With my web server, I was able to move to the next part, involving setting up rsyslog services on log01.

### Part 07 - Configuring rsyslog services on log01

For this part, I had to first open port 514 for TCP/UDP on log01. To do this I ran the following commands:

```
# Open port 514 TCP/UDP
firewall-cmd --permanent --zone=public --add-port=514/tcp
firewall-cmd --permanent --zone=public --add-port=514/udp

# Reload the firewall
firewall-cmd --reload

# Check the firewall rules
firewall-cmd --list-all
```

I ensured that ports 514 TCP and UDP were open:

![image](https://github.com/user-attachments/assets/29de0fe8-6db4-4065-bf53-331cb322a227)

I then had to adjust the rsyslog.conf file to receive logs over ports 514 TCP/UDP. To do this I ran the `sudo vi /etc/rsyslog.conf` command to open the configuration file within the vi editor. Here I uncomment the following lines:

![image](https://github.com/user-attachments/assets/e38b8584-d053-4655-8a69-edea09df9dce)

I saved the file and ran the following commands to restart rsyslog, and to ensure that it was listening to these ports appropriately:

```
# Restart rsyslog
sudo systemctl restart rsyslog

# Check if port 514 is being listened to
sudo netstat -tupan | grep 514
```

![image](https://github.com/user-attachments/assets/61a25f8a-9f41-45d2-a5af-0ef358d79580)

After confirming that rsyslog was listening to port 514, I started configuring the rsyslog client on web01.

### Part 08 - Configuring rsyslog client on web01

To start I checked if rsyslog was installed on web01 by running the command `sudo systemctl status rsyslog`. After I confirmed it was not installed, I ran the command `sudo yum install rsyslog` to install it. I then ran the `sudo vi /etc/rsyslog.d/sec350.conf` to create a file within the rsyslog folder, and I added the following contents to send UDP logs to the remote server at `172.16.50.5`:

![image](https://github.com/user-attachments/assets/e50196af-e8b8-4511-87f7-fd504b4af33c)

I then restarted the rsyslog service with the `sudo systemctl restart rsyslog` command. I then had to test rsyslog messaging from web01 to log01. To do this I ran the command `sudo systemctl restart rsyslog` to restart the service, and the command`sudo tail -f /var/log/messages` from log101 to look at the most recent log messages. 

![image](https://github.com/user-attachments/assets/108c95a2-a100-433b-8806-8411faeb919b)

I then went to web01 and ran the commands to restart rsyslog, and send a syslog message using the local logger:

```
# Restart rsyslog service
sudo systemctl restart rsyslog

# Send a syslog message
logger -t IsaiahTest TestFromWeb01ToLog01
```

I then went back to log01, and took a screenshot of the log showing up for my seventh deliverable:

![image](https://github.com/user-attachments/assets/8a88867a-1e81-400d-a0bf-3bf7d2d2bc1b)

This finished my configuration for this lab. For the last task, I simply had to remote from rw01 into web01, and then from web01 into log01.

### Part 09 - Layered SSH 

This last section required me to just SSH from rw01 into web01, and then from web01 into log01. I did this and took a screenshot for eighth deliverable:

![image](https://github.com/user-attachments/assets/f211c57d-c5c7-482a-b7a6-7e7752ae2a45)


## Deliverables

My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18507079/Lab.1-1.-.Routing.DMZ.pdf).

#### Deliverable 1: Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window:

> This screenshot shows rw01 successfully connected to the Champlain College webpage after configuring my networking.
> 
> ![image](https://github.com/user-attachments/assets/fa813a99-6340-4c62-b71a-06c06c628aab)

#### Deliverable 2: Successfully ping google.com from fw01:

> This screenshot shows a successful ping from fw01 to google.com after configuring it.
> 
> ![image](https://github.com/user-attachments/assets/0e4288bc-3649-4ed4-be03-9d9a10b6854e)


#### Deliverable 3: Provide a screenshot of a successful ping from web01 to 8.8.8.8 followed by a failed DNS lookup for google.com:

> This screenshot shows a successful ping to Google’s public DNS at 8.8.8.8, but failing to resolve google.com.
> 
> ![image](https://github.com/user-attachments/assets/f7cc18d1-c617-4cec-ba02-43933df74b0f)

#### Deliverable 4: Submit a successful ping to google.com from web01, and make sure your hostname is correct as well:

> This screenshot shows web01 now successfully resolving google.com after configuring DNS forwarding.
> 
> ![image](https://github.com/user-attachments/assets/c4ea22d7-4841-43ed-b689-d3e7f32d85eb)

#### Deliverable 5: Submit a screenshot of your ifconfig followed by a successful ping to google.com from log01:

> This screenshot shows me running the ifconfig command on log01 to show my network configuration, and then a successful ping to google.com.
> 
> ![image](https://github.com/user-attachments/assets/308481a8-08a0-47db-a332-5ac828280c5a)

#### Deliverable 6: Submit a screenshot showing rw01 successfully browsing the test page on your httpd server:

> This screenshot shows rw01 successfully accessing my web server's test page after configuring an IPv4 route to the DMZ network.
> 
> ![image](https://github.com/user-attachments/assets/71b49616-f96e-47d2-8202-7cbb73e961ef)

#### Deliverable 7: Take a screenshot that shows the test message arriving in log01’s /var/log/messages file from web01:

> This screenshot shows my test message sent from web01 appearing on log01’s /var/log/messages file.
>
> ![image](https://github.com/user-attachments/assets/33992b93-fa96-4335-9e13-0763f3daf104)

#### Deliverable 8: Provide a screenshot that shows this layered ssh session:

> This screenshot shows me using the ssh command to remote from rw01 into web01, and then from web01 into log01.
> 
> ![image](https://github.com/user-attachments/assets/c3ffdd57-caa0-4044-979f-443fddb00f67)

#### Deliverable 9: VYOS Tech Journal Entry. Create a standalone article on vyos. Make sure you document those commands used during this course of this lab like setting the hostname, interfaces, gateway,dns, nat and dns forwarding:

> Below is a link to my Github entry where I cover working with vyos, and configuring fw01:
> 
> https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-02---configuring-fw01

#### Deliverable 10: syslog Tech Journal Entry. Take notes on the configuration steps necessary to create a syslog server and a syslog client:

> Below is a link to tech journal entry where I cover creating a syslog server and client:
>
> https://github.com/Isaiah-River/SEC-350/wiki/Lab-1%E2%80%901-%E2%80%90-Routing-&-DMZ#part-07---configuring-rsyslog-services-on-log01

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>