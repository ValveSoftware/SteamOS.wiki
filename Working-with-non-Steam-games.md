<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Creating desktop files](#creating-desktop-files)
- [Workaround for games with several exec options](#workaround-for-games-with-several-exec-options)
- [Examples](#examples)
- [How-To List](#how-to-list)
- [Reference issues tickets](#reference-issues-tickets)
- [Issues](#issues)
- [Troubleshooting](##troubleshooting)
 - [The game does not open](#the-game-does-not-open)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Table of Contents
* [About](#about)
* [How-To List](how-to-list)

# About
This page contains useful information for running non-Steam games on SteamOS. Please try to keep this to Linux-native applications and games. 

# Creating desktop files

On SteamOS, the "Add Library Shortcut" function should discover .desktop files in these directories:
```
/home/steam/.local/share/applications
/usr/share/applications
/home/steam/Desktop
```

Also it needs to be an appropriate .desktop file. Please take special note of the below:

* Exec does not support relative paths, only absolute/full paths or commands in $PATH.
* The Exec= line cannot have spaces
* _Cannot_ have a configuration line of `NoDisplay=true`
* _Cannot_ have a configuration line of `Categories=Settings`
* _Requires_ the configuration file to have `Type=Applications`

# Workaround for games with several exec options

If you must have multiple options to the `Exec= ` line, consider creating a bash script as a "launcher." 

Example: "dragonslayerz-launch.sh"

```
#!/bin/bash
/usr/bin/dragonslayerz --u2 --kazoo --elephant-mode
```

Mark the script executable. You may also want to move the script to a common [$PATH](http://www.linfo.org/path_env_var.html) location for ease of use (e.g. /usr/bin/). If you choose to use a common location that is owned by root (e.g. /usr/bin/), be sure to prepend `sudo` to the below command.

```
chmod +x dragonslayerz-launch.sh
```

You would then replace the `Exec= ` line with `Exec=/path/to/dragzonslayerz-launch.sh"

# Examples

```
[Desktop Entry]
Version=1.0
Name=Retroarch-Src
GenericName=Retroarch-Src
Comment=Retroarch-Src launcher
Exec=retroarch-launch.sh
Icon=/home/steam/Pictures/retro-arch-src-logo.png
Terminal=false
Type=Application
Categories=Game
Actions=Fullscreen;Standalone;
```

As another example, here is the "Return to Steam" desktop-mode shortcut:
```
[Desktop Entry]
Name=Return to Steam
Comment=Exit desktop mode
Exec=/usr/bin/returntosteam.sh
Icon=steam
Terminal=false
Type=Application
Categories=Network;FileTransfer;Game;
MimeType=x-scheme-handler/steam;
```

# How-To List
* [How-to: Minecraft With The Steam Controller On Linux Desktop And SteamOS](https://www.gamingonlinux.com/articles/howto-minecraft-with-the-steam-controller-on-linux-desktop-and-steamos.6213)

# Reference issues tickets
* [#424](https://github.com/ValveSoftware/SteamOS/issues/424)
* [#148](https://github.com/ValveSoftware/SteamOS/issues/148)

# Issues

If you have a case where you are not seeing this behavior or you think this behavior needs to change, please open an  [issue](https://github.com/ValveSoftware/SteamOS/issues) ticket with all the details. (including the .desktop file)

# Troubleshooting

## The game does not open

In this case, if you are certain you have everything you need, and all dependencies installed, check the following:

* Via SSH, or on another TTY (CTRL+ALT+F1, for instance), run `tail -f /tmp/dumps/steam_stdout.txt` before launching the game and review the output
* Check the permissions on the files you are attempting to access
