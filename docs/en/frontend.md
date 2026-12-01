# Python in the frontend

JustBry allows browser Python code to be placed directly next to the server-side page description. This uses `<script type="text/python">` tags and Brython.

## Simple script

A string can be passed directly to a script component:

```python
from justbry.domhtml import DomHtml, Cmp


page = DomHtml(
    Cmp('h1')('Page'),
    Cmp('script', type='text/python')('''
        from browser import document

        document.getElementById('output').textContent = 'Done'
    '''),
    Cmp('output', id='output')('Waiting'),
)
```

A string inside `script` is not escaped like regular text. Brython will execute it in the browser after page initialization.

## Injecting a function body

Instead of a string, a function can be passed:

```python
def browser_script():
    from browser import document

    output = document.getElementById('output')
    if output:
        output.textContent = 'Script executed'


script = Cmp('script', type='text/python')(
    browser_script,
)
```

The function is not called on the server. JustBry obtains its source code, extracts the body, and places it in the browser script tag. Therefore, such functions must be defined in a source file available to the introspection mechanism.

This option is convenient when the editor and IDE should treat the browser script as regular Python code, with highlighting, navigation, and basic checks.

## The `@brython` decorator

If server-side values need to be passed into the script, use `DomHtml.brython` or the inherited `DomReact.brython` decorator:

```python
from justbry.domhtml import DomHtml, Cmp


@DomHtml.brython
def greeting_script(message, element_id='greeting'):
    from browser import document

    element = document.getElementById(element_id)
    if element:
        element.textContent = message


page = DomHtml(
    Cmp('p', id='greeting')('Waiting'),
    Cmp('script', type='text/python')(
        greeting_script(
            'Text prepared on the server',
            element_id='greeting',
        )
    ),
)
```

Calling `greeting_script(...)` does not execute the function body on the server. It returns script source code consisting of:

1. local variable assignments;
2. the original function body.

Default arguments are also included in the script unless they were overridden during the call.

Only pass data that can be correctly represented as a literal in the generated Python code: strings, numbers, booleans, and simple structures. Live server objects, database connections, and open files cannot be transferred to the browser.

## Difference between the two forms

The following forms have different purposes:

```python
# Pass the function body without generating local arguments:
Cmp('script', type='text/python')(
    browser_script,
)

# Generate a script with local variables:
Cmp('script', type='text/python')(
    greeting_script('Hello'),
)
```

In the second case, `greeting_script` is first decorated with `@DomHtml.brython`.

## Importing browser modules

Modules from the `static/py/` directory are available for import in Brython.

For example, the file `static/py/greetings.py`:

```python
def show(element_id, message):
    from browser import document

    element = document.getElementById(element_id)
    if element:
        element.textContent = message
```

It can be used in an injected script:

```python
def browser_script():
    import greetings

    greetings.show('greeting', 'Hello from an imported module')


page = DomHtml(
    Cmp('p', id='greeting')(),
    Cmp('script', type='text/python')(
        browser_script,
    ),
)
```

`DomHtml` automatically adds the corresponding directory to `pythonpath` when initializing Brython. Separate JavaScript import configuration or a bundler is not required.

## Script tag as a module

If a script tag has an `id`, its contents can act as a browser Python module:

```python
page.head.add(
    Cmp('script', type='text/python', id='frontend_tools')(
        tools_script,
    ),
)
```

Another script can then execute:

```python
import frontend_tools
```

The identifier of such a script tag is the module name and must not contain hyphens.

This technique is used by the framework itself for the `morpher` and `react` modules, as well as in the widget demo for the `resizer` library.

## Browser APIs

The usual Brython imports are available in frontend scripts:

```python
from browser import document, window, timer, ajax, aio, html, console
from javascript import JSON
```

Example of a background browser task:

```python
def browser_tasks():
    from browser import aio, document

    async def update_clock():
        while True:
            await aio.sleep(1)
            element = document.getElementById('clock')
            if element:
                element.textContent = 'Tick'

    aio.run(update_clock())
```

This code runs in the browser and does not create a server-side task.

## When to use a browser script and when to use a server-side handler

| Task | Approach |
|---|---|
| Immediate local UI change | Browser `text/python` script. |
| DOM manipulation without contacting the server | Brython and `document`. |
| Server-side data validation, database access, or server resources | `DomReact` and a server-side handler. |
| Updating shared server-side page state | Modify `Cmp` and call `await dom.update()`. |
| Custom widget with local behavior | Component plus its own injected module. |

These approaches can be combined. For example, a browser script prepares data and initiates an event, while a server-side handler saves the result and updates the DOM.

## Versioning and browser cache

The `DomHtml`, `DomMorph`, and `DomReact` constructors accept a `version` parameter:

```python
page = DomReact(
    Cmp('h1')('Application'),
    version='build-42',
)
```

This is the version of the application's static resources, not the version of the framework itself.

When a version is specified, JustBry forms versioned resource URLs and a versioned path for browser Python imports. After `version` changes, the browser requests the resources as new files, allowing the previous cache to be bypassed.

Practical rules:

- use a stable value within a single build;
- change it when releasing a new version of static files or modules in `static/py/`;
- do not generate a new value on every request if you want to use caching.

If `version` is not specified, version suffixes are not added, and Brython initialization is performed with caching disabled.
