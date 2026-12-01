# Components and HTML

`Cmp` is the primary way to describe HTML in JustBry. A component is simultaneously a tag, a tree node, and an object that can be modified after the initial rendering.

## Creating a tree

Nesting is defined by calling a component as a function:

```python
from justbry.domhtml import Cmp


card = Cmp('article', classes='box')(
    Cmp('h2')('Title'),
    Cmp('p')(
        'Text with a ',
        Cmp('a', href='/details')('link'),
        '.',
    ),
)
```

Calling `card(...)` adds child nodes and returns the component itself. The equivalent method is `add()`:

```python
card.add(
    Cmp('footer')('Card footer'),
)
```

For convenience, components can be saved in variables directly while building the tree:

```python
page_body = Cmp('main')(
    title := Cmp('h1')('Dashboard'),
    status := Cmp('span')('Ready'),
)
```

Later, `title`, `status`, and their child nodes are available.

## Local `Cmp` subclass and semantic references

Applications often use a small project-specific technique:

```python
from justbry.domreact import Cmp as _Cmp


class Cmp(_Cmp):
    pass
```

The base `Cmp` restricts the set of instance attributes through `__slots__`. Such a local subclass without its own `__slots__` gains a `__dict__`, so arbitrary Python attributes can be assigned to its instances. This is convenient for storing semantic references to nested elements:

```python
field = Cmp('div')(
    Cmp('input', type='text'),
    Cmp('p')(error_text := Cmp('text', '')),
)

field.error = error_text
field.error.text = 'Check the entered value'
```

Here, `field.error` is only a Python reference to a component, not an HTML attribute. HTML attributes are still modified through `field.attrs`.

References such as `form.error`, `form.button`, `widget.msg`, `navbar.langsel`, and others are stored in the same way. This is usually clearer and more robust than accessing nested elements by numeric indexes.

The same subclass is convenient for creating widgets with their own methods and an overridden `render()`. This pattern is optional: if arbitrary Python attributes and additional methods are not needed, the base `Cmp` can be used directly.

## Text nodes

A string added to a regular tag is converted into a text node:

```python
paragraph = Cmp('p')('Plain text')
```

A text node can also be created explicitly:

```python
message = Cmp('text', 'Initial value')
output = Cmp('span')(message)
```

This form is convenient for subsequent updates:

```python
message.text = 'New value'
```

For a text node, the `.text` property returns the original unescaped text and assigns a new value that will be escaped during the next rendering.

## Escaping

A positional string is treated as text and escaped:

```python
Cmp('p')('<b>This is text, not markup</b>')
```

Special characters will be represented safely in HTML.

For a text node, the `literal` keyword argument, or the `.literal` property, means raw content without escaping:

```python
Cmp('text', literal='<b>Ready-made HTML</b>')
```

Use this option only for trusted content. For user input, prefer `.text` or a regular positional string.

The contents of `script` and `style` are handled separately: strings inside these tags are not escaped like regular HTML text.

## Attributes

Attributes are passed as keyword arguments:

```python
button = Cmp(
    'button',
    type='button',
    classes='button is-primary',
    data_action='save',
    disabled=False,
)('Save')
```

Conversion rules:

| Python argument | HTML |
|---|---|
| `classes='button is-primary'` | `class="button is-primary"` |
| `data_action='save'` | `data-action="save"` |
| `aria_current='true'` | `aria-current="true"` |
| `disabled=True` | The boolean `disabled` attribute is present. |
| `disabled=False` | The attribute is omitted. |

Underscores in attribute names are replaced with hyphens. Values of regular string attributes are escaped.

### Modifying attributes

Use the `attrs` proxy:

```python
button.attrs.classes = 'button is-link'
button.attrs.disabled = True
button.attrs.data_action = 'update'
```

Reading works the same way:

```python
current_classes = button.attrs.classes
```

Modification through `attrs` prepares the tag's string representation again. Do not modify the internal attribute dictionary directly while expecting automatic re-rendering.

## Identifiers

If `id` is not specified, `Cmp` assigns it automatically:

```python
first = Cmp('div')()
second = Cmp('div')()
```

Automatic identifiers are needed primarily for morphing and event binding. If an element must be found by a browser script using a meaningful name, set `id` explicitly:

```python
status = Cmp('output', id='status')('Waiting')
```

```python
# Inside a text/python script:
from browser import document

element = document.getElementById('status')
```

For stable morphing, do not change `id` unnecessarily. The identifier participates in component comparison and in locating the element in the browser.

## Structure operations

`Cmp` supports basic list-like operations on child nodes:

```python
items = Cmp('ul')(
    Cmp('li')('First'),
)

items.add(Cmp('li')('Second'))
items.insert(0, Cmp('li')('New first'))

first_child = items[0]
items[0] = Cmp('li')('Replacement')

del items[-1]
items.clear()
```

`append()`, `remove()`, `clr()`, iteration, and `len()` are also available.

`clr()` clears the component and returns it, allowing a chain to be continued:

```python
items.clr().add(
    Cmp('li')('The only item'),
)
```

## Parent and root DOM

A component provides:

```python
component.parent  # Parent or None
component.childs  # List of child components
component.dom     # Top component of the tree
```

The parent connection is internal and weak. After a component is added to `DomMorph` or `DomReact`, the `update()` and `bind()` operations become available through its `.dom` property.

## Rendering

The main methods are:

| Method | Result |
|---|---|
| `render()` | Recursive component HTML with formatting newlines. |
| `outer()` | Complete component HTML without formatting newlines. |
| `inner()` | HTML of child components only. |

For a page, there is usually no need to create `HTMLResponse` manually:

```python
response = await page.response(request)
```

For a shared `DomHtml`, the method can be passed directly to a route:

```python
Route('/', page.response)
```

## Document configuration

`DomHtml` provides access to `head` elements. For example, the demos replace the default CSS as follows:

```python
page.head[page.head.childs.index(page.css)] = Cmp(
    'link',
    rel='stylesheet',
    href='/bulma.min.css',
)
```

Additional styles and scripts can be added in the usual way:

```python
page.head.add(
    Cmp('style')('''
        .status {
            font-weight: bold;
        }
    '''),
)
```

## `dirty()`, `update()`, and `bind()`

These methods connect a component to the capabilities of the root DOM:

- `dirty(**props)` marks the component and, when necessary, sets browser properties such as `value` or `textContent`;
- `await component.update()` invokes an update of the root `DomMorph` or `DomReact`;
- `component.bind(event_type, handler)` binds an event through the root `DomReact`.

Example for an element whose browser `value` property specifically needs to be set:

```python
textarea.dirty(value='Text to display')
await textarea.update()
```

For details, see [DOM morphing](morphing.md) and [Events](events.md).
