### Purpose of this article
Explaining the technology and giving some examples of how to use it.

## The connection
Before we can send files or scripts to the RoboMaster we need to establish a connection between the RoboMaster and the server.
The most logical way of doing this is to connect them through websockets. 

First we looked at the ready-made [websockets package](https://websockets.readthedocs.io/en/stable/). At first it looked like a good solution but sending files over the websockets is not much easier than using the normal socket import that is included in python so that makes the external package useless. When we tried to use the python socket and socketserver packages it was quite easy. We've created a prototype where you can connect to the server and instantly receive a test file. We're going to use this code in the project because we want to receive files on the RoboMaster when connecting to the server.

### Server
```python
"""Server for handling requests."""
import socketserver


class Server(socketserver.BaseRequestHandler):
    """
    The request handler class for the server.

    It's instantiated once per connection to the server.
    """

    def handle(self):
        """
        Handle an incoming request.

        Sends a file to the connection.
        """
        print("connection opened with: " + str(self.client_address))
        file = open("test", "rb")
        opened_file = file.read(1024)
        self.request.sendall(opened_file)


if __name__ == "__main__":
    HOST, PORT = "localhost", 9999
    with socketserver.TCPServer((HOST, PORT), Server) as server:
        server.serve_forever()  # Keeps the server active

```

### Client (RoboMaster)
```python
"""Connects to the server and receives a file."""
import socket

s = socket.socket()
s.connect(("localhost", 9999))

file = open("incoming_file.txt", "wb")
data = s.recv(1024)
print("Received data: " + str(data))
file.write(data)

file.close()
s.close()
```

## Sources
Aymeric Augustin and contributors. (2021). websockets. Websockets. Geraadpleegd op 5 november 2021, van https://websockets.readthedocs.io/en/stable/

## Related Issues
Issues: [#60](../issues/60)


