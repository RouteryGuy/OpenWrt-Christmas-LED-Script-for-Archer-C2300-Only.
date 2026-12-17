# OpenWrt-Christmas-LED-Script-for-Archer-C2300-Only.


Christmas LED Script for the Archer C2300 V1 only. No universal script exists. 


Modes: Auto, 1,2,3,4,5,6,7,next example: "christmas auto" "christmas 3" "christmas next" (Note: "christmas next" can be used to go to the next 

christmas mode no matter in auto or a specific mode.)


Time: Only use in auto. Example: "christmas auto 15" Format: [christmas] [auto] [TIME]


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
