# PlayStation 4 Homebrew Store CDN

## About
Host a local package CDN for your PlayStation 4 homebrew

## Required hardware and software:
A modded PS4 with the Hombrew Store installed (see [the main project](https://github.com/Gkiokan/hb-store-cdn-cli-server) software configuration)

## Installation
Install the `hb-store-cdn` from the Experimental menu

After installation the service will be accessible on http://\<retronas ip address\>:6449

## Usage
After adding new packages, reload your package cache from the RetroNAS menu by selecting Package List from the menu

## Troubleshooting
RetroNAS runs this as a systemd service as your retronas user. Journals are available.

getting info from the command line
* check the status of the service: ` systemctl status hb-store-cdn `

* systemd status history: ` journalctl -u hb-store-cdn `


Access the endpoint through the browser, you will see `Cannot GET /` the server is up


If the above is listening and accessible through telnet/browser, please consult with [the main project](https://github.com/Gkiokan/hb-store-cdn-cli-server) for further troubleshooting