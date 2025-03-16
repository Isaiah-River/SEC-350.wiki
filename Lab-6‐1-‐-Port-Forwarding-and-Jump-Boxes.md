# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Remove static route from rw01
To start this lab, I removed the static route from rw01 and moved it to the DMZ network. I did this by running the following commands:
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