The NetConsole allows us to receive diagnostic messages from the roboRIO, it can be used to remove bugs from the the software on your robot or optimize it to make it run more smoothly.

### How does it work?

- The roboRIO uses the [UDP protocol](https://en.wikipedia.org/wiki/User_Datagram_Protocol) to send NetConsole messages
- Messages are sent to 10.TE.AM.255 on port 6666
- To receive such messages, you must "listen" for any incoming data in the IP and network port mentioned above.