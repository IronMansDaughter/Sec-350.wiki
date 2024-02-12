# Wazuh Server Installation Command:

           curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i

**The installation should take a bit of time, but once it's finished you should see your username and password:**

<img width="631" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/759a9c79-34be-4aa6-892d-7794ffa8af66">

Once you get your username and password you can then go onto your mgmt01 box and go to the server's address to see the wazuh gui

**"https://{IP_OF_LOGGING_SERVER}", for example if the IP was "172.16.200.10":**

# Group creation

**To create the Wazuh group, use the dropdown menu to access Management > then under Administration > access Groups:**

<img width="561" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/0543e4f2-507a-40da-848c-b711a8551989">

**Then to make a new group, hit "Add new group":**

<img width="560" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/f925373c-6e03-4352-b194-7596432d726f">

# Agent installation - Web01

Requires a group, which in this scenario would be our "linux" group:

To install a Wazuh agent onto a host, use the dropdown menu and go to "Agents" > "Deploy new agent" 


Deploy a new agent with the following configuration:

          Redhat/CentoS

          CentOS 6 or higher (Note, it will work on rocky 8)

          x86_64

          172.16.200.10

          Linux

<img width="657" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/a2481dd4-c85a-46ea-a3cb-61858aef954b">

This will give you the syntax for a command that you can run on Web01 to install the agent

Run the command on your web01 server

Once installed, used the systemctl commands provided by Wazuh to enable and start the Wazuh agent on web01

Then your Wazuh dashboard should say that you have one active advent, which should be your web01- box. 

<img width="689" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/3d9c83da-ed85-4e23-a471-fae643313175">

Selecting the agent tab(Ex. "web01-janelle") will then give you the option to see the events related to the agent:

Ex. failed logins would be under "Security events" > Events tab > finding the event:

<img width="557" alt="image" src="https://github.com/IronMansDaughter/Sec-350/assets/90567442/93a1c0f1-a8d3-42f6-bf26-2ca5297ad538">


# Config locations

Default Wazuh configuration directory: **/var/ossec**

Wazuh main config file location: **/var/ossec/etc/ossec.conf**

Wazuh agent configuration location: **/var/ossec/etc/shared/agent.conf**

