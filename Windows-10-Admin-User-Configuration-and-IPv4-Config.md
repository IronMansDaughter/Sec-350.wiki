# Create a Named User and Add to Administrators Group:


          net user username password /add

          net localgroup administrators username /add

Replace "username" with the desired username and "password" with the desired password.

# Change Hostname:

          wmic computersystem where name="%computername%" call rename name="wks01-yourname"

          shutdown /r /t 0

# Check Network Adapter Name:

Open a Command Prompt as administrator:

         netsh interface show interface

Find the correct name of your LAN adapter (e.g., "Ethernet" or "Local Area Connection").

# Configure Network Settings:

Replace "YourAdapterName" with the actual name of your LAN adapter:

            netsh interface ipv4 set address name="YourAdapterName" static 172.16.150.50 255.255.255.0 172.16.150.2

            netsh interface ipv4 set dns name="YourAdapterName" static 172.16.150.2

Ensure you replace "YourAdapterName" with the name obtained in step 1.

# Reboot:

            shutdown /r /t 0
