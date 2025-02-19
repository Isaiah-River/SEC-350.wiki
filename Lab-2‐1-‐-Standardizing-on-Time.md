# Navigation
* [Overview](#overview)
* [Objectives](#objectives)
* [Completing the lab](#completing-the-lab)
    * [Part 01 - Resolving log discrepancies on rw01](#part-01---resolving-log-discrepancies-on-rw01)
    * [Part 02 - Resolving log discrepancies on web01](#part-02---resolving-log-discrepancies-on-web01)
    * [Part 03 - Resolving log discrepancies on log01](#part-03---resolving-log-discrepancies-on-log01)
* [Deliverables](#deliverables)

## Overview
In this [lab](https://github.com/user-attachments/files/18673243/SEC-350.Lab.2.1.Standardizing.on.Time.1.pdf), I made adjustments to my rsyslog configuration files so that it would capture precise time, so there would be better consistency among my logs. 

## Objectives
* Creating logs to display information about the date and time
* Configuring rsyslog's configuration file to enable high precision timestamps

## Completing the lab
### Part 01 - Resolving log discrepancies on rw01 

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

![{76586B58-6038-4E68-98D0-E08A1F86A004}](https://github.com/user-attachments/assets/8cf4a6b0-ca28-4f0b-adb1-cc8403519236)

I then ran the following commands to restart rsyslog and capture a new log:

```
# Restart rsyslog
sudo systemctl restart rsyslog

# Create a rsyslog entry to show the date and time in the logs 
logger -t test whattimeisit2

# Grep for those logs
sudo cat /var/log/rsyslog | grep whattimeisit
```

I then took a screenshot of this for my first deliverable:

![{2D3BA8F8-E8F1-40C4-BAB1-28296BB6B9E6}](https://github.com/user-attachments/assets/b8809231-0fc8-4a2a-83b6-c98ed5520b60)

### Part 02 - Resolving log discrepancies on web01 

After finishing this up on rw01, I went to repeat this steps on web01. I used the `ssh 172.16.50.3` command to SSH into web01. From here I ran the following commands to recreate the same first test:

```
# Display date & time
date

# Create a rsyslog entry to show the date and time in the logs 
logger -t test whattimeisit

# Grep for those logs
sudo cat /var/log/messages| grep whattimeisit
```

![{F6FF9898-F151-4372-93B9-6CFF3554010B}](https://github.com/user-attachments/assets/1c78cadd-4bbe-4fc6-b85d-29c3db6ddcbb)

I then had to adjust the log settings once more. I did this by running the `sudo vi /etc/rsyslog.conf` to pull up the rsyslog configuration file. Once again I commented out a similar line as before:

![{C559DD91-DAB2-4966-A051-455033F8B1AE}](https://github.com/user-attachments/assets/d85b36d1-6174-4170-8de6-5a9c06a27d73)

I then ran the following commands to create a new log instance:

```
# Restart rsyslog
sudo systemctl restart rsyslog

# Create a rsyslog entry to show the date and time in the logs 
logger -t test whattimeisit2

# Grep for those logs
sudo cat /var/log/rsyslog | grep whattimeisit
```

I took a screenshot of this for my second deliverable:

![{7E278F5A-C479-44F7-B56E-187ABCF5F946}](https://github.com/user-attachments/assets/d351cf3d-f480-4de2-a2dd-cf87ee93ca13)

I went on repeating this steps one final time on log01. 

### Part 03 - Resolving log discrepancies on log01 

I used the `ssh 172.16.50.5` command to remote into log01. I then ran the following commands to check the date & time once more:

```
# Display date & time
date

# Create a rsyslog entry to show the date and time in the logs 
logger -t test log01whattimeisit

# Grep for those logs
sudo cat /var/log/messages| grep log01whattimeisit
```

![{61913F78-DE50-42AA-8DDD-B469FEAFEB0F}](https://github.com/user-attachments/assets/b617d8c7-a0bd-49fa-a415-8c5f949e711b)

I then had to adjust the log settings once more. I did this by running the `sudo vi /etc/rsyslog.conf` to pull up the rsyslog configuration file. Once again I commented out a similar line as before:

![{96D6AB23-AA1B-4A0E-914E-51EF4E497A0E}](https://github.com/user-attachments/assets/ff1c6f16-b7c4-45aa-a5a4-2f837483a746)

I then ran the following commands to create a new log instance:

```
# Restart rsyslog
sudo systemctl restart rsyslog

# Create a rsyslog entry to show the date and time in the logs 
logger -t test whattimeisit2

# Grep for those logs
sudo cat /var/log/rsyslog | grep whattimeisit
```

I took a screenshot of this for my third deliverable:

![{EC87E691-186B-463E-B4DB-C592CAA901B0}](https://github.com/user-attachments/assets/86c3d9f1-1ac4-46eb-ba42-179bbf31190e)

## Deliverables
My submission for this lab can be viewed [here](https://github.com/user-attachments/files/18870983/Lab.2-1.-.Standardizing.on.Timezone.pdf).

#### Deliverable 01: Provide a screenshot that shows increased fidelity as well as timezone/offset information on rw01.
> This screenshot shows my adjusted logs after adjusting my configurations to use increased fidelity on rw01.
> 
> ![image](https://github.com/user-attachments/assets/1d756e16-7244-49e5-b222-4c91e12a1ad2)

#### Deliverable 02: Provide a screenshot that shows increased fidelity as well as timezone/offset information for web01.
> This screenshot shows my adjusted logs after adjusting my configurations to use increased fidelity on web01.
> 
> ![image](https://github.com/user-attachments/assets/c9d2c94e-8f66-4bf2-809e-f082f17a91f8)

#### Deliverable 03: Provide a screenshot that shows increased fidelity as well as timezone/offset information for log01.
> This screenshot shows my adjusted logs after adjusting my configurations to use increased fidelity on log01.
>
> ![image](https://github.com/user-attachments/assets/8b02ead3-0f78-441a-a9a9-e2956f89ff6a)

<!--Back to Top button-->
<p align="center";>
<a href="#"><img alt="Static Badge" src="https://img.shields.io/badge/Back%20to%20Top%20-%20Back%20to%20Top?style=flat&color=%23555"></a>
</p>