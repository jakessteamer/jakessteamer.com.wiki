## And how we stopped our React context from re-rendering everything

[![Sidney Alcantara](https://miro.medium.com/fit/c/56/56/1*WOlUYlhKQqjqPIeokZTIZQ.png)](https://notsidney.medium.com/?source=post_page-----4d92a8120c09-----------------------------------)

![Diagram of the article’s main idea: update a sibling component’s state via a ref](https://miro.medium.com/max/1400/1*ychn1nsfNdNxt4fRIz2qkw@2x.png)

Photo by the author.

Refs are a seldom-used feature in React. If you’ve read the [official React guide](https://reactjs.org/docs/refs-and-the-dom.html), they’re introduced as an “escape hatch” out of the typical React data flow with a warning to use them sparingly. They’re primarily billed as the correct way to access a component’s underlying DOM element.

But alongside the concept of Hooks, the React team introduced the `[useRef](https://reactjs.org/docs/hooks-reference.html#useref)` Hook, which extends this functionality:

> “`useRef()` is useful for more than the `ref` attribute. It’s [handy for keeping any mutable value around](https://reactjs.org/docs/hooks-faq.html#is-there-something-like-instance-variables) similar to how you’d use instance fields in classes.” — [React’s documentation](https://reactjs.org/docs/hooks-reference.html)

While I overlooked this point when the new Hook APIs launched, it proved to be surprisingly useful.

👉 [Click here to skip to the solution and code snippets](https://betterprogramming.pub/how-to-useref-to-fix-react-performance-issues-4d92a8120c09#f356).

I’m a software engineer working on [Rowy](https://rowy.io/?utm_source=Medium&utm_medium=blog&utm_campaign=How%20to%20useRef%20to%20Fix%20React%20Performance%20Issues&utm_content=MediumArticle), an open-source React app that combines a spreadsheet UI with the full power of Firestore and Firebase. One of its key features is the side drawer, a form-like UI to edit a single row that slides over the main table.

![Screen recording of a user selecting a cell and opening the side drawer](https://miro.medium.com/max/1400/1*1h6w52_v9rflIGJ9WlDPGw.gif)

When the user clicks on a cell in the table, the side drawer can be opened to edit that cell’s corresponding row. In other words, what we render in the side drawer is dependent on the currently selected row — this should be stored in state.

The most logical place to put this state is within the side drawer component itself because when the user selects a different cell, it should _only_ affect the side drawer. However:

-   We need to _set_ this state from the table component. We’re using `[react-data-grid](https://github.com/adazzle/react-data-grid)` to render the table itself, and it accepts a callback prop that’s called whenever the user selects a cell. Currently, it’s the only way to respond to that event.
-   But the side drawer and table components are siblings, so they can’t directly access each other’s state.

React’s recommendation is to [lift this state](https://reactjs.org/docs/lifting-state-up.html) to the components’ closest common ancestor (in this case, `TablePage`). But we decided against moving the state here because:

1.  `TablePage` didn’t contain any state and was primarily a container for the table and side drawer components, neither of which received any props. We preferred to keep it this way.
2.  We were already sharing a lot of “global” data via a [context](https://reactjs.org/docs/context.html) located close to the root of the component tree, and we felt it made sense to add this state to that central data store.

_Note: Even if we put the state in_ `_TablePage_`_, we would have run into the same problem below anyway._

The problem was whenever the user selected a cell or opened the side drawer, the update to this global context would cause the entire app to re-render. This included the main table component, which could have dozens of cells displayed at a time, each with its own editor component. This would result in a render time of around 650 ms, which is long enough to see a visible delay in the side drawer’s open animation.

![Screen recording of delay in side drawer open animation](https://miro.medium.com/max/1400/1*DPrtPDYRTq3IBR9_Hsh6dQ.gif)

Notice the delay between clicking the open button and when the side drawer animates to open.

The reason behind this is a key feature of context — the very reason why it’s better to use in React as opposed to global JavaScript variables:

> “All consumers that are descendants of a Provider will re-render whenever the Provider’s `value` prop changes.” — [React’s documentation](https://reactjs.org/docs/context.html)

While this Hook into React’s state and lifecycle had served us well so far, it seems we had now shot ourselves in the foot.

We first explored a few different solutions (from [Dan Abramov’s post](https://github.com/facebook/react/issues/15156#issuecomment-474590693) on the issue) before settling on `useRef`:

1.  Split the context (i.e. create a new `SideDrawerContext`) — The table would still need to consume the new context, which still updates when the side drawer opens, [causing the table to re-render](https://reactjs.org/docs/hooks-reference.html#usecontext) unnecessarily.
2.  Wrap the table component in `React.memo` or `useMemo` — The table would still need to call `useContext` to access the side drawer’s state and [neither API prevents it from causing re-renders](https://reactjs.org/docs/react-api.html#reactmemo).
3.  Memoize the `react-data-grid` component used to render the table — This would have introduced more verbosity to our code. We also found it prevented _necessary_ re-renders, requiring us to spend more time fixing or restructuring our code entirely just to implement the side drawer.

While reading through the Hook APIs and `useMemo` a few more times, I finally came across that point about `useRef`:

> “`useRef()` is useful for more than the `ref` attribute. It’s [handy for keeping any mutable value around](https://reactjs.org/docs/hooks-faq.html#is-there-something-like-instance-variables) similar to how you’d use instance fields in classes.” — [React’s documentation](https://reactjs.org/docs/hooks-reference.html)

And more importantly:

> “`useRef` _doesn’t_ notify you when its content changes. Mutating the `.current` property **doesn’t cause a re-render**.” — [React’s documentation](https://reactjs.org/docs/hooks-reference.html)

And that’s when it hit me: We didn’t need to store the side drawer’s state. We only needed a reference to the function that sets that state.

1.  Keep the open and cell states in the side drawer.
2.  Create a ref to those states and store it in the context.
3.  Call the set state functions (inside the side drawer) using the ref from the table when the user clicks on a cell.

![Diagram representing the preceding list](https://miro.medium.com/max/1400/1*c-pLVaF283NbO5MlFqmzjw@2x.png)

The code below is an abbreviated version of the code used on Rowy and includes the TypeScript types for the ref:

_Note: Since function components run the entire function body on re-render, whenever the_ `_cell_` _or_ `_open_` _state updates (and causes a re-render),_ `_sideDrawerRef_` _always has the latest value in_ `_.current_`_._

This solution proved to be the best since:

1.  The current cell and open states are stored inside the side drawer component itself — the most logical place to put it.
2.  The table component has access to its sibling’s state _when_ it needs it.
3.  When either the current cell or open states are updated, it only triggers a re-render for the side drawer component and not any other component throughout the app.

You can see how this is used in Rowy [on GitHub](https://github.com/rowyio/rowy/blob/6e81191fc26714c4c212bae19cfc4c16440c322f/src/components/SideDrawer/index.tsx#L37).

This doesn’t mean you should go ahead and use this pattern for everything you build, though. It’s best used when you need to access or update another component’s state at specific times, but your component doesn’t depend or render based on that state. React’s core concepts of lifting state up and one-way data flow are enough to cover most app architectures anyway.

Thanks for reading!