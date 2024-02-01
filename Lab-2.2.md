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

**Copy Public Key to web01 and log01:**

Copy public key to web01

          ssh-copy-id vyos@web01

Copy public key to log01

          ssh-copy-id vyos@log01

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

# Rsyslog Configuration Updates

Server Side Configuration:

**Rsyslog Server (e.g., log01):**

Create a drop-in configuration file

           sudo nano /etc/rsyslog.d/01-web01.conf

Add configuration to forward auth logs from web01

           if $programname == 'sshd' and $syslogseverity <= '6' then @<web01_ip>:514 
           & stop

Save and exit

Restart rsyslog service

           sudo systemctl restart rsyslog

**Client Side Configuration (web01):**

Edit rsyslog configuration file

           sudo nano /etc/rsyslog.conf

Add the following lines to forward logs to log01
           auth.* @<log01_ip>:514
           & stop

Save and exit

Restart rsyslog service

           sudo systemctl restart rsyslog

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