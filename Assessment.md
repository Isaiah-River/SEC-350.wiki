# Part 01 - Temporary Networking Setup & Initial Commands
** NOTE: Set everything to WAN to start **

## fw01
```
configure

set interfaces ethernet eth0 address 10.0.17.142/24
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2

commit
save
```

## traveler01:
Adjust internet connection:

![image](https://github.com/user-attachments/assets/2bbb746e-c923-496e-a75e-d571834b1b37)

## nginx01


```
sudo vi /etc/netplan/00-installer-config.yaml
```

![image](https://github.com/user-attachments/assets/41eb0d04-d05d-4cf1-a71e-1bc6d8fc75b2)

```
sudo netplan apply
sudo apt update
sudo apt-get install nginx -y
sudo passwd champuser
sudo adduser isaiah
sudo adduser isaiah sudo
```


## dhcp01:
```
sudo vi /etc/netplan/00-installer-config.yaml
```
![image](https://github.com/user-attachments/assets/10f95f91-961b-4ca7-a5dc-20d762b28658)



```
sudo netplan apply
sudo apt update
sudo apt install isc-dhcp-server -y
sudo passwd champuser
sudo adduser isaiah
sudo adduser isaiah sudo
```

# Part 02 - Copying scripts to hosts

## traveler01:

Download

https://tinyurl.com/sec350traveler

```
set-executionpolicy remotesigned
~/Downloads/rw01.ps1
```

Download these scripts:
https://github.com/Isaiah-River/SEC-350/blob/main/Assessment

Start PowerShell
```
scp C:\Users\champuser\Downloads\edge01.sh vyos@10.0.17.142:/home/vyos/

scp C:\Users\champuser\Downloads\nginx01\00-installer-config.yaml champuser@10.0.17.250:/home/champuser/
scp C:\Users\champuser\Downloads\nginx01\nginx01.sh champuser@10.0.17.250:/home/champuser/
scp C:\Users\champuser\Downloads\nginx01\index.html champuser@10.0.17.250:/home/champuser/

scp C:\Users\champuser\Downloads\dhcp01\00-installer-config.yaml champuser@10.0.17.251:/home/champuser/
scp C:\Users\champuser\Downloads\dhcp01\dhcp01.sh champuser@10.0.17.251:/home/champuser/
scp C:\Users\champuser\Downloads\dhcp01\dhcpd.conf champuser@10.0.17.251:/home/champuser/
scp C:\Users\champuser\Downloads\dhcp01\isc-dhcp-server champuser@10.0.17.251:/home/champuser/

```


# Part 03 - Running scripts
## nginx01:

```
chmod +x nginx01.sh
cd ~
./nginx01.sh
```

## dhcp01:

```
chmod +x dhcp01.sh
cd ~
./dhcp01.sh
```

## edge01:

```
chmod +x edge01.sh
cd ~
./edge01.sh
```

### Part 04 - Installing Wazuh Agents

## mgmt01

```
ssh isaiah@172.16.50.3

wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb && sudo WAZUH_MANAGER='172.16.50.3' WAZUH_AGENT_GROUP='linux' WAZUH_AGENT_NAME='nginx01' dpkg -i ./wazuh-agent_4.7.5-1_amd64.deb

daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

exit

ssh isaiah@172.16.150.5

wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.5-1_amd64.deb && sudo WAZUH_MANAGER='172.16.150.5' WAZUH_AGENT_GROUP='linux' WAZUH_AGENT_NAME='dhcp01' dpkg -i ./wazuh-agent_4.7.5-1_amd64.deb

daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### Part 05 - SSH keys