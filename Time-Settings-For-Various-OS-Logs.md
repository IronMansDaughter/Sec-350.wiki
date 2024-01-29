## Tech Journal: Time Settings for System Logs

In this tech journal, we will address the issue of inconsistent time recording across various systems, specifically focusing on Ubuntu and 

Rocky Linux. The lack of timezone information within syslog entries can make it challenging to establish a cohesive timeline for events across

different log sources and time zones. The goal is to standardize time settings, improve timestamp fidelity, and capture timezone information 

in syslog entries.

# RW01 (Ubuntu)

The syslog entry on RW01 lacks indication of the timezone or year, making it difficult to establish a consistent timeline.

**Commands**

Edit the main rsyslog.conf file on RW01.

         sudo nano /etc/rsyslog.conf

Comment out the line related to high precision timestamps.

         #$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

Restart rsyslog on RW01.

         sudo systemctl restart rsyslog


# VyOS

VyOS logs the local timezone by default (UTC). Further adjustments may be made on the remote syslog or SIEM server to address the missing year.

# Web01 and Log01 (Rocky Linux)

Edit the main rsyslog.conf file on Web01 and Log01.

          sudo nano /etc/rsyslog.conf

Comment out the line related to high precision timestamps.

          #$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

Restart rsyslog on Web01 and Log01.

         sudo systemctl restart rsyslog