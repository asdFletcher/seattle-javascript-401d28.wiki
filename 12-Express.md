# Express

## express is a fast, unopinionated, minimalist web framework for Node.js

#### From wikipedia: 
>It has been called the de facto standard server framework for >Node.js.
>
>The original author, TJ Holowaychuk, described it as a >Sinatra-inspired server, meaning that it is relatively minimal >with many features available as plugins.

---

Express is supremely useful and hides a lot of hte nitty gritty work of connecting routes and directing requests made to a server (the server that you're making and have to manage).

--- 

Here's some basic code that shows how easily a route can be implemented using express.
```js
// server.js

// get an instance of router
var router = express.Router();

router.get('/', function(req, res) {
    res.send('im the home page!');  
});

// apply the routes to our application
app.use('/', router);
```

---

The get route to the home page '/' is done with 3 lines, and the route is made through a single router instantiation (there can be multiple) and implemented into the server request flow. This makes for easy modularization as well.

More reading here:
[express info](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)
[experss wikipedia](https://en.wikipedia.org/wiki/Express.js)
[express middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)