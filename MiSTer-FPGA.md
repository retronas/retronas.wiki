# MiSTer FPGA

## About

MiSTer FPGA is an open source, FPGA based device that simulates numerous classic video game consoles and computers.

See the main project wiki here:
* https://github.com/MiSTer-devel/Main_MiSTer/wiki

MiSTer FPGA can mount a CIFS share (provided by [[Samba]] to load ROM, ISO, BIN/CUE, VHD and numerous other images from a network share.

Specific to the MiSTer's DE10Nano hardware, SMB/CIFS file loading over Gigabit Ethernet is the fastest method of accessing storage.  The onboard MicroSD card access is quite slow, and the USB ports are limited to USB2 which are not only quite slow, but half duplex.

PorkChop Express, owner of MiSTer Addons and the maintainer of excellent MiSTer related resources like the comprehensive controller input latency database did a deep dive on MiSTer FPGA storage options and benchmarks to match.  Read the report here:
* https://misteraddons.com/blogs/news/mister-data-io-speed-shootout

## Video

Click to watch the instructional video on YouTube (please also watch the [[Samba]] video for how to set your CIFS password):

[![Watch the video](https://img.youtube.com/vi/OrTctA-5kqk/hqdefault.jpg)](https://youtu.be/OrTctA-5kqk)

## Install RetroNAS Services

Run RetroNAS, navigate to "Install things" -> "MiSTer FPGA CIFS config".  This will install Samba automatically as a prerequisite.

See the [[Samba]] wiki page for more information on Samba, including how to set your Samba username and password.

Take note of your RetroNAS/RPi IP address, as you'll need to use that later.

## File paths on RetroNAS

RetroNAS creates a directory called `mister` (all lower case) under the top level directory.  Below it, numerous directories defined by the individual core developers (if you run the MiSTer updater scripts, you'll find similar cores on your MiSTer's SD card under "/media/fat/Games"). Note that some of these will have specific localisations, for example `Genesis` for both "Sega Megadrive" (Japan and PAL territories) and "Sega Genesis" (North American territories).  Likewise `SNES` for both the "Super Nintendo" and "Super Famicom", `NES` (NES/Famicom), `MegaCD` (MegaCD/SegaCD), etc. 

These specific directories should not be renamed or have the case changed, as they are defined elsewhere.  Extra directories can be added as new cores are released for MiSTer. 

These paths can be browsed to either directly via the `mister` share over SMB/CIFS, or via the the top level directory shared by any other protocol ([[Samba]], [[Netatalk]], [[FTP]], etc). 

You can copy your ROM, ISO, CHD, VHD, IMG images or other content needed for specific cores into the relevant directories.  If your MiSTer is correctly configure to read the share, these will appear immediately to the MiSTer framework itself (no need to reboot). 

Documentation per-core is available at the MiSTer wiki:
* https://github.com/MiSTer-devel/Main_MiSTer/wiki

## MiSTer FPGA configuration

On your MiSTer FPGA you'll find a file under /media/fat/Scripts named "cifs_mount.sh".  You can see the source version of it here:
* [https://github.com/MiSTer-devel/Scripts_MiSTer/blob/master/cifs_mount.sh](https://github.com/MiSTer-devel/Scripts_MiSTer/blob/master/cifs_mount.sh)

Edit the following configuration lines.  You'll need to substitute in the right IP address and password.

```
SERVER="ipaddress"
SHARE="mister"
USER="pi"
PASSWORD="yourpipassword"
WAIT_FOR_SERVER="true"
MOUNT_AT_BOOT="true"
```

Once saved, on reboot your MiSTer FPGA will take a few seconds to get an IP address from your DHCP server.  Once done, it should automatically mount your CIFS share.  (If not, you can press F12 at the main MiSTer menu, navigate to the "Scripts" folder and run the "mount_cifs.sh" script).

From there, navigate MiSTer cores as normal, and when loading ROM, ISO, BIN/CUE, VHD, etc files through the F12 menus, the contents of your NAS should appear in MiSTer. 