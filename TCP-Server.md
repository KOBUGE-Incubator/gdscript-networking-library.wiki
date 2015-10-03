*Implemented in `res://lib/tcp/server.gd`*

## Methods Index

* [start(`int` `port`)](#startint-port)
* [send_to(`int` `id`, `Dictionary` `message`)](#send_toint-id-dictionary-message)
* [send_to_all(`Dictionary` `message`)](#send_to_alldictionary-message)
* [stop()](#stop)

## Signals Index

* [connect(`int` `id`)](#connectint-id))
* [message(`int` `id`, `Dictionary` `message`)](#messageint-id-dictionary-message)

## Methods

### start(`int` `port`)

Starts the TCP server on port `port`.

### send_to(`int` `id`, `Dictionary` `message`)

Puts `message` in the `id`'s message queue to be processed and sent later.

### send_to_all(`Dictionary` `message`)

Puts `message` in the global message queue to be processed and sent later.

### stop()

Stops the server (any pending messages are lost).

## Signals

### connect(`int` `id`)

Fired a new connection becomes available

### message(`int` `id`, `Dictionary` `message`)

Fired when a new message arrives from the client with id `id`.
