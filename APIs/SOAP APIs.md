- Stands for Simple Object Access Protocol APIs.
- It is also a message specification for exchanging information between systems and applications.
- It is a more structured and formalized way of designing APIs.
- SOAP is older, established, and dependable nut can be slower than other architectural styles like REST.
- While it uses HTTP for passing messages, its architectural patterns are not as closely aligned with HTTP as REST.
- SOAP can also employ other protocols besides HTTP, such as Simple Mail Transport Protocol (SMTP), Transmission Control Protocol (TCP), and User Data Protocol (UDP).
- SOAP gives you much more guidance on the structure of the request and response, as well as the message content and how it will be encoded.
- It uses XML as the data format for messages being sent and received by an API client.

> Using SOAP, when designing APIs, focusses on the message, whereas REST focusses more on defining messages as resources.

It provides 4 distinct dimensions to the API protocol:
1. **Envelope:** Defines the structure of the message.
2. **Encoding:** Rules for expressing the type of data.
3. **Requests:** How each SOAP API request is structured.
4. **Response:** How each SOAP API response is structured.
# Key Characteristics Of SOAP APIs
- **XML-based messaging:** SOAP APIs use XML to structure the messages and define the structure and content of requests and responses.
- **Protocol-driven:** SOAP is a protocol itself, hence, it defines very rigid rules and standards for communication, such as message structure, encoding and error handling.
- **Emphasis on standards:** They are known for their strong emphasis on standardization, which can be useful for complex enterprise-level applications where consistency and reliability are paramount.
- **Security:** SOAP offers built-in security features, including authentication and encryption, making it suitable for sensitive data exchange.
- **Reliability:** SOAP APIs are designed for reliable transactions, with features like message integrity checks and error handling mechanisms.
# How SOAP APIs Work?
1. **Request:** A client application sends a SOAP request (an XML message) to a SOAP API endpoint.
2. **Processing:** The SOAP API endpoint receives the request, validates it against the defined XML schema, and processes the request based on the defined operations.
3. **Response:** The API endpoint returns a SOAP response (another XML message) to the client, including the results of the operation or any error information.
# Common Use Cases
- **Enterprise integration:** SOAP APIs are frequently used in enterprise environments for integrating different systems and applications, such as CRM, ERP, and other business-critical systems.
- **Financial transactions:** SOAP's security and reliability features make it suitable for financial transactions and other sensitive data exchanges.
- **Legacy systems:** SOAP APIs can be used to connect with legacy systems that may not be compatible with newer technologies.
# Advantages Of SOAP
- Since SOAP supports multiple protocols such as HTTP, SMTP, TCP, and UDP, it allows for more flexibility when it comes to moving data, content, and media.
- SOAP is language, transport, and even platform independent, whereas REST requires the use of HTTP.
- SOAP is very secure, which makes it perfect for systems that handle sensitive data, such as financial services and online banking applications.
- SOAP works well in distributed enterprise environments, instead of depending on direct point-to-point communication.
- SOAP has built-in error handling features, which makes it easy to understand what happened when a request fails.
# Disadvantages Of SOAP
- It doesn't support caching API calls making it slower than REST.
- SOAP is much more complicated than REST, which can have performance implications.
- SOAP is much less adaptable than REST.
# Differences Between REST and SOAP APIs
| **Aspect**                 | **REST**                                              | **SOAP**                                              |
| -------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
|                            | Representational State Transfer                       | Simple Object Access Protocol                         |
| **Style**                  | Architectural style                                   | Protocol                                              |
| **Standard**               | No strict standard, uses HTTP methods                 | Very strict standard (WSDL, XML schema)               |
| **Protocol**               | Primarily HTTP/HTTPS                                  | Protocol agnostic (HTTP, SMTP, TCP, UDP)              |
| **Transport**              | Lightweight                                           | Heavyweight (due to XML and headers)                  |
| **Supported data formats** | Commonly JSON, XML, YAML, etc.                        | Only XML                                              |
| **Readability**            | More human readable (JSON)                            | Verbose and complex (XML)                             |
| **Contract**               | No strict contract (Optional `OpenAPI`/Swagger)       | Strict contract defined by WSDL                       |
| **Coupling**               | Loosely coupled                                       | Tightly coupled                                       |
| **HTTP Methods**           | GET, POST, PUT, DELETE                                | Uses single POST method (all actions go through POST) |
| **Orientation**            | Resource oriented, focusses on resources (`/users/1`) | Action oriented (`getUsersById`)                      |
| **Performance**            | Faster                                                | Slower                                                |
| **Scalability**            | Better suited for large-scale systems                 | Less scalable                                         |
| **Security standards**     | Relies on HTTPS, OAuth, JWT, etc.                     | Built-in WS-Security (encryption, signature, etc.)    |
| **Suitable for**           | Public APIs                                           | Enterprise applications needing strict security       |
| **Usage Today**            | Widely popular for modern web/mobile APIs             | Mostly legacy enterprise systems                      |
