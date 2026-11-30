# События и серверные обработчики

`DomReact` добавляет к морфингу передачу браузерных событий на сервер. Разработчик привязывает Python-обработчик к компоненту, а фреймворк сам внедряет необходимый браузерный код и регистрирует маршрут событий.

## Полный пример: счётчик

```python
from justbry import Justbry, Route
from justbry.domreact import DomReact, Cmp


async def homepage(request):
    value = Cmp('text', '0')

    button = Cmp(
        'button',
        type='button',
        classes='button is-primary',
    )('Увеличить')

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

Здесь:

- `DomReact` создаётся для конкретного запроса;
- `count` принадлежит этому экземпляру страницы;
- `button.bind()` вызывается после добавления кнопки в дерево;
- `request.event` содержит сведения о событии;
- `dom.update()` отправляет новое значение счётчика в браузер.

## Способы привязки

Предпочтительный краткий вариант:

```python
button.bind('click', on_click)
```

Эквивалентный вызов через корневой DOM:

```python
dom.bind(button, 'click', on_click)
```

Компонент должен находиться в дереве данного `DomReact` и иметь `id`. Автоматически назначенный идентификатор для этого подходит.

Можно привязывать разные события:

```python
text_input.bind('input', on_input)
select.bind('change', on_change)
form.bind('submit', on_submit)
```

К одному элементу допускается добавлять несколько handlers. Для одного DOM они выполняются в порядке назначения при совпадении типа события.

## Синхронные и асинхронные handlers

Обработчик может быть обычной или асинхронной функцией:

```python
def local_handler(request):
    print(request.event.get('type'))
```

```python
async def remote_handler(request):
    # Асинхронная работа с данными.
    await dom.update()
```

Если handler изменяет страницу и должен дождаться отправки обновления, используйте `async def` и `await dom.update()`.

## Структура `request.event`

Событие передаётся как словарь. Набор полей зависит от типа события и элемента; фреймворк извлекает предусмотренный набор свойств, а не сериализует произвольный браузерный объект целиком.

Типичный доступ:

```python
async def on_click(request):
    event = request.event

    event_type = event.get('type')
    target = event.get('currentTarget', {})
    element_id = target.get('id')

    print(event_type, element_id)
```

В событие также могут входить координаты указателя, сведения о клавишах, значения элементов, состояние флажков, данные формы, временная метка, язык браузера и часовой сдвиг.

`request.event` устанавливается на время выполнения handlers и затем удаляется. Если данные нужны фоновой задаче позже, скопируйте необходимые значения заранее.

## Передача `data-*`-атрибутов

Атрибуты `data-*` текущего элемента добавляются в `currentTarget`.

Серверное описание:

```python
save_button = Cmp(
    'button',
    type='button',
    data_action='save',
    data_record_id='42',
)('Сохранить')
```

Обработчик:

```python
async def on_click(request):
    target = request.event.get('currentTarget', {})

    action = target.get('data-action')
    record_id = target.get('data-record-id')

    print(action, record_id)
```

Параметр `data_record_id` при рендеринге превращается в `data-record-id`.

Для сложных данных можно поместить в `data-*` JSON и разобрать его на сервере стандартным `json.loads()`.

## Поля ввода

Для события `input` значение обычно доступно в данных текущего элемента:

```python
async def on_input(request):
    target = request.event.get('currentTarget', {})
    current_value = target.get('value', '')

    preview_text.text = current_value
    await dom.update()
```

Привязка:

```python
field = Cmp('input', type='text', classes='input')
field.bind('input', on_input)
```

## Формы

Данные элементов формы могут быть получены через `currentTarget.elements`:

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

    # Проверка и дальнейшая серверная обработка.
```

В демонстрационном паттерне форма создаётся с отключённой стандартной браузерной отправкой:

```python
form = Cmp(
    'form',
    onsubmit='return false;',
)(
    Cmp('input', type='text', name='login'),
    Cmp('input', type='password', name='passw'),
    Cmp('input', type='submit', value='Войти'),
)

form.bind('submit', on_submit)
```

Это предотвращает обычную навигацию формы, пока событие обрабатывается через react-канал.

## Обновление после события

Обработчик может менять любые доступные ему компоненты:

```python
async def on_click(request):
    status_text.text = 'Сохранено'
    save_button.attrs.disabled = True
    result_list.add(Cmp('li')('Новая запись'))

    await dom.update()
```

Если требуется установить браузерное свойство:

```python
async def on_click(request):
    output.dirty(value='Результат операции')
    await dom.update()
```

Для перехода после завершения работы:

```python
await dom.locate('/')
```

## Пользовательские события и emitter-паттерн

Иногда данные появляются в браузерном сценарии, а не в стандартном действии пользователя. В `demo/react.py` показан следующий паттерн:

1. В DOM добавляется служебный элемент `script` с `type='application/json'` и именем `emitter`.
2. Браузерная Python-функция записывает JSON в его `data-payload`.
3. Этот же сценарий вызывает у элемента событие `change`.
4. На сервере `emitter.bind('change', handler)` принимает событие.
5. Handler читает `request.event['currentTarget']['data-payload']`.

Такой подход позволяет использовать существующий react-транспорт для произвольных браузерных данных, не создавая отдельный HTTP API.

## Общий DOM: важное правило

Для `DomReact`, созданного один раз и используемого несколькими запросами, выполняйте привязку handlers один раз при инициализации.

Не следует без необходимости повторно вызывать `bind()` для того же общего дерева при каждом запросе: список серверных обработчиков пополняется, и одна операция может быть обработана повторно.

Для DOM, созданного внутри `homepage(request)`, привязка при каждом запросе естественна, поскольку каждый раз создаётся новое дерево и новый набор handlers.
