# AD(Active Directory) Install

Navigate yourself onto your mgmt02 box and open a privileged PowerShell terminal. Next use these two commands to install AD and forest on mgmt02:

         Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

         Install-ADDSForest -DomainName “janelle.local”

**Create Admin User**

After the mgmt02 box reboots and comes back on and you sign in, we're going to **create an admin account** for us to use for the AD. 

          $password = Read-Host -AsSecureString

          New-ADUser -Name janelle.fisher-admin -AccountPassword $password -Passwordneverexpires $true -Enabled $true

          Add-ADGroupMember -Identity "Domain Admins" -Members janelle.fisher-admin

          Add-ADGroupMember -Identity "Enterprise Admins" -Members janelle.fisher-admin


![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/1c91e103-8271-4c97-b7fd-9c50c379c0e2)

Great now that the administrator account is all set up, sign out and sign back in as admin.

**Set up DNS, Zones, and PTR record** 

Now that you're signed in as admin, we're going to **Set up DNS, zones, and add the PTR record** with the commands below - as always do this in a privileged PowerShell terminal:


          Install-WindowsFeature DNS -IncludeManagementTools

          Add-DnsServerPrimaryZone -NetworkID 172.16.200.0/24 -ReplicationScope “Domain”

          Add-DnsServerPrimaryZone -NetworkID 172.16.150.0/24 -ReplicationScope “Domain”

          Add-DnsServerResourceRecordPtr -Name "11" -ZoneName “200.16.172.in-addr.arpa” -AllowUpdateAny -AgeRecord -PtrDomainName "mgmt02-janelle.janelle.local."

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/1390d460-1e20-4718-871c-eb1954d91ade)

**Add New Regular User**

         $password = Read-Host -AsSecureString
         New-ADUser -Name janelle.fisher-AccountPassword $password -Passwordneverexpires $true -Enabled $true

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/d9cb3b14-9d5e-4a4b-9fbc-782b20cab4fe)

### Adding wks01 to Active Directory

First things first, head over to your **fw-mgmt** box because we need to add some rules that will allow a bunch of ports through this firewall

The commands below are what I used to set the firewall rules on fw-mgmt:

          configure

          set firewall name MGMT-to-LAN rule 57 action 'accept'

          set firewall name MGMT-to-LAN rule 57 description 'Windows Active Directory'

          set firewall name MGMT-to-LAN rule 57 source address '172.16.200.11'

          set firewall name MGMT-to-LAN rule 57 source port '53,88,135,137-138,389,445,464,636,3268-3269,1024-65535'

          set firewall name MGMT-to-LAN rule 57 protocol 'tcp_udp'

          set firewall name LAN-to-MGMT rule 58 action 'accept'

          set firewall name LAN-to-MGMT rule 58 description 'Windows Active Directory'

          set firewall name LAN-to-MGMT rule 58 destination address '172.16.200.11'

          set firewall name LAN-to-MGMT rule 58 destination port '53,88,135,137-138,389,445,464,636,3268-3269,1024-65535'

          set firewall name LAN-to-MGMT rule 58 protocol 'tcp_udp'

          commit

          save

### DHCP Config

Access your DHCP config file with `sudo nano /etc/dhcp/dhcpd.conf` on your DHCP server.

Make your config file look like this:

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/2f30855b-d17c-431f-929e-e8f85119c1df)

After saving that file, restart DHCP with the command `sudo systemctl restart isc-dhcp-server` and make sure that that status is `"active"`.

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/61ad7ca2-75a8-4885-8794-231d9a26954f)

**Then add wsk01 to the domain**

First change your dns server address and then lease renew:

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/153d4d88-af7f-4f8b-942e-0dea136423f8)

         Add-Computer -Domain “janelle.local” -restart

`When it asks for powershell creds, it's the janelle.fisher-admin and your password for creds`

When your wks01 box restarts, your ipconfig /all should show this(if it says example.org then go to your dhcp config file on the dhcp server and change the example.org to say your domain name aka janelle.local): 

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/dae96fe3-6608-4b95-880c-7261e798d591)

### Wazuh Agent on Windows

Log into wazuh on mgmt01 box and then make a windows group and then add go to agents and set up a new one for the wks box like the screenshot below:

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/f14cb311-1bb4-49a9-8892-ede01807207a)

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/866f0091-c509-4c59-89f5-5ebe6ec9dbbc)

Great now ssh into wks while still on you MGMT01 box and then use the install command from wazuh(or you can just email the install command to yourself lol) 

          Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.10-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.10.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.10.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='Windows'

Great after that I used a powershell terminal with elevated privileges and used this command:

           NET START WazuhSvc

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/130252a8-118e-4325-9fc5-2fa68d6b931c)

**Now hop back to MGMT01 and download the Windows Wazuh agent msi:**

        mkdir its3amrn_mgmt

        cd its3amrn_mgmt

        wget https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.10-1.msi

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/85db69dd-d538-4ccc-8862-8f6b299118a4)

Now pretty much do the same stuff to add mgmt02 to wazuh ... you can also use sftp in order to get the install command over to mgmt02 ... or you can just simply type out the install command and then use this command to start the service: `NET START WazuhSvc`

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/5900657e-0616-4b88-a5fa-633f814f0fa9)

**You should now see both of the agents on your Wazuh agent dashboard and then should both be in the Windows group**

![image](https://github.com/IronMansDaughter/Sec-350/assets/90567442/5b638c22-d5a5-40b5-b3e5-91d7cbfabb7e)

## Reflection/Troubleshooting:

The lab went well overall...it's almost 3:30 am and I'm tired lol. I had a few bugs, but just thought about them logically and then they fixed themselves. As for getting the Wazuh installer on mgmt02...I literally just typed it, it wasn't that long and I managed to type it first time without any errors. I'm so excited to go to bed since I have work in the morning and then more homework and finals... yay 😭 
