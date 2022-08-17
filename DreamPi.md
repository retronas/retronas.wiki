Starting to look at DreamPi

# Issues
* Project appears abandoned
* Python2 only, needs to be updated to Python3
* Depends on ARM only binaries, no source for these
* No source ties the implementation to a Pi (this is dumb)
* Requires netfilter, might break other stuff
* Code is _interesting_

# Progress
I have forked it [here](https://github.com/sairuk/dreampi) and begun trying to port it to python3

Additional info [here](https://github.com/sairuk/dreampi/wiki/Notes-on-DreamPi)

# Roadblocks
This is currently blocked from inclusion in RetroNAS due to additional hardware requirements to initiate the connection to test the code further

Whatever we do will be based on DreamPi and require a VLI as per DreamPi

# Reference
* [DreamPi](https://blog.kazade.co.uk/p/dreampi.html)
* [DreamPi GitHub (python2)](https://github.com/kazade/dreampi)
* [DreamPi GitHub (python3)](https://github.com/sairuk/dreampi) Test only
* [VLI Build](https://dreamcast.onlineconsoles.com/phpBB2/guides_pcdcwin98.php#10)
* [Dreamcast Wiki](https://dreamcast.wiki/DreamPi)
* [Dreamcast Wiki Firewall (Pf)](https://dreamcast.wiki/DreamPi_PF_Configuration_Example)
* [Using a different Ohm resistor](https://www.reddit.com/r/dreamcast/comments/d12fzh/dreampi_resistor_using_390_ohm/) reports of the much more common 470 Ohm resistor


# Notes
Investigate _other_ systems the VLI could be used with

