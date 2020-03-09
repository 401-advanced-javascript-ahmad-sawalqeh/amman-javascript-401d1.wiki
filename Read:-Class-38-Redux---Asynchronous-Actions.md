# [Async Actions](https://redux.js.org/advanced/async-actions/)
### Actions
Usually, for any API request you'll want to dispatch at least three different kinds of actions:

* An action informing the reducers that the request began.
* An action informing the reducers that the request finished successfully.
* An action informing the reducers that the request failed.

**Synchronous Action Creators**
**Designing the State Shape**

* We store each subreddit's information separately so we can cache every subreddit. When the user switches between them the second time, the update will be instant, and we won't need to refetch unless we want to. Don't worry about all these items being in memory: unless you're dealing with tens of thousands of items, and your user rarely closes the tab, you won't need any sort of cleanup.
* For every list of items, you'll want to store isFetching to show a spinner, didInvalidate so you can later toggle it when the data is stale, lastUpdated so you know when it was fetched the last time, and the items themselves. In a real app, you'll also want to store pagination state like fetchedPageCount and nextPageUrl.

**Handling Actions**<br>
**Async Action Creators**<br>
**Connecting to UI**<br>

[Asynchronous Redux Actions Using Redux Thunk](https://alligator.io/redux/redux-thunk/)<br>
[React Suspense: Async Rendering in React](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/)