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
# Install Wireguard
sudo yum install yum-utils epel-release
sudo yum-config-manager --setopt=centosplus.includepkgs=kernel-plus --enablerepo=centosplus --save
sudo sed -e 's/^DEFAULTKERNEL=kernel$/DEFAULTKERNEL=kernel-plus/' -i /etc/sysconfig/kernel
sudo yum install kernel-plus wireguard-tools

# Reboot VM
sudo reboot

# Allow Wireguard traffic through the firwall
sudo firewall-cmd --add-port=51820/udp --permanent
sudo firewall-cmd --zone=public --add-masquerade --permanent
sudo firewall-cmd --reload
```

### Part 02 - Adjusting firewalls to allow for VPN services

Edge01: 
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

### Part 03 - Configuring Wireguard

```
# Generate Wireguard Server & Client keypairs
sudo wg genkey | sudo tee /etc/wireguard/srvkey-private | sudo wg pubkey | sudo tee /etc/wireguard/srvkey-public
sudo wg genkey | sudo tee /etc/wireguard/client-private | sudo wg pubkey | sudo tee /etc/wireguard/client-public

sudo vi /etc/wireguard/wg0.conf
```

I then populated the configuration with the following content:

```
[Interface]
Address = 10.10.10.1/24
SaveConfig = true
PrivateKey = <Insert server private key>
ListenPort = 51820
PreUp = sysctl -w net.ipv4.ip_forward=1
PreUp = iptables -t nat -A PREROUTING -p tcp -d 10.10.10.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PreUp = iptables -t nat -A POSTROUTING -o $netadapter
PostDown = iptables -t nat -D PREROUTING -p tcp -d 10.10.10.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PostDown = iptables -t nat -D POSTROUTING -o $netadapter

[Peer]
PublicKey = <Insert client public key>
AllowedIPs = 10.10.10.2/24
PersistentKeepalive = 25
```

After this, I went to jump01, and downloaded Wireguard. I then created a new tunnel, I then right clicked and edited my tunnel, adding into the following content:

```
[Interface]
PrivateKey = <Insert Client Private Key>
Address = 10.10.10.2/24

[Peer]
PublicKey = <Insert Server Public Key>
AllowedIPs = 10.10.10.1/24
Endpoint = 10.0.17.142:51820
PersistentKeepalive = 25
```

![image](https://github.com/user-attachments/assets/0af58e35-c93d-46e0-bd59-73155301d189)

