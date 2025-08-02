See [[Spring Boot WEB#REST]]
- Stands for Representational State Transfer.
- They are inherently APIs, so they help computer systems exchange information over the internet securely.
- Stands for Representational State Transfer, it is an architecture that imposes constraints on how an API should work.
- APIs following the REST design pattern are termed as `RESTful` APIs.
# Principles Of REST Architectural Style
- **Uniform interface:** The server must transfer information in a standard and uniform format.
- **Statelessness:** The server should be able to complete each client request independently. The server doesn't maintain the state of client and each request from the client must contain the entire information required to process that request. That information is generally stored in the header.
- **Layered System:** You can design your RESTful web service to run on several servers with multiple layers such as security, application, and business logic, working together to fulfill client requests. These layers remain invisible to the client.
- **`Cacheability`:** RESTful web services support caching, which is the process of storing some responses on the client or on an intermediary to improve server response time.
- **Code on Demand:** In REST architectural style, servers can temporarily extend or customize client functionality by transferring software programming code to the client. For example, when you fill a registration form on any website, your browser immediately highlights any mistakes you make, such as incorrect phone numbers. It can do this because of the code sent by the server.
# What Does The `RESTful` API Client Architecture Contain
The `RESTful` API requests contain the following components:
## Unique Resource Identifier (URI)
- The server identifies each resource with unique resource identifiers. 
- For REST services, the server typically performs resource identification by using a Uniform Resource Locator (URL). 
- The URL specifies the path to the resource. A URL is similar to the website address that you enter into your browser to visit any webpage. 
- The URL is also called the request endpoint and clearly specifies to the server what the client requires.
## Methods
- REST APIs are often implemented using the HTTP.
- The HTTP method tells the server what it needs to do with the resource.

`GET`
- Clients use GET to access resources that are located at the specified URL on the server. 
- They can cache GET requests and send parameters in the RESTful API request to instruct the server to filter data before sending.

`POST`
- Clients use POST to send data to the server. 
- They include the data representation with the request. 
- Sending the same POST request multiple times has the side effect of creating the same resource multiple times.

`PUT`
- Clients use PUT to update existing resources on the server. 
- Unlike POST, sending the same PUT request multiple times in a RESTful web service gives the same result.

`PATCH`
- The PATCH method is used to partially update a resource on the server.
- Client needs to send only the specific data that needs to be changed, rather than the entire resource representation.

`DELETE`
- Clients use the DELETE request to remove the resource. 
- A DELETE request can change the server state. 
- However, if the user does not have appropriate authentication, the request fails.
## HTTP Headers
- Request headers are the meta-data exchanged between client and the server.
- For instance, the request header indicates the format of the request and response, provides information about the request status, and so on.
- It also helps maintain the statelessness of the APIs by including the necessary information in each request.
## Data
- REST API requests might also include data for the `POST`, `PUT`, and `PATCH` requests.
## Parameters
- `RESTful` APIs can also include parameter that gives the server more details about what needs to be done. 

The following are some different types of parameters:
- Path parameters that specify the URL details.
- Query parameters that request more information about the resource.
- Cookie parameters that authenticate clients quickly.
# What Does The `RESTful` API Response Contain
REST principles require the server response to contain the following components:
## Status Line
- The status line contains a three-digit status code that communicates request success or failure. 
- For instance, 2XX codes indicate success, but 4XX and 5XX codes indicate errors. 3XX codes indicate URL redirection. (See [[HTTP Status Codes]])

The following are some common status codes:
- 200: Generic success response
- 201: POST method success response
- 400: Incorrect request that the server cannot process
- 404: Resource not found
## Message Body
- The response body contains the resource representation. 
- The server selects an appropriate representation format based on what the request headers contain. 
- Clients can request information in XML or JSON formats, which define how the data is written in plain text. 
- For example, if the client requests the name and age of a person named John, the server returns a JSON representation as follows: `'{"name":"John", "age":30}'`
## Headers
- The response also contains headers or metadata about the response. 
- They give more context about the response and include information such as the server, encoding, date, and content type.
# RESTful API Authentication Methods
- A RESTful web service must authenticate requests before it can send a response. 
- Authentication is the process of verifying an identity.

RESTful APIs has 4 common authentication methods:
## HTTP Authentication
- HTTP defines some authentication schemes that you can use directly when you are implementing REST API. 

The following are two of these schemes:
### Basic Authentication
- In basic authentication, the client sends the user name and password in the request header. 
- It encodes them with base64, which is an encoding technique that converts the pair into a set of 64 characters for safe transmission.
### Bearer Authentication
- The term bearer authentication refers to the process of giving access control to the token bearer. 
- The bearer token is typically an encrypted string of characters that the server generates in response to a login request. 
- The client sends the token in the request headers to access resources.
## API Keys
- API keys are another option for REST API authentication. In this approach, the server assigns a unique generated value to a first-time client. 
- Whenever the client tries to access resources, it uses the unique API key to verify itself. 
- API keys are less secure because the client has to transmit the key, which makes it vulnerable to network theft.
## OAuth
- OAuth combines passwords and tokens for highly secure login access to any system. 
- The server first requests a password and then asks for an additional token to complete the authorization process. 
- It can check the token at any time and also over time with a specific scope and longevity.
