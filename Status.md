RetroNAS is a tool that installs other tools. RetroNAS operates as a rolling release, i.e. each time the command line "retronas" tool is run the core project is updated to its latest stable release. The third party tools that RetroNAS provides installers and configuration for are managed via a mix of Debian APT repositories (standard linux system tooling), build scripts and for specialised tools via their upstream project pages. All tools will attempt to update when re-running the tool installer.

Features are promoted from a feature branch into a branch called testing where it will sit until we are comfortable with the feature before being promoted to the "stable" main branch.

Branches
* `feature_name`: new features WIP, may be broken
* `testing`: new complete work, needs to be tested further
* `main`: considered stable

Users can opt in/out of these brances using the Branch tool available in the Update menu. It is suggested you only opt into the testing branch if you wish you provide feedback on new features we consider complete, are having issues with a particular tool or are told in an issue that a fix has been pushed to this branch. Opting into a feature_name branch will not receive any support as the work is not considered complete until it has moved to testing.

Please read the [Wiki](https://github.com/retronas/retronas/wiki) to see what's going on.