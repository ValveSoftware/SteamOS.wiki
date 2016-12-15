# About
The purpose of this page is to breakdown the different areas of SteamOS. What is similar to Debian? What is added?

# The boot process

In a linear fashion boot workflow is:

1. User turns on machine
2. GRUB bootloader loads and executes the default kernel and initrd image
3. Services and run-level programs are started
4. If [Plymouth](https://en.wikipedia.org/wiki/Plymouth_(software)) fails to start, the [autorepair service](steamos-autorepair.service) as a "run once" type, kicking off `[/usr/bin/steamos-autorepair]
5. The greeter service, [lightdm](https://en.wikipedia.org/wiki/LightDM) is started, which processes the supplimentary file [/usr/share/lightdm/lightdm.conf.d/20_steamos.conf](https://gist.github.com/mdeguzis/f731e2f2611a145a18373d8efb1e010b). This automatically performs a log in for user "steam".



(https://gist.github.com/mdeguzis/4e53f81c82b69f5562eae510f65c85bc)`
5. [steamos-session](https://gist.github.com/mdeguzis/833507c42e366c6981ef52b52f1b6c2d) is initiated, starting the compository (steamcompmgr) and Steam itself
3. User logs in
4. `/usr/bin/steamos-update` fires off