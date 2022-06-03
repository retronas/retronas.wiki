# EmuELEC

## About
[EmuELEC](https://github.com/EmuELEC/EmuELEC) project and derivatives (e.g. [AmberELEC](https://amberelec.org/)) can support cifs mounts for rom loading. It will be dependent on the device support.


## Generic ROMs folder

Please see the notes about the [[Generic ROMs folder]] in RetroNAS. 

## Install RetroNAS Services

Run RetroNAS, navigate to "Install things" -> "EmuELEC CIFS config".  This will install Samba automatically as a prerequisite.

See the [[Samba]] wiki page for more information on Samba, including how to set your Samba username and password.

Take note of your RetroNAS/RPi IP address, as you'll need to use that later.

## File paths on RetroNAS

RetroNAS creates a directory called `emuelec` (all lower case) under the top level directory. Below it are numerous directories defined by the EmuELEC project.

Documentation how to setup EmuELEC to support game storage on a NAS is available at the [EmuELEC wiki](https://github.com/EmuELEC/EmuELEC/wiki/ROMS-on-CIFS-SAMBA-shares)