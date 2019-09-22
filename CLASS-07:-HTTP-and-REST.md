# **HTTP QUICK GUIDE**
* **Hypertext Transfer Protocol (HTTP)** - Allows for communication between a variety of hosts and clients, and supports a mixture of network configurations making it a _stateless protocol_.
* **Uniform Resource Locators (URLs)** - A reference to a web resource that specifies its location on a computer network and a mechanism for retrieving it.
### **HTTP Verbs:**
* **GET:** fetch an existing resource
* **POST:** create a new resource
* **PUT:** update an existing resource.
* **DELETE:** delete an existing resource.
* **HEAD:** used to retrieve the server headers for a particular resource, generally to check if the resource has changed, via timestamps
* **TRACE:** used to retrieve the hops that a request takes to round trip from the server
* **OPTIONS:** used to retrieve the server capabilities. On the client-side, it can be used to modify the request based on what the server can support.
### **Status Codes:**
1. **1xx (Informational Messages)** - continue sending the remainder of the request, or ignore if it has already sent it
2. **2xx (Successful)** - the request was successfully processed
   * 202 Accepted: the request was accepted but may not include the resource in the response
   * 204 No Content: there is no message body in the response
   * 205 Reset Content: reset the document view
   * 206 Partial Content: the response only contains partial content
3. **3xx (Redirection)** - additional action required
   * 301 Moved Permanently: the resource is now located at a new URL
   * 303 See Other: the resource is temporarily located at a new URL
   * 304 Not Modified: the resource has not changed and the client should use its cached copy
4. **4xx (Client Error)** - used when the server thinks that the client is at fault
   * 400 Bad Request: the request was malformed
   * 401 Unauthorized: request requires authentication
   * 403 Forbidden: server has denied access to the resource
   * 404 Not Found: the resource is invalid and does not exist on the server
   * 405 Method Not Allowed: invalid HTTP verb used in the request line
   * 409 Conflict: cannot complete request, the client is trying to modify a resource that is newer than the client's timestamp
4. **5xx (Server Error)** - used to indicate a server failure while processing the request
   * 500 Internal Server Error
   * 501 Not Implemented: the server does not yet support the requested functionality
   * 503 Service Unavailable: internal system on the server has failed or the server is overloaded