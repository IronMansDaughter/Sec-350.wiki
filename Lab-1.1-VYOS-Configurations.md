##  VYOS Tech Journal Entry

VyOS provides a powerful and platform for configuring network devices. This tech journal entry documents essential commands for configuring VyOS, covering hostname, interfaces, gateway, DNS, NAT, and DNS forwarding.

# Setting Hostname

- configure

- set system host-name "fw1-yourname"

- commit

- save

# Delete DHCP Configuration (if present)

I didn't need to but you might, if so follow the commands below:

- configure

- show interfaces

- delete interfaces ethernet [interface] address dhcp

- commit

- save

# Setting Interface Descriptions

- set interfaces ethernet [interface] description [description]

- commit

- save

# Setting IP Addresses for Interfaces

- set interfaces ethernet [interface] address [ipaddress/mask]

- commit

- save

            Use the command: "show int" in order to see them all after you configured them

            Use the command: "delete interfaces ethernet [interface] address IPADDRESS/MASK" if you need to delete one

# Set Default Gateway and DNS Server

- set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

- set system name-server 10.0.17.2

- commit

- save

# Setup NAT from DMZ to WAN

- set nat source rule 10 description "NAT FROM DMZ to WAN"

- set nat source rule 10 outbound-interface eth0

- set nat source rule 10 source address 172.16.50.0/29

- set nat source rule 10 translation address masquerade

- commit

- save

# Configure DNS Forwarding for DMZ

- set service dns forwarding listen-address 172.16.50.2

- set service dns forwarding allow-from 172.16.50.0/29

- set service dns forwarding system

- commit

- save
