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

View functions can reference State Tokens in two ways.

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
we mean by saying that `spheres/view` supports _fine-grained_ reactive
updates.

## An Example

Consider a simple counter application. The application logic consists of
a single `Container` that holds the counter value. The
view shows text with the current counter value. A button is defined with
an event handler that produces a message to update the counter. As the
button is clicked, the text with the counter value is the only part of the
view that will be re-rendered.

```
import { HTMLBuilder, renderToDOM } from "spheres/view";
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

In `spheres/view`, views are _functions_, which are used to generate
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
function. Note that a view function can return a fragment by adding multiple
elements to the root builder.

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
that returns an Array of Item objects. A function will be passed to the
`itemView` function that provides access to the Item object for rendering.

Now, let's define the `itemView` function

```
function itemView(useItem: UseItem<Item>): HTMLView {
  return (root: HTMLBuilder) => {
    root.li(el => {
      el.config
        .class("bg-red-500")
      el.children
        .textNode(useItem(item => item.data.name))
    })
  }
}
```

This function _returns_ an `HTMLView`, which is just a function that operates
on an `HTMLBuilder`. Notice that this function simply renders an `li` element
with text that is based on the `Item`. The `UseItem` function can be used within
a reactive query to provide access to the `Item` and the list index.

Each time the `myItems` state token comes to reference a new value, the
view will be updated accordingly. `spheres/view` tracks items in the list
so that it will update only those items that actually change.

Now we have a view that will automatically re-render as the list of items
referenced by the `myItems` state token changes. We render this in a browser
like so:

```
const root = document.getElementById("my-app")!
renderToDOM(createStore(), root, listView)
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

A textNode may take a string value or a `Stateful<string | undefined>`, which is
a function based on state: `(get: GetState) => string | undefined`.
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
an `HTMLBuilder` or an `SVGBuilder`. For example:

```
function view(root: HTMLBuilder) {
  root.main(el => {
    el.children
      .subview(headerView)
      .subview(contentView)
  })
}
```

#### svg

Use the `svg` function to insert an SVG view into your HTMLView via the `subview`
function. For example:

```
function view(root: HTMLBuilder) {
  root.main(el => {
    el.children.subview(svg(el => {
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
that takes a `UseItem<T>` and produces an `HTMLView` (or `SVGView`). The `UseItem<T>`
function provides access to the data, `T`, a `GetState` function, and the index of
the item in the list.

```
const items = container<Array<Item>>({ initialValue: [] })

function view(root: HTMLBuilder) {
  root.ul(el => {
    el.children.subviews(get => get(items), itemView)
  })
}

function itemView(useItem: UseItem<Item>): HTMLView {
  return (root: HTMLBuilder) => {
    root.li(el => {
      el.children.textNode(useItem((item, get) => {
        return `${item.data.name} is at index ${item.index}`
      }))
    })
  }
}
```

`subviews` matches items to the views it already rendered by identity, so a
query that rebuilds its items on every update will rebuild every view. Attach a
[reconciler](Reconcilers) to the state token to carry unchanged items forward.

Or, use [split](Store#split) to give each item its own state token. Then, when the
contents of an item change, only the parts of its view that depend on the changed
state will update, and no views in the list are rebuilt:

```
const tasks = container<Array<Task>>({ initialValue: [] })
const taskStates = split(tasks, task => task.id)

function view(root: HTMLBuilder) {
  root.ul(el => {
    el.children.subviews(get => get(taskStates), taskView)
  })
}

function taskView(useItem: UseItem<State<Task>>): HTMLView {
  return (root: HTMLBuilder) => {
    root.li(el => {
      el.children.textNode(useItem((item, get) => get(item.data).label))
    })
  }
}
```

#### subviewMatching

Use `subviewMatching` to select a particular view to render based on state.

`subviewMatching` takes a function that configures a ViewSelector. A
ViewSelector exposes two strategies for conditional rendering:

- `withUnion` -- for switching views based on a discriminated union.
- `withConditions` -- for switching views based on boolean checks.

Each strategy exposes `when` and `default` functions.

In the case of `withUnion`, the `when` function takes a type predicate
that matches some discriminated union case and a view function. The
associated view function takes a `UseCase<T>` function that provides
access to the case (properly typed) in reactive functions. If no type
predicates match then the `default` view will be rendered or nothing
at all if no default is set.

In the case of `withConditions`, the `when` function takes a stateful
predicate (`Stateful<boolean>`) and a view function. The first condition
that returns true will have its associated view function rendered. If no
conditions are true then the `default` view will be rendered or nothing
at all if no default is set.

Here's an example:

```
type Route = "unknown" | "home" | "account" | "messages"

const route = container<Route>({ initialValue: "home" })

function view (root: HTMLBuilder) {
  root.div(el => {
    el.children.subviewMatching((selector) => {
      selector.withConditions()
        .when(get => get(route) === "home", homeView)
        .when(get => get(route) === "account", accountView)
        .when(get => get(route) === "messages", messagesView)
        .default(errorView)
    })
  })
}
```

### Stateful Attributes

All attribute functions may take either a value (usually a `string`)
or a function based on state that produces that value or `undefined`:

```
type Stateful<T> = (get: GetState) => T
```

So, an attribute with a string value accepts a `string` or a
`Stateful<string | undefined>`. If the value is `undefined` then the attribute
will not be set on the element. For example,
to change the class of an element based on some state:

```
const isError = container({ initialValue: false })

function view(root: HTMLBuilder) {
  root.div(({ config }) => {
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
  root.div(({ config }) => {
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
  root.div(({ config }) => {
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

The HTML is not escaped, so do not use `innerHTML` with untrusted content.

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

#### value

For `input` and `textarea` elements, the `value` function sets the element's `value`
property. Provide a `Stateful<string>` to control the element with state.

```
const note = container({ initialValue: "" })

function view (root: HTMLBuilder) {
  root.textarea(({ config }) => {
    config
      .value((get) => get(note))
      .on("input", (evt) => write(note, (evt.target as HTMLTextAreaElement).value))
  })
}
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

### elementIdentifier

When you need to work with the actual dom element associated with a
particular element in a view -- for changing focus, calling methods like
`showPopover`, measuring geometry, or integration with a library like
floating-ui -- use an `ElementIdentifier<T>` to identify the element you want
to work with.

```
const elementId = elementIdentifier<HTMLInputElement>()

function view (root: HTMLBuilder) {
  root.input(({ config }) => {
    config.elementIdentifier(elementId)
  })
}
```

The DOM is one example of a _storage system_ and so interactions with it
should be done via commands. In order to operate on the DOM element
referenced by an `ElementIdentifier`, create a CommandManager using the
`withDomActions` function. This adds a `getElement` function to the command
actions so that the command manager can resolve an `ElementIdentifier`. For
example:

```
const focusField = command<{ field: ElementIdentifier<HTMLInputElement> }>()

useCommand(store, focusField, withDomActions({
  exec(message, actions: DomCommandActions) {
    actions.getElement(message.field).focus()
  }
}))

const nameField = elementIdentifier<HTMLInputElement>()

function form(root: HTMLBuilder) {
  root.form(el => {
    el.children
      .input(el => {
        el.config
          .elementIdentifier(nameField)
          .type("text")
      })
      .button(el => {
        el.config.on("click", () => exec(focusField, { field: nameField }))
        el.children.textNode("Focus the name field")
      })
  })
}
```

### shadowRoot

To attach a shadow DOM root to an element, use the `shadowRoot` function on
the element's `config` property. `shadowRoot` takes a configuration function,
just like an element function. The `config` property sets options for the
shadow root and the `children` property builds the content of the shadow
root. The element's own children are its light DOM children, which
can be displayed within the shadow root via a `slot` element.

```
const clickCount = container({ initialValue: 0 })

function view(root: HTMLBuilder) {
  root.div(el => {
    el.config.shadowRoot(el => {
      el.config.shadowrootmode("open")
      el.children
        .p(el => {
          el.children.textNode(get => `Clicks: ${get(clickCount)}`)
        })
        .slot()
    })
    el.children.button(el => {
      el.config.on("click", () => update(clickCount, (current) => current + 1))
      el.children.textNode("Count!")
    })
  })
}
```

The content of a shadow root is built just like any other view. Text
nodes and attributes can depend on state, and event handlers work as usual.
In the example above, clicking the button in the light DOM updates the text
inside the shadow root -- and only that text.

The following options can be set on the shadow root's `config` property:

- `shadowrootmode` -- either `"open"` or `"closed"`. If no mode is specified,
  the shadow root will be open.
- `shadowrootdelegatesfocus` -- when true, focusing the host element moves
  focus to the first focusable element in the shadow root.
- `shadowrootclonable`, `shadowrootserializable`, and
  `shadowrootcustomelementregistry`

Only certain elements may host a shadow root, so the `shadowRoot` function is
only available on those elements: `article`, `aside`, `blockquote`, `body`,
`div`, `footer`, `h1` through `h6`, `header`, `main`, `nav`, `p`, `section`,
and `span`. It's also available on elements created with the `element`
function, for use with custom elements.

When a view is rendered in the browser, the shadow root is attached to the
element directly. When a view is rendered on the server -- either as a string
or as a stream -- the shadow root is rendered as a _declarative shadow root_:
a `template` element with a `shadowrootmode` attribute. The browser turns this
into a shadow root when it parses the HTML, and `activateZone` will activate
any stateful content or event handlers inside it. Note that if a server-rendered
shadow root has content that depends on state or handles events, it must be
open; stateful content in a closed shadow root will not be activated.

#### Declarative shadow roots for custom elements

Use the `template` function to add a `template` element to a view. The
content of a template must be static -- it may not depend on state or
handle events. When rendered in the browser, spheres will not add the
template to the DOM at all.

It's possible to write a declarative shadow root by hand with the `template`
function. This is useful when rendering a custom element on the server that
manages its own shadow root:

```
function view(root: HTMLBuilder) {
  root.element("my-card", el => {
    el.children.template(el => {
      el.config.shadowrootmode("open")
      el.children.p(el => {
        el.children.textNode("Rendered on the server!")
      })
    })
  })
}
```

Since the declarative shadow root only exists in HTML that is parsed by
the browser, the custom element should attach its own shadow root if one
does not already exist -- for example, when the view is rendered in the
browser instead of on the server. In most cases, prefer the `shadowRoot`
function, which works whether the view is rendered in the browser or on
the server.

### Rendering Views

To render a view in a web browser, use `renderToDOM`. Specify the
`Store` that will manage state token values and process any messages dispatched
as a result of events. Then specify an element in the DOM to replace with
the rendered view. Finally, specify a view function. `renderToDOM`
returns a `RenderResult` that provides a function to call to unmount the view.

```
interface RenderResult {
  unmount: () => void
}

function renderToDOM(store: Store, element: Element, view: HTMLView): RenderResult
```

### Server-side Rendering

Views can also be rendered on the server -- as a string or as a stream -- and then
activated in the browser. See the docs on [spheres/server](Server).
