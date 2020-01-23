# [HTTP](https://tools.ietf.org/html/rfc7231)

The HyperText Transfer Protocol (HTTP) is a stateless request-response application layer protocol. Applications built using HTTP subscribe to the client-server computing model. Clients are hosts that make requests to that service. HTTP is often associated with serving `.html` files but is also used to transfer images, videos, `.json`, `.xml`, binary executables, and much more.

## HTTP Requests
the first line of the request contains the `METHOD`, `URL`, and `HTTP VERSION`. The following lines are the request `HEADERS`.

| HTTP Method| Function|
| --- | --- |
| GET | Retrieve a resource |
| POST | Create a resource |
| PUT | Update a resource |
| DELETE | Delete a resource |
| HEAD | Like GET but headers only |
| CONNECT | Create TCP/IP tunnel |
| OPTIONS | Returns supported methods for a URL |
| TRACE | Echos retrieved request |
| PATCH | Partial modification of resource |

***Example HTTP Request***:
```
POST /api/note HTTP/1.1
Host: api.example.com
Origin: www.example.com
Authorization: Bearer bHVsIHRoaXMgaXMgYSBmYWtlIHNlY3JldCB0b2tlbg==
Accept: application/json
Content-Type: application/json; charset=UTF-8
Content-Length: 58

{"title":"kata","content":"get 100 points on hacker rank"}
```

## HTTP Response
The first line of the response contains the `HTTP VERSION`, `STATUS CODE`, and `STATUS MESSAGE`. The following lines are the request headers and are formatted exactly the same way as the request headers. 

***Example HTTP Response***:
```
HTTP/1.1 200 OK
Date: Tue, 22 Aug 2017 06:34:16 GMT
Content-Type: application/json; charset=UTF-8
Content-Encoding: UTF-8
Content-Length: 82
Last-Modified: Mon, 21 Aug 2017 12:10:38 GMT
Server: Apache/1.3.3.7 (Unix) (Red-Hat/Linux)
ETag: "3f80f-1b6-3e1cb03b"
Connection: close

{"id":"1234123412341324","title":"kata","content":"get 100 points on hacker rank"}
```

## REST

REST is acronym for REpresentational State Transfer. In layman’s terms, is a means by which we can reference, manipulate, and transfer state.

A *“RESTful Endpoint”* is a URI that identifies the resource. When addressed with a proper method, you are able to effect state. In normal terms, this means “Performing CRUD operations over HTTP”.

RESTful Endpoint: `http://api.server.com/api/v1/people`

* `http://` - Protocol/Scheme
* `api.server.com` - Domain or Server
* `/api/v1` - API Endpoint
* `/people` - The resource (This identifies a collection: all people)
* `/people/12345` - A more specific resource: The person with id 12345

| REST Method| CRUD Operation | Function |
| --- | --- | --- |
| GET | READ | Retrieve 1 or More Records |
| POST | Create | Create a new record |
| PUT | UPDATE | Update a record through replacement (Put it back) |
| PATCH| UPDATE | Update a record (just the parts that changed) |
| DELETE | Delete | Remove a record |

Generally speaking, RESTful endpoints deliver data in JSON format. The best practice is to supply a header with metadata and a collection of results
```
{
  "count": 126,
  "rpp": 10,
  "page": 1,
  "next": "http://api.server.com/api/v1/people?page=2",
  "previous":null,
  "results": [
    {},
    {},
    ...
  ]
}
```