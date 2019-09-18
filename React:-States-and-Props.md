# setState()

* The only legitimate way to update state after the initial state setup. Let’s say we have a search component and want to display the search term a user submits.

**EXAMPLE**

`** import React, { Component } from 'react'`

`class Search extends Component {`
  `constructor(props) {`
    `super(props)`

    `state = {`
      `searchTerm: ''`
    `}`
  `}`
`}**`

An empty string has been passed as a value and to update the state of **serarchTerm** we need to call **setState()**.

`**setState({ searchTerm: event.target.value })**`

In this example we pass the object to setState(). The object contains te part of the state we want to update which, in this example, is the value of searchTerm. React takes the value and then mervges it in the object that needs it.  It's like the Search component asks what it should use for the value of searchTerm and setState() reponds with an answer.

![](https://res.cloudinary.com/css-tricks/image/upload/c_scale,w_645,f_auto,q_auto/v1523920575/image_preview-1_hfr3p1.jpg)