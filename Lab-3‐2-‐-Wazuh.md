# Navigation
## Overview
## Objectives
## Completing the lab
### Part 01 - Installing Wazuh

To start this lab I remoted from mgmt01 into wazuh. From here I ran the following commands:

```
wget https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a		
sudo bash ./wazuh-install.sh -i -o -a
```

After this lengthy install, I made sure to record the password that Wazuh gave me. I then opened a web browser and navigated to https://172.16.200.10 to visit my Wazuh server. I logged in with the credentials I was provided. I took a screenshot of my dashboard for my first deliverable:

![image](https://github.com/user-attachments/assets/75360166-f428-4e74-a70f-a0e384ccfd8c)


### Part 02 - Wazuh/OSSEC Agent on web01

For this next part, I began by navigating to "Groups" from underneath "Management" on my Wazuh dashboard. Here I created a new group named "linux":

![image](https://github.com/user-attachments/assets/48885430-22f9-47b5-946a-a04bbd13bbce)

After this I navigated to the "Agents" module. Here I selected the following settings:

```
OS: RPM amd64

```


## Navigation
