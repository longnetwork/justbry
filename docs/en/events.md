# Events and server-side handlers

`DomReact` adds browser event delivery to the server on top of morphing. The developer binds a Python handler to a component, and the framework injects the necessary browser code and registers the event route itself.

## Complete example: counter

```python
from justbry import Justbry, Route
from justbry.domreact import DomReact, Cmp


async def homepage(request):
    value = Cmp('text', '0')

    button = Cmp(
        'button',
        type='button',
        classes='button is-primary',
    )('Increase')

    dom = DomReact(
        Cmp('main', classes='container')(
            button,
            Cmp('span')(value),
        )
    )

    count = 0

    async def on_click(req):
        nonlocal count

        count += 1
        value.text = str(count)

        await dom.update()

    button.bind('click', on_click)

    return await dom.response(request)


app = Justbry(
    debug=True,
    routes=[
        Route('/', homepage),
    ],
)
```

Here:

- `DomReact` is created for a specific request;
- `count` belongs to this page instance;
- `button.bind()` is called after the button is added to the tree;
- `request.event` contains event information;
- `dom.update()` sends the new counter value to the browser.

## Binding methods

The preferred short form is:

```python
button.bind('click', on_click)
```

The equivalent call through the root DOM is:

```python
dom.bind(button, 'click', on_click)
```

The component must be in the tree of this `DomReact` and have an `id`. An automatically assigned identifier is suitable for this.

Different events can be bound:

```python
text_input.bind('input', on_input)
select.bind('change', on_change)
form.bind('submit', on_submit)
```

Multiple handlers may be added to one element. For a single DOM, they are executed in assignment order when the event type matches.

## Synchronous and asynchronous handlers

A handler can be a regular or asynchronous function:

```python
def local_handler(request):
    print(request.event.get('type'))
```

```python
async def remote_handler(request):
    # Asynchronous data processing.
    await dom.update()
```

If a handler modifies the page and must wait for the update to be sent, use `async def` and `await dom.update()`.

## Structure of `request.event`

The event is passed as a dictionary. The set of fields depends on the event type and element; the framework extracts a predefined set of properties rather than serializing an arbitrary browser object in full.

Typical access:

```python
async def on_click(request):
    event = request.event

    event_type = event.get('type')
    target = event.get('currentTarget', {})
    element_id = target.get('id')

    print(event_type, element_id)
```

The event can also include pointer coordinates, key information, element values, checkbox states, form data, a timestamp, browser language, and timezone offset.

`request.event` is set for the duration of handler execution and then removed. If the data is needed by a background task later, copy the necessary values in advance.

## Passing `data-*` attributes

The current element's `data-*` attributes are added to `currentTarget`.

Server-side description:

```python
save_button = Cmp(
    'button',
    type='button',
    data_action='save',
    data_record_id='42',
)('Save')
```

Handler:

```python
async def on_click(request):
    target = request.event.get('currentTarget', {})

    action = target.get('data-action')
    record_id = target.get('data-record-id')

    print(action, record_id)
```

The `data_record_id` parameter becomes `data-record-id` during rendering.

For complex data, JSON can be placed in `data-*` and parsed on the server with the standard `json.loads()`.

## Input fields

For an `input` event, the value is usually available in the current element data:

```python
async def on_input(request):
    target = request.event.get('currentTarget', {})
    current_value = target.get('value', '')

    preview_text.text = current_value
    await dom.update()
```

Binding:

```python
field = Cmp('input', type='text', classes='input')
field.bind('input', on_input)
```

## Forms

Form element data can be obtained through `currentTarget.elements`:

```python
async def on_submit(request):
    login = ''
    password = ''

    elements = request.event.get('currentTarget', {}).get('elements', [])

    for element in elements:
        if element.get('type') == 'text':
            login = element.get('value', '').strip()
        elif element.get('type') == 'password':
            password = element.get('value', '').strip()

    # Validation and further server-side processing.
```

In the demo pattern, the form is created with standard browser submission disabled:

```python
form = Cmp(
    'form',
    onsubmit='return false;',
)(
    Cmp('input', type='text', name='login'),
    Cmp('input', type='password', name='passw'),
    Cmp('input', type='submit', value='Log in'),
)

form.bind('submit', on_submit)
```

This prevents normal form navigation while the event is processed through the react channel.

## Updating after an event

A handler can modify any components available to it:

```python
async def on_click(request):
    status_text.text = 'Saved'
    save_button.attrs.disabled = True
    result_list.add(Cmp('li')('New record'))

    await dom.update()
```

If a browser property needs to be set:

```python
async def on_click(request):
    output.dirty(value='Operation result')
    await dom.update()
```

To navigate after the work is complete:

```python
await dom.locate('/')
```

## Custom events and the emitter pattern

Sometimes data appears in a browser script rather than in a standard user action. The following pattern is shown in `demo/react.py`:

1. A utility `script` element with `type='application/json'` and the name `emitter` is added to the DOM.
2. A browser Python function writes JSON to its `data-payload`.
3. The same script dispatches a `change` event on the element.
4. On the server, `emitter.bind('change', handler)` receives the event.
5. The handler reads `request.event['currentTarget']['data-payload']`.

This approach allows the existing react transport to be used for arbitrary browser data without creating a separate HTTP API.

## Shared DOM: important rule

For a `DomReact` created once and used by multiple requests, bind handlers once during initialization.

Do not repeatedly call `bind()` for the same shared tree on every request unless necessary: the list of server-side handlers grows, and one operation may be processed repeatedly.

For a DOM created inside `homepage(request)`, binding on every request is natural because a new tree and a new set of handlers are created each time.
