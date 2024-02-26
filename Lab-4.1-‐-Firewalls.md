# Lab 4.1 Network Firewalls 1

[Fw01 Configurations HERE!!!!!!!!!!](https://github.com/IronMansDaughter/Sec-350/blob/main/Week%204/fw01)

[Fw-mgmt Configurations HERE!!!!!!!!!](https://github.com/IronMansDaughter/Sec-350/blob/main/Week%204/fw-mgmt)

**Configuring RIP**

Enable RIP routing on each router's interfaces:

          set protocols rip interface <interface>

Say which network(s) to share on each router:

          set protocols rip network <network address with CIDR>

**VyOS Version Check**

View current VyOS version:

          show version

Install another version:

          add system image <url or path>

**Firewall Zones Creation**

Zones map firewall configurations to interfaces:

          set zone-policy zone LAN interface eth2

          set zone-policy zone WAN interface eth0

After map them to their zones:

          set zone-policy zone LAN from WAN firewall name WAN-to-LAN

          set zone-policy zone WAN from LAN firewall name LAN-to-WAN

**Firewall Rule Creation**

Create a firewall with a default action:

          set firewall name <fw name>

          set firewall name <fw name> default-action drop

          set firewall name <fw name> enable-default-log

Allow established connections back:

          set firewall name <fw name> rule 1 action 'accept'

          set firewall name <fw name> rule 1 state established 'enable'

**Debugging Firewall Blocks**

Fix your shit:

Show firewall rules

          show firewall name <fw name>

This next command is wicked useful, use it to check before you commit and save:

          show | compare

Make sure established connections are indeed allowed back through:

          set firewall … rule <num> action 'accept'

          set firewall … rule <num> state established 'enable'

Fix your spelling errors with rename command:

          rename firewall name LAM-to-DMZ to firewall name LAN-to-DMZ

**Exporting VyOS Configurations:**

This command allows you to generate the list of all your configs which is super helpful for future use.

          show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"

# Reflection:

Lab 4.1 on Network Firewalls provided a challenging yet insightful exploration into firewall management using VyOS. Throughout the lab, tasks such as enabling RIP routing, version management, firewall zone creation, rule establishment, and debugging were undertaken, each offering valuable lessons in network security. Configuring RIP routing facilitated dynamic routing, while version management underscored the significance of software updates for optimal performance and security. Creating firewall zones and rules organized policies effectively, ensuring granular control over network traffic while debugging processes helped identify and rectify configuration errors. Exporting VyOS configurations streamlined documentation and future troubleshooting. Overall, the lab reinforced fundamental concepts of firewall management, highlighting the importance of meticulous planning, diligent implementation, and continuous monitoring in maintaining robust network security.








