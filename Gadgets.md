# Introduction
The Linux kernel provides a "gadget" mode a device (e.g. rpi zero) can be turned into an On-The-Go (OTG) device emulating a serial, ethernet or mass storage device. This can be useful for adding additional support to systems easily.

The device with RetroNAS will need to support OTG mode, refer to the Vendor documentation for how to configure it.

# Usage
Gadget support is generally baked into linux, so there is not additional installation to use the functionality. RetroNAS provides some script to easy setup of gadgets and these script do need to be installed; Use the Install options from the `linux-gadgets` menu item

Run the Mass Storage option, you will be presented with a listing of available disks (block devices), partitions and roms on the system.

**WARNING** selecting the wrong disk here may nuke your installation on reboot **WARNING**

Once you have select the correct disk, systemd units will be created to mount these at boot time using the gadget. The disks will no longer be available to the OS.

Configure any Vendor specific requirements to enable OTG mode on your device

Plug the device in OTG mode and you the block storage will be made available. You can combine this with iSCSI support to enable access to Network Attached Storage for devices that may not support it.

# Devices
Known devices with OTG support
* RPI Zero(W) (USB2.0)
* RPI 4B (USB2.0)
* RockPI 4B (USB3.0)

# Troubleshooting
* dwc2 module may crash on rpi
  * There is no fix for this, rpi need to move to dwc3 or fix the broken support

# References
* https://www.kernel.org/doc/html/latest/driver-api/usb/gadget.html
* https://matt.olan.me/making-a-piscsi-usb-drive-part-1/
* https://matt.olan.me/making-a-piscsi-usb-drive-part-2/
* https://gist.github.com/gbaman/50b6cca61dd1c3f88f41
* https://github.com/retronas/retronas/discussions/287
* https://github.com/retronas/retronas/issues/288
