# The Component Lifecycle

## Mounting
1. constructor - initialize component state
1. getDerivedStateFromProps - (limited use)
1. render - "mount" JSX to the DOM
1. componentDidMount - asynchronous calls and DOM manipulation

## Updating
1. getDerivedStateFromProps - (limited use)
1. shouldComponentUpdate - determine if component should re-render
1. getSnapshotBeforeUpdate - (limited use)
1. componentDidUpdate - asynchronous calls and DOM manipulation

## Unmounting
* componentWillUnmount - clean up resources before component is removed

## Other Lifecycle Methods
* forceUpdate - forces a re-render (should be avoided)
* getDerivedStateFromError - runs in the event of an error (USE GENEROUSLY)

## Higher-Order Components
> A higher-order component is a function that takes a component and returns a new component.

## React State and `setState()`
* when there’s a state change, React will trigger a re-render on that component
* `setState()` takes an object and merges it into the current state
1. asynchronous
1. can take a callback function
1. pass a function instead of an object if the current state is needed to set the new state
```
this.setState((prevState, props) => {
  return ({ counter: prevState.counter + 1 })
});
```

## React Context
> The React context API allows you to create global context objects that can be given to any component you make. This allows you to share data without having to pass props down all the way through the DOM tree.

## `props.children`
> used to display whatever you include between the opening and closing tags when invoking a component

## React Routing
`react-router`, `react-router-dom`, and `react-router-native`

* npm install react-router-dom
1. `<BrowserRouter>` - used with a server that handles dynamic requests (any possible URI)
1. `<HashRouter>` - used for static websites (the server can only respond to requests for files that it knows about)
* A React Router component that does not have a router as one of its ancestors will fail to work