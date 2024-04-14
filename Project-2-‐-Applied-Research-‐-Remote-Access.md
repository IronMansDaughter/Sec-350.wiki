# **`Installing Wireguard and Setting Up The Network`**

# What is Wireguard?

- Explain what it is, the service it provides, and how we will use/benefit from using it for the lab . . . also when recording the demo later mention the references that we "used" to figure this stuff out and how to install it <--- Janelle or Liam talk about this in the demo video recording. 

# Pros and Cons 

- Insert a table here that tells about some of the pros and cons of wireguard and why people should use it

# Setting Up MGMT02

**Enable RDP on MGMT02**

This should have been previously done with the last lab - This can also be set up through the gui by going into server manger and then simply enabling RDP.
 
**Commands Below:**

          Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0

          Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

- Screenshot here

# Setting Up Edge02 - Firewall

**Enter `configure` mode**

**Firewall rule for DMZ-to-LAN - Allows RDP**

         set firewall name DMZ-to-LAN rule 15 action 'accept'

         set firewall name DMZ-to-LAN rule 15 description 'Allows RDP from Jump to mgmt02'

         set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.11'

         set firewall name DMZ-to-LAN rule 15 destination port '3389'

         set firewall name DMZ-to-LAN rule 15 protocol 'tcp'

         set firewall name DMZ-to-LAN rule 15 source address '172.16.50.4'

**Firewall rule for WAN-to-DMZ - Allows any IP address to access the jump box's IP on the Wireguard port aka 51820**

         set firewall name WAN-to-DMZ rule 2 action 'accept'

         set firewall name WAN-to-DMZ rule 2 description 'Allows Wireguard(51820) from WAN to the JUMP box'

         set firewall name WAN-to-DMZ rule 2 destination address '172.16.50.4'

         set firewall name WAN-to-DMZ rule 2 destination port '51820'

         set firewall name WAN-to-DMZ rule 2 protocol 'udp'

**NAT rule to allow port forwarding for the jump box's IP on port 51820 (Wireguard)**

         set nat destination rule 4 destination port 51820

         set nat destination rule 4 description 'VPN to Jump port forwarding'

         set nat destination rule 4 inbound-interface eth0

         set nat destination rule 4 protocol udp

         set nat destination rule 4 translation address 172.16.50.4

         set nat destination rule 4 translation port 51820

**In order to download we're going to temporarily open the firewall up**

`DELETE THIS RULE RIGHT AFTER YOU FINISH WIREGAURD INSTALL - COMMAND: 'delete firewall name DMZ-to-WAN rule 55'`

         set firewall name DMZ-to-WAN rule 55 action accept

         set firewall name DMZ-to-WAN rule 55 source address 172.16.50.4

**Complete Edge02 Configs**

         commit

         save

# Setting Up fw-mgmt - Firewall

**Enter `configure` mode**

**Firewall rule for LAN-to-MGMT - Allows RDP**

         set firewall name LAN-to-MGMT rule 5 action 'accept'

         set firewall name LAN-to-MGMT rule 5 description 'LAN to MGMT02 - RDP'

         set firewall name LAN-to-MGMT rule 5 destination address '172.16.200.11'

         set firewall name LAN-to-MGMT rule 5 destination port '3389'

         set firewall name LAN-to-MGMT rule 5 protocol 'tcp'

         set firewall name LAN-to-MGMT rule 5 source address '172.16.50.4'


**Complete fw-mgmt Configs**

         commit

         save

# Setting Up Jump

**Note:** Our team decided to use the easier way of installation that is pretty much just automatic, however there is a manual way that you can use(but it's way more work so don't lol just use this method ❤️ )

**Download Wireguard Script**

This is script that we found online and copied and pasted it to our github so we could use wget to get it onto our jump box. This script automates the process of install ... work smarter not harder... credits in references

**Script Link:** https://github.com/IronMansDaughter/Sec-350/blob/main/SetupFile-Wireguard.sh

**Command using wget on jump:**

          wget https://raw.githubusercontent.com/IronMansDaughter/Sec-350/main/SetupFile-Wireguard.sh

**Next we need to change the privileges' of script so we can actually run it**

          chmod +x SetupFile-Wireguard.sh

**Lastly we need to just run the script and then we're good to go **

**Note:** Run the script with a privileged user aka a sudo user

          ./SetupFile-Wireguard.sh

**Once the script runs successfully then you should see the success message written in bright green**

- Insert screenshot of the success message to show that the script went well

# Setting Up Traveler02

First things first, we need to transfer the client.conf file from the jump box to traveler02. In order to do this we invoked a ssh session and then copied the client.conf file and pasted it into an email on jump. We then sent the configuration file to yourself and then opened it via email on traveler02 and extracted the client.conf file content. Now we have the client.conf file on our traveler02 system as you can see in the screenshot below:

- screenshot here

**Installing Wireguard**

          (New-Object Net.WebClient).DownloadFile("https://download.wireguard.com/windows-client/wireguard-installer.exe", "$env:temp\wireguard-installer.exe") | Start-Process "$env:temp\wireguard-installer.exe"

**Now that wireguard is installed we have the GUI available to us. **

- screenshot showing the wireguard gui

**Within the GUI click `Add Tunnel`, then select the `client.conf` file, click `open`, and then finally activate the interface.**

- can insert screenshot here of clicking the client.conf file to show that we were selecting the tunnel

**Tunnel Activation**

- insert screenshot on tunnel activation

**YAY 😺 Everything is all set up and we can now open a RDP session to `172.16.200.11` - Need to set the RDP client to 192.168.0.1**

Screenshot below displays our RDP session to our MGMT02 box!

- insert screenshot of rdp session here


# Research and References

https://www.makeuseof.com/how-to-install-wireguard-vpn-client/

https://www.youtube.com/watch?v=YTevKW6PtII

https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04

https://www.wireguard.com/install/

https://docs.vyos.io/en/equuleus/configuration/interfaces/wireguard.html#firewall-exceptions

https://protonvpn.com/support/port-forwarding-manual-setup/#:~:text=1.-,Sign%20in%20to%20your%20Proton%20VPN%20Account%20and%20go%20to,(port%20forwarding)%20is%20enabled.

https://www.reddit.com/r/WireGuard/comments/d3thxp/port_forwarding_on_the_router_with_wireguard_is/





