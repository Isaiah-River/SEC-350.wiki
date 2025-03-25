# Part 01 - Temporary Networking Setup
** NOTE: Set everything to WAN to start **

## fw01
```
configure

set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth0 address 10.0.17.142/24
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2

commit
save
```

## traveler01:
Adjust internet connection:

![image](https://github.com/user-attachments/assets/2bbb746e-c923-496e-a75e-d571834b1b37)

Download

https://tinyurl.com/sec350traveler

```
set-executionpolicy remotesigned
~/Downloads/rw01.ps1
```

Download these scripts:

https://tinyurl.com/sec350edge01
https://github.com/Isaiah-River/SEC-350/blob/main/Assessment/nginx01/00-installer-config.yaml

Start PowerShell
```
scp ~\Downloads\edge01.sh vyos@10.0.17.142/home/vyos/
scp ~\Downloads\00-installer-config.yaml champuser@10.0.17.250/home/champuser/
scp ~\Downloads\nginx01.sh champuser@10.0.17.250/home/champuser/
scp ~\Downloads\index.html champuser@10.0.17.250/home/champuser/

```

## edge01:

```
chmod +x edge01.sh
./edge01.sh
```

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
sudo adduser isaiah sudo
sudo passwd isaiah
```

```
sudo mv /var/www/html/index.nginx-debian.html /var/www/html/index.nginx-debian.html.old
sudo cp /home/champuser/index.html /var/www/html/index.html
sudo mv /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.old
sudo cp /home/champuser/00-installer-config.yaml /etc/netplan/00-installer-config.yaml
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
sudo firewall-cmd --zone=public --add-port=443/tcp --permanent
sudo firewall-cmd --reload
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl restart nginx
sudo netplan apply
```

dhcp01:
```
sudo vi /etc/netplan/00-installer-config.yaml
```
![image](https://github.com/user-attachments/assets/10f95f91-961b-4ca7-a5dc-20d762b28658)



```
sudo netplan apply
sudo apt update
sudo apt install isc-dhcp-server -y
sudo passwd champuser
sudo adduser isaiah sudo
sudo passwd isaiah
```

```
sudo cp /home/champuser/isc-dhcp-server /etc/default/isc-dhcp-server
sudo cp /home/champuser/dhcpd.conf /etc/dhcp/dhcpd.conf
sudo ufw allow 67/udp
sudo ufw allow 68/udp
sudo ufw reload
sudo start isc-dhcp-server
sudo enable isc-dhcp-server

```