# About
The MiSTer Organize project is available in RetroNAS, we provide initial directory/application setup for Linux based on the main project and  `RomVaultCmd` (GordonJ), the dedicated Linux executable from the RomVault project and a menu item to run RomVault.

The onus is on the user to ensure appropriate dats and files are used with this tool. 

During the initial install public dats and applicable romvault configurations are pulled from the github repo and installed in the appropriate locations for use with `RomVaultCmd`

The `ToSort` directory is symlinked to the standard RetroNAS `romimport` folder, so you can use alternate tooling to manage the same roms, the main difference with MiSTer Organize is we will not move files into the appropriate places under the `mister` share after a completed scan whereas `romimport` automatically moves files. 

The expectation with MiSTer Organize is the user will move/copy the data as you would normally using the project however you would like

If you want to use private dat releases, replace the dats in `DatRoot` if the config needs to be upgraded as part of a private release, replace the file `RomVault3cfg.xml`

Unknown files will be moved to the `ToSort` folder and rebuilt to the `RomRoot` as identified, this behaviour is per standard RomVault operation.

# Layout
```
.
├── DatRoot
│   ├── MiSTer_Computer (20250608).dat
│   ├── MiSTer_Console (20251007).dat
│   ├── MiSTer_Console_CD (20250807).dat
│   └── MiSTer_Console_CD_CHD (20251007).dat
├── README.md
├── RomRoot
├── RomVault3cfg.xml
├── RomVaultCmd
└── ToSort -> ../romimport
```

# GUI Version
The Windows GUI version is compatible with `mono` however in testing we have run into multiple issues in a simple xvfb/mono environment. ~~As a result we do not offer the GUI version at the moment.~~ 

We now support the RomVault GUI version on Linux through mono, during installation we setup a [[Desktop]] environment you can access the GUI through to manage the RomVault instance.

You can still run your own GUI version locally and use the RetroNAS share to access the applicable directories, performance and reliability is dependent on your network however this may be useful for some as the Linux `RomVaultCmd` tool does not support scan statistics in any great depth.

# References
* https://github.com/MiSTerOrganize/MiSTerOrganize
* https://www.romvault.com/
