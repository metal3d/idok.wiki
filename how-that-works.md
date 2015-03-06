I will try to explain how the code works. This is not a real technical specification but if you plan to help me... maybe that page could be usefull.

# JSONRPC with XBMC

The only way to communicate commands from pc to XBMC without install external software is the JSONRPC API. It's documented [Here](http://wiki.xbmc.org/?title=JSON-RPC_API)

The form of a command is pretty simple:

```json
{
	"id":1,"jsonrpc":"2.0",
	"method":"Method.Name",
	"params": {
		...          
	 }
 }
```

"Method.Name" can be Player.Open, Player.Stop... and sometimes, you have to send parameters.

Idok uses 3 commands:

This one to send uri to stop the player (when user hit CTRL+C) 

```json
{         "id":1,"jsonrpc":"2.0",
          "method":"Player.Stop",
          "params":{"playerid": %d}
}`
```

This command is send every 4 seconds to know if player has stop.

```json
{ "id":1, "jsonrpc":"2.0",
   "method":"Player.GetActivePlayers"
}
```

And this one is used to open url (local http port or remote http port)

```json
{
	"id":1,"jsonrpc":"2.0",
	"method":"Player.Open",
	"params": {
		"item": {
		   "file": "%s"
		 }
	 }
}
```

# Lookup XBMC address

Computer can have several net interface (wlan, ethernet...) and we want that idok listen only on the right source ip. And XBMC server can have several ethernet card or IP.

To ease usage, idok make a lookup with getLocalInterfaceIP() function. The system is simple:

* get xbmc ip (if an hostname is given, resolve)
* get local interfaces list excepting loopback (lo interface)
* Test xbmc mask and local ip mask... 

This is not fully ok, but it works for 99% of cases. If you have a better method, please fill a issue.

# HTTP Server

The default mode is to open a local port then call XBMC given the http address. This is what is made in the httpserve() function.

Idok start to listen a port, tells to kodi ip:port to open, and kodi connects to idok service. 

Then idok send data to kodi.

# SSH tunneling

As explained in [Dropbear section](dropbear) we've got problem with raspbmc. Tunneling won't work as expected and I recommand to use openssh-server instead.

SSH tunneling is developped in sshforward() function. The ssh configuration is filled in main() function.

Idok connect on ssh server using login/password method. Then it creates a socket on the remote.

The socket is bind to http.Serve() so that the local httpserver respond to the remote socket. That way, there is no need to open port on local host. The connection is made in one direction HOST -> XBMC.

XBMC connect himself to "localhost:PORT" (randomly created). No one on the network can connect to the socket.


## Diagram

That's the simplified sequence diagram for "how works idok"

![Diagram](http://plant.metal3d.org/png/Cj09IEhUVFAgd2F5ID09Cm1lZGlhc3RyZWFtIC0+IGlkb2s6IHNlbmQgZGF0YSB0byBTVERJTiBvciBvcGVuIGZpbGUKaWRvayAtPiBpZG9rOiBvcGVuIGh0dHAgcG9ydCBQT1JUCgppZG9rIC0tPiBrb2RpOiBhc2sgInJlYWQgIElQIDogUE9SVCIKa29kaSAtLT4gaWRvazogY29ubmVjdCBpZG9rX3BvcnQKCmdyb3VwIGdvcm91dGluZQppZG9rIC0+IGtvZGk6IHNlbmQgbWVkaWEgYnl0ZXMKZW5kCgo9PSBTU0ggd2F5ID09CgptZWRpYXN0cmVhbSAtPiBpZG9rOiBzZW5kIGRhdGEgdG8gU1RESU4gb3Igb3BlbiBmaWxlCmlkb2sgLT4ga29kaTogb3BlbiBzc2ggY29ubmVjdGlvbgoKZ3JvdXAgZ29yb3V0aW5lCiAgICBpZG9rIC0+IGlkb2s6IHNlbmQgc3RyZWFtIHRvIHNzaCB0dW5uZWwKICAgIGlkb2sgLS0+IGtvZGkKZW5kCmlkb2sgLT4ga29kaTogYXNrICJvcGVuIGxvY2FsaG9zdDpwb3J0Igprb2RpIC0+IGtvZGk6IGNvbm5lY3QgaXRzZWxmIG9uIGl0cyBwb3J0CmtvZGkgLT4ga29kaTogcmVhZCBhbmQgcGxheQ==)