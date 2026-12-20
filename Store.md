# spheres/store

Separate application logic from state storage details to write simpler programs.

## Introduction

`spheres/store` asks you to think of your program from two perspectives: the
*application logic* and the *storage system*. 

The application logic refers to all the rules and relationships among
program state.

The storage system defines how program state is fetched or persisted beyond
the context of a particular invocation of a program.


### Application Logic

First, think of your program as a set of rules expressed
in terms of *State Tokens*. A State Token is an object that contains information
about a value. When a State Token is registered with a Store, that token
will come to represent a particular value, which may (or may not) change
over time.

There are four kinds of State Token: Derived state, Containers, Supplied state,
and Meta state.

**Derived State** represents the result of a *reactive* calculation on
the values represented by other State Tokens. That is to say, if any of the
values represented by the State Tokens composing this calculation change,
then the value represented by the Derived State Token will also change.

**Containers** represent program *input*. All containers have an initial
value, and the value they represent changes as *messages* referencing the
container are written to the Store. The simplest message is just a new
value of the appropriate type, but containers may have an `update` function
that takes a message of some type and generates a new value based on the
current value.

**Supplied State** represents read-only values that are supplied by
the storage system, with the exception of an initial value that is
supplied as part of the Supplied State definition.

**Meta State** represents a value that describes the current state of some
Supplied State or Container, with respect to the storage system that governs it.
Meta State has three possible values: `ok`, `pending`, `error`. So, if the
message written to a container is currently in the process of being
persisted by the storage system, the container's meta state should be `pending`.
If the storage system fails to persist the message, then the meta state
should be `error`; if it succeeds, the meta state will be `ok`. Meta State can
be referenced in reactive calculations just like any other State Token.
Get the meta state token for a container or Supplied State via the `meta`
function.


### Storage System

Most programs rely on some sort of system that facilitates loading
state from the world outside the program -- this could be any thing
from random values, to the current time, to domain specific content,
to state that was generated during a previous program run and persisted
for future use. We will refer to this system as the *storage* system,
even though it may provide values that are not technically 'stored',
because most of the time this system exists to provide the program
with a mechanism for persisting data between program runs.

`spheres/store` offers two methods for defining implementation details
for the storage system.

First, *hooks* offer the ability to run storage mechanisms during the lifecycle
of a Container: `StoreHooks` run when any Container is first registered with the
Store, and `ContainerHooks` run each time a particular Container receives a new
message. These storage mechanisms can set the Meta state of the container and
eventually, after the mechanism is complete, pass on a value to be represented
by the container.

Second, a `Command` is a special token that defines a message that can be
sent directly to the storage system and handled by a `CommandManager`. A
`CommandManager` can set the Meta state and provide values to any Supplied
State.

Storage system details are defined on the store via the `useHooks`,
`useContainerHooks`, and `useCommand` functions.

A program using `spheres/store` is not required to define any details about
a storage system. If no storage system is defined, program state will remain in
memory during a program's execution; once the program ends, all state will be lost.


## An Example

Consider a counter app. We could represent the logic of this program with
one Container that starts with an initial value of 0 and has an update function
that increments the count when receiving an `increment` message.

```
const counter = container({
  initialValue: 0,
  update: (message: string, current) => {
    if (message === "increment") {
      return { value: current + 1 }
    } else {
      return { value: current }
    }
  }
})
```

When we want to update the container, we write a message referencing
the counter to the store.

```
const store = createStore()
store.dispatch(write(counter, "increment"))
store.dispatch(write(counter, "increment"))
store.dispatch(write(counter, "increment"))
```

Now the value represented by the counter token will be 3. But how do we
do anything with this value? We can define an *effect* on the store that
logs the current counter value:

```
useEffect(store, {
  run: (get) => console.log(`Count: ${get(counter)}`)
})
```

Now, each time the store receives a new message to increment the counter,
the effect will run and print the new counter value to the console.

Great! We have a counter app, but the counter value will be lost when the
program ends. We can fix that by adding details about a storage system.
We'll use local storage to persist the counter value:

```
const store = createStore({
  init: async ({ supply }) => {
    supply(counter, Number(localStorage.getItem("counter-value") ?? 0))
  }
})

useEffect(store, {
  run: (get) => {
    const counterValue = get(counter)
    localStorage.setItem("counter-value", counterValue.toString())
  }
})
```

The `init` function provides an opportunity to set the initial
value of containers in a store -- here we set the counter to the value that's
found in local storage. We also register an effect with the store that persists
the counter value in local storage upon each update.

In this way, we can add persistence via the browser's
localStorage without changing the logic of our application.


## API

### Get State Values

```
type GetState = <T>(state: State<T>) => T
```

The `GetState` type refers to a function that can be called with a state
token to get its value. It is used throughout the API.

### State Tokens

Use `derived`, `supplied`, and `container` to create state tokens. Each function
takes an initializer with token-specific properties. All token initializers share
two optional properties: `name` and `reconciler`.
- Set the `name` property to identify the token for debug purposes. The value of
`name` will be included in the result of `token.toString()`
- Set the `reconciler` property to decide how much of the token's current value
should be kept when it takes on a new one. This is how you keep a token holding
an array or an object from publishing when its new value is equivalent to the
old one. See [Reconcilers](Reconcilers).

Token specific initializers are explained below:

#### Derived State

```
interface DerivedStateInitializer<T> {
  name?: string
  query: (get: GetState) => T
  reconciler?: Reconciler<T>
}

function derived<T>(initializer: DerivedStateInitializer<T> | ((get: GetState) => T)): DerivedState<T>
``` 

The `query` attribute is required and defines a *reactive* calculation on
other state tokens. This calculation will be run any time one of the referenced
state tokens come to represent a new value. Either provide the query to the
`derived` function directly or as part of a `DerivedStateInitializer`.

#### Meta State

Meta state is used to convey information from the storage system *about*
supplied state or a container. Program authors do not create Meta state directly
but may reference it from a reactive query or an effect.

Meta state is of type `State<Meta<M,E>>` where the `Meta` type is defined as follows:

```
interface PendingMessage<M> {
  type: "pending"
  message: M
}

interface OkMessage {
  type: "ok"
}

interface ErrorMessage<M, E> {
  type: "error"
  message: M
  reason: E
}

type Meta<M, E> =  OkMessage | PendingMessage<M> | ErrorMessage<M, E>
```

When supplying a value for Meta state -- in a `CommandManager`, for example --
use the `ok`, `pending`, and `error` functions to create these objects:

```
supply(meta(suppliedStateToken), pending())
supply(meta(suppliedStateToken), error("Something went wrong!"))
```


#### Supplied State

```
interface SuppliedStateInitializer<T> {
  name?: string
  initialValue: T
  reconciler?: Reconciler<T>
}

function supplied<T, E = any>(initializer: SuppliedStateInitializer<T>): SuppliedState<T, E>
```

Set the `E` type in order to properly type the `reason` for an error in the
supplied state's Meta state.

To access the Meta state token associated with a `SuppliedState` use the `meta` function
like so `meta(suppliedStateToken)`.


#### Container

```
export interface UpdateResult<T> {
  value: T
  message?: StoreMessage<any>
}

interface StateWithCells {
  cell<S>(initial: S): Cell<S>
}

interface ContainerInitializer<T, M> {
  name?: string
  initialValue: T | ((this: StateWithCells, get: GetState) => T)
  update?: (this: StateWithCells, message: M, current: T) => UpdateResult<T>
  reconciler?: Reconciler<T>
}

function container<T, M = T, E = any>(initializer: ContainerInitializer<T, M>): Container<T, M, E>
```

The `initialValue` may be a function, which can use the value of other state
tokens. The function runs each time the container is initialized in a store and
each time the container is reset, so the initial value is created fresh for every
store. It is not a *reactive* query: the container will not change when the state
tokens it references come to represent new values.

Define an `update` function if this container should accept messages of type
`M` that it will convert to values of type `T` and return along with an
optional `StoreMessage`. An `update` function is optional.

To access the Meta state token associated with a `Container` use the `meta` function
like so `meta(containerToken)`.


#### Cells

Sometimes the value of a container is made up of parts that change independently,
like a form with many fields or a list of records. Use a `Cell<T>` for each part
that should be independently subscribable and writable.

Create cells by calling `this.cell` inside a container's `initialValue` or `update`
function:

```
const people = container<Array<Cell<string>>, string>({
  initialValue() {
    return [this.cell("Cool Dude")]
  },
  update(name, current) {
    return { value: [...current, this.cell(name)] }
  }
})
```

Note that these must be written as methods or regular functions. An arrow function
does not have access to `this.cell`.

Use the container's `at` function to reference a cell:

```
const firstPerson = people.at(list => list[0])

store.dispatch(write(firstPerson, "Awesome Person"))
```

Writing to a cell does not notify subscribers of the container itself.

When an `update` function returns a new value, reuse the existing cells from the
current value and only create cells for new data. That way, anything that depends
on the existing cells stays connected to them.


### Nested State

```
at<S extends State<any>>(locator: (value: T) => S): StateReference<S>
```

The value represented by a state token may itself contain state tokens or cells.
Use the `at` function -- available on containers, supplied state, and derived
state -- to get a `StateReference` to the nested state. The reference can be used
like the state it locates: read it in a reactive query or, if the nested state
is writable, write messages to it.

```
const name = container({ initialValue: "Cool Dude" })
const leader = supplied({ initialValue: { name } })

useEffect(store, {
  run: (get) => console.log(get(leader.at(person => person.name)))
})
```

A `StateReference` follows the outer token. If the outer token comes to represent
a value with different nested state, then the reference will switch to that state.

A `StateReference` has an `at` function too, so calls can be chained to reach more
deeply nested state. The function passed to `at` may also return a Meta state
token: `leader.at(person => meta(person.name))`.


### Collections

```
interface CollectionInitializer<Key, S extends State<any>> {
  name?: string
  generator: (id: Key) => S
}

function collection<Key, S extends State<any>>(
  initializer: CollectionInitializer<Key, S> | ((id: Key) => S)
): Collection<Key, S>

class Collection<Key, S extends State<any>> {
  token(key: Key): StateTokenHandle<S>
}
```

Use a `collection` to create state tokens on demand, one for each key.

```
const scores = collection((playerId: string) => container({ initialValue: 0 }))

store.dispatch(write(scores.token("player-1"), 27))
```

The `token` function returns a `StateTokenHandle`, which can be used like the token
it stands for: read it, write to it, reset it, or pass it to `meta` or
`useContainerHooks`. It also has an `at` function for referencing nested state.

The generator creates a token the first time its key is used in a store. Each store
has its own tokens, so a generator may run more than once for the same key and
should depend only on that key. And since `token` returns a new handle each time
it's called, don't compare handles to determine if they refer to the same state.

When a collection is defined inside a view function, its tokens are discarded when
that view is removed.


### Split

```
function split<T>(list: State<Array<T>>, key: (item: T) => string): State<Array<State<T>>>
```

Use `split` to turn a state token for a list of items into a state token for
a list of state tokens, one per item. The resulting list changes only when items
are added, removed, or reordered. When the contents of an item change, only the
state token for that item is updated.

The `key` function must return a unique value for each item. The state tokens for
each item are read-only; to change an item, write to the original list.

This is especially useful for rendering lists. See [subviews](View#subviews)
for an example.


### Store

```
export interface StoreInitializerActions {
  get: GetState
  supply<T>(container: PublishableState<T>, value: T): void
}

export interface StoreOptions {
  id?: string
  init?: (actions: StoreInitializerActions, store: Store) => Promise<void>
}

class Store {
  dispatch(message: StoreMessage<any>)
  initialized: Promise<void>
}

function createStore(options: StoreOptions = {}): Store
```

Use the `createStore` function to create a Store. Provide an optional id
to identify this store in case there are multiple; this is useful only when
serializing and deserializing data for multiple stores.

Provide an `init` function to set the initial value of containers or supplied
state in the store. Use the `Store.initialized` promise to await for
initialization to complete.

Values supplied before the first `await` in the `init` function are available as
soon as `createStore` returns.

Use the Store's `dispatch` method to send messages to the Store -- objects of type
`StoreMessage`. There are several cases of `StoreMessage`:


#### WriteMessage

```
write<T, M>(state: WritableState<T, M>, value: M): WriteMessage<T, M>
```

Generate a `WriteMessage` with the `write` function. Use this to send a
message to a Container, or to a writable reference like a cell or a token from
a collection.


#### UpdateMessage

```
update<T, M>(state: WritableState<T, M>, generator: (current: T) => M): UpdateMessage<T, M>
```

Generate an `UpdateMessage` with the `update` function. Use this to send a
message to a container that will write a new message to the container based
on its current state.


#### ResetMessage

```
reset<T>(container: ResettableState<T>): ResetMessage<T>
```

Generate a `ResetMessage` with the `reset` function. Use this to reset
a Container to its initial value.


#### RunMessage

```
run(effect: () => void): RunMessage
```

Generate a `RunMessage` with the `run` function. Use this to run an
arbitrary function. Useful to sequence changes when using BatchMessages.


#### BatchMessage

```
batch(messages: ReadonlyArray<StoreMessage<any>>): BatchMessage
```

Generate a `BatchMessage` with the `batch` function. Use this to dispatch
many messages to the Store at once. The messages will be processed by the
Store in the sequence specified and applied together in one update. In
other words, any effects will only be triggered once when a batch is
processed, even if they depend on multiple values changed as part of the
batch.


#### UseMessage

```
function use(rule: (get: GetState) => StoreMessage<any> | undefined): UseMessage
```

Generate a `UseMessage` with the `use` function. Use this to generate an
arbitrary message based on querying the store (via the `GetState` function).
The generated message will be dispatched to the store immediately after
the `UseMessage` is processed.


#### ExecMessage

```
exec<M>(command: Command<M>, message: M): ExecMessage<M>
```

Generate an `ExecMessage` with the `exec` function. Use this to send a message
to the `CommandManager` registered for a [Command](#commands). If the command
does not take a message, just provide the command: `exec(myCommand)`.


### Configuring the Store

There are several functions that allow for configuring the store by defining hooks,
commands, and effects.

### Hooks

Use hooks to interact with the lifecycle of a container.

#### StoreHooks

```
interface RegisterHookActions {
  get: GetState,
  supply(value: any): void
  pending(value?: any): void
  error(reason: any, value: any): void
}

export interface StoreHooks {
  onRegister(container: Container<any>, actions: RegisterHookActions): void
}

function useHooks(store: Store, hooks: StoreHooks): void
```

Register `StoreHooks` via the `useHooks` function in order to run
some function whenever a container is registered with the store. This
is useful to attach `ContainerHooks` at runtime.


#### ContainerHooks

```
interface WriteHookActions<T, M, E> {
  get: GetState
  ok(value: M): void
  pending(value: M): void
  error(reason: E, value: M): void
  current: T
}

interface ContainerHooks<T, M, E = unknown> {
  onWrite(message: M, actions: WriteHookActions<T, M, E>): void
}

function useContainerHooks<T, M, E>(store: Store, container: Container<T, M, E> | StateTokenHandle<Container<T, M, E>>, hooks: ContainerHooks<T, M, E>): void
```

Register `ContainerHooks` for a particular Container in a Store via the
`useContainerHooks` function.
- The `onWrite` hook is run whenever a *message* is written to the container
by dispatching a message to the Store.


### Commands

Commands are used to represent messages sent from the application logic
to the storage system.

Generate a command using the `command` function:

```
interface CommandInitializer<M> {
  trigger?: (get: GetState) => M
}

function command<M>(initializer: CommandInitializer<M> = {}): Command<M>
```

A `Command<M>` typically just serves as a way to capture type information
about the message (the `M` type) that must be passed when invoking it
with the `exec` StoreMessage.

Use the optional `trigger` attribute to define a *reactive* query that will
run to invoke the command with the resulting message when the command is registered
via `useCommand` and then every time one of the referenced state tokens comes to
represent a new value.

Call the `useCommand` function to register a `CommandManager`
for a particular `Command` in a Store.

```
interface CommandActions {
  get<T>(state: State<T>): T
  supply<T>(state: PublishableState<T>, value: T): void
  dispatch(message: StoreMessage): void
}

interface CommandManager<M> {
  exec(message: M, actions: CommandActions): void
}

function useCommand<M>(store: Store, command: Command<M>, handler: CommandManager<M>): void
```

A `CommandManager` implements one method, `exec`, that is called whenever the
associated command is invoked. A `CommandManager` can get the value of other
state tokens, supply values to SuppliedState or Meta state, and dispatch messages
to the Store.


### Effects

```
export interface ReactiveEffectHandle {
  unsubscribe(): void
}

interface ReactiveEffect {
  init?: (get: GetState) => void
  run: (get: GetState) => void
}

function useEffect(store: Store, effect: ReactiveEffect): ReactiveEffectHandle
```

Use `ReactiveEffects` to perform side effects on state changes.

Register a `ReactiveEffect` with a Store via the `useEffect` function, which returns
a `ReactiveEffectHandle` that provides a method for unsubscribing the effect from
future updates.

A `ReactiveEffect` implements an optional `init` function and a required `run`
function. Both are *reactive* queries: `run` will be executed any time the state
tokens referenced by the most recent query come to represent a new value.

When the effect is registered with the store via `useEffect`, the `init` function is
run immediately. If there is no `init` function, then the `run` function is run
immediately instead. So, provide an `init` function if the side effect should only
occur on subsequent changes. In that case, be sure to reference the relevant state
tokens in `init`, since that's what subscribes the effect to them:

```
useEffect(store, {
  init: (get) => { get(counter) },
  run: (get) => console.log(`Count changed: ${get(counter)}`)
})
```
