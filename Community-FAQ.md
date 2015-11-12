# Table of Contents

* [How do I know what Steam Machine is for me?](https://github.com/ValveSoftware/SteamOS/wiki/Community-FAQ#how-do-i-know-what-steam-machine-is-for-me)
* [Help! My game has frozen and the Guide button does not show the overlay to exit!](https://github.com/ValveSoftware/SteamOS/wiki/Community-FAQ#help-my-game-has-frozen-and-the-guide-button-does-not-show-the-overlay-to-exit)
* [What SteamOS is and What it is not](https://github.com/ValveSoftware/SteamOS/wiki/Community-FAQ#what-steamos-is-and-what-it-is-not)
* [What services with DRM work in the Steam Browser?](https://github.com/ValveSoftware/SteamOS/wiki/Community-FAQ#what-services-with-drm-work-in-the-steam-browser)
* [WHY is this controller shaped so funny and feels odd to hold? The buttons suck! I don't like it!](https://github.com/ValveSoftware/SteamOS/wiki/Community-FAQ#why-is-this-controller-shaped-so-funny-and-feels-odd-to-hold-the-buttons-suck-i-dont-like-it)

# How do I know what Steam Machine is for me?

<p align=center><a href=""https://www.youtube.com/watch?v=PXrkHbxvumY"><img src="http://i.imgur.com/VKg0Ut7.png" title="Picking the Right Steam Machine? - The Linux Gamer" width=100% /></a></p>
<p align=center>Video: Picking the Right Steam Machine (Click to play)</p>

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

# What services with DRM work in the Steam Browser

These services were last checked: 2015111 in the Steam beta client:
* Netflix (yes)
* Hulu (no)

# WHY is this controller shaped so funny and feels odd to hold? The buttons suck! I don't like it!
[ProfessorKaos](https://github.com/ProfessorKaos64) made a [video](https://www.youtube.com/watch?v=yrF3vgTzO6k) detailing some of the common complaints and what he feels about them. Keep in mind this is merely my opinion from usage, since the Steam Controller was released to preorder purchasers.

Additionally, a comment on that video by [8BitCerberus](https://www.youtube.com/user/8BitCerberus) sums things up well:

>Valve actually described precisely this thought process for the ergonomics back in late 2013 or early 2014 (will have to see if I can dig up the interview or article I saw it in), because it tended to more natural positioning of your thumbs over the pads, but also so they can take a rest without actually touching the pads all the time (and thus constantly sending input). You also might notice with typical controllers, that your hands tend to "roll" inward for proper grip, but with the Steam Controller it encourages them to roll outward. Imagine sitting cross-legged and letting your hands fall palm-up on your knees, that's kind of the position the Steam Controller is going for (though not quite so completely relaxed :) ), the curve of the controller seems to be suggesting this, too.

>It's something I noticed immediately with the prototype, how natural and comfortable it felt to hold it, even for extended gaming sessions. And that's carried over to the final build, even if the handles are slightly narrower. With my Xbox 360 and Sixaxis/Dualshock 3 I have to take breaks every few hours because my hands get crampy, and don't even get me started on older NES/SNES controllers... how on earth did we make it past our youth without crippling ourselves with those unergonomic beasts?
