## Forge
Forge admittedly isn't where I want it to be, and am very much hoping that in the future we have a better solution for working around hiccups
Once you install the forge server, it will default to the last version we set it to (as of now is 1.20.4)

To change the version, you have to change the "startup" section in the panel

Enter the "forge-version" exactly as shown from the "https://files.minecraftforge.net/net/minecraftforge/forge/" website for the version you want

Example: "1.20.4-49.0.11"

Click "re-install server" in the settings tab

Go to the files tab, and rename the .jar file | Example: "forge-1.20.4-49.0.11-shim.jar" | to "server.jar" (to match the "Server Jar" variable in the startup tab)

Start the server

DON'T FORGET TO CHANGE THE DOCKER IMAGE IF YOU ARE HAVING PROBLEMS LAUNCHING!


***


## How to get Geyser (cross platform plugin) to work?
Please go into your files, and navigate to the "plugins" folder
Find the Geyser.yml file
Open the file and change the "port" to one of the 2 extra allocated ports your server has
Now restart your server in the panel
You should be able to join your server on bedrock clients connecting to your server utilizing "you server ip:your port you chose"