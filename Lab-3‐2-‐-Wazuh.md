# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Installing Wazuh](#part-01---installing-wazuh)
    * [Part 02 - Wazuh/OSSEC Agent on web01](#part-02---wazuhossec-agent-on-web01)
* [Deliverables](#deliverables)

## Overview

In this [lab](https://github.com/user-attachments/files/18869724/SEC-350.Lab.3.2.-.Wazuh.pdf), I installed a Wazuh server on my wazuh box, connected to it via the mgmt01 box, and installed a Wazuh agent on web01.

## Objectives
* Installing Wazuh
* Installing a Wazuh agent on web01
* Viewing a failed login attempt through Wazuh's logs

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
Server Address: 172.16.200.10
Group: linux
```

I then pulled the command it provided, remote into web01, and ran the following commands:

```
# Install the Wazuh agent
curl -o wazuh-agent-4.7.5-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' WAZUH_AGENT_NAME='web01-isaiah' rpm -ihv wazuh-agent-4.7.5-1.x86_64.rpm

# Reload daemons, and enable and start the Wazuh agent
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

# Ensure the Wazuh agent is running
```

![image](https://github.com/user-attachments/assets/f7d916aa-9e48-4ef4-b3e1-be2dff676e2a)

After this, I went back to my Wazuh dashboard and went underneath "Agents" to find my registered agent. I took a screenshot for my second deliverable:

![image](https://github.com/user-attachments/assets/78ab50ce-4a2f-4bf6-ba83-f7ed1743c56f)

I then attempted to remote into web01 via an invalid account. After doing so, I went back to my Wazuh dashboard and went to my web01 agent. Here I went to "Security Events", and then found my recent log in failure. I took a screenshot for my third deliverable:

![image](https://github.com/user-attachments/assets/e8ed4def-b579-4c12-a19c-17cd8fa5e03b)


## Deliverables
My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18871050/Lab.3-2.-.Wazuh.pdf).

#### Deliverable 1: A screenshot that clearly shows your wazuh server as accessed via mgmt01 similar to the one below
> This screenshot shows mgmt01 successfully being able to access my Wazuh dashboard after installing and starting the server on my wazuh VM.
> 
> ![image](https://github.com/user-attachments/assets/86ec7101-c032-4cca-aab2-aba5047cd18e)

#### Deliverable 2.  Provide a wazuh screenshot that shows the registered agent on web01
> This screenshot shows my web01-isaiah agent showing up in my dashboard after setting up the agent on web01.
> 
> ![image](https://github.com/user-attachments/assets/61ff5460-5217-4d01-b98d-902413f64754)

#### Deliverable 3.  Attempt an ssh login using an invalid user on web01 similar to the screenshot below.  Search web01's wazuh security events until you find the associated event.
> This screenshot shows the logs of my failed login attempts from trying to SSH into web01 with a fake user named “invaliduser”.
> 
> ![image](https://github.com/user-attachments/assets/16634717-c53d-41f0-b7e9-d2d51312ee5a)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>