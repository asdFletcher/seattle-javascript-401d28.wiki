# REST servers

From stack overflow:
***REST*** stands for **Re**presentational **S**tate **T**ransfer It relies on a stateless, client-server, cacheable communications protocol -- and in virtually all cases, the HTTP protocol is used. REST is an architecture style for designing networked applications.

From wikipedia:
RESTful web services allow the requesting systems to access and manipulate textual representations of web resources by using a uniform and predefined set of stateless operations.

When HTTP is used, as is most common, the operations available are GET, POST, PUT, DELETE, and other predefined CRUD HTTP methods.

By using a stateless protocol and standard operations, RESTful systems aim for fast performance, reliability, and the ability to grow, by re-using components that can be managed and updated without affecting the system as a whole, even while it is running.

---

So, a REST api is one that has a defined set of operations, a given URL, and a description of the data that will be sent back when an HTTP request is sent. 

As an example api URL:
```
https://api.example.com/resources/
```
The type of request, along with the request parameters and the request body can describe the set of operations that the user wants to do, and if the server allows it, it'll happen! Pretty straightforward, but powerful.

In 401 we're building REST servers that respond to given requests in a particular way that we define based on the desired behavior. In the past, we've been the users of such APIs to access data from other sources.
