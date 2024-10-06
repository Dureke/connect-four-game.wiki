# Server

This is the application that starts-up the server and listens for client connections.

### Requirements:

usage: Server.py [-h] -i IP [-p N]

This is the server portion of the connect four python game.

options:

  -h, --help      show this help message and exit

  -i IP, --ip IP  an IPv4/IPv6 address for server

  -p N, --port N  the port of the server

## Functions

| Functions                   | Arguments                | Returns    | Description                                                                                                                                                                                              |
|-----------------------------|--------------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| setup_lsock(server_address) |    tuple: (host, port)   | None       | Function called before the server event loop. Establishes server listening socket.     Throws error if server_address provided is invalid. Logs a sucessful setup in the terminal.                       |
| accept_wrapper(sock)        | selectorKey.fileobj sock | None       | Function called when client is trying to connect to server. Establishes connection and registers client socket.     Logs a sucessful connection into the terminal.                                       |
| parse_args()                | None                     | host, port | Function neatly takes sys.argv arguments and outputs returns host, port based on the input values.     If there is additional unexpected arguments, an error is thrown and program is prematurely ended. |