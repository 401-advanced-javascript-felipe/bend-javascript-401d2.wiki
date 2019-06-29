## [React Hello World](https://reactjs.org/docs/hello-world.html)

The smallest React example looks like this:

```Javascript
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

## [Introducing JSX](https://reactjs.org/docs/introducing-jsx.html)
* It is called JSX, and it is a syntax extension to JavaScript.
```React
const element = <h1>Hello, world!</h1>;
```
* Why JSX?
  * React embraces the fact that rendering logic is inherently coupled with other UI logic: how events are handled, how the state changes over time, and how the data is prepared for display.
```Javascript
const name = 'Josh Perez';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);
```