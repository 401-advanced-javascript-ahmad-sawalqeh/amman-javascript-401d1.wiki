# Testing a React-Redux app using Jest and Enzyme
* could be easily setup and start testing
* run tests in parallel
* snapshot testing
* code coverage is available out of the box
* manual mocking

### Dependencies
* jest — Unit Testing framework for ReactJs developed by Facebook. Read about it here.
* babel-jest — To support ES6 and ES7 for our tests.
* enzyme — JS testing utility developed by Airbnb to make it easier to assert React Components.
* react-addons-test-utils — Provides the React TestUtils which we won’t use directly but it is required as a dependency to enzyme.
* react-test-renderer — Used to grab snapshot of DOM tree rendered by React DOM/ React Native components
* redux-mock-store — Used to mock our Redux store.<br>
For more: [Testing a React-Redux app using Jest and Enzyme](https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9)

### Testing Redux reducers with Jest
Reducers

* pure functions that take the previous state and an action, and return the next state
* * pure functions are easy to test (deterministic, no side-effects)

### Boilerplate
* test initial state and each switch/case in the reducer to verify action.payload
```
import reducer from './getPostsReducer';
import * as types from '../actions/posts/getPostsReduxAction';
import expect from 'expect';

describe('team reducer', () => {
  it('should return the initial state');
  it('should handle GET_POST_SUCCESS');
  it('should handle UPDATE_POST_SUCCESS');
  it('should handle GET_POST_FAIL');
  it('should handle GET_POST_START');
});
```