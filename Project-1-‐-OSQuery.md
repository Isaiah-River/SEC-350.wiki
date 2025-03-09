# Navigation
## Overview
## Objectives
## Completing the project
### Part 01 - Installing OSQuery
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

