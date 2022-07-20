# CUE2POPS

## About
The CUE2POPS tool will convert PS1 disc images for use with the POPS emulator on PS2

It is possible to run PS1 with POPS from a samba share with POPSTARTER and OPL

**NOTE:** this is preliminary information and needs to be fully tested

## Implementation
RetroNAS implements the [linux build of cue2pops](https://github.com/makefu/cue2pops-linux)

## Configuration
Add games to the POPS subfolder in the ps2 share this links to the `vcd` folder under `roms/sony/playstation1` 

Configure POPSTARTER as per the [project documentation ](https://bitbucket.org/ShaolinAssassin/popstarter-documentation-stuff/wiki/smb-mode)

Refer to the [POPSTARTER SMB Compatiblity List](https://docs.google.com/spreadsheets/d/1LoLl_YVY2qlJN6F3Ubwd0AvqkeK0tbHqrIEjBiGmDpQ/edit#gid=0)