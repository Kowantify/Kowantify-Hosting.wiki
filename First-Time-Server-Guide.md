## First Time Setup
Please go to the panel for your server after any order, and ensure the EULA has been accepted (just press start in the console and wait a couple seconds)

***

## Crashing On First Startup
This is usually caused by the "docker java" image being out of date / deprecated for the version you are playing

Please go to the "startup" section in the panel and change the "docker" image to a different version (newer version of MC require newer versions of java)

***

## Forge Setup
Forge admittedly isn't where I want it to be, and am very much hoping that in the future we have a better solution for working around hiccups
Once you install the forge server, it will default to the last version we set it to (as of now is 1.20.4)

To change the version, you have to change the "startup" section in the panel

Enter the "forge-version" exactly as shown from the "https://files.minecraftforge.net/net/minecraftforge/forge/" website for the version you want | 
Example: "1.20.4-49.0.11"

Click "re-install server" in the settings tab

Go to the files tab, and find the name of the forge .jar file | Example: "forge-1.20.4-49.0.11-shim.jar" |

Change the "Server Jar File" in the startup tab to the same name as the jar file | Example: "forge-1.20.4-49.0.11-shim.jar" |

Start the server

DON'T FORGET TO CHANGE THE DOCKER IMAGE IF YOU ARE HAVING PROBLEMS LAUNCHING!

Example Configuration for Forge 1.20.4
![image](https://github.com/Kowantify/Kowantify-Hosting/assets/153790092/7ce92876-312e-411f-9a95-464666d8c918)

***

## Geyser Setup (cross platform spigot plugin)

Please go into your files, and navigate to the "plugins" folder

Find the Geyser.yml file

Open the file and change the "port" to one of the 2 extra allocated ports your server has (check network tab and look for additional ports not labeled "primary" and give it a name in the note so you remember what is being used for)

Now restart your server in the panel

You should be able to join your server on bedrock clients connecting to your server utilizing "you server ip:your port you chose"

***