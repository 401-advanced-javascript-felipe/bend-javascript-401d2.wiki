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
```Javascript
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

## [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* Unlike browser DOM elements, React elements are plain objects, and are cheap to create. React DOM takes care of updating the DOM to match the React elements.
### Rendering an Element into the DOM
Let’s say there is a <div> somewhere in your HTML file:
```Javascript
<div id="root"></div>
```
* We call this a “root” DOM node because everything inside it will be managed by React DOM.
* React elements are immutable. Once you create an element, you can’t change its children or attributes. An element is like a single frame in a movie: it represents the UI at a certain point in time.

