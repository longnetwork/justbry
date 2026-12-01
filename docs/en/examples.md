# Usage examples

The demos in the `justbry.demo` directory serve both as checks of framework mechanisms and as small learning examples. They are convenient to study in order of increasing architectural complexity.

## Running the demos

After installing the package from GitHub, run the commands from the project directory:

```bash
python -m uvicorn --log-level debug justbry.demo.bulma:app
python -m uvicorn --log-level debug justbry.demo.pico:app
python -m uvicorn --log-level debug justbry.demo.dom:app
python -m uvicorn --log-level debug justbry.demo.async:app
python -m uvicorn --log-level debug justbry.demo.morph:app
python -m uvicorn --log-level debug justbry.demo.mlist:app
python -m uvicorn --log-level debug justbry.demo.react:app
python -m uvicorn --log-level debug justbry.demo.widget:app
python -m uvicorn --log-level debug justbry.demo.corsess:app
python -m uvicorn --log-level debug justbry.demo.wnotify:app
```

Run one demo at a time, then open the address used by Uvicorn.

## What each demo shows

| Demo | Main topic |
|---|---|
| `bulma` | Static `DomHtml`, nested components, attributes, text, and escaping. |
| `pico` | The same static approach with different CSS and resource replacement in `head`. |
| `dom` | String scripts, functions, lambda, `@brython`, importing `auxbry`, and the Brython console. |
| `async` | Asynchronous `aio` tasks directly in the browser. |
| `morph` | Shared `DomMorph`, background task, changes to attributes, text, tags, and lists. |
| `mlist` | Morphing a large number of lists and adding/removing elements. |
| `react` | Buttons, checkbox, select, text input, keys, form, files, and the emitter pattern. |
| `widget` | Custom `HSplitter`/`VSplitter` components and the browser `resizer` module. |
| `corsess` | `DomReact`, login form, sessions, middleware, updates, and `locate()`. |
| `wnotify` | Self-injecting notification widget and browser observation of element changes. |

The `HSplitter`, `VSplitter`, `WNotify`, and `DomView` classes are defined in the demos themselves. They are examples of custom components, not a mandatory part of the package's public API.

## Example: background page updates

Below is a complete application with a shared `DomMorph`. The counter is changed by a server-side background task and updated in all active connections for this DOM.

```python
import asyncio
from contextlib import asynccontextmanager, suppress

from justbry import Justbry, Route
from justbry.dommorph import DomMorph, Cmp


counter_text = Cmp('text', '0')

page = DomMorph(
    Cmp('main', classes='container')(
        Cmp('h1')('Server-side counter'),
        Cmp('p')(
            'Current value: ',
            Cmp('b')(counter_text),
        ),
    )
)


@asynccontextmanager
async def lifespan(_app):
    async def tick():
        value = 0

        while True:
            await asyncio.sleep(1)

            value += 1
            counter_text.text = str(value)

            await page.update()

    task = asyncio.create_task(tick())

    try:
        yield
    finally:
        task.cancel()
        with suppress(asyncio.CancelledError):
            await task


app = Justbry(
    routes=[
        Route('/', page.response),
    ],
    lifespan=lifespan,
)
```

Important details:

- `page` is shared and created before route registration;
- `counter_text` is a separate text node inside `b`;
- the background task starts together with the application;
- the task is cancelled when the application stops;
- `update()` is called after the tree is modified.

## Example: browser module next to backend code

A server-side file can contain both the page description and the source of browser behavior:

```python
from justbry import Justbry, Route
from justbry.domhtml import DomHtml, Cmp


@DomHtml.brython
def frontend(start_text):
    from browser import document, timer

    output = document.getElementById('output')

    def change_text():
        if output:
            output.textContent = start_text

    timer.set_timeout(change_text, 500)


page = DomHtml(
    Cmp('output', id='output')('Waiting'),
    Cmp('script', type='text/python')(
        frontend('Text set by browser Python'),
    ),
)

app = Justbry(
    routes=[
        Route('/', page.response),
    ],
)
```

`frontend(...)` generates the script source. The timer and access to `document` are executed in the browser.

## Example: individual react page

For pages with their own state, it is convenient to create the DOM inside the HTTP handler:

```python
async def homepage(request):
    output_text = Cmp('text', '')
    field = Cmp('input', type='text', placeholder='Enter text')

    dom = DomReact(
        Cmp('div')(
            field,
            Cmp('p')(output_text),
        )
    )

    async def on_input(req):
        target = req.event.get('currentTarget', {})
        output_text.text = target.get('value', '')
        await dom.update()

    field.bind('input', on_input)

    return await dom.response(request)
```

No separate JavaScript file is required here: event binding, server-side processing, and updating are described in one place.

## Page as a class and request-dependent `response()`

For a page with its own state, it is convenient to inherit from the appropriate DOM class. The constructor builds the layout and registers handlers once, while `response()` prepares data for the current request:

```python
from justbry.domreact import DomReact, Cmp as _Cmp


class Cmp(_Cmp):
    pass


class DomView(DomReact):
    def __init__(self):
        super().__init__()

        self.status = Cmp('text', '')
        self.button = Cmp('button', type='button')('Check')

        self.body.add(
            Cmp('main')(
                self.button,
                Cmp('p')(Cmp('span')(self.status)),
            )
        )

        self.button.bind('click', self.check)

    async def check(self, _request):
        self.status.text = 'Done'
        await self.update()

    async def response(self, request=None):
        if request is not None:
            self.title.text = request.query_params.get(
                'title',
                'My page',
            )

        return await super().response(request)


async def homepage(request):
    return await DomView().response(request)
```

Important properties of this pattern:

- `super().__init__()` is called before accessing `body`, `head`, and other elements of the base document;
- `bind()` is executed after the component is added to the tree;
- for a `DomView` created on every request, handler registration in the constructor happens exactly once;
- the overridden `response()` must call the base implementation, which forms the response and registers the DOM in the morphing and event infrastructure;
- request-dependent values are set before calling the base `response()`.

For a shared `DomMorph` or `DomReact`, the initial HTML can be cached by the `body` hash. Therefore, do not expect every `response()` call to produce a new rendering, and do not modify `head` expecting a new version to be served immediately. Changes to the `body` of a shared object are shared state; for individual request-dependent content, a new DOM per request is preferable.

## Self-injecting widget pattern

The `wnotify` demo shows a more advanced approach:

1. The widget inherits from `Cmp`.
2. Its visual part and utility elements are created in the constructor.
3. On the first `render()`, the widget finds the root `dom`.
4. It adds browser scripts and the notification container to `dom.body`.
5. A flag prevents repeated injection during subsequent renderings.
6. The notification method changes component data, calls `dirty(textContent=...)` and `update()`.
7. A browser `MutationObserver` reacts to the change and creates a visual notification.

The `__rendered` flag is not part of JustBry. It is an optional project technique that prevents scripts, containers, and handlers from being added again during repeated renderings. Double underscores enable Python name mangling, so private flags of different classes in a widget hierarchy do not overlap.

In the constructor, the widget may not yet be in the page tree. During its `render()`, the root `self.dom` is already available. Adding to the end of `dom.body` is safe with respect to recursive rendering order; elements should not be inserted into already rendered `head` or previous tree branches. The overridden `render()` remains synchronous and returns `super().render()`.

This is an example of separation of responsibilities: the server manages notification content, while a local browser script handles animation and removal of the toast.

## Widget pattern with its own browser library

In `demo/widget.py`:

- `resizer` is a decorated browser script;
- a script tag with `id='resizer'` makes it an importable module;
- `HSplitter` and `VSplitter` create the markup;
- each instance adds a small `resizer.bind(...)` script with its own `splitter.id`;
- the server-side part does not participate in every mouse movement.

For local continuous interaction, this is more efficient than sending every `mousemove` to the server. The server-side react channel is better reserved for meaningful actions and data changes.

## How to transfer demos into an application

1. Start with `bulma` or `pico` if you need a static page.
2. Add browser scripts following the `dom` example.
3. For server-side background updates, use the `morph` structure.
4. For user actions, move on to `react`.
5. Implement repeated UI as a `Cmp` subclass, as in `widget` and `wnotify`.
6. Decide in advance whether state should be shared or individual for each loaded page.
