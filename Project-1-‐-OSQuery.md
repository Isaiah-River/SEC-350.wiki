# Navigation
## Overview
## Objectives
## Completing the project
### Part 01 - Installing OSQuery

On web01:
```
curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
sudo yum-config-manager --enable osquery-s3-rpm-repo
sudo yum install osquery

sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery.conf

sudo systemctl enable osqueryd
sudo systemctl start osqueryd
sudo systemctl status osqueryd

```

