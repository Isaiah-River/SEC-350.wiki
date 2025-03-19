# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Remove static route from rw01](#part-01---remove-static-route-from-rw01)
    * [Part 02 - Port forwarding](#part-02---port-forwarding)
    * [Part 03 - Configuring log01 as a jump box](#part-03---configuring-log01-as-a-jump-box)
    * [Part 04 - Firewalls and SSH](#part-04---firewalls-and-ssh)
    * [Part 05 - Key generation on rw01](#part-05---key-generation-on-rw01)
    * [Part 06 - Port Forward TCP/22 to jump01](#part-06---port-forward-tcp22-to-jump01)
    * [Part 07 - Installing Wazuh agent on jump01](#part-07---installing-wazuh-agent-on-jump01)
* [Deliverables](#deliverables)
## Overview
In this [lab](https://github.com/user-attachments/files/19341147/SEC-350.Lab.6.1.Port.Forwarding.and.Jump.Boxes.pdf),  I fine tuned my network configurations to remove rw01 static route to my webserver. I also configured port forwarding via NAT for my webserver as well as a newly configured jump box. I then set up SSH keys between jump01 and rw01, and installed a Wazuh agent on jump01.

## Objectives
* Set up NAT to the web server as well as the newly created jump box
* Create and share a keypair between jump01 and rw01. 
* Install a Wazuh agent on jump01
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
# Remove rsyslog
sudo yum remove rsyslog -y

# Adjust the networking to give it an address of 172.16.50.4, and a hostname of jump01-isaiah
nmtui

# Show IP configuration
ip a

curl http://172.16.50.3
```

I then took a screenshot for my third deliverable:

![image](https://github.com/user-attachments/assets/9fc19906-daa1-4a1d-b6fd-f40611ae8796)

### Part 04 - Firewalls and SSH

At this point I adjusted my firewall to allow mgmt to SSH into any box on the DMZ network. To do so, I ran the following commands:

```
# Remove SSH service to any address
delete service ssh listen-address 0.0.0.0

# Set SSH service to the MGMT network
set service ssh listen-address 172.16.150.2

# Commit and save
commit
save
```

### Part 05 - Key generation on rw01

Next up I went to create SSH keys on rw01, and then copied them over to jump01. To do so I ran the following commands:

```
# SSH into rw01
ssh 10.0.17.42

# Generate a keypair
ssh-keygen -t rsa -C "Isaiah-Sec350"

# Exit out of SSH
exit

# Secure copy the public key from rw01 to jump01
scp 10.0.17.42:/home/isaiah/.ssh/id_rsa.pub /home/isaiah/.ssh

# Create a new user
sudo adduser isaiah-jump

# Remove their password
sudo passwd -d isaiah-jump 

# Copy the public key to the new users authorized keys 
sudo cp /home/isaiah/.ssh./id_rsa.pub /home/isaiah-jump/.ssh/authorized_keys

# Adjust permissions
sudo chmod 700 /home/isaiah-jump/.ssh
sudo chmod 600 /home/isaiah-jump/.ssh/authorized_keys
sudo chown -R isaiah-jump:isaiah-jump /home/isaiah-jump/.ssh
```

After this, I edited my SSH settings by running the command `vi /etc/ssh/sshd_config` and made sure to uncomment the pubkey authentication line. I then ran the command `sudo systemctl restart sshd` to restart the SSH daemon. 

### Part 06 - Port Forward TCP/22 to jump01
At this point I went to set up port forwarding of traffic on TCP/22 to my jump box. I did this by running the following commands:
```
# Set up an SSH rule to allow SSH capabilities
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 description "ssh capabilities"
set firewall name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 20 destination port 22
set firewall name WAN-to-DMZ rule 20 protocol tcp

# Set up a NAT to send SSH traffic to jump01.
set nat destination rule 20 description "ssh to jump"
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 destination port 22
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4

# Commit and save
commit
save
```

I then went to rw01, and ran the command `ssh -i /.ssh/id_rsa isaiah-jump@10.0.17.142` to remote into jump01 without a password. I took a screenshot for my fourth deliverable:

![image](https://github.com/user-attachments/assets/9f67d0fa-fe2b-4fc7-94b4-4e913f3dc39d)

### Part 07 - Installing Wazuh agent on jump01

For this part, I went to my Wazuh dashboard, and then to "Agents" and selected "Deploy a new agent". I then selected the following settings:

```
OS: RPM amd64
Server Address: 172.16.200.10
Group: linux
```

I then copied the command it provided and ran the following on jump01:

```
curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm

# Reload daemons, and enable and start the Wazuh agent
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

I then went back into my Wazuh dashboard, and ensured my agent was up and running. I took a screenshot for my fifth deliverable:

![image](https://github.com/user-attachments/assets/4bb8fdf0-d6c0-415c-bbf2-a9a57dccb64e)

## Deliverables

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>
