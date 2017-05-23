<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
  - [Graphics Driver Problems](#graphics-driver-problems)
  - [Recovery mode](#recovery-mode)
  - [Restoring missing files and/or updating Steam](#restoring-missing-files-andor-updating-steam)
  - [Still stuck after reading through this wiki page?](#still-stuck-after-reading-through-this-wiki-page)
  - [Troubleshooting resources](#troubleshooting-resources)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

Methods and topics for recovering your system if you are unable to reach Steam BPM or boot your system.

## Graphics Driver Problems

* [Nvidia](https://github.com/ValveSoftware/SteamOS/wiki/manually-installing-nvidia-drivers)
* AMD
* Intel/Mesa

## Recovery mode

See the "[Recovery Mode](https://github.com/ValveSoftware/SteamOS/wiki/Recovery-Mode)" wiki entry.

## Restoring missing files and/or updating Steam

At times, a bad update, or incorrectly applied Steam update can really bring things to a halt. Most recently (as of time of writing), the update did not go smoothly, and users were left without a key folder, `/home/steam/.local/share/Steam/tenfoot`. This folder is required to launch Big Picture Mode. So what do you do? You have 2 main options:

**Run steam via a "fake X server" utility**

The below command should allow Steam to update from Recovery Mode or via SSH. You will need the program xvfb, which is in the SteamOS repository. An example log of the below actions can be found [here](http://sprunge.us/IXEU
). It is best to do this over SSH, but can be done in Recovery Mode, provided you have a working network connection.

If you are doing this via SSH, after some time of pulling down files, you should get a "Continuing" message. SteamOS BPM should just automatically start. If it does not, wait 5 or so minutes and perform `sudo reboot`. If BPM starts by itself, let your system sit for 5-10 minutes. Chances are, `/usr/bin/steamos-autorepair.sh` will reboot when it has finished it's part.

```
# Ensure we have a network connection first
# This is REQUIRED
ping www.google.com

# Run fix
apt-get install -y xvfb
su - steam -c '/usr/bin/xvfb-run -a -e /tmp/steam_update_log.txt /usr/bin/steam'
```

**Do NOT attempt unless you are brave :)**

If this does not work, you can reset the Steam folder and bootstrap again

```
rm -rf /home/steam/.local/share/Steam*
su - steam -c '/usr/bin/xvfb-run -a -e /tmp/steam_update_log.txt /usr/bin/steam --reset'
su - steam -c '/usr/bin/xvfb-run -a -e /tmp/steam_update_log.txt /usr/bin/steam'
```

If you are told you are missing 32-bit libraries, punch the filename into [packages.debian.org](https://www.debian.org/distrib/packages#search_contents) under the search type "Package Contents." You will want to install the 32 bit variant, such as `package:i386`. 

**Temporarily disabling Auto-login and updating Steam manually**

Ensure you have the [desktop and steam logins](https://github.com/ValveSoftware/SteamOS/wiki/Setting-steam-and-desktop-user-passwords) set. Follow the [Change The Default Login To The Desktop Session](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Change-The-Default-Login-To-The-Desktop-Session) wiki page to boot into desktop mode directly. 

Once you login to the desktop (preferably as user "steam"). Start 'steam' from a terminal window. If you login as user "desktop", you should be able to run `sudo -u steam -c '/usr/bin/steam'` from a terminal window. 

## Still stuck after reading through this wiki page?

If any of the below steps or logs proves too much, or the system is still unusable, you can also consider re-installing SteamOS. This should be considered a *last step*, unless you do not mind loosing any data. Not all games with Steam Cloud service store game saves /configurations (though, most do). You can retain the `/home` partition that stores user information by choosing the "Expert Install" of the [installation process](https://github.com/ValveSoftware/SteamOS/wiki/Installation).

## Troubleshooting resources

* [Reviewing log information](https://github.com/ValveSoftware/SteamOS/wiki/Reviewing-log-information)
* [Community-made diagnostic script](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/brewmaster/utilities/steamos-systeminfo-tool.sh)
