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
![](https://res.cloudinary.com/css-tricks/image/upload/c_scale,w_645,f_auto,q_auto/v1523920575/image_preview-1_hfr3p1.jpg)

