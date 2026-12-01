# Примеры использования

Демонстрации в каталоге `justbry.demo` одновременно служат проверкой механизмов фреймворка и небольшими учебными примерами. Их удобно изучать в порядке усложнения архитектуры.

## Запуск демонстраций

После установки пакета из GitHub выполняйте команды из каталога проекта:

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

Запускать следует по одной демонстрации, открывая затем адрес, который использует Uvicorn.

## Что показывает каждая демонстрация

| Демонстрация | Основная тема |
|---|---|
| `bulma` | Статический `DomHtml`, вложенные компоненты, атрибуты, текст и экранирование. |
| `pico` | Тот же статический подход с другим CSS и заменой ресурса в `head`. |
| `dom` | Строковые сценарии, функции, lambda, `@brython`, импорт `auxbry` и Brython-консоль. |
| `async` | Асинхронные задачи `aio` непосредственно в браузере. |
| `morph` | Общий `DomMorph`, фоновая задача, изменение атрибутов, текста, тегов и списков. |
| `mlist` | Морфинг большого количества списков и добавление/удаление элементов. |
| `react` | Кнопки, checkbox, select, ввод текста, клавиши, форма, файлы и emitter-паттерн. |
| `widget` | Собственные `HSplitter`/`VSplitter` и браузерный модуль `resizer`. |
| `corsess` | `DomReact`, форма входа, сессии, middleware, обновления и `locate()`. |
| `wnotify` | Само-внедряемый виджет уведомлений и наблюдение браузера за изменением элемента. |

Классы `HSplitter`, `VSplitter`, `WNotify` и `DomView` определены в самих демонстрациях. Это примеры пользовательских компонентов, а не обязательная часть публичного API пакета.

## Пример: фоновое обновление страницы

Ниже полное приложение с общим `DomMorph`. Счётчик изменяется серверной фоновой задачей и обновляется во всех активных подключениях этого DOM.

```python
import asyncio
from contextlib import asynccontextmanager, suppress

from justbry import Justbry, Route
from justbry.dommorph import DomMorph, Cmp


counter_text = Cmp('text', '0')

page = DomMorph(
    Cmp('main', classes='container')(
        Cmp('h1')('Серверный счётчик'),
        Cmp('p')(
            'Текущее значение: ',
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

Важные детали:

- `page` общий и создаётся до регистрации маршрута;
- `counter_text` — отдельный текстовый узел внутри `b`;
- фоновая задача запускается вместе с приложением;
- при остановке приложения задача отменяется;
- `update()` вызывается после изменения дерева.

## Пример: браузерный модуль рядом с backend-кодом

Серверный файл может содержать и описание страницы, и исходник браузерного поведения:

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
    Cmp('output', id='output')('Ожидание'),
    Cmp('script', type='text/python')(
        frontend('Текст установлен браузерным Python'),
    ),
)

app = Justbry(
    routes=[
        Route('/', page.response),
    ],
)
```

`frontend(...)` формирует исходник сценария. Таймер и обращение к `document` выполняются уже в браузере.

## Пример: индивидуальная react-страница

Для страниц с собственным состоянием удобно создавать DOM внутри HTTP-обработчика:

```python
async def homepage(request):
    output_text = Cmp('text', '')
    field = Cmp('input', type='text', placeholder='Введите текст')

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

Здесь не требуется отдельный JavaScript-файл: привязка события, серверная обработка и обновление описаны в одном месте.

## Страница как класс и request-зависимый `response()`

Для страницы с собственным состоянием удобно наследоваться от подходящего DOM-класса. Конструктор формирует layout и один раз регистрирует handlers, а `response()` подготавливает данные текущего запроса:

```python
from justbry.domreact import DomReact, Cmp as _Cmp


class Cmp(_Cmp):
    pass


class DomView(DomReact):
    def __init__(self):
        super().__init__()

        self.status = Cmp('text', '')
        self.button = Cmp('button', type='button')('Проверить')

        self.body.add(
            Cmp('main')(
                self.button,
                Cmp('p')(Cmp('span')(self.status)),
            )
        )

        self.button.bind('click', self.check)

    async def check(self, _request):
        self.status.text = 'Готово'
        await self.update()

    async def response(self, request=None):
        if request is not None:
            self.title.text = request.query_params.get(
                'title',
                'Моя страница',
            )

        return await super().response(request)


async def homepage(request):
    return await DomView().response(request)
```

Важные свойства этого паттерна:

- `super().__init__()` вызывается до обращения к `body`, `head` и другим элементам базового документа;
- `bind()` выполняется после добавления компонента в дерево;
- для создаваемого на каждый запрос `DomView` регистрация handler в конструкторе происходит ровно один раз;
- перегруженный `response()` обязательно вызывает базовую реализацию, которая формирует ответ и регистрирует DOM в инфраструктуре морфинга и событий;
- request-зависимые значения устанавливаются до вызова базового `response()`.

У общего `DomMorph` или `DomReact` первоначальный HTML может кешироваться по хешу `body`. Поэтому не следует рассчитывать, что каждый вызов `response()` приведёт к новому рендерингу, или изменять `head` в расчёте на немедленную отдачу новой версии. Изменения `body` общего объекта являются общим состоянием; для индивидуального request-зависимого содержимого предпочтительнее новый DOM на запрос.

## Паттерн само-внедряемого виджета

Демонстрация `wnotify` показывает более сложный подход:

1. Виджет наследуется от `Cmp`.
2. Его визуальная часть и служебные элементы создаются в конструкторе.
3. При первом `render()` виджет находит корневой `dom`.
4. Он добавляет браузерные сценарии и контейнер уведомлений в `dom.body`.
5. Флаг предотвращает повторное внедрение при следующих рендерах.
6. Метод уведомления меняет данные компонента, вызывает `dirty(textContent=...)` и `update()`.
7. Браузерный `MutationObserver` реагирует на изменение и создаёт визуальное уведомление.

Флаг `__rendered` здесь не является частью JustBry. Это необязательный проектный приём, предотвращающий повторное добавление сценариев, контейнеров и handlers при повторных рендерах. Двойное подчёркивание включает Python name mangling, поэтому приватные флаги разных классов в иерархии виджетов не пересекаются.

В конструкторе виджет ещё может не находиться в дереве страницы. Во время его `render()` корневой `self.dom` уже доступен. Добавление в конец `dom.body` безопасно относительно порядка рекурсивного рендеринга; вставлять элементы в уже отрисованные `head` или предыдущие ветки дерева не следует. Перегруженный `render()` остаётся синхронным и возвращает `super().render()`.

Это пример разделения ответственности: сервер управляет содержимым уведомления, а локальный браузерный сценарий отвечает за анимацию и удаление плашки.

## Паттерн виджета с собственной браузерной библиотекой

В `demo/widget.py`:

- `resizer` — отдекорированный браузерный сценарий;
- script-тег с `id='resizer'` делает его импортируемым модулем;
- `HSplitter` и `VSplitter` создают разметку;
- каждый экземпляр добавляет небольшой сценарий `resizer.bind(...)` со своим `splitter.id`;
- серверная часть не участвует в каждом движении мыши.

Для локального непрерывного взаимодействия это эффективнее, чем отправлять каждое `mousemove` на сервер. Серверный react-канал лучше оставить для значимых действий и изменений данных.

## Как переносить демонстрации в приложение

1. Начните с `bulma` или `pico`, если нужна статическая страница.
2. Добавьте браузерные сценарии по образцу `dom`.
3. Для серверных фоновых обновлений используйте структуру `morph`.
4. Для действий пользователя перейдите к `react`.
5. Повторяющийся интерфейс оформляйте наследником `Cmp`, как в `widget` и `wnotify`.
6. Решите заранее, должно ли состояние быть общим или индивидуальным для каждой загруженной страницы.
