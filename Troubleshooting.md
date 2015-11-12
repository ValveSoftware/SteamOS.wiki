* [About](#about)
* Steam Browser issues
* Steam Controller issues
* Steam Link issues
* [In-game issues](#in-game-issues)
  * [Help! My game has frozen and the Guide button does not show the overlay to exit!](#help-my-game-has-frozen-and-the-guide-button-does-not-show-the-overlay-to-exit)
* Installation issues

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