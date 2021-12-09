# MiSTer FPGA

## About

MiSTer FPGA is an open source, FPGA based device that simulates numerous classic video game consoles and computers.

See the main project wiki here:
* [https://github.com/MiSTer-devel/Main_MiSTer/wiki](https://github.com/MiSTer-devel/Main_MiSTer/wiki)

## Install RetroNAS Services

MiSTer FPGA can mount a CIFS share (provided by [Samba](Samba)) to load ROM, ISO, BIN/CUE, VHD and numerous other images from a network share.

Run RetroNAS, navigate to "Install things" -> "MiSTer FPGA CIFS config".  This will install Samba automatically as a prerequisite.

See the [Samba](Samba) wiki page for more information on Samba, including how to set your Samba username and password.

Take note of your RetroNAS/RPi IP address, as you'll need to use that later.

RetroNAS will configure a folder named "mister" under its top level directory, and below it numerous directories expected by the individual MiSTer cores and frameworks.  These will be named the same as the individual folders normally created under /media/fat/Games on your MiSTer's SD card, and you can place the same sorts of files on RetroNAS for MiSTer to load over the network. 

There are numerous advantages to storing MiSTer files on a NAS, including
* Faster storage access (USB3 connected SSD storage over Gigabit Ethernet instead of SD cards or USB2 storage on MiSTer)
* [BtrFS Compression](BtrFS-Compression)
* [BtrFS Deduplication](BtrFS-Deduplication) 

## MiSTer FPGA configuration

On your MiSTer FPGA you'll find a file under /media/fat/Scripts named "cifs_mount.sh".  You can see a version of it here:
* [https://github.com/MiSTer-devel/Scripts_MiSTer/blob/master/cifs_mount.sh](https://github.com/MiSTer-devel/Scripts_MiSTer/blob/master/cifs_mount.sh)

Edit the following configuration lines.  You'll need to substitute in the right IP address and password.

```
SERVER="ipaddress"
SHARE="mister"
USER="pi"
PASSWORD="pipass"
WAIT_FOR_SERVER="true"
MOUNT_AT_BOOT="true"
```

Once saved, on reboot your MiSTer FPGA will take a few seconds to get an IP address from your DHCP server.  Once done, it should automatically mount your CIFS share.  (If not, you can press F12 at the main MiSTer menu, navigate to the "Scripts" folder and run the "mount_cifs.sh" script).

From there, navigate MiSTer cores as normal, and when loading ROM, ISO, BIN/CUE, VHD, etc files through the F12 menus, the contents of your NAS should appear in MiSTer. 