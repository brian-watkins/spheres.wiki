# spheres/server

Render `spheres/view` views on the server, as a string or as a stream, and activate
them in the browser.

## Introduction

`spheres/server` provides functions for generating HTML on the server from the same
view functions and state tokens you use in the browser.

- To render HTML all at once, use `createStringRenderer`.
- To stream HTML while data is still loading, use `createStreamRenderer`.
- To make the HTML interactive in the browser, use `activateZone` from `spheres/view`.
- To link to assets built with vite, use the `spheres` vite plugin or
  `setServerContext`.

## API

### Server-side Rendering

For applications that render views on the server as HTML that will be
sent to the browser, use `createStringRenderer` to create an `HTMLStringRenderer`
that can generate HTML text based on values in a Store.

```
type SerializableState = Container<any> | SuppliedState<any>

type StateManifest = Record<string, SerializableState>

interface RendererOptions {
  stateManifest?: StateManifest
  activationScripts?: ReadonlyArray<string>
}

type HTMLStringRenderer = (store: Store) => string

function createStringRenderer(view: HTMLView, options?: RendererOptions): HTMLStringRenderer
```

Create the HTMLStringRenderer once and reuse it on different requests
with different store values. The HTMLStringRenderer provides an
optimized mechanism for generating HTML based on values in a Store
without having to render the entire view to HTML each time it is called.

If the server supplies values to the Store used when generating the HTML
string, then these values will need to be synced with the client in order
for the spheres application to run correctly. Provide a `StateManifest` in
the `RendererOptions` to specify which state tokens should be serialized
and provided to the client. And specify the path to any scripts that should
be loaded and invoked on the client to activate the view.

A container whose value contains [cells](Store#cells) can be included in the
`StateManifest`, as long as the rest of its value can be serialized as JSON.

On the client, use `activateZone` in your activation script to activate
the spheres application with the serialized state from the server.

```
import { activateZone } from "spheres/view"

interface ActivationOptions {
  storeId?: string
  stateManifest?: StateManifest
  configureStore?: (store: Store) => void
  setupView: (activate: (element: Element, view: HTMLView) => void) => void
}

interface ActivatedZone {
  store: Store
}

function activateZone(options: ActivationOptions): Promise<ActivatedZone>
```

Provide the same `StateManifest` on the client when calling `activateZone` as
you used on the server. Note that it's only necessary to activate views
that should respond to user activity in the client application. So, it's possible
to use spheres to generate HTML for a full page on the server, but only
activate on the client the parts of that page that should respond to
user activity.

Use the `configureStore` function to register hooks, commands, or effects with
the client's store before any state from the server is processed.

#### Escaping

Text, attribute values, and serialized state are escaped when rendering on the
server. However, HTML provided via `innerHTML` and the text content of `script` and
`style` elements are rendered as is, so do not use untrusted content there.

### Server-side Streaming

If the server needs to load data to generate HTML, it's possible to begin
streaming any generated HTML to the client and then later stream the data
when it has been fetched, allowing the client to update the view as that
data is provided.

To accomplish this, use the `createStreamRenderer` function to generate an
`HTMLStreamRenderer`.

```
interface StreamOptions {
  stateManifest?: StateManifest
  activationScripts?: ReadonlyArray<string>
  zones?: ReadonlyArray<ZoneOptions>
}

type HTMLStreamRenderer = (store: Store) => ReadableStream

function createStreamRenderer(view: HTMLView, options?: StreamOptions): HTMLStreamRenderer
```

Use the `ReadableStream` provided by passing the store to the `HTMLStreamRenderer`
function to stream content to the client. As data is written to the store,
it will be serialized and written to the `ReadableStream`. Once the store
is completely initialized, the stream will be closed.

On the client, use the `activateZone` function in your activation script to
activate any views. The promise returned by `activateZone` will resolve when
streaming is complete.

The server and the client must use the same version of spheres.

### Zones

If your application uses multiple stores, a page can contain *zones* -- parts of the
page that are each backed by their own store.

```
function zone(store: State<Store>, view: HTMLView): HTMLView

interface ZoneOptions {
  stateManifest?: StateManifest
  activationScripts?: ReadonlyArray<string>
  store: State<Store>
}
```

The root store -- the one passed to the `HTMLStreamRenderer` -- holds the store for
each zone, so a zone is identified by the state token for its store. There are two
parts to set up:

- Use the `zone` function with `subview` to render the HTML for the zone in place on
  the page.
- List the zone in the `zones` option of `createStreamRenderer` to stream its state
  and load its activation scripts. A zone that is not listed is just static HTML.

For example, define a page with a zone for a shopping cart:

```
// page.ts

import { zone } from "spheres/server"
import { createStore, supplied } from "spheres/store"
import { HTMLBuilder } from "spheres/view"
import { cartView } from "./cart"

export const cartStore = supplied({ initialValue: createStore() })

export function page(root: HTMLBuilder) {
  root.html(el => {
    el.children.body(el => {
      el.children.div(el => {
        el.config.id("cart")
        el.children.subview(zone(cartStore, cartView))
      })
    })
  })
}
```

On the server, describe what to stream for the zone and supply its store:

```
// server.ts

const renderPage = createStreamRenderer(page, {
  zones: [
    {
      store: cartStore,
      stateManifest: { items: cartItems },
      activationScripts: ["./src/activateCart.ts"]
    }
  ]
})

// for each request ...
const rootStore = createStore({
  init: async ({ supply }) => {
    supply(cartStore, createStore({ id: "cart", init: loadCart }))
  }
})

const stream = renderPage(rootStore)
```

Finally, activate the zone on the client:

```
// activateCart.ts

activateZone({
  storeId: "cart",
  stateManifest: { items: cartItems },
  setupView: (activate) => {
    activate(document.getElementById("cart")!, cartView)
  }
})
```

Some things to note:

- Make each zone the only child of its container element, since that element is
  what will be activated.
- Give the store for each zone an `id` and use the same value for the `storeId` when
  calling `activateZone`.
- Give each zone its own activation script.
- Supply the store for a zone before the page is rendered; that is, before any
  `await` in the root store's `init` function. The data inside the zone's
  store can arrive later.
- The `zone` function will throw an error if it's used in a view rendered in the
  browser. So, only use it in a part of the page that is not itself activated.

### Content Security Policy

Spheres does not add any inline scripts that need to be executed. So, pages rendered
or streamed from the server work with a content security policy like
`script-src 'self'`, as long as the policy allows the origin that serves your
activation scripts. State is sent to the client in `script` tags with the
type `application/json`, which the browser treats as data.

### Vite Plugin

For a production build of a server-side rendered or server-side streamed
spheres application, you'll probably want to use [vite](https://vite.dev)
with the provided spheres plugin. For example, in your vite config:

```
import { defineConfig } from "vite"
import { spheres } from "spheres/server"

export default defineConfig({
  build: {
    target: "esnext",
  },
  plugins: [
    spheres({
      client: {
        entries: {
          client: "./src/index.ts",
          styles: "./src/styles.css",
        }
      },
      server: {
        entries: {
          server: "./deploy/cloudRun-bun/run.ts",
        }
      }
    })
  ]
})
```

With the `spheres` plugin, vite will build the server bundle and the client bundle
based on the entry points provided. The `client` and `server` objects also
optionally accept a `build` attribute that allows you to specify any vite
`BuildEnvironmentOptions`.

The client entry points should
correspond to the `activationScripts` referenced when creating the
string renderer or stream renderer on the server. These script references
will be transformed to load the appropriate vite optimized files in
the client. Additionally, if you are rendering a full html page on the
server via spheres, paths referenced in `link` elements (like ./src/styles.css) or
`script` elements will be replaced with the vite optimized references.

The `spheres` plugin will also inject the vite dev server client when
running locally via `vite dev`.

### Building the Server without Vite

The `spheres` plugin tells the renderers how to link to client assets. If you build
the server with some other tool (like [bun](https://bun.sh)), or run it directly
from source, use the `setServerContext` function to provide this information. Note that
the client must still be built with vite.

```
type ServerContext =
  | { command: "serve" }
  | { command: "build", manifest: Manifest, base?: string }

function setServerContext(context: ServerContext): void
```

Call `setServerContext` in the entry point for your server, before anything is
rendered, with the manifest generated when vite builds the client:

```
import { setServerContext } from "spheres/server"
import manifest from "../dist/.vite/manifest.json" with { type: "json" }

setServerContext({ command: "build", manifest })

// ... start the server
```

- Use `build` to replace references to scripts, stylesheets, and activation scripts
  with the assets built by vite. The `base` is added to the front of
  each path and defaults to `/`. It should match the `base` used for the client build.
- Use `serve` when a vite dev server handles requests at the same origin as the page.
  The vite dev server client will be added to the `head` element and
  references to assets will not be changed.

If no context is set, then references to assets will not be changed and there will
be no error. So, if a production page links to source files, check that
`setServerContext` is called before the first render.

Build the client before the server so that the manifest exists. The `spheres` plugin
always generates a manifest; if you're not using the plugin, set `build.manifest` to
`true` in your vite config.

There's no need to call `setServerContext` when using the `spheres` plugin to build
or serve the server. If you do call it, your context will be used instead.
