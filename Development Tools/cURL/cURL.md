**Resources:** 
- Official [curl website](https://curl.se/).
- [everything-curl](https://github.com/curl/everything-curl?tab=readme-ov-file) repository.

`cURL`:
- Command line tool and library for transferring data with URLs.
- It stands for client URL, which is a development tool used to transfer data to and from the server.
- `cURL` lets you talk to a server by specifying its location (URL) and the data you want to send.
- It is ideal for testing communication from almost any device, because it supports various protocols and runs on all platforms.

**Fetching data from a URL:**
```shell
curl http://example.com
```
- It is one of the most basic curl command which is used to retrieve data.
- The above code will return the HTML source for `example.com`.

> `cURL` is also the name of the [software project](https://curl.se/), which encompasses both the `curl` command-line tool and the `libcurl` development library.
# Why Use curl
- It is highly portable. It is compatible with almost every operating system and connected device.
- It is useful for testing endpoints, to check if they are working.
- It can be verbose, providing details of exactly what has been sent/received, which is helpful for debugging.
- It has good error logging.
- It can be rate limited.
# curl Command Options
- `-I` returns only the HTTP headers.
**Example:**
```shell
curl --request GET "example-url.com" -I
```
****
- `-v` is the verbose option.
This verbose command will show you everything that happens when you run the curl command, from connection to the headers and any data returned.

**Example:**
```shell
curl --request GET "example-url.com" -v
```
****
- `-o` stores the output in a file.

**Example:**
```shell
curl --request GET "example-url.com" --output "path/to/file.txt"
```
- The above command will create a new file if it doesn't exist already. Otherwise, the contents will be overwritten.
- If the extension `.txt` is not provided, a simple file with no extension will be created.

> We can also combine curl commands with other CLI commands using a technique called pipelining (`|`).

