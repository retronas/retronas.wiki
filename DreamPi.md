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
Detecting connection and modem...
Internet connected and device found!
Dreamcast IP: 192.168.0.252
Opening serial interface to ttyACM0
ATZ0
ATE0
AT+FCLASS=8
AT+VLS=1
AT+VSM=1,8000
AT+VTX 
```