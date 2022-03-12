Starting to look at DreamPi

# Issues
* Project appears abandoned
* Python2 only, needs to be updated to Python3
* Depends on ARM only binaries, no source for these
* No source ties the implementation to a Pi (this is dumb)
* Requires netfilter, might break other stuff
* Code is _interesting_

# Progress
I have forked it [here]() and begun trying to port it to python3


# Installation
* Clone my git repo
* `cd dreampi/bin`
* `apt install dnsutils libnetfilter-queue1 libnetfilter-queue-dev`
* `apt install ./dc*`
* `cd ..`
* `python3 -m pip install -r requirements.txt`
* `./dreampi --no-daemon`

Can expect to see something like

```
root@raspberrypi:/opt/retronas/bin/dreampi# ./dreampi.py --no-daemon
AFO routing enabled
Starting dcvoip process - Thanks Jonas Karlsson!
Starting dcgamespy process - Thanks Jonas Karlsson!
Starting dc2k2 process - Thanks Jonas Karlsson!
Detecting connection and modem...
Internet connected and device found!
Dreamcast IP: 192.168.0.252
Opening serial interface to ttyACM0
Serial device settings
 Baud: 57600
 Bytes: 8
 Parity: N
 StopBits: 1
 XON/XOFF: False
 RTS/CTS: False
 DSR/DTR: False
Initiating Reset
ATZ0
OK
ATE0
OK
ATX0
OK
Start Dial Tone
AT+FCLASS=8
OK
AT+VLS=1
OK
AT+VSM=1,8000
OK
AT+VTX
CONNECT
```

Breakdown of the above `AT` commands
| Command | Function  |
| ------------ | ------------ |
| ATZ0 |  Soft reset, restore profile 0  |
| ATE0 | Disable command echo  |
| ATX0  | Disable Dialtone and Busy signal detection with Basic command set  |
| AT+FCLASS=8 |  Service Class ID,   `8` enter Voice Mode|
| AT+VLS=1 |  Voice Line Select, Source/Destination selection, label `1` is DCE off-hook, connected to Telco provided with power to detect hook condition |
| AT+VSM=1,8000 |  Voice compression method and sampling rate specifications  |
| AT+VTX  |  Start the Voice Transmission Process  |


# Command line options
|  Option  | Description  |
| ------------ | ------------ |
| --no-daemon  | Run in the foreground, do not daemonize  |
| --disable-dial-tone |  Don't use the dail tone mode, no voice/wav broadcast  |
| start  |  start and daemonize  |
| stop  |  stop dreampi daemon |
| restart  | restart dreampi daemon |




# References
* https://files.sandberg.world/support/manual/130-16%20AT%20Commands.pdf
* https://www.gutenberg.org/files/33437/33437-h/33437-h.htm
* https://electronics.stackexchange.com/questions/324590/why-telephone-dc-voltage-drops-to-about-8-volts
* https://en.wikipedia.org/wiki/Plain_old_telephone_service
* https://tldp.org/HOWTO/Modem-HOWTO-12.html
* https://tldp.org/HOWTO/Modem-HOWTO-18.html
* https://ads.usr.com/support/5637/5637-ug/ref_voice.html

TIL ZOC is still in development (rejoice)
* https://www.emtec.com/downloads/zoc/
