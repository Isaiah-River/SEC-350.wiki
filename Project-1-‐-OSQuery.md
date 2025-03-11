# Navigation
## Overview
## Objectives
## Completing the project
### Part 01 - What is OSQuery?
OSQuery is an open‐source operating system instrumentation framework that transforms your computer into a high‐performance relational database. In essence, it allows you to use familiar SQL queries to extract detailed information about system components, such as running processes, network connections, user accounts, and hardware data from a wide variety of operating systems. 

![image](https://github.com/user-attachments/assets/01ceb5f9-4f76-4758-8df7-9a8acc6eb6f8)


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

To start working with OSQuery, I ran some basic commands to familiarize myself with the tool.

web01:
```
# Enter the OSQuery interace
sudo osqueryi

# Pull all the uptime information
select * from uptime;

* Pull a list of users and their account descriptions
select username, description from users;

```

### Part 05 - Pros & Cons of OSQuery
| **Pros**                      |                                                                                                                                                                                                                                           | **Cons**                              |                                                                                                                                                                                               |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unified Visibility            | OSQuery exposes operating system internals as SQL tables, offering a standardized, detailed view of system processes, network connections, user activity, and more. This unified approach simplifies troubleshooting and system auditing. | High Data Volume & Storage Challenges | OSQuery can generate large amounts of data, especially when deployed at scale, which could lead to increased storage costs and management overhead if not carefully optimized.                |
| Cross-Platform Support        | OSQuery runs on Windows, macOS, Linux, and other systems, meaning you can apply the same SQL queries across a diverse environment. This helps in streamlining operations and ensuring consistency.                                        | Complex Data Analysis                 | The raw data returned by OSQuery requires a level of expertise to interpret and analyze effectively, potentially necessitating additional tools or skilled personnel for meaningful insights. |
| Flexibility & Customizability | With its modular design and extensible architecture, using OSQuery you can create custom query packs, add new tables, or integrate it with broader security platforms.                                                                    | Polling Limitations                   | OSQuery relies on periodic polling rather than continuous monitoring, which means it may miss real-time events or short-lived anomalies.                                                      |
| SQL-Based Query Language      | Leveraging the familiarity of SQL, OSQuery makes it easier for teams to write and adapt queries without needing to learn a new, proprietary language.                                                                                     | Potential Performance Impact          | If queries are not well-optimized or scheduled too aggressively, the polling mechanism can consume considerable resources, impacting endpoint performance.                                    |

### Part 06 - Demo Video