# HTTP and REST

**H**yper**T**ext **T**ransfer **P**rotocol

HTTP is a protocol. Meaning that it is a set of **rules**. In this case it is rules that govern how communications are made between distributed systems. When multiple parties are communicating , they need to know the format that the incoming data will be in. 

If you're decoding Morse code and you see two dots and a dash come over the ticker, and the person on the other end has a different meaning than you do for those two dots and 1 dash, you're out of luck.

HTTP is meant for transferring data between parties, and has a particular format.

1. An HTTP request is made
  - Most requests are of the following type:
    - GET
    - POST
    - PUT
    - DELETE
And these follow the standard suite of CRUD (create, update, delete, read) that convey what the request is trying to do. When you load a web page it sends a GET requst, which is a read, of the data that the server will be sending you.

2. An HTTP response is sent
  - Responses have codes that identify their response:
    - 100's: informational message
    - 200's: OK, good, success
    - 300's: Redirect, we're sending you somewhere else
    - 400's: Failure, you requested the wrong resource
    - 500's: Failure, Server had an error


HTTP is said to be **stateless**. In fact it is not just said to be stateless, it is stateless. This means that the sending and receiving parties don't know about the previous resquests and responses sent between them, even if they are in contact frequently. Read about stateless protocols here: [stateless protocol](https://en.wikipedia.org/wiki/Stateless_protocol)

HTTP is an application-layer protocol. Like any good 7 layer dip, there are 7 protocol layers. Read about them here: [OSI model](https://en.wikipedia.org/wiki/OSI_model)
