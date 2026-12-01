# Framework architecture

JustBry is built around a single component tree and a sequential extension of its capabilities: from static HTML to an updatable, event-driven application.

## Class hierarchy

```text
Tag
└── Cmp
    └── DomHtml
        └── DomMorph
            └── DomReact
```

| Class | Purpose |
|---|---|
| `Tag` | Stores the tag name, attributes, and prepared opening and closing HTML parts. |
| `Cmp` | Adds child components, a parent, an automatic `id`, structure operations, and recursive rendering. |
| `DomHtml` | Creates a complete HTML document with `head`, `body`, Brython, and default resources. |
| `DomMorph` | Registers the DOM on the server, opens a morphing channel, and sends `<body>` changes through WebSocket. |
| `DomReact` | Adds an HTTP event channel, connects elements to server-side handlers, and uses morphing to respond to events. |

Inheritance reflects a practical development path: you can start with a static page and then replace the base class with `DomMorph` or `DomReact` while preserving the component model.

## Recommended separation of responsibilities

For a non-trivial application, it is convenient to separate the page from its widgets:

- the root page class inherits from `DomHtml`, `DomMorph`, or `DomReact`;
- its constructor creates the main layout, semantic component references, and one-time handler bindings;
- reusable widgets inherit from `Cmp` and do not create their own root DOM;
- widget browser behavior is implemented through `@brython` or a module from `static/py/`.

The `response()` method can be overridden to prepare data that depends on the current request, after which `await super().response(request)` must be called. A widget's `render()` method can be overridden for one-time injection of scripts and other elements that require an already known root `dom`. Such injection is protected from repeated execution by a custom flag.

These are recommended project patterns, not additional mandatory framework APIs. Examples are provided in [examples.md](examples.md).

## Two Python environments

An application has two different execution environments.

| Environment | What runs there |
|---|---|
| Server-side Python | Routes, DOM creation, event handlers, background tasks, data access, and calls to `update()`. |
| Python in the browser | Code injected into `<script type="text/python">`, access to `document`, `window`, timers, AJAX, and other browser APIs. |

For example, `from browser import document` is intended for a script that Brython will execute in the browser. It is not a server-side API for modifying HTML.

JustBry allows both kinds of code to be placed side by side, but it does not mix their execution times.

## The `Justbry` application

`Justbry` extends `Starlette` and automatically adds the infrastructure required by DOM classes:

- middleware for versioned static resource paths;
- static file serving;
- the WebSocket morphing route;
- the HTTP react event route.

Therefore, a regular application does not create `MorphEndpoint` and `ReactEndpoint` manually:

```python
from justbry import Justbry, Route


app = Justbry(
    routes=[
        Route('/', homepage),
    ],
)
```

The following logical routes are used by default:

| Route | Purpose |
|---|---|
| `/` and other custom paths | Application pages and APIs. |
| `/dom/{dom_id}` | WebSocket for a specific `DomMorph` or `DomReact` instance. |
| `/evt/{dom_id}` | HTTP POST containing an event for a specific `DomReact` instance. |
| Static mount | Project files and resources supplied with the package. |

`dom_id` connects the loaded page to the corresponding server-side object. It is not an HTML element identifier: components inside the tree have their own `id` values.

## `DomHtml` document structure

Creating `DomHtml` produces a document containing:

- `html`, `head`, and `body`;
- a title, icon, and basic `meta` tags;
- CSS and icons;
- Brython and its standard library;
- the Brython initialization script;
- light or dark theme configuration based on browser preferences.

The main references are available as object attributes:

```python
page.html
page.head
page.body
page.title
page.css
page.style
page.icons
```

For example, the title can be changed before the first rendering:

```python
page.title.text = 'My application'
```

Components passed to the constructor are added to `body`:

```python
page = DomHtml(
    Cmp('h1')('Title'),
    Cmp('p')('Content'),
)
```

## `DomHtml` lifecycle

1. The server-side handler creates or returns a previously created `DomHtml`.
2. `response()` invokes recursive `render()`.
3. The browser receives regular HTML.
4. Brython loads and executes the injected `text/python` scripts.
5. After loading, the server does not track the subsequent page state.

`DomHtml` is suitable for static sites, documentation, simple pages, and applications whose dynamic behavior is entirely implemented by browser scripts.

## `DomMorph` lifecycle

1. `response()` renders the document and registers the DOM in the morphing registry.
2. The internal `morphhash` and the browser `morpher` module are added to the HTML.
3. The browser opens a WebSocket to the route for this `dom_id` and reports the initial hash.
4. The server associates the socket with a tree snapshot corresponding to the delivered page.
5. After components are modified, server-side code calls `await dom.update()`.
6. The server compares the current tree with the snapshot for each active socket.
7. The browser receives a compressed list of changes and applies it to the existing DOM.

Morphing applies to `<body>`. The contents of `<head>` should be constructed before the initial page delivery.

The built-in browser script also manages reconnections and the provided page recovery scenarios after a connection loss.

## `DomReact` lifecycle

`DomReact` uses two channels simultaneously:

```text
Browser event
       │
       │ HTTP POST /evt/<dom_id>
       ▼
Server-side handler(request)
       │
       │ modification of the Cmp tree
       ▼
await dom.update()
       │
       │ WebSocket /dom/<dom_id>
       ▼
Targeted browser DOM update
```

Thus, WebSocket is primarily used for updates from the server, while HTTP POST is used to deliver events to the server.

## Shared DOM and per-request DOM

Both approaches are supported, but they have different semantics.

### Shared object

```python
page = DomMorph(...)

app = Justbry(
    routes=[Route('/', page.response)],
)
```

One object serves multiple browser connections. A change to the shared tree can be sent to all active sockets for that object. This approach is used in the background morphing demos.

### Per-request object

```python
async def homepage(request):
    page = DomReact(...)
    # Components and handlers belong to this instance.
    return await page.response(request)
```

This approach is suitable for individual page state, forms, and handlers closed over data belonging to a specific instance.

These models should not be mixed unnecessarily. For example, binding handlers again to the same shared `DomReact` on every HTTP request can add duplicate handlers.

## Where state is stored

Server-side DOM objects, response snapshots, sockets, and react handlers are stored in the memory of the running process. This explains both the simplicity of working without an external state store and the supported deployment limitation: standalone Uvicorn with one worker and `reload=False`.

See [Running and deployment](deployment.md).
