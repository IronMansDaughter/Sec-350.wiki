# On Web 01 - Agent:

**Install yum-utils:**

          sudo yum install yum-utils

**Import GPG Key:**

          sudo curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery

**Add osquery repo:**

          sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo

**Enable osquery repo:**

          sudo yum-config-manager --enable osquery-s3-rpm-repo

**Install osquery:**

          sudo yum install osquery

# Configuring osquery

Edit the /etc/osquery/osquery.conf with nano:

          nano /etc/osquery/osquery.conf

Make the file look like this:

          {
              "options": {
                  "utc": "true"
              },
              "schedule": {
                  "logged_in_users": {
                      "query": "SELECT * from logged_in_users WHERE type = 'user';",
                      "interval": 60
                  },
                  "process_with_open_port": {
                      "query": "SELECT processes.name, listening_ports.port FROM processes INNER JOIN listening_ports ON processes.pid = listening_ports.pid WHERE port != 0;",
                      "interval": 60
                  }
              }
          }

Now use this command to make sure the osquery daemon is enabled to run on startup and all good to go:

         sudo systemctl enable --now osqueryd

# Enabling osquery Integration in Wazuh

Go onto your mgmt01 box and login into your Wazuh account.

Go to your wazuh dashboard and then navigate to `Settings > Modules > Threat Detection & Response` and enable OSQuery with the toggle switch:

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/db7c59d1-daab-4d31-be64-27387673cd5a)

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/3b04f4bc-dff7-4b99-9e3f-0b5c45daa546)


# Back On Web-01 agent:

Access the Wazuh config file `/var/ossec/etc/ossec.conf` by usin nano:

          nano /var/ossec/etc/ossec.conf

          <!-- Osquery integration -->
          <wodle name="osquery">
              <disabled>`no`</disabled>

Make sure the `disabled `attribute is set to `no `like in the code above ⏫ 

**Now simply restart the wazuh-agent and your osquery should be all setup and you can view it inn your wazuh dashboard under: `Modules > Threat detection and response > Osquery > Events > Click the down arrow on your agent in the dashboard to see the table`**

Your output should look like this:

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/4e178fcd-f314-4afb-8c7a-34523ae669fc)



