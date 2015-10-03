#TCP/Client
*Implemented in `res://lib/tcp/client.gd`*

## Methods

* [connect_to(`String` `host`, `int` `port`)](#connect_tostring-host-int-port)
* [send(`Dictionary` `message`)](#senddictionary-message)
* [stop()](#stop)

## Signals

* [message(`Dictionary` `message`)](#message)

### connect_to(`String` `host`, `int` `port`)

Connects to `host:port`. Expects `host` to be the IP of the targeted host.

### send(`Dictionary` `message`)

Puts `message` in the message queue to be processed later.

### stop()

Disconnects from the server (any pending messages are lost).
