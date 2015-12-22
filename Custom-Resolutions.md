# Warning!
Valve, nor the author of this section is responsible for damage to your system! Modifying the resolution of Big Picture Mode (running on top of steamcompmgr) in SteamOS is an advanced action, and should _not_ be attempted by novice users. Proceed at your own risk.

There are plans to officially add this functionlity, there is some more work to do with the Steam client itself and additional plumbing to let people decide if they want to run a given game at 4K or not, and to opt into 4K native support to begin with, to limit performance and compatibility problems.There are many TVs out there right now where making that change would net you a blank 'no signal' screen without any recourse.

Note that if you chose to do this yourself in the short term, you should probably also add -fulldesktopres to the Steam client arguments in /usr/bin/steamos-session in order to take advantage of the extra DPI in the system UI, not just in games.

# Process
Currently SteamOS only supports the 1920x1080 and 1280x720, but not 3840x2160 or 2560x1440. 

The developer behind [VaporOS](http://vapor.net) found that this is because the script `/usr/bin/steamos/set_hd_mode.sh` found in the steamos-compositor package, which is used to set the resolution, doesn't consider those options. Making the following change to the script should make SteamOS able to use higher resolutions.

**Old text**
```
      return 1
  }

  GOODMODES=("1920x1080" "1280x720")
  GOODRATES=("60.0" "59.9") # CEA modes guarantee or one the other, but not both?

  # First, some logging
```

**New text**
```
      return 1
  }

  GOODMODES=("3840x2160" "2560x1440" "1920x1080" "1280x720")
  GOODRATES=("60.0" "59.9") # CEA modes guarantee or one the other, but not both?

  # First, some logging
```

# Cleanup
Reboot your SteamOS machine to complete the process

# Issues tickets in progress regarding this matter

* [Issue 387](https://github.com/ValveSoftware/SteamOS/issues/387)  
* [Issue 445](https://github.com/ValveSoftware/SteamOS/issues/445)