# Augmenting VyOS Password Management

**Change VyOS Password:**

Enter configuration mode

         configure

Change the password for the vyos user

         set system login user vyos authentication plaintext-password <new_password>

Commit the changes

         commit

Save the configuration

         save

# Implementing SSH Key-based Authentication in SYS Classes

**Generate SSH Key Pair on mgmt01:**

Generate SSH key pair

          ssh-keygen -t rsa -b 2048

<img width="495" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/c575db92-b905-4603-8010-982606764886">


**Copy Public Key to web01 and log01:**

Copy public key to web01

          ssh-copy-id vyos@web01

<img width="828" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/a6c135e0-9668-4fa3-bfb7-015cfbf16bab">


Copy public key to log01

          ssh-copy-id vyos@log01

<img width="819" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/3d95fa2d-c839-48b8-95f7-0d73d7327443">


# Logging authpriv Messages on Linux Systems

**Edit /etc/rsyslog.conf on Linux Server:**

Open rsyslog configuration file

          sudo nano /etc/rsyslog.conf

Add the following line to log authpriv messages

          authpriv.* /var/log/authpriv.log

Save and exit

**Restart rsyslog Service:**

Restart rsyslog service

          sudo systemctl restart rsyslog

# Log Organization

Reapply # comments to the /etc/rsyslog.conf file on log01: See screenshot below to compare:

<img width="572" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/83c71610-207a-4e55-adef-abfdaf925755">

# Custom rsyslog drop in file

Make sure to be in the /rsyslog.d directory and then type this command:

           wget http://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf

The config file should be saved to /etc/rsyslog.d

Restart rsyslog

           sudo systemctl restart rsyslog

Screenshot below shows commands for testing:

<img width="688" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/12c6becf-e910-4e97-9c8f-ad08230a517d">

# Article 5: Forwarding VyOS Authentication Events to a Remote Syslog Server

**VyOS Configuration:**

Enter configuration mode

          configure

Set up remote syslog server

          set system syslog host <log01_ip> facility local7

Commit the changes

          commit

Save the configuration
          save

# Reflections on Difficulties and Observations

Firewall settings: Ensure that firewalls on VyOS, web01, and log01 allow necessary traffic for SSH and syslog.
Permission issues: Verify correct permissions for SSH key files and log directories.
Testing: Regularly test the configuration changes to catch any issues early on.
This comprehensive guide aims to empower administrators to enhance security, implement SSH key-based authentication, configure syslog for monitoring, and seamlessly forward authentication events across network devices.