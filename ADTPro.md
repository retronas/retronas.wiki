Currently experimental and needs community testing

# About
Apple Disk Transfer ProDOS (ADTPro) transfers physical/imaged disks between Apple //-era machines and RetroNAS. Additionally you are able to boot a machine from ADTPro. This is a java based tool, you may need to run the client as per the main project documentation.


# Implementation
Our implementation of ADTPro provides menus to configure (serial over ip) localhost mode connection properties. All other functionality is by accessing the GUI available through VNC on <retronas ip>:60000

A systemd instance is generated based on the mode at runtime, we install a generic type of systemd service unit that can be called with arguments to start the service, in the case of ADTPro we use this is to start a service in `localhost` mode. Due to the way linux operates with protected port ranges these services run as root.

During installation we pull the latest version from github and install it to `/opt/adtpro` at this time we drop a config template for `ADTPro.properties` into the same location. The config template may be edited directly or through the tui


# Installation
1. Install from the Experimental menu
1. Once installed **configure the VNC password** through the normal Config->Password menu
1. Configure the service, note in localhost mode ADTPro is considered to be a client
1. Start the service
1. Connect with a VNC client to retronas:60000

![image](https://user-images.githubusercontent.com/526372/204015645-c8f670d4-b109-49e2-a4dd-2e5bf6b39494.png)


# Troubleshooting
General systemd troubleshooting applies

## Can't connect to VNC
Try the retronas device ip address for the connection as <retronas_ip>:60000

## Trace logging
To enable trace logging
1. stop the service
1. edit the `ADTPro.properties` setting `TraceEnabled=true`
1. start the service
1. check the journals with `journalctl -u adtpro@localhost.service`

# References
* [Configurable from headerless mode](https://github.com/ADTPro/adtpro/issues/164)
* [Main Project](https://adtpro.com/)
* [Wah!Ki MAME apple2 driver notes](https://wahki.mameau.com/index.php?title=Guides:MAME_-_driver_-_apple2p)