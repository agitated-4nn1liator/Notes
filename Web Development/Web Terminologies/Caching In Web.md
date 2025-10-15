- Web caching is done by a Proxy Server. (See [[Proxy Design Pattern]])
# Proxy Servers
- It is a system or router that provides a gateway between users and the internet.
- It is referred to as an intermediary server, because it is present between the end users and the web pages they visit.
- When a computer connects to the internet, it uses an IP address telling incoming data where to go and marking outgoing data with a return address for other devices to authenticate.
- A proxy server is essentially a computer on the internet having its own IP address.
## Proxy Servers And Network Security
- Proxies can be set up as web filters or firewalls, protecting the computer from internet threats.
- It can aid in filtering traffic based on the level of safety or the amount of traffic the network or the computer can handle.

Potential benefits of using proxies in a business organization:
1. Improve security
2. Secure employees’ internet activity from people trying to snoop on them
3. Balance internet traffic to prevent crashes
4. Control the websites employees and staff access in the office
5. Save bandwidth by caching files or compressing incoming traffic
## How A Proxy Works
- Since a proxy server has its own IP address, it acts as an intermediary between the computer and the internet.
- The computer sends the request to the proxy server which gets the response from the web server and forwards it back to the computer.
- This adds an extra layer of security.

> For more information, refer to [Fortinet - What is a Proxy Server?](https://www.fortinet.com/resources/cyberglossary/proxy-server)

# Caching
- Caching is the process of storing copies of files in a cache, or temporary storage location, so that they can be accessed more quickly.
- Web browsers use HTML cache files, JavaScript and images in order to load websites more quickly.
- DNS servers cache [[DNS]] records for faster lookups, and [[CDN]] servers cache content to reduce latency.
## Browser Cache
- To shorten the page load times, browsers save a copy of webpage's content locally on the device's hard drive.
- This way, the next time user loads the webpage, it will load more quickly.
- The cache files have TTL (time-to-live) associated with them. The browser stores the cache files until their TTL expires or the cache becomes full.
- The caches can be cleared. After clearing the cache and loading the webpage, the page will load as if the user is visiting the webpage for the first time.
# Web Caching And Conditional GET Statements
- When a client requests for information over the internet, it goes through the Proxy server.
- The Proxy server checks if it has the copy of the requested resource available locally. If present, it forwards the result directly to the client.
- If not, it queries the web server on behalf of the end host for the resource. It then stores the copy locally and forwards the result back to the end host.

Web Caches or Proxy Servers can be installed and has multiple advantages:
- Substantially reduces the response time for repeated requests.
- Reduces the access link bandwidth, essentially reducing the cost.
- Reduces the traffic on the internet.
## Need For Conditional GET Statement
Using a Proxy server has its advantages, but what if the copy stored locally was modified on the server after it was cached. This prompts the need for conditional GET statement.
- When the proxy server receives an HTTP request and it has the result stored locally, it still queries the server, asking if the resource was modified since the last time it was requested.
- The conditional GET statement has an additional field called `if-modified-since`, which specifies the last time when the same request was made.
- The web server either-
	- tells the proxy server that the content was not modified - HTTP status code 304 with no message body (See [[HTTP Status Codes]]), or
	- if there was some modification, sends the updated resource as message body with HTTP status code 200.
