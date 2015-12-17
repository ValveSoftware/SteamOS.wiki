# About
[steamcompmgr](https://lwn.net/Articles/611969/) is the dedicated SteamOS compositing manager for the default "steamos-session" Steam Machines / Steamboxes boot into. It is the same compositor/session which handles launching your games. "Desktop mode," on the contrary, runs "gnome-session," the display session for the Gnome 3 environment, and is only conjuired upon exiting to the desktop. They are not one in the same. steamcompmgr runs as little as possible, keeping Steam, and by extension, the game itself, front and center.

Warning:  The information in this article is not officially sanctioned, nor written by Valve. Information is subject to change.

# Display resolutions
Community members seem to agree that steamcompmgr, running the Steam Client under BPM, renders at 1080p. While in desktop mode, due to the separate display manager. You also have to understand that desktop mode is running a different display manager / compositor (gnome-session on Mutter) than BPM/Steam Client's (steamos-session on steamcompmgr). 

Reddit user [/u/ChaosDent](https://www.reddit.com/r/SteamOS/comments/3x59e6/how_do_i_run_a_game_at_1440p_on_steamos/cy2ft85) notes:

> The SteamOS compositor won't let games set the display mode. They do render at whatever resolution you tell them to and the compositor scales them to fit the screen. This is helpful when your target environment is TVs that may not support many display modes or may flicker badly when switching.

>According to this post on the steam forums, you can edit /usr/bin/steamos-session to add an xrandr command that sets your display mode. It won't change the target resolution of BPM from 1080p, but it will let games rendering at 1440p display at their full pixel resolution.

>I tested this out on my 4k TV, and it works as described. I switched it back to the default though since I can only get 30 FPS out of 4k with my hardware, and it probably wouldn't be powerful enough to handle high performing games at 4k anyway.

# Display sizing
SteamOS BPM handles sizing via a "scaling" adjustment in the system settings > display area. Resolutions above 1080p seem to be downsized to 1080p @ 16:9 aspect. This means, 16:10 aspects may look strange.