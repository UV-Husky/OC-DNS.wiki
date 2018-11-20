### Installation
1. Computer (T2) with "network card" (and "Internet card" and internet access enabled in config (for installation)).
2. Download the installation file with command: `wget https://raw.githubusercontent.com/SpaceBeeGaming/OC-DNS/master/bin/dns_installer.lua`
3. Run the installer When it asks, choose "client" and then port to use.
4. Done. You can now use it like other libraries.

## Documentation

### Functions
* `register(ip: string): boolean`
   Returns `true` if registration was successful and `false` and an error message if failed.
* `discover(): string`
   Returns the hw address of the server or `false`and an error message.
* `lookup(IP: string): string`
   Returns a hw address that is related to given IP or `false` and an error message.
* `rlookup(hw_addr: string): string`
   The reverse of `lookup()`
* `start(): boolean`
   Starts to listen on a preconfigured port.
* `stop(): boolean`
   Stops listening.