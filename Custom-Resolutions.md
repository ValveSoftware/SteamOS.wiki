# Warning!
Valve, nor the author of this section is responsible for damage to your system! Modifying the resolution of Big Picture Mode (running on top of steamcompmgr) in SteamOS is an advanced action, and should _not_ be attempted by novice users. Proceed at your own risk.

# Process
You need to modify `/usr/bin/steamos-session`. _Please backup this file first_. After the "xset" lines, add a line reading:

```
xrandr output OUTPUT --mode RESOLUTION
```

Replace OUTPUT with your desired output, such as HDM1. Replace RESOLUTION with the desired range (e.g. 2560x1080). If you are unsure of your target output, type `xrandr` in a terminal window to find the name of the output.

Restart and it should start in the mode / resolution specified.

# Issues tickets in progress regarding this matter

* [Issue 387](https://github.com/ValveSoftware/SteamOS/issues/387)  
* [Issue 445](https://github.com/ValveSoftware/SteamOS/issues/445)

# Video demonstrations
* [daniel.mantione (steam community)](http://freepascal.org/~daniel/steamosrandr.mkv)