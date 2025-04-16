# Navigation
## Overview

For my project I worked alone, as I've been unable to get in touch with my groupmate. I decided to focus on Wireguard, a relatively simple and straightforward VPN solution.

## Objectives
## Completing the project

### Part 01 - Installing Wireguard

```
# Install Wireguard
sudo apt install wireguard

# Allow Wireguard traffic through Firewalld
sudo firewall-cmd --add-port=51820/udp --permanent
sudo firewall-cmd --reload

sudo systemctl start wireguard
sudo systemctl status wireguard
```

### Part 02 - Adjusting firewalls to allow for VPN services
