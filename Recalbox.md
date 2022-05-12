# Recalbox

## About
[Recalbox](https://www.recalbox.com/) project is a non-free dedicated gaming OS focused on retrogaming. It can support remote mounted storage and as such has been added to RetroNAS


## Generic ROMs folder

Please see the notes about the [[Generic ROMs folder]] in RetroNAS. 

## Install RetroNAS Services

Run RetroNAS, navigate to "Install things" -> "Recalbox CIFS config".  This will install Samba automatically as a prerequisite.

See the [[Samba]] wiki page for more information on Samba, including how to set your Samba username and password.

Take note of your RetroNAS/RPi IP address, as you'll need to use that later.

## File paths on RetroNAS

RetroNAS creates a directory called `recalbox` (all lower case) under the top level directory. Below it are numerous directories defined by the Recalbox project. Currently RetroNAS supports `ROMS`, `SAVES` and `BIOS` directories.

Documentation how to setup Recalbox to support game storage on a NAS is available at the [Recalbox wiki](https://wiki.recalbox.com/en/tutorials/network/share/roms-on-a-network-share-samba-nas)

