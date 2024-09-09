# Spheres

Write browser-based web applications using Typescript. Spheres features:
- state management that separates application logic from state storage details
- a declarative view framework that supports fine-grained reactive updates

Check out this wiki for the documentation.
- [spheres/store](./Store.md)
- [spheres/view](./View.md)

## Example

Here's a simple counter app:

```
import { renderToDOM } from "spheres/view";
import { container, update, Store } from "spheres/store";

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

renderToDOM(new Store(), document.getElementById("app"), counter)
```

Find [more examples here](https://github.com/brian-watkins/spheres/tree/main/examples).


## Getting Started

Spheres is a node package for writing browser-based web applications using Typescript,
so to really get started you'll need some way to package up, build, and run your
application in the browser.

We recommend installing [vite](https://vitejs.dev) to use as your build tool and dev
web server.

You can create a new project with typescript using the `vanilla-ts` template, like so:

```
npm create vite@latest my-spheres-app -- --template vanilla-ts
```

Within the `my-spheres-app` directory, install spheres:

```
$ npm install --save spheres
```

Then replace `src/main.ts` with a `spheres/view` program. You can use the example
above for reference. 

Finally, enjoy!