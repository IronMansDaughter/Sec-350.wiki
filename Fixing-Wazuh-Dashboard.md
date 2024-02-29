## This is how to quickly fix the Wazuh Dashboard

Just follow these commands and input them on your WAZUH SERVER!!!!!!! No other box cause you'll fuck shit up

I'm not going to explain how I figure shit out, just input the following commands:

        sudo chmod 777 /etc/init.d/wazuh-indexer

        sudo la -la /etc/init.d/wazuh-indexer

After that command you should see that the permissions have now been changed to allow everyone to read, write, and execute (-rwxrwxrwx)

Next we need to reload the daemon and the enable and start it, follow these commands:

Also its going to ask you to pick a specific user to complete these actions with, make sure the user you pick has admin privilege's and can change shit.

         systemctl daemon-reload

         systemctl enable wazuh-indexer

         systemctl start wazuh-indexer

This will take a minute or so to start so don't worry.

Once that's completed go back onto mgmt01 and then reload or get to the wazuh address: https://172.16.200.10

Everything should be fixed now!!!! Just log in with your username and password 😸 

---------------------------------------------------------------------------------------------------------------------
Additional info on Wazuh indexer: https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/step-by-step.html#configuring-the-wazuh-indexer