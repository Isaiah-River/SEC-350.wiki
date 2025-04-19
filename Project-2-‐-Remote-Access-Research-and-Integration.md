# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the project](#completing-the-project)
    * [Part 01 - Installing WireGuard](#part-01---installing-wireguard)
    * [Part 02 - Adjusting firewalls to allow for VPN services](#part-02---adjusting-firewalls-to-allow-for-vpn-services)
    * [Part 03 - Configuring WireGuard](#part-03---configuring-wireguard)

## Overview

For my project, I worked alone, as I've been unable to get in touch with my groupmate. I decided to focus on WireGuard, a relatively simple and straightforward VPN solution.

## Objectives
* Installing & configuring WireGuard
    * Setting up client and server sides with key pairs and configurations
* Configuring firewalls to allow WireGuard traffic
* Remoting from traveler to mgmt02 using WireGuard

## Completing the project

### Part 01 - Installing WireGuard

To start this project, I went to edge01, and I opened up traffic to the WAN from my jump01 box to allow me to download WireGuard.
```
# Enter Config Mode
configure

# Firewall Rule used to give WAN access to jump01
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 description "Allow Jump to WAN"
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.4

# Set Config
commit
```

After opening up my firewall, I installed WireGuard, and opened up my local firewall for its traffic by running the following commands:
```
# Install WireGuard
sudo yum install yum-utils epel-release
sudo yum-config-manager --setopt=centosplus.includepkgs=kernel-plus --enablerepo=centosplus --save
sudo sed -e 's/^DEFAULTKERNEL=kernel$/DEFAULTKERNEL=kernel-plus/' -i /etc/sysconfig/kernel
sudo yum install kernel-plus wireguard-tools

# Reboot VM
sudo reboot

# Allow WireGuard traffic through the firewall
sudo firewall-cmd --add-port=51820/udp --permanent
sudo firewall-cmd --zone=public --add-masquerade --permanent
sudo firewall-cmd --reload
```

With this finished, I went back and removed my temporary rule on edge01.

```
# Enter Config Mode
configure

# Firewall Rule used to give WAN access to jump01
remove firewall name DMZ-to-WAN rule 999 action accept
remove firewall name DMZ-to-WAN rule 999 description "Allow Jump to WAN"
remove firewall name DMZ-to-WAN rule 999 source address 172.16.50.4

# Set Config
commit
```

### Part 02 - Adjusting firewalls to allow for VPN services

With WireGuard installed, I went to adjust my edge01 firewall rules to allow for its traffic through my network. I did this by running the following commands: 
```
# Enter Config Mode
configure

# Allow Wireguard traffic from WAN to jump01
set firewall name WAN-to-DMZ rule 25 action accept
set firewall name WAN-to-DMZ rule 25 description 'Allow Wireguard from WAN to jump01'
set firewall name WAN-to-DMZ rule 25 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 25 destination port 51820
set firewall name WAN-to-DMZ rule 25 protocol udp

# Add NAT Forward Rule for Wireguard
set nat destination rule 25 description 'WireGuard to jump01'
set nat destination rule 25 destination port 51820
set nat destination rule 25 inbound-interface eth0
set nat destination rule 25 protocol udp

# Add NAT rules
set nat destination rule 25 translation address 172.16.50.4
set nat destination rule 25 translation port 51820

# Save Configuration
commit
save
```

I then went on to finish up my WireGuard configuration.

### Part 04 - Configuring WireGuard and enabling Remote Desktop Services

To start with my Wireguard configuration I went to jump01, and ran the following commands:

```
# Generate WireGuard Server & Client keypairs
sudo wg genkey | sudo tee /etc/wireguard/client-private | sudo wg pubkey | sudo tee /etc/wireguard/client-public
sudo wg genkey | sudo tee /etc/wireguard/srvkey-private | sudo wg pubkey | sudo tee /etc/wireguard/srvkey-public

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
PreUp = iptables -t nat -A POSTROUTING -o ens192
PostDown = iptables -t nat -D PREROUTING -p tcp -d 10.10.10.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
PostDown = iptables -t nat -D POSTROUTING -o ens192

[Peer]
PublicKey = <Insert client public key>
AllowedIPs = 10.10.10.2/24
PersistentKeepalive = 25
```

I then ran the command `sudo systemctl start wg-quick@wg0` to start the service.

After this, I went to jump01, and downloaded WireGuard. I then created a new tunnel, and I then right-clicked and edited my tunnel, adding in the following content:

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

After this, I clicked "Activate" on my tunnel and ensured I was able to ping my `10.10.10.1` address. 

![image](https://github.com/user-attachments/assets/7afb3aae-ba10-4654-8319-eeb14187ce56)

After this, I went to mgmt02 and navigated to "Remote Desktop Settings", and then enabled remote desktop. After this I went back to jump01, and used Remote Desktop to remote into `10.10.10.1`, which brought me to my mgmt02 VM.

![image](https://github.com/user-attachments/assets/e715eb1f-d4ba-48dd-a850-c98306a05579)


