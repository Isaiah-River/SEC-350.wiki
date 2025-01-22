# Navigation
## Overview
In this lab, 
## Objectives
## Completing the lab
### Part 01 - 

To start this lab, I went to resolve discrepancies in the time recorded in logs. I began by testing my current syslogs by running the following commands:

```
# Display date & time
date

# Create a rsyslog entry to show the date and time in the logs 
logger -t test whattimeisit

# Grep for those logs
sudo cat /var/log/rsyslog | grep whattimeisit
```

In my case, the time was correct. In the off chance it wasn't it could be resolved by enabling high precision timestamps. I enabled this by running the command `sudo vi /etc/rsyslog.conf` to pull up the syslog configuration file in the Vi editor, and ensuring commenting out the following line:

![{5F0DBDF6-B36B-46CB-8A0E-01723B82554E}](https://github.com/user-attachments/assets/6c1075ef-1aa6-44f9-aae6-04112cecac3e)

I then

## Deliverables