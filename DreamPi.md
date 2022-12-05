# About
dreampi is a rpi based solution to allow your Dreamcast (and Saturn, etc) get online using the build in modem.


# Installation
Install the dreampi service from the Install section of RetroNAS. Note dreampi is *only* compatible with arm based platforms due to `.deb` dependencies. You can check the service status from the Services menu after install, it will fail if your modem is not plugged into your RetroNAS at startup.

# Warning
* If you run your own internal DNS/DHCP/dual nics you will need additional configuration to support this
* You cannot run both dreampi and netlink on the same device without manual configuration

# Requirements
Requirements vary depending on the type of Dreamcast you own as it may influence the type of modem you have available. At a minimum you will probably need a Voltage Line Inducer (VLI) so the modem will be able to dial the dreampi service successfully.

A VLI generally comes either with 9v or 2x9v series versions. The latter targeting PAL modems. It is a modified phone cable (or modem) that sits between you dreampi and the dc modem.

You will need:
* USB voice compatible modem
* RetroNAS with dreampi service
* Voltage Line Inducer
* Dreamcast with a modem
* Dreamkey, Quake 3 or other online title for Dreamcast

# Compatibility

## Modem
I have tested this with an "USB 56K External Dial Up Voice Fax Data Modem V.90 V.92 Win7 32/64 Bit XP" as advertised
![image](https://user-images.githubusercontent.com/526372/205460894-72dc59ed-a534-4059-9561-c60b0a2f1091.png)

## VLI
Built one myself with an old RJ11 cable, 2x9v batteries although there are better solutions out there where the VLI is built into the modem directly. e.g. https://dreamcastlive.net/shop/ (haven't used them)

# Usage
## dreampi
Check the dreampi service is running from the Status menu
```
● dreampi.service - DreamPi Service
     Loaded: loaded (/etc/systemd/system/dreampi.service; enabled; vendor preset: enabled)
     Active: active (running) since Sat 2022-12-03 07:48:48 GMT; 12h ago
   Main PID: 318 (python3)
      Tasks: 2 (limit: 415)
        CPU: 9min 13.146s
     CGroup: /system.slice/dreampi.service
             └─318 python3 /usr/local/bin/dreampi --no-daemon

Dec 03 07:50:12 raspberrypi dreampi[318]: INFO OK
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO:dreampi:OK
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO AT+VSM=1,8000
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO:dreampi:AT+VSM=1,8000
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO OK
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO:dreampi:OK
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO AT+VTX
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO:dreampi:AT+VTX
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO CONNECT
Dec 03 07:50:12 raspberrypi dreampi[318]: INFO:dreampi:CONNECT
```

## Quake 3
* At the main menu select Internet Game
* Configure username: `dc`, password `dc`
* Dial No: `555`
* Select Dial
Quake will begin to connect, once connected it will  display a list of available servers to join

# Resources
* http://blog.kazade.co.uk/p/dreampi.html
* https://dreamcast.wiki/DreamPi
* https://jackrafter.medium.com/i-made-mistakes-setting-up-a-dreampi-so-that-you-dont-have-to-7acaecf44ae3
* https://dreamcast-talk.com/forum/viewtopic.php?t=8453 (Saturn)