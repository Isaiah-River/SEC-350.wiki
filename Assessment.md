### fw01
```
configure
set system host-name fw1-yourname
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description SEC350-DMZ
set interfaces ethernet eth1 description SEC350-LAN

set interfaces ethernet eth0 address 10.0.17.142/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2

commit
save
```

### traveler01:
Adjust internet connection:

![image](https://github.com/user-attachments/assets/2bbb746e-c923-496e-a75e-d571834b1b37)

Download

https://tinyurl.com/sec350traveler

```
set-executionpolicy remotesigned
~/Downloads/rw01.ps1
```

Download this script:

https://tinyurl.com/sec350edge01

Start PowerShell
```
scp ~\Downloads\edge01.sh vyos@10.0.17.142/home/vyos/
```

edge01:

```
chmod +x edge01.sh
./edge01.sh
```

