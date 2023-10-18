


## Organize the API design around resources
A resource is any object, data, or service that can be accessed by the client. A resource has an identifier, which is a URI that uniquely identifies that resource.
[For example, the URI for a particular customer order might be: `https://example.com/orders/1`](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design) [1](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design).


-------------------------------------------------------------------------------
## Use Nouns instead of verbs in the link and let the HTTP methods define the action 

- wrong example
### `https://www.domain.com/posts/get-posts`
### `https://www.domain.com/posts/:categoryId`


- correct example 
### `https://www.domain.com/posts`



-------------------------------------------------------------------------------
## HTTP Methods  

Here is a summary of HTTP request methods and their usage:

|**Method**|**Usage**|
|---|---|
|GET|Requests a representation of the specified resource. Should only retrieve data.|
|HEAD|Asks for a response identical to a GET request, but without the response body.|
|POST|Submits an entity to the specified resource, often causing a change in state or side effects on the server.|
|PUT|Replaces all current representations of the target resource with the request payload.|
|DELETE|Deletes the specified resource.|
|CONNECT|Establishes a tunnel to the server identified by the target resource.|
|OPTIONS|Describes the communication options for the target resource.|
|TRACE|Performs a message loop-back test along the path to the target resource.|
|PATCH|Applies partial modifications to a resource.|



-------------------------------------------------------------------------------
## Status Codes

Use HTTP status codes consistently throughout the API to indicate the success or failure of requests. [For example, use 200 for successful requests, 400 for bad requests, and 500 for server errors](https://microsoft.github.io/code-with-engineering-playbook/design/design-patterns/rest-api-design-guidance/) [1](https://microsoft.github.io/code-with-engineering-playbook/design/design-patterns/rest-api-design-guidance/).


Table of HTTP status codes in markdown format:

|**Status Code**|**Message**|
|---|---|
|200|OK|
|201|Created|
|202|Accepted|
|203|Non-Authoritative Information|
|204|No Content|
|205|Reset Content|
|206|Partial Content|
|300|Multiple Choices|
|301|Moved Permanently|
|302|Found|
|303|See Other (since HTTP/1.1)|
|305|Use Proxy (since HTTP/1.1)|
|307|Temporary Redirect (since HTTP/1.1)|
|400|Bad Request|
|401|Unauthorized (RFC 7235)|
|402|Payment Required|
|403|Forbidden|
|404|Not Found|
|405|Method Not Allowed|
|406|Not Acceptable|
|407|Proxy Authentication Required (RFC 7235)|
|408|Request Timeout|
|409|Conflict|
|410|Gone|
|411|Length Required|
|412|Precondition Failed (RFC7232)|
|413|Payload Too Large (RFC7231)|
|414|URI Too Long (RFC7231)|
|415|Unsupported Media Type|
|416| Range Not Satisfiable||
|417| Expectation Failed||
|418| I’m a teapot (RFC2324)||
|421| Misdirected Request||
|429| Too Many Requests (RFC6585)||
|431| Request Header Fields Too Large (RFC6585)||
|451| Unavailable For Legal Reasons||
|500| Internal Server Error||
|501| Not Implemented||
|502| Bad Gateway||
|503| Service Unavailable||
|504| Gateway Timeout||
|505| HTTP Version Not Supported||
|507| Insufficient Storage (WebDAV)||
|508| Loop Detected (WebDAV)||
|510| Not Extended (RFC2774)||
|511| Network Authentication Required (RFC6585)||


-------------------------------------------------------------------------------


-------------------------------------------------------------------------------
## Name collections with plural nouns
Use plural nouns when naming collections. [For example, use `/orders` instead of `/order`](https://www.freecodecamp.org/news/rest-api-design-best-practices-build-a-rest-api/) [3](https://www.freecodecamp.org/news/rest-api-design-best-practices-build-a-rest-api/).

-------------------------------------------------------------------------------
## Nest resources for hierarchical objects
Use nested resources for hierarchical objects.
[For example, use `/orders/1/items/2` to get the second item in order 1](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/) [2](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/).
## `/chatgroups/:chatgroupId/users/:userId`


-------------------------------------------------------------------------------
## Allow filtering, sorting, and pagination
Allow clients to filter, sort, and paginate results. [This can improve performance and reduce the amount of data returned by the API](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/) [2](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/)[4](https://medium.com/bytebytego-system-design-alliance/best-practice-and-cheat-sheet-for-rest-api-design-6a6e12dfa89f).
## `?pageNum= &pageFields= & sort & filter`

-------------------------------------------------------------------------------
## Maintain security best practices 

- Sanitize each and every input coming through post requests .

- Validate each and every input to the server from the client .

- keep in mind best security practice such as hashing and encrypting sensitive info 

- Using an environment variable file for all secrets


-------------------------------------------------------------------------------
## Use consistent naming conventions
Use consistent naming conventions for resources, endpoints, and HTTP methods. This makes it easier 


-------------------------------------------------------------------------------
## Provide Clear documentation 
Provide clear documentation For each part taken 



-------------------------------------------------------------------------------

## For each endpoint there is a request and response DTO 


