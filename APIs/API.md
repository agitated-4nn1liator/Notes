- Stands for Application Programming Interface.
- APIs can be thought of as contracts that define how different software applications can interact and exchange information with each other.
- A Web API acts as a gateway between clients and resources on the web.
- Clients are users or software systems who want to access information on the web.
- Resources are the information that the server provides to the client upon getting a valid request.

> [API Guide](https://www.moesif.com/blog/api-guide/)

**What is an API**
- An API is a set of rules and protocols that allow different software applications to communicate and exchange data with each other smoothly without needing to understand each other's internal workings.
- It acts as a bridge between systems, enabling one application to request data or perform specific operations on another application or server, which then responds accordingly.
- It defines how requests and responses should be structured so that applications can interact in a consistent and reliable manner.
- APIs abstract the internal complexities of the systems, exposing only what is necessary to developers or other software.

**Example of APIs:**
- They are used in fetching weather updates, payment gateways for processing transactions, or social media platforms for integrating with other services.

**Types of APIs:**
- Different types of APIs exist, for e.g., REST, SOAP, RPC (Remote Procedure Call), and `WebSocket` APIs, each with distinct methods for communication and data formatting. 

> See [[Spring Boot WEB#APIs]] for details on REST APIs.

**API consumer:** It is typically a developer building an application using an API from the internet.
**API provider:** It is the organization that offers the APIs for developers to use, such as Google providing the Google Maps API.
# Best Practices For Creating APIs
## Versioning
- APIs should be versioned to allow for improvements and new features without immediately impacting existing clients using an older version.
- This enables current and new versions to run in parallel, giving clients time to migrate when ready.
- A common practice is to include a version segment in the URL, such as `/api/v1/workouts` or `/api/v2/workouts`.
## Name Resources In Plural
- Endpoint names should refer to resources in their plural form (e.g., `/api/v1/workouts` instead of `/api/v1/workout`).
- This makes it clear to consumers that the endpoint represents a collection of resources, like a "box" storing different workouts.
## Accept And Respond With Data In JSON Format
- APIs should primarily accept and respond with data in **JSON (JavaScript Object Notation)** format.
- JSON is a standardized format that can be handled by various programming languages (e.g., JavaScript, Java, Python), making the API widely consumable.
## Respond With Standard HTTP Error Codes
- It is crucial to return appropriate HTTP error codes when something goes wrong, whether due to a faulty request or an internal API error.
- This helps the API consumer or the developer easily identify and debug problems.
- Including a quick, specific error message alongside the error response can further improve the experience, though one should be mindful of not revealing sensitive information. 
- For example, a `400 Bad Request` might indicate missing parameters in the request body.
## Avoid Verbs In Endpoint Names
- Endpoint URLs should not contain verbs (e.g., `/api/v1/getAllWorkouts` or `/api/v1/createWorkout`). 
- The **HTTP verb itself (GET, POST, PATCH, DELETE) already indicates the action** to be performed. 
- URLs should consistently point to a resource (a noun), making the API cleaner, less confusing, and more aligned with the "HTTP verb describes the action, the URL the target" principle (e.g., `GET /api/v1/workouts`).
## Group Associated Resources Together (Logical Nesting)
- When resources are related, it is good practice to group them together through logical nesting in the URL (e.g., `/api/v1/workouts/:workoutId/records`). 
- This approach helps organize associated data, even if it doesn't directly mirror the database structure. 
- While nesting can go deep, a rule of thumb is to **limit it to a maximum of three levels** to maintain manageability. 
- For deeper relationships, it might be better to include a direct URI to the related resource within the data itself (e.g., including `/members/:memberId` in a record object).
## Integrate Filtering, Sorting, And Pagination
- For APIs dealing with potentially large datasets (e.g., thousands of workouts), implementing filtering, sorting, and pagination is essential for performance.
- **Filtering** allows consumers to retrieve specific subsets of data (e.g., `GET /api/v1/workouts?mode=amrap`).
- **Pagination** splits large collections into smaller, manageable "pages" (e.g., 20 items per page), preventing the API from sending excessive data at once.
- **Sorting** allows the API to send data in a predefined order, which is often more efficient than client-side sorting. These parameters are typically added as query parameters to the URL.
## Use Data Caching For Performance Improvements
- Caching is an effective practice for **improving API performance**, especially for frequently requested resources or data that is costly to retrieve from the database. 
- By storing data in a cache (e.g., using `apicache` or Redis), the API can serve responses much faster on subsequent requests, avoiding repetitive database queries. 
- However, it's critical to ensure cached data remains up-to-date and to consider how new requests are handled while the cache is being filled.
## Security Practices
- Using **SSL/TLS** for all communications, which is a standard for internet communication, especially when private data is exchanged.
- Implementing authentication checks to ensure only authenticated users can access protected resources. This can be done via middleware (e.g., in Express).
- Employing a **role system for users** and corresponding **authorization checks** to control which users have privileges to access specific resources or perform certain actions (e.g., only coaches can create/update workouts).
## Document Your APIs Properly
- API documentation is vital because it is often the **first interaction consumers have with the API**, significantly impacting its usability. 
- A well-documented API is easier and faster for developers to understand and use. 
- Tools such as **`OpenAPI` Specification**, `swagger-ui-express`, and `swagger-jsdoc` can streamline the documentation process, allowing developers to define API metadata, endpoints, and data schemas using comments directly in the code, which then generate interactive documentation pages. 
- This not only serves external consumers but also acts as internal documentation for the API developers themselves.
# Types Of APIs
> RESTful APIs which use JSON on the HTTP is by far the most popular approach for creating Web APIs.

There are 3 major aspects upon which APIs are categorized:
1. Design philosophy (e.g., `RESTful` vs `GraphQL`)
2. Communication protocol (e.g., HTTP vs `WebSocket)
3. Encoding (e.g., Human readable such as JSON vs Binary formats like `ProtoBuf`)

> Often, these three different aspects can be mixed together. For example, you can use RESTful API over `WebSockets` but using a Binary Protocol like `MessagePack`.

