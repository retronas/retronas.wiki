# SabreTools

SabreTools is a fully-featured DAT management tool. It is a commandline tool, but can process most style dats to allow for advanced rom management options.

## References
* [Main Project](https://github.com/SabreTools/SabreTools)
* [Wiki](https://github.com/SabreTools/SabreTools/wiki)

## Output
```
SabreTools - Manipulate, convert, and use DAT files
-----------------------------------------
Usage: SabreTools [option] [flags] [filename|dirname] ...

Available options:
  -?, -h, --help              Show this help
  -??, -hd, --help-detailed   Show this detailed help
  -bt, --batch                Enable batch mode
  -d, --d2d, --dfd            Create DAT(s) from an input directory
  -ex, --extract              Extract and remove copier headers
  -re, --restore              Restore header to file based on SHA-1
  -ss, --sort                 Sort inputs by a set of DATs
  -sp, --split                Split input DATs by a given criteria
  -st, --stats                Get statistics on all input DATs
  -ud, --update               Update and manipulate DAT(s)
  -ve, --verify               Verify a folder against DATs

For information on available flags, put the option name after help

Press enter to continue...
```

It's packaged as x86_64 but appears to run at some level on rpi

