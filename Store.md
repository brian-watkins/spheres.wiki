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
persisted by the storage system, the container's meta state will be `pending`.
If the storage system fails to persist the message, then the meta state
will be `error`; if it succeeds, the meta state will be `ok`. Meta State can
be referenced in reactive calculations just like any other State Token.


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

First, `ContainerHooks` offer the ability to
run storage mechanisms when a Container is first registered with the
Store and each time it receives a new message. These storage mechanisms
can set the Meta state of the container and eventually, after the mechanism
is complete, pass on a value to be represented by the container.

Second, a `Command` is a special token that defines a message that can be
sent directly to the storage system and handled by a `CommandManager`. A
`CommandManager` can set the Meta state and provide values to any Supplied
State.

Storage system details are defined on the store via the `useContainerHooks`
and `useCommand` methods.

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
  update: (message, current) => {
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
initialize(store, counter, ({ supply }) => {
  supply(Number(localStorage.getItem("counter-value") ?? 0))
})

useEffect(store, {
  run: (get) => {
    const counterValue = get(counter)
    localStorage.setItem("counter-value", counterValue.toString())
  }
})
```

The `initialize` function provides an opportunity to set the initial
value of the container in a store -- here we set it to the value that's found in
local storage. We also register an effect with the store that persists
the counter value in local storage upon each update.

In this way, we can add persistence via the browser's
localStorage without changing the logic of our application.


## API

### Get State Values

```
type GetState = <T, M>(state: State<T, M>) => T
```

The `GetState` type refers to a function that can be called with a state
token to get its value. It is used throughout the API.

### State Tokens

Use `derived`, `supplied`, and `container` to create state tokens. Each function
takes an initializer with token-specific properties. All token initializers share
one optional property: `name`. 
- Set the `name` property to identify the token for debug purposes. The value of
`name` will be included in the result of `token.toString()`

Token specific initializers are explained below:

#### Derived State

```
interface DerivedStateInitializer<T> {
  name?: string
  query: (get: GetState) => T
}

function derived<T>(initializer: DerivedStateInitializer<T> | ((get: GetState) => T)): DerivedState<T>
``` 

The `query` attribute is required and defines a *reactive* calculation on
other state tokens. This calculation will be run any time one of the referenced
state tokens come to represent a new value. Either provide the query to the
`derived` function directly or as part of a `DerivedStateInitializer`.

#### Meta State

Meta state is used to convey information from the storage syatem *about*
supplied state or a container. Program authors do not create Meta state directly
but may reference it in from a reactive query or an effect.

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


#### Supplied State

```
interface SuppliedStateInitializer<T> {
  name?: string
  initialValue: T
}

function supplied<T, M = any, E = any>(initializer: SuppliedStateInitializer<T>): SuppliedState<T, M, E>
```

Set the `M` and `E` types in order to properly type the supplied state's Meta state.

`SuppliedState` has one attribute: `meta` that provides access to the state's meta token.


#### Container

```
export interface UpdateResult<T> {
  value: T
  message?: StoreMessage<any>
}

interface ContainerInitializer<T, M> {
  name?: string
  initialValue: T,
  update?: (message: M, current: T) => UpdateResult<T>
}

function container<T, M = T, E = any>(initializer: ContainerInitializer<T, M>): Container<T, M, E>
```

Define an `update` function if this container should accept messages of type
`M` that it will convert to values of type `T` and return along with an
optional `StoreMessage`. An `update` function is optional.

`Container` has one attribute: `meta` that provides access to the state's
meta token.


### Store

```
class Store {
  dispatch(message: StoreMessage<any>)
}

function createStore(id?: string): Store
```

Use the `createStore` function to create a Store. Provide an optional id
to identify this store in case there are multiple; this is useful only when
serializing and deserializing data for multiple stores.

Use the Store's `dispatch` method to send messages to the Store -- objects of type
`StoreMessage`. There are several cases of `StoreMessage`:


#### WriteMessage

```
write<T, M = T>(container: Container<T, M>, value: M): WriteMessage<T, M>
```

Generate a `WriteMessage` with the `write` function. Use this to send a
message to a Container.


#### UpdateMessage

```
update<T, M = T>(container: Container<T, M>, generator: (current: T) => M): UpdateMessage<T, M>
```

Generate an `UpdateMessage` with the `update` function. Use this to send a
message to a container that will write a new message to the container based
on its current state.


#### ResetMessage

```
reset<T, M = T>(container: Container<T, M>): ResetMessage<T, M>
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
batch(messages: Array<StoreMessage<any>>): BatchMessage
```

Generate a `BatchMessage` with the `batch` function. Use this to dispatch
many messages to the Store at once. The messages will be processed by the
Store in the sequence specified.


#### UseMessage

```
function use(rule: (get: GetState) => StoreMessage<any> | undefined): UseMessage
```

Generate a `UseMessage` with the `use` function. Use this to generate an
arbitrary message based on querying the store (via the `GetState` function).
The generated message will be dispatched to the store immediately after
the `UseMessage` is processed.


### Configuring the Store

There are several functions that allow for initializing the store, adding hooks,
defining commands and effects.


### Initialization

```
interface Initializer<T, M, E = unknown> {
  get: GetState
  supply(value: T): void
  pending(message: M): void
  error(reason: E, message: M): void
}

function initialize<T, M, E, S>(store: Store, container: Container<T, M, E>, initializer: (actions: Initializer<T, M, E>) => S): S
```

Use the `initialize` store method to set the initial value of a
container in a store. If the initializer function returns a promise then the
entire `initialize` call will return a promise and so can be awaited:

```
await initialize(store, myContainer, async (actions) => {
  const someResult = await fetchSomething()
  actions.supply(someResult)
})
```


### Hooks

Use hooks to interact with the lifecycle of a container.

#### StoreHooks

```
interface StoreHooks {
  onRegister(container: Container<any>): void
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
  onWrite?(message: M, actions: WriteHookActions<T, M, E>): void
}

function useContainerHooks<T, M, E>(store: Store, container: Container<T, M>, hooks: ContainerHooks<T, M, E>): void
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
run to invoke the command with the resulting message every time one of the
referenced state tokens comes to represent a new value.

Call the `useCommand` function to register a `CommandManager`
for a particular `Command` in a Store.

```
interface CommandActions {
  get<T, M>(state: State<T, M>): T
  supply<T, M, E>(state: SuppliedState<T, M, E>, value: T): void
  pending<T, M, E>(state: SuppliedState<T, M, E>, message: M): void
  error<T, M, E>(state: SuppliedState<T, M, E>, reason: E, message: M): void
}

interface CommandManager<M> {
  exec(message: M, actions: CommandActions): void
}

function useCommand<M>(store: Store, command: Command<M>, handler: CommandManager<M>): void
```

A `CommandManager` implements one method, `exec`, that is called whenever the
associated command is invoked. A `CommandManager` can get the value of other
state tokens, and set the value or meta status of SuppliedState.

A `CommandManager` may dispatch arbitrary messages to the Store by capturing
a reference to the Store and calling `dispatch` explicitly.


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
function that defines a *reactive* query. The `init` function is run immediately
when the Effect is registered with the store via `useEffect`. The `run` function will be
executed any time the state tokens referenced in the definition come to
represent a new value.


### Token Value Serialization

```
function serialize(store: Store, map: Map<string, State<any>>): string
function deserialize(store: Store, map: Map<string, State<any>>): void
```

For applications that render views on the server, the data used in rendering
those views must be synced with the client on page load if those same views
are to be activated on the client.

Use the `serialize` function to create a string of Javascript code that
represents the values associated with the tokens referenced in the provided
map. In a typical setup, you should include this string in a `script` tag
in the server-rendered HTML, so that it can be processed by the browser
when the HTML is loaded. Once this javascript is processed by the browser,
call the `deserialize` function with the same token map to populate the
Store with the serialized values for those tokens.

Note that the value of the string key in the map for a token doesn't matter --
it only needs to be the same on the client and the server to match the
serialized value with the correct token.
