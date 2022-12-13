# PlayStation 4 Homebrew Store CDN

## About
Host a local package CDN for your PlayStation 4 homebrew

## Required hardware and software:
A modded PS4 with the Hombrew Store installed (see [the main project](https://github.com/Gkiokan/hb-store-cdn-cli-server) software configuration)

## Installation
Install the `hb-store-cdn` from the Experimental menu

After installation the service will be accessible on `http://<retronas ip address>:6449`

The `settings.ini` on your PS4 should look something like this
```
[Settings]
CDN=http://<retronas_ip>:6449
Secure_Boot=1
temppath=/user/app/NPXS39041/downloads
TTF_Font=/system_ex/app/NPXS20113/bdjstack/lib/fonts/SCE-PS3-RD-R-LATIN.TTF
StoreOnUSB=0
Show_install_prog=1
HomeMenu_Redirection=0
Daemon_on_start=1
Legacy=0

```


## Usage
After adding new packages, reload your package cache from the RetroNAS menu by selecting Package List from the menu

## Troubleshooting
RetroNAS runs this as a systemd service as your retronas user. Journals are available.

### RetroNAS side
#### hb-store-cdn service
* check the status of the service: ` systemctl status hb-store-cdn `

* systemd status history: ` journalctl -u hb-store-cdn `

#### Is the service listening
Access the endpoint through the browser, you will see `Cannot GET /` the server is up

If the above is listening and accessible through telnet/browser, please consult with [the main project](https://github.com/Gkiokan/hb-store-cdn-cli-server) for further troubleshooting

#### is the service sending store.db?
The PS4 will attempt to download the `store.db` file from the hb-store-cdn

Access the store.db endpoint through the browser, if the file downloads the RetroNAS is successfully setup
```
http://<retronas_ip>:6449/store.db
```

### PS4 Side
#### Settings
Check you `settings.ini` file on the PS4 it is located in `/user/app/NPXS39041`

#### Logs
Check the logs on the PS4 there are two `log.txt` and `loader.log` located in `/user/app/NPXS39041`

#### The store.db file

#### Check the store.db file is valid
`store.db` file is an sqlite3 db, check it on your RetroNAS
```
# file /opt/retronas/bin/hb-store-cdn/bin/store.db 
/opt/retronas/bin/hb-store-cdn/bin/store.db: SQLite 3.x database, last written using SQLite version 3034001
```

Query the db to confirm it is generated properly
```
apt-get install sqlite3
sqlite3 /opt/retronas/bin/hb-store-cdn/bin/store.db
SQLite version 3.34.1 2021-01-20 14:10:07
Enter ".help" for usage hints.
sqlite> select id,package from homebrews;
PFBN00001|http://192.168.0.123:6449/IV0001-PFBN00001_00-PFBN000016050000.pkg
sqlite> .quit
```
the url listed here should be `http://<retronas_ip>:6449/<pkg_filename`