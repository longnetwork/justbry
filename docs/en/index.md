# JustBry

JustBry is a Python framework for building web pages and interactive applications in which server-side code, DOM descriptions, and browser scripts are written in Python within a single project and a single IDE.

The framework combines:

- **Starlette** — HTTP routes, middleware, static files, and WebSocket;
- **Brython** — execution of Python code in the browser;
- its own component model — building an HTML tree through Python objects;
- DOM morphing — updating changed parts of a page through WebSocket;
- react events — passing browser events to the server and invoking Python handlers.

Application code does not require a separate JavaScript project, npm, or a frontend build step. The browser still uses the Brython JavaScript engine and standard browser APIs, but the developer describes behavior in Python.

> The name `DomReact` does not imply the use of the React library or its Virtual DOM. In JustBry, it is the layer that connects browser events to server-side Python handlers.

## Key features

- Creating regular static pages without WebSocket or server-side event handlers.
- Declarative HTML construction through nested `Cmp` components.
- Automatic escaping of text content.
- Injecting Python scripts into the frontend directly where the page is described.
- Importing Python modules in the browser from the `static/py/` directory.
- Updating the DOM without a full page reload.
- Handling `click`, `input`, `submit`, `change`, and other events on the server.
- Creating self-contained widgets that add the browser scripts they need.
- Automatic registration of internal routes and static resources in the `Justbry` application.

## Architecture in one paragraph

On the server, the application builds a component tree. `DomHtml` turns it into an HTML document. `DomMorph` additionally preserves the state of the delivered page and can send only `<body>` changes to the browser. `DomReact` adds browser event delivery to the server: a handler modifies the Python component tree, after which `update()` sends the diff back to the browser.

```text
Tag
└── Cmp
    └── DomHtml       — HTML document and static response
        └── DomMorph  — WebSocket and DOM updates
            └── DomReact — browser events and server-side handlers
```

For details, see [architecture](architecture.md).

## Development with an LLM

A [dedicated prompt for developing and modifying code](https://raw.githubusercontent.com/longnetwork/justbry/main/docs/en/prompt.md) has been prepared for an LLM that is not yet familiar with JustBry. It can be added to the model context in full: it describes the architecture, core APIs, rules for working with an existing application, common mistakes, and a final checklist. If it differs from the source code, the code of the framework version in use takes precedence.

## Installation

Install directly from GitHub:

```bash
pip install --force-reinstall git+https://github.com/longnetwork/justbry.git
```

## Quick start

Create an `app.py` file:

```python
from justbry import Justbry, Route
from justbry.domhtml import DomHtml, Cmp


page = DomHtml(
    Cmp('main', classes='container')(
        Cmp('h1')('JustBry'),
        Cmp('p')(
            'HTML, server-side logic, and browser scripts '
            'can be described in Python.'
        ),
        Cmp('p')(
            'Details on ',
            Cmp('a', href='https://github.com/longnetwork/justbry')('GitHub'),
            '.',
        ),
    )
)

app = Justbry(
    debug=True,
    routes=[
        Route('/', page.response),
    ],
)
```

Run the application:

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000/`.

This example uses `DomHtml`, so the page is static. To modify it after loading, use `DomMorph`. To additionally handle user actions on the server, use `DomReact`.

## First interactive scenario

A typical `DomReact` handler looks like this:

```python
async def on_click(request):
    # request.event is a dictionary containing browser event data
    button_text.text = 'The button has been clicked'
    await dom.update()
```

The `update()` method does not reload the page. It compares the current server-side tree with the state previously sent to the browser and transmits only the necessary changes.

A complete counter example is provided in [Events and server-side handlers](events.md).

## Documentation

1. [Framework architecture](architecture.md) — classes, routes, and the page lifecycle.
2. [Components and HTML](components.md) — `Tag`, `Cmp`, attributes, text, and tree structure.
3. [Python in the frontend](frontend.md) — script injection, the `@brython` decorator, and imports.
4. [DOM morphing](morphing.md) — updates, `dirty()`, `update()`, and navigation.
5. [Events and server-side handlers](events.md) — `bind()`, `request.event`, forms, and element data.
6. [Usage examples](examples.md) — demos and ready-made application templates.
7. [Running and deployment](deployment.md) — static files, caching, and the supported production mode.

## How to choose a base class

| Task | Class |
|---|---|
| Serve HTML and execute browser Python scripts | `DomHtml` |
| Update a page from a background task or other server-side code | `DomMorph` |
| Update a page and handle browser events on the server | `DomReact` |

All three classes accept page body components as positional arguments:

```python
page = DomReact(
    Cmp('h1')('Interactive page'),
    Cmp('button', type='button')('Click'),
)
```

Components can then be modified through saved references without manually rebuilding the entire page.
