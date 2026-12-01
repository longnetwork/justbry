# DOM morphing

`DomMorph` allows the server-side component tree to be modified and changes to be delivered to an already loaded page without a complete repeated HTML rendering in the browser.

## Basic principle

```python
from justbry.dommorph import DomMorph, Cmp


message = Cmp('text', 'Waiting')
page = DomMorph(
    Cmp('p')(
        Cmp('b')('Status: '),
        message,
    )
)
```

After modifying the server-side object, an update must be invoked explicitly:

```python
message.text = 'Operation completed'
await page.update()
```

Simply assigning `message.text = ...` does not itself send a network request. This allows several changes to be made first and then sent as one accumulated update.

## What happens during `update()`

For each active WebSocket connection, the server:

1. checks whether the `<body>` hash has changed;
2. creates a snapshot of the current tree;
3. compares it with the state previously sent to the specific browser;
4. builds a list of differences;
5. removes duplicate operations;
6. serializes and compresses the result;
7. sends it through WebSocket;
8. after successful delivery, records the socket's new state.

If there are no active sockets or the tree has not changed, no update is sent. The method returns an indication of whether any updates were performed.

## Types of morphing operations

The internal comparison uses several types of changes:

| Operation | Purpose |
|---|---|
| `outerHTML` | Replace an entire element, for example when the tag type changes. |
| `attrs` | Update attributes and selected browser properties. |
| `innerHTML` | Replace an element's contents. |
| `remove` | Remove an element. |
| `afterbegin` | Add elements at the beginning. |
| `beforeend` | Add elements at the end. |

For long lists, the framework attempts to recognize insertion at the beginning or end and removal from the edges. If this optimization cannot be preserved, the parent's contents are updated.

These are implementation details: application code modifies regular `Cmp` objects rather than constructing a diff manually.

## Changing text and attributes

```python
status_text.text = 'Running'
button.attrs.disabled = True
button.attrs.classes = 'button is-warning'

await page.update()
```

The structure can also be changed:

```python
items.add(Cmp('li')('New item'))
del items[0]

await page.update()
```

## `dirty()` and browser properties

Not every displayed element state is conveniently expressed through a regular HTML attribute. For example, the current value of a `textarea` or the `textContent` property often needs to be set directly in the browser.

Use `dirty()` for this:

```python
output.dirty(value='New value')
await page.update()
```

Or:

```python
notification.dirty(textContent='<b>Done</b>')
await page.update()
```

The passed parameters are placed in an internal property set that the browser morpher applies through `setattr` to the located element.

Calling without parameters is also allowed:

```python
button.dirty()
await page.update()
```

It marks the component for guaranteed processing of its update.

For regular changes to text, attributes, or child nodes, `dirty()` is usually not required.

## Updating through a component

If a component is already in a `DomMorph` or `DomReact` tree, there is no need to save a separate root reference in every function:

```python
message.text = 'Done'
await message.update()
```

`Cmp.update()` finds the root DOM and calls its `update()`. For a tree without morphing support, such a call does not update the page.

## Recommendations for dynamic DOM structure

### Wrap dynamic text

Text nodes do not have their own HTML element through which the browser could update them selectively. Therefore, a neutral container is useful for frequently changing text:

```python
value = Cmp('text', '0')
counter = Cmp('span')(value)
```

This also makes the structure clearer and reduces the need to update the contents of a larger parent.

### Keep identifiers stable

Do not change component `id` values unnecessarily. It is especially undesirable to plan complex identifier changes and dependent content changes in the same update.

### Modify the tree before calling `update()`

```python
# Several changes:
title.text = 'New title'
items.add(Cmp('li')('Added'))
panel.attrs.classes = 'box is-active'

# One synchronization point:
await page.update()
```

### Remember the shared object

If one `DomMorph` is used by multiple pages, its tree is shared server-side state. An update can be broadcast to all active connections for that DOM. For individual state, create a separate object in the page handler.

## Background tasks

Morphing can be invoked not only from an event handler but also from a background coroutine:

```python
async def worker():
    while True:
        await asyncio.sleep(1)
        message.text = 'Next iteration'
        await page.update()
```

A complete example with task startup and shutdown through `lifespan` is provided in [examples.md](examples.md).

## Navigating to another URL

`DomMorph` and `DomReact` support server-initiated navigation:

```python
await page.locate('/next')
```

The method sends a command to active sockets, after which the browser performs navigation. This is convenient, for example, after a successful form submission.

## What morphing does not replace

- It does not make `DomHtml` automatically updatable: `DomMorph` or `DomReact` is required.
- It does not replace local browser code where contacting the server is unnecessary.
- It does not transfer DOM state between different server processes.
- It does not require `response()` to be called again after every change: use `update()` for updates.
