# Warning!
Valve, nor the author of this section is responsible for damage to your system! Modifying the resolution of Big Picture Mode (running on top of steamcompmgr) in SteamOS is an advanced action, and should _not_ be attempted by novice users. Proceed at your own risk.

# Process
Currently SteamOS only supports the 1920x1080 and 1280x720, but not 3840x2160 or 2560x1440. 

The developer behind [VaporOS](http://vapor.net) found that this is because the script `/usr/bin/steamos/set_hd_mode.sh` found in the steamos-compositor package, which is used to set the resolution, doesn't consider those options. Making the following change to the script should make SteamOS able to use higher resolutions.

**Old text**
```
      return 1
  }

! GOODMODES=("1920x1080" "1280x720")
  GOODRATES=("60.0" "59.9") # CEA modes guarantee or one the other, but not both?

  # First, some logging
```

**New text**
```
      return 1
  }

! GOODMODES=("3840x2160" "2560x1440" "1920x1080" "1280x720")
  GOODRATES=("60.0" "59.9") # CEA modes guarantee or one the other, but not both?

  # First, some logging
```

# Issues tickets in progress regarding this matter

* [Issue 387](https://github.com/ValveSoftware/SteamOS/issues/387)  
* [Issue 445](https://github.com/ValveSoftware/SteamOS/issues/445)

# Video demonstrations
* [daniel.mantione (steam community)](http://freepascal.org/~daniel/steamosrandr.mkv)