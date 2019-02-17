# Socket.io

Socket.io is possible to use with React to enable event-style actions and behavior on the front-end.
# Server-side code:

Add the `socket.io` dependency

```
npm i socket.io
```

Import it into your app:
```js
const io = require('socket.io')();
```

When a client connects, we can do things using a callback function:

```js
io.on('connection', (client) => {
  // here you can start emitting events to the client 
});
```
Things in the callback are specific to that client's socket.

To start the server:
```js
io.listen(8000);
```

This should all be familiar.

# Client side code:

Just like on the backend we use socket.io-client

```
npm i socket.io-client
```

To create the socket do something like the following:

```js
import io from 'socket.io-client';
const socket = io('http://localhost:8000');
```

Alternatively we can do:
```js
const socket = io.connect(url);
```

`io([url][, options])`

Here, `io`: 
>Creates a new Manager for the given URL

We can now use this client socket to emit events:

```js
socket.emit('eventName', someData);
```

Or handle incoming events:
```js
socket.on("incoming", payload => this.handleIncomingMessage(payload))
```









