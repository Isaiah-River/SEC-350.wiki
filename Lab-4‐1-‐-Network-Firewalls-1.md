# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Ensuring connectivity](#part-01---ensuring-connectivity)
    * [Part 02 - Creating zone policies on fw01](#part-01---ensuring-connectivity)
    * [Part 03 - Creating default drop and log rules across fw01](#part-03---creating-default-drop-and-log-rules-across-fw01)
    * [Part 04 - Allowing inbound HTTP](#part-04---allowing-inbound-http)
    * [Part 05 - DMZ and LAN Traffic Firewalls](#part-05---dmz-and-lan-traffic-firewalls)
    * [Part 06 - Allow Wazuh agent communications](#part-06---allow-wazuh-agent-communications)
    * [Part 07 - Configure LAN-TO-WAN Firewall](#part-07---configure-lan-to-wan-firewall)
    * [Part 08 - Configure WAN-TO-LAN Firewall](#part-08---configure-wan-to-lan-firewall)
    * [Part 09 - Configure LAN to DMZ Firewall](#part-09---configure-lan-to-dmz-firewall)
    * [Part 10 - Configuring fw-mgmt](#part-10---configuring-fw-mgmt)
    * [Part 11 - Capturing the rest of the deliverables](#part-11---capturing-the-rest-of-the-deliverables)
* [Deliverables](#deliverables)
## Overview
In this [lab](https://github.com/user-attachments/files/18985472/SEC-350.Lab.4.1.-.Network.Firewalls.1.pdf), I worked to configure my firewalls with much stricter policies. This involved setting up a rule to drop packets by default, and then allowing only the relevant traffic through each segment of my network.

## Objectives
* Configuring fw01 & fw-mgmt
* Setting up default logging
* Setting up drop packet policies
* Configuring zones to allow specific traffic through

## Completing the lab
### Part 01 - Ensuring connectivity
To start this lab I had to make sure that each of these following criteria was met:

* rw01 can ping web01 via its static route, rw01 can browse to web01
* wks01 can browse web01
* wks01 can browse wazuh 
* web01 can ping wazuh

After checking each of these requirements, I was able to move on.

### Part 02 - Creating zone policies on fw01
For this part, I connected to fw01, and I began by creating and linking firewall zones to interfaces:

```
# Enter the configuration terminal
configure

# Creating zone policies
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2

# Commit and save changes
commit
save
```

### Part 03 - Creating default drop and log rules across fw01

I next set up some drop and log rules on fw01, applying the rules to the previously created zones. To do this I ran the following commands:

```
# Define firewalls for WAN and DMZ
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log

# Apply the firewall configuration to the previous created zones
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

After this I attempted to ping web01 from rw01, which resulted in a failure due to my newly set rules:

![{DAB069B8-2D4E-41AE-B076-1178C4EA824C}](https://github.com/user-attachments/assets/14cde00d-cd1f-411e-b936-6e89ffbd85f3)

Going back to fw01, I ran the command `tail -f /var/log/messages | grep WAN` to monitor my logs. I then attempted another ping. This showed me a log on fw01, I took a screenshot for my first deliverable:

![{4A60BFA9-B4FE-4E61-9998-35980097D875}](https://github.com/user-attachments/assets/9e139734-e3fd-4374-8753-347a6ea29a8c)

### Part 04 - Allowing inbound HTTP

For this next part, I created a rule that would allow for inbound HTTP within the WAN to DMZ network. To do so I ran the following commands:

```
# Create a rule allowing HTTP to the DMZ from the WAN network
set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"

# Commit and save
commit
save
```

![image](https://github.com/user-attachments/assets/99ba641c-3597-4799-9398-a7e22ca70651)

I then went to rw01, and ran the command `wget http://172.16.50.3`. This failed, in order to resolve this I had to go back to fw01, and I ran the following commands:

```
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state establish 'enable'

# Commit and save
commit
save
```

I then navigated to web01, and setup a basic index.html file in my Apache directory. Going back to rw01, I connected to my webpage and ran the command `wget http://172.16.50.3` to successfully download my webpage this time. I took a screenshot of these for my second deliverable:

![image](https://github.com/user-attachments/assets/6d823dbf-9f7f-489f-94af-addaf635c0df)


### Part 05 - DMZ and LAN Traffic Firewalls

For this next part, I went to configure the connections between the DMZ and LAN network. I began by defining a default policy to drop packets for these networks by running the following commands:

```
# Set the default policy to drop packets, and enable logs
set firewall name LAN-to-DMZ default-action drop
set firewall name DMZ-to-LAN default-action drop
set firewall name LAN-to-DMZ enable-default-log
set firewall name DMZ-to-LAN enable-default-log
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ

# Commit and save
commit
save
```

With my drop rule defined, I went on to examine my drop logs. I started by accessing mgmt01, and pinging web01 (172.16.50.3). Going back to fw01, I then ran the following commands:

```
cat /var/log/messages | grep 1514 | head -1
cat /var/log/messages | grep 1515 | head -1
```

I took a screenshot for my third deliverable: 

![image](https://github.com/user-attachments/assets/86754bbd-82af-491f-831e-1422b279ab34)

### Part 06 - Allow Wazuh agent communications

At this point, I went to allow Wazuh agent communications. To do so I ran the following commands on fw01:

```
# Allow packets to reach the Wazuh server througgh ports 1514 & 1515/TCP
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall name DMZ-to-LAN rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 state establish enable

# Commit and save changes
commit
save
```

I took a screenshot of this for my fourth deliverable

![image](https://github.com/user-attachments/assets/a8f864b3-20b4-49ff-af1e-a6ba93a2d2ee)


### Part 07 - Configure LAN-TO-WAN Firewall

At this point I went on to configure the LAN-to-WAN firewall to allow for my LAN network to reach the internet. To do so I configured fw01 by running the following commands:

```
# Set logging and allow policies for the LAN-to-WAN network
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action accept
set zone-policy zone WAN from LAN firewall name LAN-to-WAN

# Commit and save changes
commit
save
```
### Part 08 - Configure WAN-TO-LAN Firewall

Continuing, I then did the WAN-to-LAN side of the network.
```
# Set up logging, default drop policy, and allow policies for the WAN-to-LAN network
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 10 state established enable
set firewall name WAN-to-LAN rule 10 action accept
set firewall name WAN-to-LAN rule 10 state related enable
set zone-policy zone LAN from WAN firewall name WAN-to-LAN

# Commit and save changes
commit
save
```

I then booted up wks01, and tested my connectivity to champlain.edu. I took a screenshot for my fifth deliverable:

![image](https://github.com/user-attachments/assets/ae2cbcef-9947-41f6-be69-019bcd7eec12)

### Part 09 - Configure LAN to DMZ Firewall

I moved on and configured the firewall between the LAN and the DMZ by running the following commands to allow my LAN network to reach my webserver:
```
# Open access to the webserver from the LAN network
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 source address 172.16.150.0/24
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 protocol TCP
set firewall name LAN-to-DMZ rule 10 destination port 80,443

# Open up port 22 over TCP
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol TCP

# Open up DMZ to LAN 
set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 state establish enable
set firewall name DMZ-to-LAN rule 1 state related enable

# Commit and save changes
commit
save
```

I then connected to my web server from wks01, and took a screenshot for my sixth deliverable.

![image](https://github.com/user-attachments/assets/9f1d7973-e60a-4f4a-a8f0-f0ebd42b56a1)


I then attempted to SSH into web01 with an invalid user, pulled up Wazuh, and found the log for my seventh deliverable:

![image](https://github.com/user-attachments/assets/7baf07aa-95be-4903-b7e1-62cba02a1567)

### Part 10 - Configuring fw-mgmt

At this point I had finished my configuration on fw01, and I went on to now configure the fw-mgmt side. To do so I had to do a lot of similar configuration, to do so I ran the following commands:

```
# Set zones
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1

# Configure LAN to MGMT
set firewall name LAN-to-MGMT default-action drop
set firewall name LAN-to-MGMT enable-default-log
set firewall name LAN-to-MGMT rule 1 action accept
set firewall name LAN-to-MGMT rule 1 state established enable
set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 10 protocol TCP
set firewall name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall name LAN-to-MGMT rule 20 action accept
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 20 destination port 443
set firewall name LAN-to-MGMT rule 20 protocol tcp
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT

# Configure MGMT to LAN
set firewall name MGMT-to-LAN default-action drop
set firewall name MGMT-to-LAN enable-default-log
set firewall name MGMT-to-LAN rule 1 action accept
set firewall name MGMT-to-LAN rule 1 state established enable
set firewall name MGMT-to-LAN rule 10 action accept
set firewall name MGMT-to-LAN rule 10 destination address 172.16.150.0/24
set firewall name MGMT-to-LAN rule 20 action accept
set firewall name MGMT-to-LAN rule 20 destination address 172.16.50.0/29
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN

# Commit and save
commit
save
```

With this finished, I then went to mgmt02, and ran the following commands:

```
wget http://172.16.50.3
ping 172.16.150.10 -n 1
ping champlain.edu -n 1
```

I took a screenshot for my eighth deliverable:

![image](https://github.com/user-attachments/assets/dfa00a55-9d9e-4880-9008-34707460168d)
![image](https://github.com/user-attachments/assets/964addf7-8a47-4de8-bb87-0c57c3e459f2)


### Part 11 - Capturing the rest of the deliverables
For this next part I ran the following commands fw-mgmt:

```
# Deliverable 9 - On fw-mgmt
show zone 
```

![image](https://github.com/user-attachments/assets/322e86c4-e500-40d0-bf33-da2b7772995c)


```
# Deliverable 10 - On fw01 & fw-mgmt
show firewall name LAN-TO-MGMT
```
![image](https://github.com/user-attachments/assets/e131a65a-a3aa-4640-befd-7413f17ab878)
![image](https://github.com/user-attachments/assets/74ec48e3-43c8-471d-9348-4d4f29af2fcc)



```
# Deliverable 11 - On fw01 & fw-mgmt
show firewall name MGMT-TO-LAN
```

![image](https://github.com/user-attachments/assets/4604fc68-a2be-4fdd-81ca-018ebe551ad3)


After this, I went to mgmt01 and tried to ssh into web01 using a fake account. I then once again pulled up the log in Wazuh and took a screenshot for my 12th deliverable:

![image](https://github.com/user-attachments/assets/31790e9b-d4e4-418f-90ab-5a3cd77a98e6)


## Deliverables
My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18985740/Lab.4.1.-.Network.Firewalls.1.pdf).



<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>