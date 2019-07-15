## [https://reactjs.org/docs/hooks-overview.html](https://reactjs.org/docs/hooks-overview.html)
> Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.

### But what is a Hook?
* Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes. 

### ✌️ Rules of Hooks
Hooks are JavaScript functions, but they impose two additional rules:
* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions. (There is just one other valid place to call Hooks — your own custom Hooks. We’ll learn about them in a moment.)

## [Using the Effect Hook](https://reactjs.org/docs/hooks-effect.html)

The Effect Hook lets you perform side effects in function components:
```Js
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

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