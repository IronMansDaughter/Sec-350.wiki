# **`Installing Wireguard and Setting Up The Network`**

# What is Wireguard?

WireGuard is a VPN protocol and a software implementation of that protocol developed by Jason A. Donenfeld intended for easy installation and management. It is an open-source project that allows users to create secure encrypted connections over the internet and is even cross platform across Linux and Windows. Protocols and cryptography that are used include the Noise protocol framework, Curve25519, ChaCha20, Poly1305, BLAKE2, SipHash24, HKDF, and secure trusted constructions.

# How does it work?

WireGuard functions by having a server and clients starting off with a key exchange for authentication where each device generates a public and private key. When the two devices want to establish a connection, they exchange public keys to authenticate each other. After the authentication process, WireGuard establishes a session key using a handshake protocol. This session key is used for encrypting and decrypting the data transmitted between the client and server. WireGuard next creates a secure tunnel between the two devices over the internet encapsulating IP packets over UDP with each client being assigned a WireGuard interface behaving like a network interface. A concept called Cryptokey Routing is used by WireGuard by associating public keys with a list of allowed tunnel IP addresses for each peer which is called a Cryptokey Routing Table. 

# What will we be using it for?

We will be deploying Wireguard to our Jump VM for our newly hired network administrator Tanisha. Our Jump VM will be the server and Tanisha’s home computer is the client. She will connect to the VPN then be able to RDP into MGMT2 where she can remotely manage the network. 

# Pros and Cons 


Pros| Cons
-- | -- 
Simple configuration/implementation | Large scale deployment
Open Source | Limited Protocol Support
Cross platform between Linux and Windows | Dependency on UDP
Strong Security

# Link To Demo Video: https://drive.google.com/file/d/1Zaei4JsnLN6cVinDbJ9E_X3hhXOLNTtK/view

# Setting Up MGMT02

**Enable RDP on MGMT02**

This should have been previously done with the last lab - This can also be set up through the gui by going into server manger and then simply enabling RDP.
 
**Commands Below:**

          Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0

          Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

<img width="896" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/04e57520-b489-4aea-9592-ea0f068da053">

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

**Update and Install** ❤️

        sudo apt update

        sudo apt install wireguard -y

`Make sure you are doing everything with a privileged user aka root`

**Generate Keys - Server**

         wg genkey | tee /etc/wireguard/server_private_key | wg pubkey > /etc/wireguard/server_public_key

**Generate Keys - Client**

        wg genkey | tee /etc/wireguard/client_private_key | wg pubkey > /etc/wireguard/client_public_key

**Edit Wireguard `Server`Configurations with `nano` /etc/wireguard/wg0.conf**

Make the wg0.conf file look like the configurations below:

        [Interface]
        PrivateKey = {INSERT THE CONTENTS OF '/etc/wireguard/server_private_key'}
        Address = 192.168.0.1/24
        ListenPort = 51820
        SaveConfig = true
        PreUp = sysctl -w net.ipv4.ip_forward=1
        PreUp = iptables -t nat -A PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
        PostDown = iptables -t nat -D PREROUTING -p tcp -d 192.168.0.1 --dport 3389 -j DNAT --to-destination 172.16.200.11:3389
        PreUp = iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
        PostDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE

        [Peer]
        PublicKey = {INSERT THE CONTENTS OF '/etc/wireguard/client_public_key'}
        AllowedIPs = 192.168.0.2/32

**Edit the Wireguard `client` Configurations with `nano` /etc/wireguard/client.conf**

Make the client.conf file look like the configurations below:

         [Interface]
         PrivateKey = {INSERT THE CONTENTS OF '/etc/wireguard/client_private_key'}
         Address = 192.168.0.2/24
         ListenPort = 51820

         [Peer]
         PublicKey = {INSERT THE CONTENTS OF '/etc/wireguard/server_public_key'}
         AllowedIPs = 192.168.0.1/32
         Endpoint = 10.0.17.125:51820
         PersistentKeepalive = 25

`Now that we have the server and the client configurations edited and set up properly, we can now get out of using the root user`

**Enable Wireguard Interface on Server**

         sudo wg-quick up wg0

<img width="1004" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/604c44d0-0f9b-495f-99c0-b864b84ff4fa">

# Setting Up Traveler02

First things first, we need to transfer the client.conf file from the jump box to traveler02. In order to do this we invoked a ssh session and then copied the client.conf file and pasted it into an email on jump. We then sent the configuration file to yourself and then opened it via email on traveler02 and extracted the client.conf file content. Now we have the client.conf file on our traveler02 system as you can see in the screenshot below:

<img width="1134" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/497c4da2-eec3-4ebc-ba25-0122bfd451b4">


**Installing Wireguard**

          (New-Object Net.WebClient).DownloadFile("https://download.wireguard.com/windows-client/wireguard-installer.exe", "$env:temp\wireguard-installer.exe") | Start-Process "$env:temp\wireguard-installer.exe"

**Now that wireguard is installed we have the GUI available to us.**

<img width="662" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/edf3021e-e3f6-46ac-8540-45a30efcbea2">

**Within the GUI click `Add Tunnel`, then select the `client.conf` file, click `open`, and then finally activate the interface.**

<img width="862" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/b4c60b61-d578-461a-aa34-206ec0a274d2">

**Tunnel Activation**

<img width="667" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/68de80c4-5c62-42aa-bc10-4a4763118a0f">

**YAY 😺 Everything is all set up and we can now open a RDP session to `172.16.200.11` - Need to set the RDP client to 192.168.0.1**


<img width="396" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/d0de4edc-bcc1-4e18-bf3e-4d3143152170">


# Research and References

https://www.makeuseof.com/how-to-install-wireguard-vpn-client/

https://www.youtube.com/watch?v=YTevKW6PtII

https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04

https://www.wireguard.com/install/

https://docs.vyos.io/en/equuleus/configuration/interfaces/wireguard.html#firewall-exceptions

https://protonvpn.com/support/port-forwarding-manual-setup/#:~:text=1.-,Sign%20in%20to%20your%20Proton%20VPN%20Account%20and%20go%20to,(port%20forwarding)%20is%20enabled.

https://www.reddit.com/r/WireGuard/comments/d3thxp/port_forwarding_on_the_router_with_wireguard_is/

https://www.wireguard.com/

https://nordvpn.com/blog/vpn-wireguard/#:~:text=WireGuard%20is%20a%20very%20secure,brute%20force%20WireGuard's%20encryption%20keys.

https://www.techradar.com/vpn/what-is-wireguard








