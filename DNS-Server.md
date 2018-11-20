### Installation

1. Computer (T2) with "network card" (and "Internet card" and internet access enabled in config (for installation)).
2. Download the installation file with command: `wget https://raw.githubusercontent.com/SpaceBeeGaming/OC-DNS/master/bin/dns_installer.lua`
3. Run the installer When it asks, choose `server` and then port to use. (also asks whether to enforce ipv4 addresses.)
4. When it has downloaded it will ask whether to enable and start the service.

The server can be started/stopped with the `rc` system. e.g. `rc dns enable` will start the server automatically during boot `rc dns disable` will stop autoboot.
`rc dns start` and `rc dns stop` are also available.

Congratulations! The server is now running log file can be read with `less /dns/DNS_LOG.log`
