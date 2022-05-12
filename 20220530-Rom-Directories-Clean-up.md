# Rom Directories Clean up of /other

## Reasoning
The `/other` directory was a of a dumping ground for systems at the beginning of the project, time for a clean up

## What do you need to do?
Nothing initially, do note though that if you do a reinstall your rom directories will use the new paths, the symlinks used by services will also point to the new paths so some of your roms (see table below) may _appear_ to be missing.

Your roms will be untouched and you can copy/move them from the old to the new directories at your leisure

### When you are ready you can either 
- Manually migrate your directories to the new locations (as listed in the table below)
- (feeling brave?) you can run the script `migrate_romdirs.py` and it will attempt to move your directories to the new structure for you.

```
cd /opt/retronas/scripts/maint
sudo chmod +x ./migrate_romdirs.py
sudo ./migrate_romdirs.py
```

the output will comeback as per below
```
Creating parent directory: /data/retronas/roms/antonic
Dest /data/retronas/roms/antonic/galaksija, doesn't exist, this is good we can move to this location
Moving /data/retronas/roms/other/antonic_galaksija to /data/retronas/roms/antonic/galaksija
Creating parent directory: /data/retronas/roms/cambridge
Dest /data/retronas/roms/cambridge/edsac, doesn't exist, this is good we can move to this location
Moving /data/retronas/roms/other/cambridge_edsac to /data/retronas/roms/cambridge/edsac
Creating parent directory: /data/retronas/roms/camputers
```

### Failed to move in dir-mode?
If you have inadvertently run the playbooks to build the new path structure before migration you can try to run the script in `--file-mode` this will copy your files one by one (instead of moving the dirs) to the new path, confirm filesizes match from old to new and then remove the old file if deemed OK. (Make sure you have appropriate backups in place)

```
sudo ./migrate_romdirs.py --file-mode
```

### Once the new layout is applied 
You will have to **rerun your installers to update the symlinks** for the services you are using (e.g MiSTer), until this done the symlinks will still point to the old location.

## Rom Directory changes log

| old | new  |
| ------------ | ------------ |
| `other/coleco_colecovision`  | `coleco/colecovision`  |
| `other/magnavox_odyssey`  | `magnavox/odyssey`  |
| `other/magnavox_odyssey2` | `magnavox/odyssey2`  |
| `other/antonic_galaksija` | `antonic/galaksija` |
| `other/cambridge_edsac`  | `cambridge/edsac`  |
| `other/camputers_lynx`  |  `camputers/lynx` |
| `other/compukit_uk101`  | `compukit/uk101`  |
| `other/electronika_bk`  | `electronika/bk`  |
| `other/emerson_arcadia2001`  | `emerson/arcadia2001`  |
| `other/entex_adventurevision`  | `entex/adventurevision`  |
| `other/fairchild_channelf` | `fairchild/channelf` |
| `other/generalinstrument_ay38500` | `generalinstrument/ay38500` |
| `other/interact_homecomputer` | `interact/homecomputer` |
| `other/interton_vc4000` | `interton/vc4000` |
| `other/jupiter_ace` | `jupiter/ace` |
| `other/milesgordon_samcoupe` | `milesgordon/samcoupe` |
| `other/mits_altair8800` | `mits/altair8800` |
| `other/pelvarazdin_orao` | `pelvarazdin/orao` |
| `other/sord_m5` | `sord/m5` |
| `other/spectravideo_sv328` |  `spectravideo/sv328` |
| `other/tatung_einstein` | `tatung/einstein` |
| `other/tesla_ondraspo186` | `tesla/ondraspo186` |
| `other/tesla_pmd85` | `tesla/pmd85` |
| `other/texasinstruments_ti994a` | `texas_instruments/ti99` |
| `other/vector06c` | `vector/06c` |
| `other/vectrex` | `vectrex` |
| `other/videotechnology_vtechlaser` | `videotechnology/vtechlaser` |
| `other/3do` | `panasonic/3do` |
