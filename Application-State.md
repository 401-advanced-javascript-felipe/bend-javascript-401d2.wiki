## [Understanding Redux: The World’s Easiest Guide to Beginning Redux](https://www.freecodecamp.org/news/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6/)

* The Redux principle #1. Have a single source of truth: The state of your whole application is stored in an object tree within a single Redux store.
  * ONE application STATE OBJECT managed by ONE STORE 
* The Redux principle #2. The only way to change the state is to emit an action, an object describing what happened.
* The Redux principle #3. To specify how the state tree is transformed by actions, you write pure reducers.

Here’s what the code to create a Redux store looks like:
```Js
import { createStore } from "redux"; //an import from the redux library
const store = createStore();  // an incomplete solution - for now.
```