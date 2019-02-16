# Remote APIs

The middleware Thunk can be used for handling asynchronous operations

```js
import thunk from 'redux-thunk';
```


If there are asynchronous things happening when your action is dispatched, it'll have to go to a place that can essentially await the completion of that operation and then dispatch another action that is handled by the reducer.

This is a common wayof handling asyncronous operations that happen between an action and a reducer.

In the component, we dispatch actions as usual. The asyncronous logic goes int he actions file.


```js
import {
  ADD_TODO_SUCCESS,
  ADD_TODO_FAILURE,
} from './types';

import superagent from 'superagent';

export const addTodo = ({ title, userId }) => {
  return dispatch => {
    superagent
      .get(`https://api/v1/get-my-data})
      .then(res => {
        dispatch(addTodoSuccess(res.data));
      })
  };
};

const addTodoSuccess = todo => ({
  type: ADD_TODO_SUCCESS,
  payload: {
    ...todo
  }
});

```

Here the exported action `addTodo` returns a function rather than a regular action object. This function , on successful API call, calls another action `addToDoSuccess` which returns a regular action object. The Reducer will have listeners for Success, failure, etc to handle the various cases.

It is sometimes not clear where in the process we should put our async logic. Putting it in the actions file seems a little odd to me, but that's where people seem to put it. Maybe eventually we'll see more formalized patters arise around this subject.

