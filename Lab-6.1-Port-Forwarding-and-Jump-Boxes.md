# Netplan configuration:

Access your netplan config file on your jump box at this location:

         /etc/netplan/00-installer-config.yaml

          network:
            renderer: networkd
            version: 2
            ethernets:
              ens160:
                addresses:
                  - 172.16.50.4/29
                routes:
                  - to: default
                    via: 172.16.50.2
                nameservers:
                  addresses: [172.16.50.4, 8.8.8.8]
     

After use `sudo netplan apply` in order to apply changes

# Configuring Port Forwarding:

`configure`
`set nat destination rule 100 destination port {DESINATION_PORT}`

`set nat destination rule 100 inbound-interface eth{NUMBER}`

`set nat destination rule 100 protocol {DESTINATION_PROTOCOL i.e = tcp}`

`set nat destination rule 100 translation address {IP_TO_BE_TRANSLATED_TO}`

`set nat destination rule 100 translation port {PORT_TO_BE_TRANSLATED_TO}`

`set nat destination rule 100 description {DESCRIPTION}`

`commit`

`save`


# How to make a passwordless user on your jump box:

First your need to create the user:

          useradd -m janelle-jump

Shell is bash: 

          chsh -s /bin/bash janelle-jump

Make a temp password: 

         passwd janelle-jump

**On the SSH client(aka rw01):**

(may need to mkdir called "keys" and then go into that directory)

**Make the key pair(no need to specify rsa or 2048): **

         ssh-keygen -C "janellejumpkey" -f jump-janelle

Copy the public key over: 

         ssh-copy-id janelle-jump@172.16.50.4

If the command above doesn't work then you need to specify to the computer which key your trying to copy so use `-i` and then the public key

Example: `ssh-copy-id -i {key's name}.public janelle-jump@172.16.50.4`

**Go back to SSH server(aka the jump box)**

Lock the password after ssh key is copied over with the following command:

         passwd -l janelle-jump


# Agent installation on jump:

In the Wazuh GUI, Navigate to Agent > Deploy new agent.

You will need to choose OS type, architecture, the wazuh server address, the name of the agent, and the your group which is linux.

Wazuh will give you the command generated to automatically install/set up the agent. If the agent doesn't have internet access, wget half on a different machine (mgmt possibly) and use scp to send the binary to the agent and execute the second half of the command (to install the package) there.

On jump, follow the commands that wazuh provided to start the daemon:

         systemctl daemon-reload

         systemctl enable --now wazuh-agent

