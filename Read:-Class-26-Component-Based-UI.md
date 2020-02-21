## Smallest React Example
```
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```
## JSX
```
const element = <h1>Hello, world!</h1>;
```

Describes the UI with the full power of JavaScript

* Produces React "elements"
* Separates concerns rather than separating by technologies
* JSX tags may contain children
* React DOM escapes any values embedded in JSX before rendering
***This helps prevent XSS (cross-site-scripting) attacks***<br>
Evaluate JavaScript expressions by wrapping them in curly braces:
```
let element = <h1>Hello, {name}</h1>;

element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);
```

## Rendering Elements
* React elements are plain objects, and are cheap to create
* Elements are what components are made of
* React elements are immutable
* React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.<br>

Generally, there is a single "root" DOM node in the HTML:
```
<div id="root"></div>
```

To render a React element into a root DOM node, pass both to ReactDOM.render():
```
const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
```