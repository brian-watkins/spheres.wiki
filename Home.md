# Spheres

Write browser-based web applications using Typescript. Spheres features:
- state management that separates application logic from state storage details
- a declarative view framework that supports fine-grained reactive updates

Spheres is divided into three main modules.
- `spheres/store` provides state management. [Docs](Store)
- `spheres/view` provides a framework for building browser-based views. [Docs](View)
- `spheres/server` renders views on the server, as a string or a stream. [Docs](Server)

In addition, `spheres/store/reconciler` provides functions for controlling how a
state token updates as its value changes. [Docs](Reconcilers)


## Getting Started

Spheres is a node package for writing browser-based web applications using Typescript,
so to really get started you'll need some way to package up, build, and run your
application in the browser.

We recommend using [vite](https://vitejs.dev) as your build tool and dev
web server.

While there are many ways to setup a project with vite, you can get started
quickly by using the `vanilla-ts` vite template to create a typescript project.

```
npm create vite@latest my-spheres-app -- --template vanilla-ts
```

Within the `my-spheres-app` directory, install spheres:

```
$ npm install --save spheres
```

Then replace `src/main.ts` with a `spheres/view` program. You can use the example
below for reference.

Enjoy!


## Example

Here's a simple counter app:

```
import { HTMLBuilder, renderToDOM } from "spheres/view";
import { container, update, createStore } from "spheres/store";

const clickCount = container({ initialValue: 0 })

function counter (root: HTMLBuilder) {
  root.main(el => {
    el.children
      .p(el => {
        el.config.dataAttribute("counter-text")
        el.children.textNode((get) => `Clicks: ${get(clickCount)}`)
      })
      .button(el => {
        el.config.on("click", () => update(clickCount, (count) => count + 1))
        el.children.textNode("Count!")
      })
  })
}

renderToDOM(createStore(), document.getElementById("app")!, counter)
```

Find [more examples here](https://github.com/brian-watkins/spheres/tree/main/examples).
