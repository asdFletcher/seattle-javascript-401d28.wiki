# 36 Context and Hooks

In the beginning, props were passed down component to component.

Then there was `Redux` which added global state.

Then there was context which also provided global state.

In `Redux` there is the concept of a Provider:

```js
import { Provider } from 'react-redux'

render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
)
```

With context, there is also the concept of a provider:

```js
// a provider is created, note: NO redux required
const ThemeContext = React.createContext('light');

class App extends React.Component {
  render() {
    return (
      // the app is wrapped in the provider, just like Redux
      // here we're over-writing the default "light" with "dark"
      <ThemeContext.Provider value="dark">
        <Toolbar />
      </ThemeContext.Provider>
    );
  }
}

function Toolbar(props) {
  return (
    // Note: context is not explicitly passed to the button
    <ThemedButton />
  );
}

class ThemedButton extends React.Component {
  // this line is necessary to read in the context
  static contextType = ThemeContext;
  render() {
    // Here the button is grabbing the context.
    // Since we over-wrote the value, the theme is "dark".
    return <Button theme={this.context} />;
  }
}
```

Be warned: using context makes components more difficult to re-use.

As an alternative, consider using component composition.

But, having context globally is super nice.

To create a provider:

```js
// creates a context object
const MyContext = React.createContext(defaultValue);
```

From the docs (https://reactjs.org/docs/context.html):
> When React renders a component that subscribes to this Context object it will read the current context value from the closest matching Provider above it in the tree.

The `context object` has something called a `Provider` React component.

The `Provider` component accepts a prop called `value` that is passed down to all children in the tree.

This is extremely similar to `Redux`:
Using `Redux`:
```js
import { Provider } from 'react-redux'

render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
)
```

Using `Context`:
```js
render() {
  // The entire state is passed to the provider
  return (
    <ThemeContext.Provider value={this.state}>
      <Content />
    </ThemeContext.Provider>
  );
}
```

Some cool things to note: if a `component` is a `subscriber` to a `Provider`, and that `Provider's` `value` prop changes, it will re-render. Basically we want to pass down the pertinent state.


### React Hooks

Here's an example of using hooks in a counter app:

```js
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

Note the line:
```js
const [count, setCount] = useState(0);
```
useState provides a pair:
  - the current state of the variable
  - a function to set the new state of the variable

Note that the parameter passed into useState is 0, which is the initial value for count.

Notably, state does NOT have to be an object!

Note: hooks DO NOT WORK in class components, ONLY functional components!

