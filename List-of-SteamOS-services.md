# About is a list of SteamOS services, as of 20160711.

# Services

```
UNIT                                                                                       LOAD   ACTIVE SUB       DESCRIPTION
proc-sys-fs-binfmt_misc.automount                                                          loaded active running   Arbitrary Executable File Formats File System Automount Point
sys-devices-pci0000:00-0000:00:01.0-0000:01:00.1-sound-card2.device                        loaded active plugged   GK104 HDMI Audio Controller
sys-devices-pci0000:00-0000:00:02.0-backlight-acpi_video0.device                           loaded active plugged   /sys/devices/pci0000:00/0000:00:02.0/backlight/acpi_video0
sys-devices-pci0000:00-0000:00:03.0-sound-card0.device                                     loaded active plugged   Xeon E3-1200 v3/4th Gen Core Processor HD Audio Controller
sys-devices-pci0000:00-0000:00:14.0-usb3-3\x2d11-3\x2d11:1.0-bluetooth-hci0-rfkill1.device loaded active plugged   /sys/devices/pci0000:00/0000:00:14.0/usb3/3-11/3-11:1.0/bluetooth/hci0/rfkill1
sys-devices-pci0000:00-0000:00:14.0-usb3-3\x2d11-3\x2d11:1.0-bluetooth-hci0.device         loaded active plugged   /sys/devices/pci0000:00/0000:00:14.0/usb3/3-11/3-11:1.0/bluetooth/hci0
sys-devices-pci0000:00-0000:00:19.0-net-eth1.device                                        loaded active plugged   Ethernet Connection I217-V
sys-devices-pci0000:00-0000:00:1b.0-sound-card1.device                                     loaded active plugged   9 Series Chipset Family HD Audio Controller
sys-devices-pci0000:00-0000:00:1c.3-0000:03:00.0-net-eth0.device                           loaded active plugged   AR8161 Gigabit Ethernet
sys-devices-pci0000:00-0000:00:1c.4-0000:04:00.0-ieee80211-phy0-rfkill0.device             loaded active plugged   /sys/devices/pci0000:00/0000:00:1c.4/0000:04:00.0/ieee80211/phy0/rfkill0
sys-devices-pci0000:00-0000:00:1c.4-0000:04:00.0-net-wlan0.device                          loaded active plugged   Wireless 7260 (Dual Band Wireless-AC 7260)
sys-devices-pci0000:00-0000:00:1f.2-ata3-host2-target2:0:0-2:0:0:0-block-sda-sda1.device   loaded active plugged   Samsung_SSD_850_EVO_1TB 1
sys-devices-pci0000:00-0000:00:1f.2-ata3-host2-target2:0:0-2:0:0:0-block-sda-sda2.device   loaded active plugged   Samsung_SSD_850_EVO_1TB 2
sys-devices-pci0000:00-0000:00:1f.2-ata3-host2-target2:0:0-2:0:0:0-block-sda-sda3.device   loaded active plugged   Samsung_SSD_850_EVO_1TB 3
sys-devices-pci0000:00-0000:00:1f.2-ata3-host2-target2:0:0-2:0:0:0-block-sda-sda4.device   loaded active plugged   Samsung_SSD_850_EVO_1TB 4
sys-devices-pci0000:00-0000:00:1f.2-ata3-host2-target2:0:0-2:0:0:0-block-sda-sda5.device   loaded active plugged   Samsung_SSD_850_EVO_1TB 5
sys-devices-pci0000:00-0000:00:1f.2-ata3-host2-target2:0:0-2:0:0:0-block-sda.device        loaded active plugged   Samsung_SSD_850_EVO_1TB
sys-devices-platform-serial8250-tty-ttyS1.device                                           loaded active plugged   /sys/devices/platform/serial8250/tty/ttyS1
sys-devices-platform-serial8250-tty-ttyS2.device                                           loaded active plugged   /sys/devices/platform/serial8250/tty/ttyS2
sys-devices-platform-serial8250-tty-ttyS3.device                                           loaded active plugged   /sys/devices/platform/serial8250/tty/ttyS3
sys-devices-pnp0-00:05-tty-ttyS0.device                                                    loaded active plugged   /sys/devices/pnp0/00:05/tty/ttyS0
sys-module-fuse.device                                                                     loaded active plugged   /sys/module/fuse
sys-subsystem-bluetooth-devices-hci0.device                                                loaded active plugged   /sys/subsystem/bluetooth/devices/hci0
sys-subsystem-net-devices-eth0.device                                                      loaded active plugged   AR8161 Gigabit Ethernet
sys-subsystem-net-devices-eth1.device                                                      loaded active plugged   Ethernet Connection I217-V
sys-subsystem-net-devices-wlan0.device                                                     loaded active plugged   Wireless 7260 (Dual Band Wireless-AC 7260)
-.mount                                                                                    loaded active mounted   /
boot-efi.mount                                                                             loaded active mounted   /boot/efi
boot-recovery.mount                                                                        loaded active mounted   /boot/recovery
dev-hugepages.mount                                                                        loaded active mounted   Huge Pages File System
dev-mqueue.mount                                                                           loaded active mounted   POSIX Message Queue File System
home.mount                                                                                 loaded active mounted   /home
proc-sys-fs-binfmt_misc.mount                                                              loaded active mounted   Arbitrary Executable File Formats File System
run-user-1000.mount                                                                        loaded active mounted   /run/user/1000
run-user-1001.mount                                                                        loaded active mounted   /run/user/1001
sys-fs-fuse-connections.mount                                                              loaded active mounted   FUSE Control File System
sys-kernel-debug-tracing.mount                                                             loaded active mounted   /sys/kernel/debug/tracing
sys-kernel-debug.mount                                                                     loaded active mounted   Debug File System
acpid.path                                                                                 loaded active running   ACPI Events Check
systemd-ask-password-plymouth.path                                                         loaded active waiting   Forward Password Requests to Plymouth Directory Watch
systemd-ask-password-wall.path                                                             loaded active waiting   Forward Password Requests to Wall Directory Watch
session-1.scope                                                                            loaded active running   Session 1 of user steam
session-75.scope                                                                           loaded active running   Session 75 of user desktop
accounts-daemon.service                                                                    loaded active running   Accounts Service
acpid.service                                                                              loaded active running   ACPI event daemon
avahi-daemon.service                                                                       loaded active running   Avahi mDNS/DNS-SD Stack
bluetooth.service                                                                          loaded active running   Bluetooth service
chrony.service                                                                             loaded active running   LSB: Controls chronyd NTP time daemon
console-setup.service                                                                      loaded active exited    LSB: Set console font and keymap
cron.service                                                                               loaded active running   Regular background program processing daemon
dbus.service                                                                               loaded active running   D-Bus System Message Bus
getty@tty1.service                                                                         loaded active running   Getty on tty1
grub-common.service                                                                        loaded active exited    LSB: Record successful boot for GRUB
irqbalance.service                                                                         loaded active running   LSB: daemon to balance interrupts for SMP systems
kbd.service                                                                                loaded active exited    LSB: Prepare console
keyboard-setup.service                                                                     loaded active exited    LSB: Set preliminary keymap
kmod-static-nodes.service                                                                  loaded active exited    Create list of required static device nodes for the current kernel
lightdm.service                                                                            loaded active running   Light Display Manager
networking.service                                                                         loaded active exited    LSB: Raise network interfaces.
NetworkManager.service                                                                     loaded active running   Network Manager
packagekit.service                                                                         loaded active running   PackageKit Daemon
polkitd.service                                                                            loaded active running   Authenticate and Authorize Users to Run Privileged Tasks
pulseaudio.service                                                                         loaded active running   Sound Service
rc-local.service                                                                           loaded active exited    /etc/rc.local Compatibility
rsyslog.service                                                                            loaded active running   System Logging Service
ssh.service                                                                                loaded active running   OpenBSD Secure Shell server
systemd-backlight@backlight:acpi_video0.service                                            loaded active exited    Load/Save Screen Backlight Brightness of backlight:acpi_video0
systemd-fsck@dev-disk-by\x2duuid-82352e67\x2d3dab\x2d462c\x2db1ec\x2d9b00fee88e3e.service  loaded active exited    File System Check on /dev/disk/by-uuid/82352e67-3dab-462c-b1ec-9b00fee88e3e
systemd-fsck@dev-disk-by\x2duuid-85615ac9\x2d0f71\x2d4b5a\x2d8aca\x2d41968442ab96.service  loaded active exited    File System Check on /dev/disk/by-uuid/85615ac9-0f71-4b5a-8aca-41968442ab96
systemd-fsck@dev-disk-by\x2duuid-CDA6\x2d69E5.service                                      loaded active exited    File System Check on /dev/disk/by-uuid/CDA6-69E5
systemd-journald.service                                                                   loaded active running   Journal Service
systemd-logind.service                                                                     loaded active running   Login Service
systemd-modules-load.service                                                               loaded active exited    Load Kernel Modules
systemd-random-seed.service                                                                loaded active exited    Load/Save Random Seed
systemd-remount-fs.service                                                                 loaded active exited    Remount Root and Kernel File Systems
systemd-rfkill@rfkill0.service                                                             loaded active exited    Load/Save RF Kill Switch Status of rfkill0
systemd-rfkill@rfkill1.service                                                             loaded active exited    Load/Save RF Kill Switch Status of rfkill1
systemd-setup-dgram-qlen.service                                                           loaded active exited    Increase datagram queue length
systemd-sysctl.service                                                                     loaded active exited    Apply Kernel Variables
systemd-tmpfiles-setup-dev.service                                                         loaded active exited    Create Static Device Nodes in /dev
systemd-tmpfiles-setup.service                                                             loaded active exited    Create Volatile Files and Directories
systemd-udev-trigger.service                                                               loaded active exited    udev Coldplug all Devices
systemd-udevd.service                                                                      loaded active running   udev Kernel Device Manager
systemd-update-utmp.service                                                                loaded active exited    Update UTMP about System Boot/Shutdown
systemd-user-sessions.service                                                              loaded active exited    Permit User Sessions
udev-finish.service                                                                        loaded active exited    Copy rules generated while the root was ro
update-graphics.service                                                                    loaded active exited    Update Default Graphics
upower.service                                                                             loaded active running   Daemon for power management
user@1000.service                                                                          loaded active running   User Manager for UID 1000
user@1001.service                                                                          loaded active running   User Manager for UID 1001
wpa_supplicant.service                                                                     loaded active running   WPA supplicant
-.slice                                                                                    loaded active active    Root Slice
system-getty.slice                                                                         loaded active active    system-getty.slice
system-systemd\x2dbacklight.slice                                                          loaded active active    system-systemd\x2dbacklight.slice
system-systemd\x2dfsck.slice                                                               loaded active active    system-systemd\x2dfsck.slice
system-systemd\x2drfkill.slice                                                             loaded active active    system-systemd\x2drfkill.slice
system.slice                                                                               loaded active active    System Slice
user-1000.slice                                                                            loaded active active    user-1000.slice
user-1001.slice                                                                            loaded active active    user-1001.slice
user.slice                                                                                 loaded active active    User and Session Slice
acpid.socket                                                                               loaded active running   ACPID Listen Socket
avahi-daemon.socket                                                                        loaded active running   Avahi mDNS/DNS-SD Stack Activation Socket
dbus.socket                                                                                loaded active running   D-Bus System Message Bus Socket
syslog.socket                                                                              loaded active running   Syslog Socket
systemd-initctl.socket                                                                     loaded active listening /dev/initctl Compatibility Named Pipe
systemd-journald-dev-log.socket                                                            loaded active running   Journal Socket (/dev/log)
systemd-journald.socket                                                                    loaded active running   Journal Socket
systemd-shutdownd.socket                                                                   loaded active listening Delayed Shutdown Socket
systemd-udevd-control.socket                                                               loaded active running   udev Control Socket
systemd-udevd-kernel.socket                                                                loaded active running   udev Kernel Socket
uuidd.socket                                                                               loaded active listening UUID daemon activation socket
dev-disk-by\x2duuid-c858e44f\x2dd919\x2d4b86\x2db55e\x2dbf5414a19a76.swap                  loaded active active    /dev/disk/by-uuid/c858e44f-d919-4b86-b55e-bf5414a19a76
dev-sda4.swap                                                                              loaded active active    Swap Partition
basic.target                                                                               loaded active active    Basic System
bluetooth.target                                                                           loaded active active    Bluetooth
cryptsetup.target                                                                          loaded active active    Encrypted Volumes
getty.target                                                                               loaded active active    Login Prompts
graphical.target                                                                           loaded active active    Graphical Interface
local-fs-pre.target                                                                        loaded active active    Local File Systems (Pre)
local-fs.target                                                                            loaded active active    Local File Systems
multi-user.target                                                                          loaded active active    Multi-User System
network-online.target                                                                      loaded active active    Network is Online
network.target                                                                             loaded active active    Network
paths.target                                                                               loaded active active    Paths
remote-fs-pre.target                                                                       loaded active active    Remote File Systems (Pre)
remote-fs.target                                                                           loaded active active    Remote File Systems
slices.target                                                                              loaded active active    Slices
sockets.target                                                                             loaded active active    Sockets
sound.target                                                                               loaded active active    Sound Card
swap.target                                                                                loaded active active    Swap
sysinit.target                                                                             loaded active active    System Initialization
timers.target                                                                              loaded active active    Timers
systemd-tmpfiles-clean.timer                                                               loaded active waiting   Daily Cleanup of Temporary Directories

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of SUB.
SUB    = The low-level unit activation state, values depend on unit type.

133 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```