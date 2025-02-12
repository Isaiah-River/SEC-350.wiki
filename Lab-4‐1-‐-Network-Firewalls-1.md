# Navigation
## Overview
## Objectives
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

### Part 04 -
### Part 05 -
### Part 06 -
### Part 07 -
### Part 08 -
### Part 09 -
### Part 10 -
## Deliverables