# Communication Models
## Simplex Communication
- Data can flow in only one direction.
- **For example,** A television broadcast, where data flows from the station to the viewer but not the other way around.
## Half-Duplex Communication
- Data can travel in both direction, but not at the same time.
- The communication alternates between sending and receiving.
- **For example,** Walkie-talkies, where one person speaks, and the other listens, but they can't do both at the same time.
## Full-Duplex Communication
- Data can flow in both direction simultaneously without waiting for other to finish transmitting.
- **For example,** Telephone calls, where both parties can speak and listen simultaneously.

**How Full-Duplex Works?**
- In full-duplex systems, both devices have separate channels or paths for sending and receiving data.
- **In telephones**, one channel carries your voice (transmit), and another channel carries the other person's voice (receive).
- **In computer networks**, full-duplex communication is achieved through two separate circuits (e.g., sending data on one wire, receiving data on another wire). 
- Many modern Ethernet connections (e.g., over CAT5 cables) support full-duplex communication, allowing devices to transmit and receive data at the same time.

**Advantages of Full-Duplex:**
- **Higher Efficiency**: Since both ends can send and receive data at the same time, full-duplex systems can achieve faster data transfer rates.
- **Real-time Interaction**: Ideal for real-time applications (e.g., video calls, live chat) where both parties need to exchange data in real-time without delays.
- **Improved User Experience**: Full-duplex enables smoother interactions, such as conversations, without the need for pauses or waiting.
# Communication Protocols
## Web Sockets (Refer [HTTP Vs Web Socket](https://www.geeksforgeeks.org/what-is-web-socket-and-how-it-is-different-from-the-http/))
- It is a communication protocol that enables bi-directional, full-duplex communication between client and server over a persistent connection.
- Unlike traditional HTTP requests (typically follows a request-response model), which are unidirectional and require a new connection for each request, `WebSockets` allow for continuous data exchange in both directions simultaneously, making them ideal for real-time applications.
- Once established, a WebSocket connection remains open, allowing for continuous data exchange between client and server without the overhead of establishing a new connection for each message
- `WebSockets` are well-suited for applications that require real-time updates, such as chat applications, online games, live dashboards, and collaborative editing tools.
- `WebSockets` are initiated over HTTP but then upgrade to a dedicated TCP connection for the actual `WebSocket` communication.
- The `ws` protocol is used for unencrypted `WebSocket` connections, while `wss` is used for encrypted connections.
- `WebSockets` are implemented using JavaScript on the client side and various server-side technologies like Node.js, Java, or Python.