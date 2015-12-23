* [About](#about)
* [Game Issues](#game-issues)
  * [Game freezes](#game-freezes)
  * [Game Doesn't Launch](#games-doesn't-launch)

# About
This page contains community-driven help for various SteamOS and Steam hardware issues. For most issues, it is asked that you please first check the [Steam Universe](https://steamcommunity.com/groups/steamuniverse
) community discussions (please note the subsections there) before checking this page.

# Game Issues

## Game Freezes

If an application has frozen, you can often still open the Steam Overlay by pressing the home/Steam/Xbox button on your controller. Alternatively, if this doesn't work, hold it for a couple of seconds to get asked if you want to close the game. 

If even that fails, you're have to manually kill the game. If you do not have a keyboard connected to your system the easiest way to do this if to press the power button on the system, wait for the system to fully shut down and turn it back on again.

If you do have a keyboard connected, you can press the key combination Ctrl+Alt+F4 to switch to a terminal. Log in with the username desktop, after which you can use the following command to force Steam to restart: 
```
sudo pkill steam
```
This will both kill the game and force Steam to restart.

## Game Doesn't Launch
Unfortunately there are currently games in SteamOS which do not launch. This can be because of various causes and can sometimes be hard to troubleshoot. Some games will give you a clear error message, while other don't seems to do anything. In most cases only the developer is able to fix this problem. Reporting the issue to the game's gamehub usually gets the attention of the developer.

When you report this to a developer, you will want to include any error messages you got and a log of what the Steam client does when you try to launch the game. You can get this log by going into desktop mode, opening a terminal and starting the following command:
```
tail -f /tmp/dumps/steam_stdout.txt
```
After which you return to Steam, try to launch the game again, fail and go back to desktop mode. When in desktop mode again, press ctrl+c to stop following the Steam log. Copy everything currently displayed on terminal window into a discussion threat on the game's hub with the relevant info. You will want to use [code] blocks.