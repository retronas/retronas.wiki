# Supported hardware

RetroNAS currently supports any Raspberry Pi that runs Raspberry Pi OS 11, based on Debian 11 "Bullseye", initially released October 2021. 

You can find Raspberry Pi OS ("RPiOS") downloads on the Raspberry Pi foundation's official website:

[https://www.raspberrypi.com/software/operating-systems/](https://www.raspberrypi.com/software/operating-systems/)

Older versions (10 Buster, etc) may work for certain features, however they remain untested and unsupported. Similarly OSes such as Ubuntu may work, but also remain untested and unsupported.

For best network performance, a Raspberry Pi model 4 with gigabit Ethernet is recommend. Older models have limited Ethernet speeds either due to the Ethernet hardware being connected to the USB bus of the device, and also much older models only including 10/100Mbps Ethernet.

Either 32bit or 64bit RPiOS will work fine, however RPiOS 64bit is also recommended for performance.  At time of writing this is in beta testing by the RPi Foundation, however you can find 64bit images here:

* [Raspberry Pi OS 64bit](https://downloads.raspberrypi.org/raspios_arm64/images/)
* [Raspberry Pi OS Lite 64bit](https://downloads.raspberrypi.org/raspios_lite_arm64/images/)

Note that 64bit Raspberry Pi OS will only work on models that come with 64bit CPUs, which at time of writing are the following models:
* RPi Model 3A+ and 3B+
* RPi Model 4B and 400
* RPi Zero 2W

