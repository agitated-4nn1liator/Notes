[Source Course](https://www.youtube.com/watch?v=VywxIQ2ZXw4)

- Postman is a tool that allows us to easily work with APIs.
- It is used to build the HTTP requests that we send to the server running the API.
- Work in postman is organized in workspaces.

**Using an API:**
- To use an API, you need to read the API documentation.
# Postman Collections And Variables
- All requests in Postman need to be added to a collection.
- A typica use case is to have different collections for different APIs.
- We can create collection variables in Postman that contains information valid in that collection only.
- We can also define global variables applicable to all collections in Postman.
- In the variables tab, we have 2 options: Initial value - the value that is shared with others, and Current value - the value that Postman uses locally on the machine.
- We can access the values within the variables by using `{{variableName}}`.

>You can use a special type of Postman variable to generate random data.
>For example, `{{$randomFullName}}`
>Postman provides various such random variables. (See [dynamic variables in Postman](https://learning.postman.com/docs/tests-and-scripts/write-scripts/variables-list/))
# Query Parameters in Postman
- JSON is the most popular format that APIs use to send data.
- Query parameters start after the `?` in the URL.
    - example : `{{baseUrl}}/books?type=fiction`
- The format is `key=value`
- Multiple query parameters are delimited in the URL with an `&`.
    - example: `foo=1&bar=2`
- Depending on the API, some query parameters can be optional or mandatory.
- A response status 400 indicates an issue with the request data.
- You can enable and disable parameters by clicking the checkbox associated with each key-value pair.
# Path Variables In Postman
- `:bookId` is a path variable in the URL.
	- example, `{{baseUrl}}/orders/:bookId`
- `:bookId` is just a placeholder and does not get sent, it is replaced with the value of the variable.
- You can use path variables in combination with query parameters (if the API accepts this).
# Testing And Automation With Postman
- We can write custom test scripts in the Scripts tab of the HTTP requests.
- These scripts are written in JavaScript and test use the `pm.test()` function.
- Tests are executed ONLY after the response has arrived from the API.
## `Chai.js`
- Postman uses an assertion library called `Chai.js`.
- It is a popular assertion library (libraries used for testing) for JavaScript used in testing to verify that code behaves as expected.
- It is compatible with various JavaScript testing frameworks, including Mocha and Jasmine, and can be used in both `Node.js` environments and web browsers.
## Examples
- To check if the response has a specific status code, we can use:
```js
// Verify the status code is 200
pm.test("Status code is OK", function () {
    pm.expect(pm.response.code).to.equal(200);
});
```
- To check if the response body has some property set to a particular vale, we can use:
```js
// Verify the response body has property(status) set to value(OK)

pm.test("Response status is OK", function () {
    const response = pm.response.json();
    console.log(response['status'])
    pm.expect(response.status).to.equal("OK");
});
```
