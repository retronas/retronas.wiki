# About
UDP Block Device connects a block device across your network as though it was a local device on the PS2, you will not have visiblity of the device from the RetroNAS side (see [[OpenPS2Loader]] for SMB support), everything is managed on the PS2.

# Integration
Server is installed along side either an image file in `<retronas_path>/ps2_udpbd/retronas_udpbd.img` or a block device selected by the user

If you want to use the img file option, create an image file of whatever size you need and format it with fat32/exfat

Setup a loader on the PS2 that supports UDPBD (some builds of OPL support this). You will need to disable SMB/ETH to access the BDM menu in OPL, configure your RetroNAS IP as the gateway then start device.

# References
* https://www.psx-place.com/threads/testers-needed-udpbd-the-next-generation-of-loading-games-through-lan-on-a-ps2.40132/