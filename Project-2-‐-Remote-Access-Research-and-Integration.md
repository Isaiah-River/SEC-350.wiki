```
  docker run -d \
  --name=wg-easy \
  -e WG_HOST=172.16.50.4 \
  -e PASSWORD=KWPWG501!123 \
  -v ~/.wg-easy:/etc/wireguard \
  -p 51820:51820/udp \
  -p 51821:51821/tcp \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_MODULE \
  --sysctl="net.ipv4.conf.all.src_valid_mark=1" \
  --sysctl="net.ipv4.ip_forward=1" \
  --restart unless-stopped \
  weejewel/wg-easy
```


# Navigation
## Overview

For my project I worked alone, as I've been unable to get in touch with my groupmate. I decided to focus on Wireguard, a relatively simple and straightforward VPN solution.

## Objectives
## Completing the project

### Part 01 - Installing Wireguard

edge 01
```
# Enter Config Mode
configure

# Firewall Rule used to give WAN access to Jump
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 description "Allow Jump to WAN"
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4

# Set Config
commit
```

jump01
```
# Install Docker
curl -sSL https://get.docker.com | sh
exit



# Allow Wireguard traffic through Firewalld
sudo firewall-cmd --add-port=51820/udp --permanent
sudo firewall-cmd --reload

sudo systemctl start wireguard
sudo systemctl status wireguard
```

### Part 02 - Adjusting firewalls to allow for VPN services

```
# Enter Config Mode
configure

# Allow Wireguard traffic from WAN to JUMP
set firewall name WAN-to-DMZ rule 25 action accept
set firewall name WAN-to-DMZ rule 25 description 'Allow Wireguard from WAN to JUMP'
set firewall name WAN-to-DMZ rule 25 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 25 destination port 51820
set firewall name WAN-to-DMZ rule 25 protocol udp

# Add NAT Forward Rule for Wireguard
set nat destination rule 25 description 'WG->JUMP'
set nat destination rule 25 destination port 51820
set nat destination rule 25 inbound-interface eth0
set nat destination rule 25 protocol udp
set nat destination rule 25 translation address 172.16.50.4
set nat destination rule 25 translation port 51820

# Save Configuration
commit
save
```