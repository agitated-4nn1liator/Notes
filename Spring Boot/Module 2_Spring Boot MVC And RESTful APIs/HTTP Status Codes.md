- They are standardized 3 digit codes returned by servers to indicate the result of the client's HTTP requests.
- They are grouped into 5 main categories based on their first digit.

| **Category** | **Range** | **Represents**    | **Description**                                              |
| ------------ | --------- | ----------------- | ------------------------------------------------------------ |
| 1xx          | 100 - 199 | **Informational** | Request received, continuing process.                        |
| 2xx          | 200 - 299 | **Successful**    | The request was successfully received, understood, accepted. |
| 3xx          | 300 - 399 | **Redirection**   | Further action needs to be taken by the client.              |
| 4xx          | 400 - 499 | **Client Error**  | The request contains bad syntax or can not be fulfilled.     |
| 5xx          | 500 - 599 | **Server Error**  | The server failed to fulfill a valid request.                |
# Common HTTP Status Codes
**1xx - Informational**

| **Code** | **Represents**          | **Description**                                                      |
| -------- | ----------------------- | -------------------------------------------------------------------- |
| **100**  | **Continue**            | Server received headers, client should proceed to send the body.     |
| **101**  | **Switching Protocols** | Protocol change requested by the client is being processed.          |
| **103**  | **Early Hints**         | Used to pre-load resources while the server is preparing a response. |
**2xx - Successful**

| **Code** | **Represents** | `HttpStatus`            | **Description**                              |
| -------- | -------------- | ----------------------- | -------------------------------------------- |
| **200**  | **OK**         | `HttpStatus.OK`         | Request succeeded.                           |
| **201**  | **Created**    | `HttpStatus.CREATED`    | Resource created as a result of the request. |
| **202**  | **Accepted**   |                         | Request accepted but not yet processed.      |
| **204**  | **No Content** | `HttpStatus.NO_CONTENT` | Request succeeded, no content to return.     |
**3xx - Redirection**

| **Code** | **Represents**         | **Description**                                                       |
| -------- | ---------------------- | --------------------------------------------------------------------- |
| **301**  | **Moved Permanently**  | Resource has been moved to a new URL.                                 |
| **302**  | **Found**              | Resource temporarily located at a different URL.                      |
| **304**  | **Not Modified**       | Resource not modified since last request.                             |
| **307**  | **Temporary Redirect** | Resource temporarily moved, use original method for the next request. |
**4xx - Client Error**

| **Code** | **Represents**           | `HttpStatus`              | **Description**                                      |
| -------- | ------------------------ | ------------------------- | ---------------------------------------------------- |
| **400**  | **Bad Request**          | `HttpStatus.BAD_REQUEST`  | Malformed request syntax.                            |
| **401**  | **Unauthorized**         | `HttpStatus.UNAUTHORIZED` | Authentication required.                             |
| **403**  | **Forbidden**            | `HttpStatus.FORBIDDEN`    | Server refuses to fulfill the request.               |
| **404**  | **Not Found**            | `HttpStatus.NOT_FOUND`    | Resource not found.                                  |
| **409**  | **Conflict**             | `HttpStatus.CONFLICT`     | Request conflicts with the current server state.     |
| **422**  | **Unprocessable Entity** |                           | Server understands the request but can't process it. |

**5xx - Server Error**

| **Code** | **Represents**            | `HttpStatus`                       | **Description**                                   |
| -------- | ------------------------- | ---------------------------------- | ------------------------------------------------- |
| **500**  | **Internal Server Error** | `HttpStatus.INTERNAL_SERVER_ERROR` | Generic server error.                             |
| **501**  | **Not Implemented**       |                                    | Server does not support the request method.       |
| **502**  | **Bad Gateway**           |                                    | Invalid response from the upstream server.        |
| **503**  | **Service Unavailable**   | `HttpStatus.SERVICE_UNAVAILABLE`   | Server is currently unable to handle the request. |
| **504**  | **Gateway Timeout**       |                                    | Upstream server failed to send a request in time. |
