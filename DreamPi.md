Starting to look at DreamPi

# Issues
* Project appears abandoned
* Python2 only, needs to be updated to Python3
* Depends on ARM only binaries, no source for these :/
* No source ties the implementation to a Pi
* Requires netfilter, might break other stuff

# Progress
I have forked it [here](https://github.com/sairuk/dreampi) and begun trying to port it to python3

Additional info [here](https://github.com/sairuk/dreampi/wiki/Notes-on-DreamPi)

Whatever we do will be based on DreamPi and require a VLI as per DreamPi

# Reference
* [DreamPi](https://blog.kazade.co.uk/p/dreampi.html)
* [DreamPi GitHub (python2)](https://github.com/kazade/dreampi)
* [DreamPi GitHub (python3)](https://github.com/sairuk/dreampi) Test only
* [VLI Build](https://dreamcast.onlineconsoles.com/phpBB2/guides_pcdcwin98.php#10)
* [Dreamcast Wiki](https://dreamcast.wiki/DreamPi)
* [Dreamcast Wiki Firewall (Pf)](https://dreamcast.wiki/DreamPi_PF_Configuration_Example)
* [Using a different Ohm resistor](https://www.reddit.com/r/dreamcast/comments/d12fzh/dreampi_resistor_using_390_ohm/) reports of the much more common 470 Ohm resistor


# DreamPi functional review
probably going to miss a bit but lets see how we go

## IP
looks for a free ip address using arp

tries a number of hardcoded well-known servers (DNS) to check for a successful connection

## DNS
local dns config, tries to download this config for dnsmasq
```
$ curl -IL https://dreamcast.online/dreampi/dreampi_dns.conf
HTTP/2 404 
vary: Cookie
content-type: text/html
x-cloud-trace-context: 899da51499cb924df055128af540f689
content-length: 77
date: Wed, 24 Aug 2022 07:00:39 GMT
server: Google Frontend
```
custom resolv.conf is installed (at some point in the flow) points to Slyverant

dnsmasq is installed, main config is symlinked to dreampi dir
```
root@dreampi:/etc# ls -la /etc/dnsmasq.conf 
lrwxrwxrwx 1 root root 33 Apr  4  2018 /etc/dnsmasq.conf -> /home/pi/dreampi/etc/dnsmasq.conf
root@dreampi:/etc# ls -la /etc/dnsmasq.d/README 
-rw-r--r-- 1 root root 211 Oct  2  2017 /etc/dnsmasq.d/README
root@dreampi:/etc# 
```
active dnsmasq config options
```
bogus-priv
cache-size=500
domain-needed
log-queries
no-hosts
no-resolv
server=46.101.91.123
```

## Firewall
uses iptables for AFO patching

## PPP
pppd, executed by `dreampi.py`
```
$ dpkg -l | grep ppp
ii  ppp                             2.4.7-1+4+deb9u1                  armhf        Point-to-Point Protocol (PPP) - daemon
```
creates
```
$ sudo cat /etc/ppp/peers/dreamcast
ttyACM0
57600
192.168.0.99:192.168.0.98

$ sudo cat /etc/ppp/options 
debug
ms-dns 192.168.0.99
proxyarp
ktune
```

## AFO Patching
Need to find out what this is

## Custom DEBs from dreampi
these are for arm only, afaik there is no other platform supported
* [dc2k2_1.0.deb](https://github.com/sairuk/dreampi/blob/master/arm/dc2k2_1.0.deb)
* [dcgamespy_1.0-1.deb](https://github.com/sairuk/dreampi/blob/master/arm/dcgamespy_1.0-1.deb)
* [dcvoip_1.0-1.deb](https://github.com/sairuk/dreampi/blob/master/arm/dcvoip_1.0-1.deb)

## Modem
Inline modem class default device is `ttyACM0`

leverages `wvdialconf` for modem info

```
# cat /etc/wvdial.conf
[Dialer Defaults]
Phone = 
Username = 
Password = 
New PPPD = yes
```

## Wifi
Theres some wifi hackery in here somewhere, need to look into it

## Misc
`/root/dreampi.json` exists, establish purpose


# Notes
Investigate _other_ systems the VLI could be used with





