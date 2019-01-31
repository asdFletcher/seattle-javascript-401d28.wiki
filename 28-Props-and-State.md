# props and state React

Does all the state belong in a single top level component?

Nope. Often, sub components have their own state.

`setState()` is an included function in `React` components that is used to set the state!

Example:
```js
import React, { Component } from 'react'

class Search extends Component {
  constructor(props) {
    super(props)

    state = {
      searchTerm: ''
    }
  }
}
```

Example useage of `setState()`:
```js
setState({ searchTerm: event.target.value })
```

setState takes a parameter, which is an object, and in that object is a key value pair. The key `searchTerm` matches the `state.searchTerm` and so that key is assigned the value of, in this case, `event.target.value`.

This is the first step in the process of what is called in `React` **`reconciliation`**. This is the process by which the DOM is updated.

`setState()` does a few things:
- updates the new state
- `React` creates a new tree of `React` elements
- the new tree is compared to the old tree
- only the changes are rendered

`reconciliation` is where `react` detects the changes in the DOM tree

It is called the `diffing` algorithm (which compares the two trees of `React` elements)

From (https://css-tricks.com/understanding-react-setstate/)

> `setState()` should be treated asynchronously — in other words, do not always expect that the state has changed after calling setState().

Wise words!

So, a callback functio ncan be used:
```js
changeCount = () => {
  this.setState((prevState) => {
    return { count: prevState.count - 1}
  })
}
```
Successive calls to changeCount will then behave synchronously.

This is called an `updater` function.

More reading:
https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108
https://reactjs.org/docs/handling-events.html
https://reactjs.org/docs/forms.html
https://reactjs.org/docs/reconciliation.html

