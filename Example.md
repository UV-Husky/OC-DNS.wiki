Requires two (2) computers with the client program and a server.

You need to run register on both clients:
in lua: `require("dns_client").register(<your ip>)` 

Sender:

    local dns = require("dns_client")
    local modem = require("component").modem
    local ip = "<receiver ip>"
    dns.start()
    local hw_addr, err = dns.lookup(ip)

    if (hw_addr) then
      modem.send(hw_addr, 1234, "message: 'message'")
    else
      print(hw_addr, err)
    end

Receiver:

    local event = require("event")
    local dns = require("dns_client")
    local modem = require("component").modem
    
    modem.open(1234)
    local _, _, rAddr, port, _, message = event.pull("modem_message")
    dns.start()
    print(dns.rlookup(rAddr), port, message)