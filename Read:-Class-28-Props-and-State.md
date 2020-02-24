## Understanding React `setState`
* `setState()` is the only legitimate way to update state after the initial state setup
1. passing an object will update its contained fields in the state
1. passing a function, you have access to previousState
use this when updating state using its previous value
*When the function triggers, React re-renders the DOM automatically
only the components that use the updated state!

## Functional vs ClassComponents in React
* The simplest way to define a component is via a function
* Both versions are equivalent and give the same output

### Functional Components

* plain JavaScript function which accepts `props` as an argument and returns a React element
* stateless; cannot use `setState()`
* easier to read and test
* possible performance boost

### Class Components

* extend from `React.Component` and create a `render()` function which returns a React element
* built for use with state and component lifecycle

## Handling React Element Events

* React events are named using `camelCase` rather than `lowercase`
* With JSX, event handlers are passed functions instead of strings
* Event handlers must call `preventDefault()` to prevent default behavior
* A common pattern is for an event handler to be a method of its Component class
* Use arrow functions for event handlers to ensure correct binding of and access to this

> Note: this syntax causes a callback to be created for each render, potentially affecting performance


## Forms

### Controlled Components

* In HTML, form elements such as `<input>`, `<textarea>`, and `<select>` typically maintain their own state and update it based on user input
* In React, mutable state is typically kept in the `state` property of components, updated with `setState()`
* By making the React state the "single source of truth," the component controls form updates

### Changes in React

* `<textarea>` uses a `value` attribute to define its text (instead of a child text node)
* `<select>` updates via a `value` attribute in the root tag