## [Understanding React `setState`](https://css-tricks.com/understanding-react-setstate/)
* Workings of `setState()`
  * setState() is the only legitimate way to update state after the initial state setup. Let’s say we have a search component and want to display the search term a user submits.
```Javascript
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
* When working with setState(), these are the major things you should know:
  * Update to a component state should be done using setState()
  * You can pass an object or a function to setState()
  * Pass a function when you can to update state multiple times
  * Do not depend on this.state immediately after calling setState() and make use of the updater function instead.

## [Functional vs Class-Components in React](https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108)
* So why should I use functional components at all?
  * You might ask yourself why you should use functional components at all, if they remove so many nice features. But there are some benefits you get by using functional components in React:
Functional component are much easier to read and test because they are plain JavaScript functions without state or lifecycle-hooks
  * You end up with less code
  * They help you to use best practices. It will get easier to separate container and presentational components because you need to think more about your component’s state if you don’t have access to setState() in your component
  * The React team mentioned that there may be a performance boost for functional component in future React versions