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