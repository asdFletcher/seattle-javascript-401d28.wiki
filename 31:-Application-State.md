# 31 application state

Redux revolutionizes React functionality.

The main problem that it solves is the messieness of storing state and keeping track of which components have access to which proprties of state.

It converts the entire thing into event-listener style functionality, similar to what we learned with messaging queue servers in the first half o 401.

There are a few key players in the Redux world:

`Reducers`

`Actions`

`Components`

`Store`

The `store` holds the `state`. The `store` and thus `state` can be accessed by any low level component (provided we've given it access).

How though?

When a component subscribes to state, it is done via the magical `connect` component imported from `react-redux`:

```js
import { connect } from 'react-redux';
```

This component can take the state from the "global" store and essentially import it in to the props of that component as follows:


```js
import { connect } from 'react-redux';

const mapStateToProps = state => ({
  interesting: state.data,
});

const MyComponent = (props) = <h1>props.interesting</h1>;

export default connect(mapStateToProps)(MyComponent);

```

Note that the exported component essentially joins together the definition of `MyComponent` and `connect`. This is because we're always exporting instances of the components that we define, and the definition above, which is seemingly totally separate from the definition of `mapStateToProps` can be joined on export.

`connect` is a built-in redux function that is purpose built. The first argument that it accepts is the `mapStateToProps` function. It actually accepts 2 arguments, the second being `mapDispatchToProps` , which is how the components get access to `actions`, which are essentially events fired off to change `state`.

Similar to `mapStateToProps` we `mapDispatchToProps` as follows:

```js
import { connect } from 'react-redux';
import * as actions from '../../actions-definition.js';

const mapStateToProps = state => ({
  interesting: state.data,
});

const mapDispatchToProps = (dispatch) => ({
  handleButton: () => dispatch(actions.dostuff()),
});

const MyComponent = (props) = {
  return (
    <h1>props.interesting</h1>
    <Button onClick={() => {this.props.handleButton()}}>Do Something!</Button>
  );

export default connect(
  mapStateToProps,
  mapDispatchToProps,
)(MyComponent);

```

Note that we are now exporting `connect` with 2 arguments passed in. Note that we now have a button that when clicked calls the `handleButton` callback, a simple funciton that could take parameters but here, doesn't. The callback function handleButton is linked to `redux` functionality called `dispatch` which fires off an `action`.

The `dispatch` is used on this line:
```js
  handleButton: () => dispatch(actions.dostuff()),
```

This action has to be imported separately, along with all other actions. The:

```js
import * as actions from '../../actions-definition.js';
```
Is standard, and means import all exports from the actions definition file. We don't know how many there are, and we want them all. In the above example, this gives us access to the function `doStuff()`, which is attached to the `actions` object. When we `import * as ...` it attaches all the exports from that file into an object, so we need to call:

```js
actions.dostuff()
```
This is a function call, but is defined within an anonymous function alredy, so it will not run on compile. 

The `actions` that are `dispatched` to update `state` are heard by the `reducer`. The `reducer` is the most important part of `redux`. 

The `reducer` is essentially a global event listener that decides how to process events. It normally is a giant switch statement with the cases being strings that are the names of events decided on by the architects of the app. It has 2 required arguments, the `state` and the `action`, and it always returns the new `state`.

... to be continued ...

Further reading:
https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6
https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9
https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1
