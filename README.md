# OpenWrt-Christmas-LED-Script-for-Archer-C2300-Only.


Code assisted by: Gemini Hydrogen on web browser

Christmas LED Script for the Archer C2300 V1 only. No universal script exists for any router (means this script is not universally compatible with all routers only the C2300 V1)


Modes: Auto, 1,2,3,4,5,6,7,next example: "christmas auto" "christmas 3" "christmas next" (Note: "christmas next" can be used to go to the next 
christmas mode no matter in auto or a specific mode.)


• Mode 1: Traveling sine wave across all 9 LEDs.


• Mode 2: Shooting comet with a soft decaying tail.


• Mode 3: Center-outward breathing ripple using dists.


• Mode 4: Knight Rider / Cylon scanner bouncing back and forth.


• Mode 5: Random starfield twinkle with slow decay.


• Mode 6 & 7: Launch/charge-up sequence that triggers blast_and_fade()—flashing the dual-color amber:wan LED, expanding a shockwave outward using dists, and leaving glowing, flickering embers that slowly burn out


Time: Only use in auto. Example: "christmas auto 15" Format: [christmas] [auto] [TIME]

Installation:

1. Run this:

```sh
eval "$(printf 'uclient-fetch -O /usr/bin/christmas "https://raw.%s/RouteryGuy/OpenWrt-Christmas-LED-Script-for-Archer-C2300-Only./main/christmas" && chmod +x /usr/bin/christmas' 'githubusercontent.com')"
```

2. Check that it downloaded properly:

```sh
head -n 2 /usr/bin/christmas
```
It should output: #!/usr/bin/ucode

3. If you want, preserve it so that it does not get wiped after SysUpgrades:

```sh
echo "/usr/bin/christmas" >> /etc/sysupgrade.conf
```

4. Verify it is saved:

```sh
sysupgrade -l | grep christmas
```
It should output /usr/bin/christmas

Note: This will only stay as long as you select in the sysupgrade popup "Keep settings and configurations intact"

Warning: This maybe break your backlight button in OpenWrt, nevertheless the backlight button script is not working, only once but it is now removed.

Example of me using it:

```text
BIG-FART:~$ ssh root@192.168.0.1
root@192.168.0.1's password: 


BusyBox v1.38.0 (2026-05-13 02:19:59 UTC) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt SNAPSHOT, r0+80-954fb2b202
 -----------------------------------------------------
root@Archer-C2300:~# christmas 1
Christmas (1) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas 2
Christmas (2) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas 3
Christmas (3) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas 4
Christmas (4) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas 5
Christmas (5) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas 6
Christmas (6) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas 7
Christmas (7) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas auto
Christmas (auto) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas 3
Christmas (3) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas next
Christmas (4) running in background! Use 'christmas off' to restore LEDs.
root@Archer-C2300:~# christmas off
Christmas OFF. Normal router LEDs restored.
root@Archer-C2300:~# 
```
