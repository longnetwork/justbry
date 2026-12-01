# Running and deployment

## Installation

The primary installation method is from GitHub:

```bash
pip install --force-reinstall git+https://github.com/longnetwork/justbry.git
```

Web server, Starlette, WebSocket, and form processing dependencies are installed as package dependencies.

## Application structure

A minimal project can consist of a single file:

```text
my_application/
└── app.py
```

If custom browser modules and resources are used:

```text
my_application/
├── app.py
└── static/
    ├── py/
    │   └── frontend_tools.py
    ├── styles.css
    └── other_assets...
```

Modules from `static/py/` are intended for import by Brython scripts. Regular server-side Python application modules do not have to be located in this directory.

`Justbry` automatically adds static file serving. Resources supplied with the package are also used.

## Running during development

For an `app.py` file with an `app` variable:

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

During development, the application's diagnostic mode can be enabled:

```python
app = Justbry(
    debug=True,
    routes=[
        Route('/', homepage),
    ],
)
```

## Supported production mode

At present, the framework has been tested and used in production only in the following configuration:

- standalone **Uvicorn**;
- **one worker**;
- **`reload=False`**.

Example command:

```bash
python -m uvicorn app:app --host 0.0.0.0 --port 8000 --workers 1
```

Do not add `--reload` to the production command. For production, also use `debug=False` or leave `debug` disabled.

Operation with multiple workers, multiple processes, and other horizontal scaling schemes has not currently been tested and does not have the same guarantee. Such configurations should not be considered supported merely because the ASGI server allows them to be started.

This limitation is related, among other things, to DOM objects, their snapshots, WebSocket connections, and react handlers being stored in process memory.

## Routes and infrastructure

When `Justbry` is created, the following are automatically registered:

- version middleware;
- static files;
- the WebSocket morphing route;
- the HTTP react event route.

A regular application only needs to pass its own routes:

```python
app = Justbry(
    debug=False,
    routes=[
        Route('/', homepage),
    ],
)
```

There is no need to run a separate morphing server and a separate event server: both channels are served by one application.

## Reverse proxy

If the application is behind a reverse proxy, the proxy must pass:

- regular HTTP page requests;
- event POST requests;
- WebSocket Upgrade for morphing routes;
- static resources and browser Python modules.

WebSocket cannot be treated as a regular short HTTP POST: the proxy must support a long-lived connection and correct forwarding of protocol upgrade headers.

## Static resources and `version`

DOM classes accept a `version` parameter:

```python
page = DomReact(
    Cmp('h1')('My application'),
    version='release-42',
)
```

The parameter controls URL versioning for resources and the browser Python import path. Its purpose is to allow the browser to cache resources within a release and request new files after the version changes.

Recommendations:

1. Set a stable value for a specific build.
2. Change the value when JS/CSS resources or files in `static/py/` are updated.
3. Do not use a random value or the current time on every production request: this effectively cancels the benefits of caching.
4. Do not confuse the page `version` with the JustBry package version.

If `version=None`, version suffixes are not used, and Brython is initialized with caching disabled.

## Shared and individual DOM

Before deployment, check the state model:

- a module-level object is suitable for demos and pages with shared state;
- an object created inside `homepage(request)` stores individual components and handlers;
- handlers of a shared `DomReact` should be registered once;
- a process restart is not a persistent application state storage mechanism.

Data that must survive a restart should be stored in an appropriate external application store rather than relying only on the component tree.

## Checklist

Before running, check:

- [ ] The application installs from GitHub in a clean environment.
- [ ] The Uvicorn command uses one worker.
- [ ] `reload` is disabled.
- [ ] `debug` is disabled in production.
- [ ] HTTP and WebSocket are accessible through the proxy in use.
- [ ] The `static/py/` directory contains the necessary browser modules.
- [ ] `version` changes when new static files are released.
- [ ] Shared or individual DOM has been consciously selected for each page.
- [ ] Background tasks are started and stopped through the application lifecycle.
- [ ] Scenarios with multiple workers are not used as guaranteed supported configurations.
