# Component based UI

The most basic `React` element:
```js
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

It looks like HTML, but in reality , it is `JSX`.

`JSX` is a syntax sxtension to `JavaScript`, it was released alongside `React` and is ultimately what makes `React` useable.


To put variables in JSX:

```js
const name = 'Josh Perez';
const element = <h1>Hello, {name}</h1>;
```

We can also put function calls in JSX:

```js
  <h1>
    Hello, {formatName(user)}!
  </h1>
```

In `React`, there is by convention an element with an id of `root` somewhere on the DOM. This is where all the react components are rendered to, often as a single combined app.

To do this, the magical line is:

```js
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
```

Where element could be an entire web page with multiple sub components, also built with `React`.

Ultimately, the beauty of `React` is that when there is a change to the DOM , it only updates the things that changed. This seems obvious from an efficiency standpoint, but is a big leap forward in terms of using resources wisely.
