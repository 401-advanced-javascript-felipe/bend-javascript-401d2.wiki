## [WebSocket](https://en.wikipedia.org/wiki/WebSocket)
* WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection.
* The WebSocket protocol enables interaction between a web browser (or other client application) and a web server with lower overhead than half-duplex alternatives such as HTTP polling, facilitating real-time data transfer from and to the server. 
* Unlike HTTP, WebSocket provides full-duplex communication.[2][3] Additionally, WebSocket enables streams of messages on top of TCP. TCP alone deals with streams of bytes with no inherent concept of a message. Before WebSocket, port 80 full-duplex communication was attainable using Comet channels; however, Comet implementation is nontrivial, and due to the TCP handshake and HTTP header overhead, it is inefficient for small messages. The WebSocket protocol aims to solve these problems without compromising security assumptions of the web.

## [Socket.IO Tutorial](https://www.tutorialspoint.com/socket.io/)
* Socket.IO enables real-time bidirectional event-based communication. It works on every platform, browser or device, focusing equally on reliability and speed. Socket.IO is built on top of the WebSockets API (Client side) and Node.js. It is one of the most depended upon library on npm (Node Package Manager).
* Writing a real-time application with popular web applications stacks like LAMP (PHP) has traditionally been very hard. It involves polling the server for changes, keeping track of timestamps, and it is a lot slower than it should be.

## [WebSocket vs Socket.io](https://www.educba.com/websocket-vs-socket-io/)
* Why do we need Socket.IO:
  * It handle all the degradation of your technical alternatives to get full duplex communication in real time.
  * It also handles the various support level and the inconsistencies from the browser.
  * It also gives the additional feature room support for basic publish infrastructure and thinks like automatic reconnect.
Currently, AFAIK is the most used one and easier to help with vanilla web sockets.