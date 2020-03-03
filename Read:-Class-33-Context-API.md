# Context

Context provides a means of passing state down the component tree through a Provider/Consumer relationship.

At as high a level as makes sense, a “provider” can make it’s state available, along with means of altering it (methods).
```
export const SettingsContext = React.createContext();
class SettingsProvider extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      changeTitleTo: this.changeTitleTo,
      title: 'My Amazing Website',
    };
  }
  changeTitleTo = title => {
    this.setState({ title });
  };
  render() {
    return (
      <SettingsContext.Provider value={this.state}>
        {this.props.children}
      </SettingsContext.Provider>
    );
  }
}
```

At the app level …
```
<SettingsContext>
  <Content />
</SettingsContext>
```

At the lower levels any component can “opt-in” and become a “consumer” and receive `this.state` from context.

## In a class style component, you can attach to context in 2 ways:

Wrap your component with, and use a function to “get” the context object itself, which is this.state from the provider component.<br>
Statically declare a connection to the context provider and then use this.context to connect to state from the context provider
```
import {SettingsContext} from '../settings/context.js';
class MyComponent extends React.Component {
  static contextType = SettingsContext;
  render() {
    return (
      <div>
        <h1>{this.context.title}</h1>
        <button onClick={() => this.context.changeTitleTo('Your Website')}>
          Change Title
        </button>
      </div>
    );
  )
}
```
In a functional component, you can use the `useContext()` hook to tap right in.

Returns and provides access to whatever your context provider exports






