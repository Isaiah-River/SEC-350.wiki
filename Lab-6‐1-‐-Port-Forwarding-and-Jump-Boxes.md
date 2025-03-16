# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Remove static route from rw01
To start this lab, I removed the static route from rw01 and the DMZ network. I did this by running the following commands:
```
# View current IP routes
ip route

# Delete the route to the DMZ network
sudo ip route del 172.16.50.0/29 via 10.0.14.142

# View the IP routes now that the route to the DMZ has been removed.
ip route
```

I took a screenshot for my first deliverable.

![image](https://github.com/user-attachments/assets/43758264-6637-4ea6-a30e-21e878a23c62)

### Part 02 - Port forwarding

I then moved on to set up NAT between traffic going from the inside of the network to the WAN. To do this, I went to fw01, and I ran the following commands:

```
# Adjust the DMZ to WAN rule to set up NAT 
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
set nat destination rule 10 protocol tcp
set nat source rule 10 description "HTTP -> web01"
set nat source rule 10 destination port 80

# Show the new NAT rule
show nat destination rule 10
```

![image](https://github.com/user-attachments/assets/6c95d4d9-2be6-4c7a-8083-8872d0808e5f)

After this, I went to rw01, and curled my WAN address with the command `curl http://10.0.17.142`. I took a screenshot for my second deliverable:

![image](https://github.com/user-attachments/assets/5e5d6cca-5de7-48af-aee1-771329b2b305)

### Part 03 - Configuring log01 as a jump box

For this next part, I went to repurpose my log01 box as a jump box. To do so I did the following:

```
# Set the hostname
sudo hostname jump01-isaiah

# Remove rsyslog
sudo yum remove rsyslog -y

# Adjust the networking to give it an address of 172.16.50.4
nmtui
```

