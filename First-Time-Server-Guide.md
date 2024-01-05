## First Time Setup
Please go to the panel for your server after any order, and ensure the EULA has been accepted (just press start in the console and wait a couple seconds)

***

## Crashing On Startup
This is usually caused by the "docker java" image being out of date / deprecated for the version you are playing

Please go to the "startup" section in the panel and change the "docker" image to a different version (newer versions of MC require newer versions of java)

***

## Geyser Setup (cross platform spigot plugin)

Please go into your files, and navigate to the "plugins" folder

Find the Geyser.yml file

Open the file and change the "port" to one of the 2 extra allocated ports your server has (check network tab and look for additional ports not labeled "primary" and give it a name in the note so you remember what is being used for)

Now restart your server in the panel

You should be able to join your server on bedrock clients connecting to your server utilizing "you server ip:your port you chose"

***