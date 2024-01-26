## Rsyslog Configuration Guide

Configuring a syslog server and client using Rsyslog involves several steps to ensure proper log management. This tech journal entry documents the essential commands and configuration steps for both the Rsyslog server and client.

          **Rsyslog Server Configuration**

# Firewall Configuration

- sudo firewall-cmd --add-port 514/tcp --permanent

- sudo firewall-cmd --add-port 514/udp --permanent

- sudo firewall-cmd --reload

# Modify Rsyslog Configuration

Uncomment lines under "Provides UDP/TCP syslog reception" in /etc/rsyslog.conf, then continue:

- sudo systemctl restart rsyslog

- netstat -tupan | grep 514

               **Rsyslog Client Configuration**

# Install Rsyslog

- sudo yum install rsyslog

# Enable Rsyslog Service

- sudo systemctl enable rsyslog

# Configure Rsyslog Client

- sudo echo "user.notice @172.16.50.5" > /etc/rsyslog.d/sec350.conf

- sudo systemctl restart rsyslog