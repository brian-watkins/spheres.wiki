# spheres/view

Create a browser-based user interface as a function of application state,
with fine-grained reactive updates.


## Introduction

`spheres/view` provides a Typescript API for building views composed of HTML
or SVG elements.

Application logic is defined using state primitives provided by
`spheres/store`. Browser events trigger handlers that produce messages
that will be dispatched automatically to the application `Store`. These
messages in turn trigger state updates that are automatically propagated
to update the view as necessary. `spheres/view` will only
update those parts of the view that depend on state that has changed.

The views created with `spheres/view` are composed of synchronous
functions. Furthermore, all state is handled in terms of `spheres/store`
State Tokens. There are no components; there are no props; there are no
hooks. There are only view-generating functions that reference State Tokens.

View functions can reference State Tokens in two says. 

First, the value of a particular HTML attribute or text node can depend
on state. In this case, a function can be provided that generates this
value based on state. In such a case, the attribute's value -- and
only the attribute's value -- will be updated whenever the referenced
state tokens come to represent a new value. The same is true for text
nodes associated with an element.

Second, the structure of some view can depend on state. For example,
one might want to show one of several possible views based on program
state at a given time. Or, one might want to show a list of items, each
of which is provided by some array of state values. In these cases,
`spheres/view` will dynamically update the structure of the view when the
referenced state tokens come to represent a new value.

In these ways, the areas of the View that depend on state can be specified
precisely and updates will be performed in those areas only. This is what
we mean by saying that `spheres/view` supports *fine-grained* reactive
updates.


## An Example

Consider a simple counter appliction. The application logic consists of
a single `Container` that holds the counter value. The
view shows text with the current counter value. A button is defined with
an event handler that produces a message to update the counter. As the
button is clicked, the text with the counter value is the only part of the
view that will be re-rendered.


```
import { HTMLBuilder } from "spheres/view";
import { container, update, createStore } from "spheres/store";

const clickCount = container({ initialValue: 0 })

function counter(root: HTMLBuilder) {
  root.main(el => {
    el.children
      .p(el => {
        el.children.textNode((get) => `Clicks: ${get(clickCount)}`)
      })
      .button(el => {
        el.config.on("click", () => update(clickCount, (current) => current + 1))
        el.children.textNode("Count!")
      })
  })
}

renderToDOM(createStore(), document.getElementById("app")!, counter)
```

See more examples [here](https://github.com/brian-watkins/spheres/tree/main/examples).

## API

`spheres/view` provides a Typescript API to build views composed
of HTML or SVG elements.

### Building Views

In `spheres/view`, views are *functions*, which are used to generate
HTML as necessary when a view is rendered -- either to the DOM in a
web browser or to a string when rendered on the server.

In general, views are created by calling functions on an `HTMLBuilder` or
`SVGBuilder` to build up a view. 

```
type HTMLView = (root: HTMLBuilder) => void
type SVGView = (root: SVGBuilder) => void
```

Both `HTMLBuilder` and `SVGBuilder` expose functions named for HTML or SVG
elements, respectively. Each element function takes a configuration function
that has one argument: `ConfigurableElement`. A `ConfigurableElement` exposes
two properties `config` and `children` which allow for setting the attributes
of the element and its child elements. Chain attributes to add more. To build
child elements, chain calls to the appropriate element function and follow
the same procedure for each, passing in to the element function a configuration
function.

Let's consider an example to show how view functions work. Suppose we'd like
to build a view that displays a list of items, which are stored in a container.

First, let's build a simple view to display our list.

```
const myItems = container<Array<Item>>({ initialValue: [] })

function listView(root: HTMLBuilder) {
  root.ul(el => {
    el.children.subviews(get => get(myItems), itemView)
  })
}
```

Notice the use of the `subviews` function. Here we provide a reactive query
that returns an Array of Item objects. A state token representing each
item will be passed to the `itemView` function for rendering.

Now, let's define the `itemView` function

```
function itemView(item: State<Item>): HTMLView {
  return (root: HTMLBuilder) => {
    root.li(el => {
      el.config
        .class("bg-red-500")
      el.children
        .textNode(get => get(item).name)
    })
  }
}
```

This function *returns* an `HTMLView`, which is just a function that operates
on an `HTMLBuilder`. Notice that this function simply renders an `li` element
with text that is based on the `Item`. The item token is just like any other
state token and can be used in reactive queries, as we see here.

Each time the `myItems` state token comes to reference a new value, the
view will be updated accordingly. `spheres/view` tracks items in the list
so that it will update only those items that actually change.

Now we have a view that will automatically re-render as the list of items
referenced by the `myItems` state token changes. We render this in a browser
like so:

```
const root = document.getElementById("my-app")
renderToDom(new Store(), root, listView)
```

Notice that we provided a reference to a store to the `renderToDOM` function.
This `Store` holds the values referenced by state tokens used within the
view to be rendered. When events occur, any messages that are dispatched will
be processed by this particular `Store`. It's possible to have multiple
`Stores` associated with different views within the same application, if it
makes sense to do so.


### Special Element Functions

Builder functions (either `HTMLBuilder`, `SVGBuilder`, or the
`children` property of some ConfigurableElement), expose functions for
creating elements of a specific type (like `a`, `p`, `div`, etc). In addition,
there are a few special functions to note.


#### element

Use the `element` function to create an element with an arbitrary tag name,
useful for working with custom elements.

```
(root: HTMLBuilder) =>
  root.element("my-cool-element", ({ config, children }) => {
    ...
  })
```


#### textNode

To add text call the `textNode` function

```
function view(root: HTMLBuilder) {
  root.p(el => {
    el.children.textNode("My paragraph!")
  })
}
```

A textNode may take a string value or a `Stateful<string>`, which is a function
based on state that produces a string: `(get: GetState) => string | undefined`.
For example:

```
const content = container({ initialValue: "hello!" })

function view(root: HTMLBuilder) {
  root.p(({ config, children }) => {
    children.textNode((get) => get(content))
  })
}
```

Here, the `p` element's text content -- and only the text content -- will
update whenever the `content` state token comes to represent a new value.


#### subview

Use the `subview` function to compose small View functions into more
complicated structures.

`subview` takes an `HTMLView` or an `SVGView` depending on whether you are using
an `HTMLBuilder` or an `SVGBuilder`:


#### svg

Use the `svg` function to insert an SVG view into your HTMLView via the `subview`
function. For example:

```
function view(root: HTMLBuilder) {
  root.main(el => {
    el.subview(svg(el => {
      el.config.width("300").height("200")
      el.children.circle(el => {
        el.config
          .cx("150").cy("100").r("80")
          .fill("green")
      })
    }))
  })
}

// HTML generated:
// <main>
//   <svg width="300" height="200">
//     <circle cx="150" cy="100" r="80" fill="green"></circle>
//   </svg>
// </main>
```


#### subviews

Use the `subviews` function to render a list of items based on state.

`subviews` takes a function that produces an `Array<T>` and a another render function
that takes a `State<T>` and produces an `HTMLView` (or `SVGView`). Optionally,
the render function can take a second argument that is a `State<number>` that
represents the index of the item in the list.

```
const items = container<Array<Item>>({ initialValue: [] })

function view(root: HTMLBuilder) {
  root.ul(el => {
    el.children.subviews(get => get(items), itemView)
  })
}

function itemView(item: State<Item>, index: State<number>): HTMLView {
  return (root: HTMLBuilder) => {
    root.li(el => {
      el.children.textNode(get => {
        return `${get(item)} is at index ${get(index)}`
      })
    })
  }
}
```


#### subviewOf

Use `subviewOf` to select a particular view to render based on state.

`subviewOf` takes a function that configures a ViewSelector -- either `HTMLViewSelector`
or `SVGViewSelector`. A ViewSelector exposes two functions: `when` and `default`. Call
`when` with a stateful predicate (`Stateful<boolean>`) and an View. Chain calls
to `when` to specify conditions for multiple views. The view associated with the first
predicate to return `true` will be rendered. Use the `default` function to specify a
View that will be rendered if all the predicates return `false`.

Here's an example:

```
type Route = "unknown" | "home" | "account" | "messages"

const route = container<Route>({ initialValue: "home" })

function view (root: HTMLBuilder) {
  root.div(el => {
    el.children.subviewOf((selector) => {
      selector
        .when(get => get(route) === "home", homeView)
        .when(get => get(route) === "account", accountView)
        .when(get => get(route) === "messages", messagesView)
        .default(errorView)
    })
  })
}
```


### Stateful Attributes

All attribute functions may take either a value `T` (usually a string)
or a `Stateful<T>` value:

```
type Stateful<T> = (get: GetState) => T | undefined
```

which is just a function based on state that produces a value. For example,
to change the class of an element based on some state:

```
const isError = container({ initialValue: false })

function view(root: HTMLBuilder) {
  root.div({ config } => {
    config
      .class((get) => get(isError) ? "error-class" : "ok-class")
  })
}
```

Once this View is rendered, the class attribute -- and only the class
attribute -- will be updated whenever the `isError` state token comes to
represent a new value.


### Special Attribute Functions

When configuring an element, the `config` property contains functions
for defining all the possible attributes that belong to that element. In
addition, there are a few more functions available through the `config`
property to note.


#### attribute

Create an arbitrary attribute by providing a name and string or `Stateful<string>`
value to the `attribute` function.

```
function view (root: HTMLBuilder) {
  root.div({ config } => {
    config
      .attribute("my-attr", "my-value")
  })
}

// Generates
//
// <div my-attr="my-value">
```


#### dataAttribute

Provide a data attribute with the `dataAttribute` function. The value may be
a `Stateful<string>`.

```
function view (root: HTMLBuilder) {
  root.div({ config } => {
    config
      .dataAttribute("sports", "bowling")
  })
}

// Generates
//
// <div data-sports="bowling"></div>
```


#### innerHTML

Provide an HTML string or `Stateful<string>` to be set as the content of this
element. Any children set on the element will be ignored.


#### aria

Provide an aria attribute and value or `Stateful<string>` via the `aria` function.

```
function view (root: HTMLBuilder) {
  root.div(({ config }) => {
    config
      .aria("hidden", "true")
  })
}

// Generates
//
// <div aria-hidden="true"></div>
```


#### on

To add an event handler to an element, use the `on` function and provide
the appropriate event type. The event handler function must return a `StoreMessage`
that will be automatically dispatched to the Store associated with this view (as
set when invoking `renderToDOM`).

```
const myContainer = container({ initialValue: "hello" })

function view (root: HTMLBuilder) {
  root.button(({ config }) => {
    config
      .on("click", () => write(myContainer, "some text"))
  })
}
```


### Rendering Views

To render a view in a web browser, use `renderToDOM`. Specify the
`Store` that will manage state token values and process any messages dispatched
as a result of events. Then specify an element in the DOM to replace with
the rendered view. Finally, specify a view function or template view. `renderToDOM`
returns a `RenderResult` that provides a reference to the root node and a function
to call to unmount the view.

```
interface RenderResult {
  root: Node
  unmount: () => void
}

function renderToDOM(store: Store, element: Element, view: HTMLDisplay): RenderResult
```


### Generating HTML on the Server

For applications that render views on the server as HTML that will be
sent to the browser, use `createStringRenderer` to create an `HTMLStringRenderer`
that can generate HTML text based on values in a Store.

```
type HtmlStringRenderer = (store: Store) => string

function createStringRenderer(view: HTMLView): HtmlStringRenderer
```

Create the HTMLStringRenderer once and reuse it on different requests
with different store values. The HTMLStringRenderer provides an
optimized mechanism for generating HTML based on values in a Store
without having to render the entire view to HTML each time it is called.
