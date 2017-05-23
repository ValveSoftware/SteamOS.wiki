<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Where to find crash logs and other output](#where-to-find-crash-logs-and-other-output)
  - [Steam Client logs](#steam-client-logs)
  - [steamos-autorepair logs](#steamos-autorepair-logs)
  - [Upgrade logs](#upgrade-logs)
- [How else can I review what is going on?](#how-else-can-i-review-what-is-going-on)
- [What should I do with these logs?](#what-should-i-do-with-these-logs)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Where to find crash logs and other output
Logs In many cases, reviewing the logs under `/tmp/dumps/` can help. You will see crash logs and typically a "steam_stdout.txt" log which will contain useful information. 

## Steam Client logs
* `/home/steam/.local/share/Steam`
* `/home/steam/.steam`

## steamos-autorepair logs

Use systemd's journalctl command for this:

`sudo journalctl -u steamos-autorepair.service`

## Upgrade logs
* `/var/log/unattended-upgrades`

# How else can I review what is going on?
Since SteamOS runs in its own session, under the steamcompmgr compositor, it is not easy to just fire up a terminal in desktop mode and run `steam`. The logs mentioned at the top of this page should be sufficient for reporting issues.

# What should I do with these logs?
Please paste the logs into a [GitHub Gist](https://gist.github.com/) and provide the link in your issues submission. If you are in SteamOS itself, using an SSH connection, or unable to use the desktop, [sprunge.us](http://sprunge.us/) will work as an alternative, due to issues with piping commands to pastebinit.

Example:
```
cat log.txt | curl -F 'sprunge=<-' http://sprunge.us
```