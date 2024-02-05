# Add a named administrative user

                 New-LocalUser -Name "your_username" -Password (ConvertTo-SecureString -AsPlainText "your_password" -Force) -Description "Administrative User"

                 Add-LocalGroupMember -Group "Administrators" -Member "your_username"

# Change Hostname

                Rename-Computer -NewName "mgmt02-yourname" -Force

# Display the user information and hostname

                whoami

                hostname
