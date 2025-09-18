This project is in a perpetual state of early development, as such things can change quickly.

Community feedback and bug reporting is vital. Use "Issues" to report problem, Issues are not intentded for feature requests nor generalised support. When reporting an issue please include the branch you are currently on which is reported on the main menu in current releases of RetroNAS.

We have [Discussions](https://github.com/orgs/retronas/discussions) open for general help with getting things working, feature requests and community tutorials.

Client-side documentation is also quite limited currently. Making videos showing how to use RetroNAS with retro computers and consoles is time consuming, so if you have done so, please let everyone know about your videos in the "Discussion" pages.

A number of people have asked for it to be available as a Docker container for Synology/QNAP/UnRAID style setups, however there will be limitations with this method (e.g. port conflicts with internal SMB/CIFS, non-IP traffic like AppleTalk/EtherDFS probably won't work, etc, and likewise managing the numerous services that all need to start and currently rely on systemd). For simple SMB/CIFS things like MiSTer and OpenPS2Loader, it may be possible to integrate with these devices.

For code submissions, Pull Requests must be based off the `testing` branch before they will be considered