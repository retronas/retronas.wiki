Currently experimental and needs community testing

# About
Apple Disk Transfer ProDOS (ADTPro) transfers physical/imaged disks between Apple //-era machines and RetroNAS. Additionally you are able to boot a machine from ADTPro. This is a java based tool, you will need to run the client as per the main project documentation.


# Implementation
Our implementation of ADTPro provides menus to configure serial mode connection properties and the ethernet mode listen port through the tui. Menus to start in the audio and localhost modes are provided although support at this current time is limited

A systemd instance is generated based on the mode at runtime, we install a generic type of systemd service unit that can be called with arguments to start the service, in the case of ADTPro we use this is to start a service in `serial`, `ethernet`, `audio` or `localhost` modes. Due to the way linux operates with protected port ranges these services run as root.

During installation we pull the latest version from github and install it to `/opt/adtpro` at this time we drop a config template for `ADTPro.properties` into the same location. The config template may be edited directly or through the tui

# Troubleshooting
General systemd troubleshooting applies

## Trace logging
To enable trace logging
1. stop the service
1. edit the `ADTPro.properties` setting `TraceEnabled=true`
1. start the service
1. check the journals with `journactl`

# References
* [Configurable from headerless mode](https://github.com/ADTPro/adtpro/issues/164)
* [Main Project](https://adtpro.com/)
