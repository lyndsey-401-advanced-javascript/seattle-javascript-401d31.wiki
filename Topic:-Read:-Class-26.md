Read
react hello world
introducing JSX
rendering elements

function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

this is valid React because it accepts a single prop (property), object argument with data and returns a React element

The building blocks of react apps are components and elements. React is a JavaScript library.

Elements are the smallest building blocks. Components are 'made of' elements. 

A "Root” DOM node means everything inside it will be managed by React DOM.

Applications built with just React usually have a single root DOM node. If you are integrating React into an existing app, you may have as many isolated root DOM nodes as you like.


