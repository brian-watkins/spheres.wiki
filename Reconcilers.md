# Reconcilers

```
import { reconcileArray, reconcileObject } from "spheres/store/reconciler"
```

## Introduction

When a state token is about to take on a new value, the store compares that
value to the current one. If they are the same, nothing happens. If they
differ, the token publishes and everything that depends on it runs again.

That comparison is by reference. And so, depending on how you update token values,
you could end up publishing new values when they are actually equivalent
to the old. Consider a derived state token that filters a list:

```
const visibleItems = derived({
  query: (get) => get(allItems).filter(item => !get(hidden).has(item.id))
})
```

Every time `allItems` or `hidden` changes, `filter` builds a brand new array.
Even if that array holds exactly the same items in exactly the same order, it
is a new array, so `visibleItems` publishes and every view bound to it updates.

A *reconciler* is a function that allows you to address this problem. It receives
both the current and the new value and returns a value of the same type.

```
type Reconciler<T> = (current: T, next: T) => T
```

The rule is simple: **if a reconciler returns the current value, the token does
not publish at all.** If it returns anything else, that becomes the token's new
value and listeners run as usual.

A reconciler never invents a value. It offers a chance to reuse as much (or all)
of the current value as possible so that subscribers only see values that really
have changed.

Spheres provides some built-in reconciler functions that should handle most
typical cases. In the example above, `filter` returns a new array, but the
elements inside it are the very same objects that are in `allItems`. So all we
need is a reconciler that checks whether the new array has the same elements
in the same order:

```
import { derived } from "spheres/store"
import { reconcileArray } from "spheres/store/reconciler"

const visibleItems = derived({
  query: (get) => get(allItems).filter(item => !get(hidden).has(item.id)),
  reconciler: reconcileArray()
})
```

Now when the filter produces an equivalent list, `visibleItems` does not
publish, and nothing that depends on it runs again.

Things get more expensive when the *elements* are recreated too. Consider a
derived token that maps each item to a new object:

```
const itemRows = derived({
  query: (get) => get(allItems).map(item => ({
    id: item.id,
    label: item.name,
    selected: get(selectedId) === item.id
  }))
})
```

Every update now produces new objects for every row, even for rows whose
contents are the same. `subviews` compares items by reference to decide whether
an item view can be kept, so without a reconciler, every row view rendered from
`itemRows` would be destroyed and recreated each time `selectedId` changes.

To fix this, the reconciler needs to match each new row with its current
counterpart and keep the current object when the two are equivalent:

```
import { reconcileArray, reconcileObject } from "spheres/store/reconciler"

const itemRows = derived({
  query: (get) => get(allItems).map(item => ({
    id: item.id,
    label: item.name,
    selected: get(selectedId) === item.id
  })),
  reconciler: reconcileArray({
    key: row => row.id,
    itemReconciler: reconcileObject<Row>()
  })
})
```

With this reconciler in place, now when `selectedId` changes, itemsRows will have a
new array where only the two elements whose `selected` field changed
are new objects. Every other element is the very same object as before, so
`subviews` recreates only the two views that actually changed. The same holds
when elements are added, removed, or reordered: elements that survived keep their
identity (because of the reconciler), and `subviews` just moves their associated views.

## API

### reconcileArray

```
type ItemKey = string | number

interface ReconcileArrayOptions<T> {
  key?: (item: T) => ItemKey
  itemReconciler?: Reconciler<T>
}

function reconcileArray<T>(options?: ReconcileArrayOptions<T>): Reconciler<Array<T>>
```

Use `reconcileArray` to reconcile a state token whose value is an array.

The `key` function determines how an element of the current array is selected
to be compared with an item from the new array. If no `key` function is
specified, then items are selected based on their position in the array.

The `itemReconciler` is a reconciler function to be applied to an element
and its counterpart selected from the current array -- when a counterpart
can be found for the element. If no `itemReconciler` is provided, then the 
default behavior is to return the current element, when a counterpart is
found.

If neither `key` or `itemReconciler` is provided, then the arrays are compared
by checking reference equality for each of their elements. If they all match
the current array is returned.

Here are some more details on how to use these options to construct a
reconciler that makes sense for your use case.


#### Matching by Key

Provide a `key` function when the elements of your array are recreated on every
update but carry some stable identity, like an id from a database. A key must be
a `string` or a `number`. Usually you will pair it with an `itemReconciler`:

```
reconcileArray({
  key: item => item.id,
  itemReconciler: reconcileObject<Item>()
})
```

Each element of the new array is matched against the current array by its key,
no matter where it appears, and the matched pair is passed to the
`itemReconciler`. If the reconciler finds them equivalent, the current element
is kept, so an element that merely moved keeps its identity. If its contents
changed, the element is reconciled, so its unchanged parts can be carried
forward. Elements with no counterpart are new and pass through untouched.

Matching by key does not hide a change in order. Once the new array is built,
it is compared with the current array position by position. If an element ended
up at a different index, the array counts as changed and the token publishes,
even though the element itself kept its identity.

Elements that share a key are matched one for one, in the order they appear, so
a duplicated key will never hand out the same element twice.

You can provide a `key` without an `itemReconciler`:

```
reconcileArray({ key: item => item.id })
```

But be careful: the default `itemReconciler` always keeps the current element,
so **any change to the contents of an element with a matching key is ignored**.
If `[{ id: 1, done: false }]` is replaced with `[{ id: 1, done: true }]`, the
token will not publish. Only use a `key` alone when an element's contents
never change once it has a given key.

#### Matching by Position

If you provide an `itemReconciler` but no `key`, elements are matched by
position instead:

```
reconcileArray({ itemReconciler: reconcileObject<Item>() })
```

This is appropriate when elements never move — a fixed set of rows whose
contents update in place. Note that position says nothing about identity, so if
elements *do* move, they will be reconciled against whatever happens to sit at
the same index. Provide a `key` when order can change.

#### Matching Nothing

With no options at all, `reconcileArray` only detects an array that was rebuilt
without actually changing:

```
reconcileArray()
```

This is the right choice when the elements are the very same objects from one
update to the next and only the array around them is new — which is exactly
what `filter` produces.

### reconcileObject

```
type FieldReconcilers<T> = {
  [K in keyof T]?: Reconciler<T[K]>
}

function reconcileObject<T extends object>(fields?: FieldReconcilers<T>): Reconciler<T>
```

Use `reconcileObject` to reconcile a state token whose value is an object. Each
field is reconciled on its own, and if every field comes out unchanged then the
current object is kept.

```
reconcileObject<Post>({
  author: reconcileObject<Author>(),
  tags: reconcileArray<string>()
})
```

A field with no reconciler of its own is compared by reference. There is no
implicit deep equality: nested values that were recreated with equal contents
count as changed unless you say how to compare them.

This means `reconcileObject()` with no fields is a shallow comparison of every
field, which is usually just what you want for a record of primitives.

Adding or removing a field counts as a change, even when every field that
remains still matches.

### useCurrent and useNext

```
const useCurrent: Reconciler<any>
const useNext: Reconciler<any>
```

Two trivial reconcilers, useful as building blocks. `useCurrent` always keeps
the current value and `useNext` always takes the new one.

`useCurrent` is the default `itemReconciler` for `reconcileArray`. As a field
reconciler it pins a field so that it is never updated again:

```
reconcileObject<Settings>({
  fontSize: useCurrent
})
```

### Composing Reconcilers

Both `reconcileArray` and `reconcileObject` return a plain `Reconciler`, and
both accept a `Reconciler` for their parts. So they nest to describe the shape
of whatever your token holds:

```
const reconcileGroups = reconcileArray<Group>({
  key: group => group.id,
  itemReconciler: reconcileObject<Group>({
    messages: reconcileArray<Message>({
      key: message => message.id,
      itemReconciler: reconcileObject<Message>()
    })
  })
})
```

Reorder the groups and edit a single message, and what you get back is: the
untouched groups by reference, a new object only for the group that changed,
its unchanged messages by reference, and a new object only for the message you
edited.

## Using split Instead

With a reconciler, when the contents of an item change, `subviews` will still recreate
the view for that item. If you'd like to keep the view and update only the parts that
depend on the change, use [split](Store#split) to create a state token for each item
in the list.

## When Not to Use a Reconciler

A reconciler walks your data on every update, so it is not free.

You do not need one for primitives — numbers, strings, and booleans are already
compared by value. You do not need one for a value that genuinely changes
completely on every update, since there would be nothing to carry forward.

Consider using a reconciler when you are using `map` or `filter` on an array,
or in other cases where updates to state might result in a brand new object
that could be structurally equivalent to the old.
