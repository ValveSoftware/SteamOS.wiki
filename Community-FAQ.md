# Table of Contents

* [About](#about)
* [How do I know what Steam Machine is for me?](#how-do-i-know-what-steam-machine-is-for-me)
* [How can I trick the Steam Linux client into thinking it's running on a 32-bit system?](#how-can-i-trick-the-steam-linux-client-into-thinking-its-running-on-a-32-bit-system)
* [Help! My game has frozen and the Guide button does not show the overlay to exit!](#help-my-game-has-frozen-and-the-guide-button-does-not-show-the-overlay-to-exit)
* [What SteamOS is and What it is not](#what-steamos-is-and-what-it-is-not)
* [What services with DRM work in the Steam Browser?](#what-multimedia-services-work-in-the-steam-browser)
* [WHY is this controller shaped so funny and feels odd to hold? The buttons suck! I don't like it!](#why-is-this-controller-shaped-so-funny-and-feels-odd-to-hold-the-buttons-suck-i-dont-like-it)
* [Can I install SteamOS on the same drive as my Windows OS without formatting it?](#can-i-install-steam-os-on-the-same-drive-as-my-windows-os-without-formatting-it)

# About
List of community submitted, discovered, and unofficial information around SteamOS, and Steam hardware.

# How do I know what Steam Machine is for me?

<p align=center><a href=""https://www.youtube.com/watch?v=PXrkHbxvumY"><img src="http://i.imgur.com/VKg0Ut7.png" title="Picking the Right Steam Machine? - The Linux Gamer" width=100% /></a></p>
<p align=center>Video: Picking the Right Steam Machine (Click to play)</p>

# How can I trick the Steam Linux client into thinking it's running on a 32-bit system?

As daniel.mantione points out on Steam Universe:

>Isn't it a better idea to make Steam launch the right version for you? In the startup options of the game you can usually do something like %command%.x86 in order to make Steam launch a 32-bit version.

>How to make Steam think you are running on a 32 bit system is a good question, because we do not know how it detects 32/64 bit systems. The most extreme solution is to install a 32-bit Linux distribution, which you could run a 64-bit kernel in order to make sure it uses all your memory. As a less extreme option, maybe creating a chroot environment with a 32-bit distribution would also work.

ProfessorKaos64 says:

As with normal with Steam in-home streaming, the stream is a mere presentation of the host computer, and what it is running. If the host system is 64 bit, and the launch command on the host machine has not been altered, the game would more than likely run as 64 bit game. Altering launch commands on the host machine, or changing the streaming host for the game session.

# Help! My game has frozen and the Guide button does not show the overlay to exit!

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

# What SteamOS is and What it is not

Please reference this [Reddit post](https://www.reddit.com/r/pcmasterrace/comments/2yfx1l/psa_what_steamos_is_and_is_not/). It contains some well written points about SteamOS.

# What multimedia services work in the Steam Browser?
Please the [Multimedia services](Multimedia-Services) wiki page.

# WHY is this controller shaped so funny and feels odd to hold? The buttons suck! I don't like it!
[ProfessorKaos](https://github.com/ProfessorKaos64) made a [video](https://www.youtube.com/watch?v=yrF3vgTzO6k) detailing some of the common complaints and what he feels about them. Keep in mind this is merely my opinion from usage, since the Steam Controller was released to preorder purchasers.

Additionally, a comment on that video by [8BitCerberus](https://www.youtube.com/user/8BitCerberus) sums things up well:

>Valve actually described precisely this thought process for the ergonomics back in late 2013 or early 2014 (will have to see if I can dig up the interview or article I saw it in), because it tended to more natural positioning of your thumbs over the pads, but also so they can take a rest without actually touching the pads all the time (and thus constantly sending input). You also might notice with typical controllers, that your hands tend to "roll" inward for proper grip, but with the Steam Controller it encourages them to roll outward. Imagine sitting cross-legged and letting your hands fall palm-up on your knees, that's kind of the position the Steam Controller is going for (though not quite so completely relaxed :) ), the curve of the controller seems to be suggesting this, too.

>It's something I noticed immediately with the prototype, how natural and comfortable it felt to hold it, even for extended gaming sessions. And that's carried over to the final build, even if the handles are slightly narrower. With my Xbox 360 and Sixaxis/Dualshock 3 I have to take breaks every few hours because my hands get crampy, and don't even get me started on older NES/SNES controllers... how on earth did we make it past our youth without crippling ourselves with those unergonomic beasts?

# Can I install Steam OS on the same drive as My Windows OS without formatting it?

Yes this can be done under the SteamOS expert installation option. As DirectHex notes:

>First, check whether your PC boots using UEFI or BIOS - you need to make sure you install SteamOS using the same method. Hold Start & press R, type "msinfo32" and hit enter. Look at the row "BIOS Mode".

>You'll need to prepare your install media. If you want to use a USB stick and have UEFI, then download the .zip from repo.steampowered.com/download and extract it onto a clean FAT32-formatted USB stick. If you want to use optical media, or BIOS, download the .iso. The .iso is also a valid USB disk image, so you can use a tool like Rufus or Win32 Disk Imager to copy it onto a USB stick. When booting optical media, on a UEFI system, you might see the CD drive listed twice, e.g. "SATA Lite-on" and "UEFI Life-on". Pick the one that corresponds to step 1 above.

>You'll need to resize your Windows partition, to free up some space. You can't do this within the regular SteamOS installer (you'll have to use another tool). You can from my fork, Stephenson's Rocket.
Go to stephensonsrocket.horse, watch the video tutorials, it covers the whole thing.