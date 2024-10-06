# Client

This is the application that connects to a host server and port.
### Requirements:
usage: Client.py [-h] -i IP [-p N]

This is the client portion of the connect four python game.

options:

-h, --help           show this help message and exit

-i IP, --ip IP  an IPv4/IPv6 address of the server the client is connecting to

-p N, --port N       the port of the server client is connecting to

## Functions
| Functions                      | Arguments           | Returns    | Description                                                                                                                                                                                              |
|--------------------------------|---------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| start_connections(server_addr) | tuple: (host, port) | None       | Function called before the client event loop. Establishes connection to server.                                                                                                                          |
| service_connection(key, mask)  | key, mask           | None       | Function called when a client triggers a read or write event.                                                                                                                                            |
| parse_args()                   | None                | host, port | Function neatly takes sys.argv arguments and outputs returns host, port based on the input values.     If there is additional unexpected arguments, an error is thrown and program is prematurely ended. |