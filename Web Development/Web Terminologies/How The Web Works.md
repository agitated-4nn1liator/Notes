# Clients And Servers
- Computers connected to the internet are called clients and servers.

![[clients-and-servers.png | center]]

- **Clients:** They are typical web user's devices and application that are accessing the internet for a specific service or request.
- **Servers:** They are computers that hold the actual resource on the internet. When client wishes to access a service over the internet, servers send the response to that request.
## Communication Facilitation
- **Internet Connection:** Allows you to send and receive data on the internet.
- **TCP/IP:** Stands for Transaction Control Protocol and Internet Protocol, are communication protocol that define how data should travel across the internet.
- **DNS:** Stands for Domain Name System. The web address is parsed by the browser by a process called DNS lookup to fetch the IP address of the website.
- **HTTP:** Stands for Hyper Text Transfer Protocol, is an application protocol that defines a language for clients and servers to communicate with each other.
### DNS Lookup
- Upon entering the name of the website, the browser finds the IP address of the website on the DNS server.
- The browser then sends an HTTP request to the server, requesting for a copy of the website. All requests made to the server and responses to the client are sent across the internet connection using the TCP/IP.
- If the connection is successfully established, the server responds with status "200 OK".

> You can find the IP address of a website by using a DNS lookup tool.
# Packets
- Packets are the format in which data is transferred between the client and server.
- They are small chunks of data. There are multiple reasons for small sizes of packets but most significantly:
	- Packets can sometimes get corrupted or dropped, and if that happens, it is easier to replace small chunks of data than entire files.
	- Packets can along be routed along different paths, allowing multiple users to access the same website at the same time.
