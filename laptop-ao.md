# Laptop Always-On

Will attempt to disable lid detection on a laptop using `systemd-logind` so you can shut the lid and still keep a RetroNAS installation up

Drops `retronas.conf` in the directory `/etc/systemd/login.conf.d/` and restarts the `systemd-logind` service

To uninstall this simple remove the configuration file mentioned above