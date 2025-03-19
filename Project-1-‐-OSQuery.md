# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the project](#completing-the-project)
    * [Part 01 - What is OSQuery?](#part-01---what-is-osquery)
    * [Part 02 - Installing OSQuery](#part-02---installing-osquery)
    * [Part 03 - Connecting OSQuery with Wazuh](#part-03---connecting-osquery-with-wazuh)
    * [Part 04 - Using OSQuery](#part-04---using-osquery)
    * [Part 05 - Pros & Cons of OSQuery](#part-05---pros--cons-of-osquery)
    * [Part 06 - Demo Video](#part-06---demo-video)
## Overview
In this [project](https://github.com/user-attachments/files/19268458/SEC-350-.Project.1.-.OSQuery.docx), I worked to familiarize myself with OSQuery, a powerful tool that allows one to make various queries to one's system. I then integrated this into Wazuh with some basic logging. 

## Objectives
* Conduct research on OSQuery
* Install OSQuery on either web01
* Demonstrate some of the features of the OSQuery client application
* Integrate OSQuery with Wazuh
* Develop an end-to-end demonstration showing an event that is detected through OSQuery and makes it to Wazuh
* Determining the pros & cons of the tool

## Completing the project
### Part 01 - What is OSQuery?
OSQuery is an open‐source operating system instrumentation framework that transforms your computer into a high‐performance relational database. In essence, it allows you to use familiar SQL queries to extract detailed information about system components, such as running processes, network connections, user accounts, and hardware data from a wide variety of operating systems. 

### Part 02 - Installing OSQuery

To install OSQuery, I first needed to allow traffic from the DMZ network to the WAN I did this by running the following commands:
```
# Temporarily allow connection to the WAN to install OSQuery
set firewall name DMZ-to-WAN default-action accept
```

After this I was ready to install the OSQuery. I did so with the following commands:
```
# Install Yum utils
sudo yum install yum-utils

# Pull the package for OSQuery, and install it.
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
sudo yum-config-manager --enable osquery-s3-rpm-repo
sudo yum install osquery

# Copy the sample configuration to the regular configuration
sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf

# Enable OSQuery on startup, and start the service
sudo systemctl enable osqueryd
sudo systemctl start osqueryd
sudo systemctl status osqueryd
```

After ensuring that OSQuery was up and running, I moved on to adjusting my configuration for integration with Wazuh.

### Part 03 - Connecting OSQuery with Wazuh
Going to mgmt01, I navigated to Wazuh, and then went underneath the Wazuh dropdown menu, selected management, and went to groups. 

![image](https://github.com/user-attachments/assets/62619f0d-bbf8-4b9f-a1d7-1713636319c3)

Here I selected the Linux group, and then went to the Files tab and edited the agent.conf file. Here I populated it with the following lines:

```
<agent_config>
	<wodle name="osquery">
	    <disabled>no</disabled>
	    <run_daemon>yes</run_daemon>
	    <bin_path>/usr/bin/</bin_path>
	    <log_path>/var/log/osquery/osqueryd.results.log</log_path>
	    <config_path>/etc/osquery/osquery.conf</config_path>
	</wodle>
</agent_config>
```

I then navigated to underneath the Wazuh dropdown, and selected settings. Here I found and enabled OSQuery to get the module on my dashboard:

![image](https://github.com/user-attachments/assets/c44b899e-7148-4a3b-95fa-e8eaa380ba0c)

After this, I adjusted my OSQuery configuration file with the following content to set up some of the basic default OSQuery monitoring:

```
{
 "options": {
 "disable_events": "false",
 "disable_audit": "false"
 "enable_syslog": "true",
 "config_plugin": "filesystem",
 "logger_plugin": "filesystem",
 "utc": "true",
 "logger_path": "/var/log/osquery",
 "disable_logging": "false"

 },

 // Set some basic scheduled tasks
 "schedule": {
 "system_info": {
 "query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
 "interval": 60
 },

 "high_load_average": {
 "query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",
 "interval": 900,
 "description": "Report if load charge is over 70 percent."
 },
 "low_free_memory": {
 "query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",
 "interval": 1800,
 "description": "Free RAM is under 10%."
 }
 },
 "packs": {
 "osquery-monitoring": "/usr/share/osquery/packs/osquery-monitoring.conf",
 "incident-response": "/usr/share/osquery/packs/incident-response.conf",
 "it-compliance": "/usr/share/osquery/packs/it-compliance.conf",
 "vuln-management": "/usr/share/osquery/packs/vuln-management.conf",
 "hardware-monitoring": "/usr/share/osquery/packs/hardware-monitoring.conf",
 "ossec-rootkit": "/usr/share/osquery/packs/ossec-rootkit.conf"
 }
}
```

This ensured that logging was on and working, as well as set up several scheduled queries. I also enabled some of the default OSQuery packs. I then reloaded OSQuery by running the command `sudo systemctl restart osqueryd`. After this I navigated back into Wazuh, and then to my OSQuery section. Here I was able to find the scheduled "system_info" query that I set up in the configuration.

![image](https://github.com/user-attachments/assets/b159017b-38b0-4a34-881a-eda87c490f9b)

### Part 04 - Using OSQuery

To start working with the OSQuery interface, I ran some basic commands to familiarize myself with the tool. On web01, I ran the following commands:

```
# Enter the OSQuery interface
sudo osqueryi

# Pull all the uptime information
select * from uptime;

* Pull a list of users and their account descriptions
select username, description from users;
```

Overall, working with OSQuery's interface is relatively simple, it uses an SQL-like language, making it familiar to users who already have some experience working with other databases. It also seems particularly flexible, allowing for a wide range of use-cases.

### Part 05 - Pros & Cons of OSQuery
| **Pros**                      |                                                                                                                                                                                                                                           | **Cons**                              |                                                                                                                                                                                               |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unified Visibility            | OSQuery exposes operating system internals as SQL tables, offering a standardized, detailed view of system processes, network connections, user activity, and more. This unified approach simplifies troubleshooting and system auditing. | High Data Volume & Storage Challenges | OSQuery can generate large amounts of data, especially when deployed at scale, which could lead to increased storage costs and management overhead if not carefully optimized.                |
| Cross-Platform Support        | OSQuery runs on Windows, macOS, Linux, and other systems, meaning you can apply the same SQL queries across a diverse environment. This helps in streamlining operations and ensuring consistency.                                        | Complex Data Analysis                 | The raw data returned by OSQuery requires a level of expertise to interpret and analyze effectively, potentially necessitating additional tools or skilled personnel for meaningful insights. |
| Flexibility & Customizability | With its modular design and extensible architecture, using OSQuery you can create custom query packs, add new tables, or integrate it with broader security platforms.                                                                    | Polling Limitations                   | OSQuery relies on periodic polling rather than continuous monitoring, which means it may miss real-time events or short-lived anomalies.                                                      |
| SQL-Based Query Language      | Leveraging the familiarity of SQL, OSQuery makes it easier for teams to write and adapt queries without needing to learn a new, proprietary language.                                                                                     | Potential Performance Impact          | If queries are not well-optimized or scheduled too aggressively, the polling mechanism can consume considerable resources, impacting endpoint performance.                                    |

### Part 06 - Demo Video
My demo video for the project can be viewed at this [link here](https://drive.google.com/file/d/1EBELfzMXQK9Nfl8dB0KV3Uyr1cbmfChP/view?usp=sharing).

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>