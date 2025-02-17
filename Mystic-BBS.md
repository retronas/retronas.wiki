# Mystic BBS

## Integration
We provide an installer for the current version of Mystic BBS installing a basic BBS. Post installation we also build out File Areas (Bases) for the RetroNAS `rom` directory structure. Past this point it is up to you the SYSOP to build out your BBS as you see fit, RetroNAS will not provide an automated upgrade for existing installations as the author does not recommend this. We do however provide a file area generation script that does its best to diff the existing before `mutil` attempt to import them as `mutil` will create duplicate file areas if asked to.

Mystic provides its own servers (TELNET, SSH, FTP, etc), which may conflict with existing services. Telnet access is enabled by default in the installation, refer to the Mystic documentation for information on how to provide additional services to your users.

## Recommendations
After installation it is suggested you make the Mystic BBS documentation your primary resource to customising your BBS. 

However there are a some initial steps you may want to take before starting your BBS

Though the `Config` option

1. Name your BBS
2. Update the SYSOP account
3. Rename the SYSOP User
4. Rename the Default File Group (e.g. RetroNAS)

Finally the launch the BBS in local mode from the menu and create your SYSOP user, you will need to grant privileges to this user after creation

# References
* https://wiki.mysticbbs.com/doku.php?id=start
