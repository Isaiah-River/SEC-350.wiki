# Navigation
## Overview
## Objectives
## Completing the project
### Part 01 - What is OSQuery?
OSQuery is an open‐source operating system instrumentation framework that transforms your computer into a high‐performance relational database. In essence, it allows you to use familiar SQL queries to extract detailed information about system components, such as running processes, network connections, user accounts, and hardware data—from a wide variety of operating systems. 


### Part 02 - Installing OSQuery
On fw01:
```
# Temporarily allow connection to the WAN to install OSQuery
set firewall name DMZ-to-WAN default-action accept
```
On web01:
```
# Install Yum utils
sudo yum install yum-utils

# Pull the package for OSQuery, and install it.
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
sudo yum-config-manager --enable osquery-s3-rpm-repo
sudo yum install osquery

# Copy the sample configuration to the regular configuration
sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery.conf

# Enable OSQuery on startup, and start the service
sudo systemctl enable osqueryd
sudo systemctl start osqueryd
sudo systemctl status osqueryd
```

### Part 03 - Connecting OSQuery with Wazuh
Going to mgmt01, I navigated to Wazuh, and then went underneath the Wazuh dropdown menu, selected management, and went to groups. 

![image](https://github.com/user-attachments/assets/62619f0d-bbf8-4b9f-a1d7-1713636319c3)

Here I selected the Linux group, and then went to the Files tab and edited the agent.conf file. Here I populated it with the following lines:

```
<agent_config>
	<woodle name="osquery">
	    <disabled>no</disabled>
	    <run_daemon>yes</run_daemon>
	    <bin_path>/usr/bin/</bin_path>
	    <log_path>/var/log/osquery/osqueryd.results.log</log_path>
	    <config_path>/etc/osquery/osquery.conf</config_path>
	</woodle>
</agent_config>
```

### Part 04 - Using OSQuery

### Part 05 - Pros & Cons of OSQuery

