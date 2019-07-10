## [Redux - Async Actions](https://redux.js.org/advanced/async-actions)

## [Asynchronous Redux Actions Using Redux Thunk](https://alligator.io/redux/redux-thunk/) 
* Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { createStore, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';
import thunk from 'redux-thunk';

import rootReducer from './reducers';
import App from './App';

// use applyMiddleware to add the thunk middleware to the store
const store = createStore(rootReducer, applyMiddleware(thunk));

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

## [React Suspense: Async Rendering in React](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/)
