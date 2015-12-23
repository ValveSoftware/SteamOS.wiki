* [About](#about)
* Steam Browser issues
* Steam Controller issues
* Steam Link issues
* [In-game issues](#in-game-issues)
  * [Help! My game has frozen and the Guide button does not show the overlay to exit!](#help-my-game-has-frozen-and-the-guide-button-does-not-show-the-overlay-to-exit)
* Installation issues
* [Launch Issues](#launch-issues)

# About
This page contains community-driven help for various SteamOS and Steam hardware issues. For most issues, it is asked that you please first check the [Steam Universe](https://steamcommunity.com/groups/steamuniverse
) community discussions (please note the subsections there) before checking this page.

# In-Game issues

## Help! My game has frozen and the Guide button does not show the overlay to exit!

If an application has frozen, you may need to find and kill it via another tty line (CTRL+ALT+F#), where # is another numerical digit besides 7 (the line steamcompmgr runs under). Look for a line that reads:
```
steam     2614 10.2  1.8 320376 110888 ?       Sl   10:21   0:01 /home/steam/.local/share/Steam/steamapps/common/game/game-executable 
```

Kill the application from the example above (if the Steam guide button does not allow you to exit the game):

```
sudo kill -9 2614
```

Alternatively, to "reboot" Steam / kill the steamos session, issue:
```
sudo pkill steam
```

# Launch issues
Unfortunately there are currently games in SteamOS which do not launch. This can be because of various causes and can sometimes be hard to troubleshoot. Some games will give you a clear error message, while other don't seems to do anything. In most cases only the developer is able to fix this problem. Reporting the issue to the game's gamehub usually gets the attention of the developer.

When you report this to a developer, you often will want to include a log of what the Steam client does when you try to launch the game. You can get this log by going into desktop mode, opening a terminal and starting the following command:
```
tail -f /tmp/dumps/steam_stdout.txt
```
After which you return to Steam, try to launch the game again, fail and go back to desktop mode. When in desktop mode again, press ctrl+c to stop following the Steam log. Copy everything currently displayed on terminal window into a discussion threat on the game's hub with the relevant info. You will want to use [code] blocks.