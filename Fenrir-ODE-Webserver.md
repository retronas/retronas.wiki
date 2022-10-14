# Fenrir ODE Webserver

## About

Serve a filetree to a Fenrir-ODE device with the (at time of writing beta) firmware, currently (as of [this](https://github.com/Fenrir-ode/webserver/commit/05a60508fe603fc5a00f5b4da691edbe126f17d1) commit) the setup is still highly experimental in both application and the firmware required.


## Required hardware and software:

An appropriately installed [Fenrir-ODE](https://www.fenrir-ode.fr/installation/) device, with the [wifi firmware](https://www.fenrir-ode.fr/wifi.html)


## Installation
Install the fenrir-ode-webserver from the Experimental menu

After installation the service will be accessible on http://\<retronas ip address\>:31994


## Troubleshooting

RetroNAS runs this as a systemd service as your retronas user. Journals are available but are fairly basic, unfortunately the application will crash with the verbose flag enabled in this scenario.

some options for getting some info in the terminal

* check the status of the service: ` systemctl status fenrir-ode-webserver `

* systemd status history: ` journalctl -u fenrir-ode-webserver `

* stop the service and run the application manually with `--verbose` (as your retronas user)
```
$ sudo systemctl stop fenrir-ode-webserver
$ /usr/local/bin/FenrirServer --dir /data/retronas/fenrir-ode-webserver --port 31994 --verbose
```

Ensure the application is listening and enumerates content

```
$ /usr/local/bin/FenrirServer --dir /data/retronas/fenrir-ode-webserver --port 31994 --verbose
23:12:11 INFO  /tmp/webserver/src/server.c:41: Cache cd image folder
23:12:11 INFO  /tmp/webserver/src/menu.http.c:80: add[0]: /data/retronas/fenrir-ode-webserver/test.iso test.iso
23:12:11 INFO  /tmp/webserver/src/menu.http.c:80: add[1]: /data/retronas/fenrir-ode-webserver/test2.iso test2.iso
23:12:11 INFO  /tmp/webserver/src/server.c:45: start http server
2022-07-18 22:12:11 2 mongoose.c:3328:mg_listen  1 accepting on http://0.0.0.0:31994 (port 31994)
```

```
$ telnet retronas 31994
Trying 192.168.0.176...
Connected to retronas.
Escape character is '^]'.
```

Access the endpoint through the browser, see "Nothing here" presented

![image](https://user-images.githubusercontent.com/526372/179626789-b1280975-fe44-41d7-9317-74cff9251358.png)

If the above is listening and accessible through telnet/browser, please consult with [the main project](https://github.com/Fenrir-ode/webserver) for further troubleshooting