# About
RomM is self hosted rom manager with a number of features to help keep you enjoying your collection. 

RetroNAS provides a remote storage interface for RomM to access collections from, it does not host a RomM instance for you.

RomM uses an incompatible file structure with the standard retronas paths but thanks to the work of @minorOffense we now have an alternate way (hardlinks vs symlinks) of supporting systems (e.g. RomM) with incompatible layouts.

The by-product of this support is that uploading through the RomM cifs share does not put the uploaded software into the standard RetroNAS paths, therefore the RomM cifs share is read-only by default. Users should upload their software through the standard RetroNAS share into the appropriate directory.

Once uploaded using the RetroNAS share a process runs daily (or can be manually run from the menu) to hardlink the new software back to the RomM structure.


# References
* https://romm.app/