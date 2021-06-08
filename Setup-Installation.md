# Setup and Installation

To use this bot with your own bot token, please follow the following steps.

> This was with Windows 10 in mind only. May be different procedures for Mac, Linux, and older Windows versions.

## 1. Download/clone the repository

To download the repository you can head to the [main page](https://github.com/6gh/6gh-Server-Bot) and click `Code` and then `Download ZIP`.

![Code > Download ZIP](https://github.com/6gh/6gh-Server-Bot/blob/main/images/setup/downloadrepo.png?raw=true)

## 2. Extract into a new folder

Extract the zip into a brand new folder (does not matter where).

> What the folder should look like

![Folder contents](https://github.com/6gh/6gh-Server-Bot/blob/main/images/setup/unzip.png?raw=true)

## 3. Create a new .env file

Right-click and create a new text file named `.env` and nothing else. If you can't change the extension then [click on `View` on the top, and then have `File name extensions` checked](https://youtu.be/PoTah9YBG2Y?t=22). In the .env file you will want to edit the file to have `TOKEN=` and then your Discord bot token on the right side of the equals sign(no spaces). 

![TOKEN=discord-token-here](https://github.com/6gh/6gh-Server-Bot/blob/main/images/setup/envfile.png?raw=true)

## 4. Edit settings

In the folder `configs`, open `settings.json` and here change the server ID to your server, and you can change the prefix and other things as well.

![Settings.json Explained](https://github.com/6gh/6gh-Server-Bot/blob/main/images/setup/settings.png?raw=true)

## 5. Install dependencies and run

Open a Terminal/Command Prompt/PowerShell in the folder and run `npm i`. [You will need node.js installed so install that if you haven't already](https://nodejs.org/en/). After it is done, run `node .` and you're good to go!

## 6. Done!

Your bot should be up and running. If not go to the issues tab and try looking for your issue there. You can also change all the other settings in the `configs` folder. In `defaults.json` though, do not edit the `default-server-id` key. Doing so will activate other things that will probably be unfavorable for you (3 warns = kick, 5 warns = ban, etc). If you leave it there, these will not activate but instead only count the warns and reasons.