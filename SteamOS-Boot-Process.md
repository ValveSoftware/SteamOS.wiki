In a linear fashion boot workflow is:

1. User turns on machine
2. GRUB bootloader loads and executes the default kernel and initrd image
3. Services and run-level programs are started
4. If [Plymouth](https://en.wikipedia.org/wiki/Plymouth_(software)) fails to start, the [autorepair service](steamos-autorepair.service) as a "run once" type, kicking off `[/usr/bin/steamos-autorepair](https://gist.github.com/mdeguzis/4e53f81c82b69f5562eae510f65c85bc)`
5. [steamos-session](https://gist.github.com/mdeguzis/833507c42e366c6981ef52b52f1b6c2d) is initiated, starting the compository (steamcompmgr) and Steam itself
3. User logs in
4. `/usr/bin/steamos-update` fires off