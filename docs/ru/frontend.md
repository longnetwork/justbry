# Python во фронтенде

JustBry позволяет размещать браузерный Python-код непосредственно рядом с серверным описанием страницы. Для этого используются теги `<script type="text/python">` и Brython.

## Простой сценарий

Строку можно передать прямо в script-компонент:

```python
from justbry.domhtml import DomHtml, Cmp


page = DomHtml(
    Cmp('h1')('Страница'),
    Cmp('script', type='text/python')('''
        from browser import document

        document.getElementById('output').textContent = 'Готово'
    '''),
    Cmp('output', id='output')('Ожидание'),
)
```

Строка внутри `script` не экранируется как обычный текст. Brython выполнит её в браузере после инициализации страницы.

## Внедрение тела функции

Вместо строки можно передать функцию:

```python
def browser_script():
    from browser import document

    output = document.getElementById('output')
    if output:
        output.textContent = 'Сценарий выполнен'


script = Cmp('script', type='text/python')(
    browser_script,
)
```

Функция не вызывается на сервере. JustBry получает её исходный код, извлекает тело и помещает его в браузерный script-тег. Поэтому такие функции должны быть определены в исходном файле, доступном механизму introspection.

Этот вариант удобен, когда редактор и IDE должны воспринимать браузерный сценарий как обычный Python-код: с подсветкой, навигацией и базовыми проверками.

## Декоратор `@brython`

Если в сценарий нужно передать серверные значения, используйте `DomHtml.brython` или унаследованный декоратор `DomReact.brython`:

```python
from justbry.domhtml import DomHtml, Cmp


@DomHtml.brython
def greeting_script(message, element_id='greeting'):
    from browser import document

    element = document.getElementById(element_id)
    if element:
        element.textContent = message


page = DomHtml(
    Cmp('p', id='greeting')('Ожидание'),
    Cmp('script', type='text/python')(
        greeting_script(
            'Текст подготовлен сервером',
            element_id='greeting',
        )
    ),
)
```

Вызов `greeting_script(...)` не запускает тело функции на сервере. Он возвращает исходный текст сценария, состоящий из:

1. присваиваний локальных переменных;
2. тела исходной функции.

Аргументы по умолчанию также попадают в сценарий, если не были переопределены при вызове.

Передавайте таким способом данные, которые можно корректно представить литералом в генерируемом Python-коде: строки, числа, булевы значения и простые структуры. Живые серверные объекты, соединения с БД и открытые файлы в браузер перенести нельзя.

## Отличие двух форм записи

Следующие формы имеют разное назначение:

```python
# Передать тело функции без формирования локальных аргументов:
Cmp('script', type='text/python')(
    browser_script,
)

# Сформировать сценарий с локальными переменными:
Cmp('script', type='text/python')(
    greeting_script('Привет'),
)
```

Во втором случае `greeting_script` предварительно отдекорирована через `@DomHtml.brython`.

## Импорт браузерных модулей

Модули из каталога `static/py/` доступны для импорта в Brython.

Например, файл `static/py/greetings.py`:

```python
def show(element_id, message):
    from browser import document

    element = document.getElementById(element_id)
    if element:
        element.textContent = message
```

Его можно использовать во внедряемом сценарии:

```python
def browser_script():
    import greetings

    greetings.show('greeting', 'Привет из импортированного модуля')


page = DomHtml(
    Cmp('p', id='greeting')(),
    Cmp('script', type='text/python')(
        browser_script,
    ),
)
```

`DomHtml` автоматически добавляет соответствующий каталог в `pythonpath` при инициализации Brython. Отдельная настройка JavaScript-импортов или сборщика не требуется.

## Script-тег как модуль

Если script-тегу задан `id`, его содержимое может выступать браузерным Python-модулем:

```python
page.head.add(
    Cmp('script', type='text/python', id='frontend_tools')(
        tools_script,
    ),
)
```

Другой сценарий сможет выполнить:

```python
import frontend_tools
```

Идентификатор такого script-тега является именем модуля и не должен содержать дефисы.

Этот приём используется самим фреймворком для модулей `morpher` и `react`, а также в демонстрации виджетов для библиотеки `resizer`.

## Браузерные API

Во фронтенд-сценариях доступны привычные для Brython импорты:

```python
from browser import document, window, timer, ajax, aio, html, console
from javascript import JSON
```

Пример фоновой браузерной задачи:

```python
def browser_tasks():
    from browser import aio, document

    async def update_clock():
        while True:
            await aio.sleep(1)
            element = document.getElementById('clock')
            if element:
                element.textContent = 'Тик'

    aio.run(update_clock())
```

Этот код выполняется в браузере и не создаёт серверную задачу.

## Когда нужен браузерный сценарий, а когда серверный handler

| Задача | Подход |
|---|---|
| Мгновенное локальное изменение интерфейса | Браузерный `text/python`-сценарий. |
| Работа с DOM без обращения к серверу | Brython и `document`. |
| Проверка данных на сервере, доступ к БД или серверным ресурсам | `DomReact` и серверный handler. |
| Обновление общего серверного состояния страницы | Изменение `Cmp` и `await dom.update()`. |
| Пользовательский виджет с локальным поведением | Компонент плюс собственный внедряемый модуль. |

Эти подходы можно комбинировать. Например, браузерный сценарий подготавливает данные и инициирует событие, а серверный handler сохраняет результат и обновляет DOM.

## Версионирование и кеш браузера

Конструкторы `DomHtml`, `DomMorph` и `DomReact` принимают параметр `version`:

```python
page = DomReact(
    Cmp('h1')('Приложение'),
    version='build-42',
)
```

Это версия статических ресурсов приложения, а не версия самого фреймворка.

При заданной версии JustBry формирует версионные URL ресурсов и версионный путь для браузерных Python-импортов. После изменения `version` браузер запрашивает ресурсы как новые, что позволяет обойти прежний кеш.

Практическое правило:

- используйте стабильное значение в пределах одной сборки;
- меняйте его при выпуске новой версии статики или модулей `static/py/`;
- не генерируйте новое значение на каждый запрос, если хотите использовать кеширование.

Если `version` не задана, версионные суффиксы не добавляются, а инициализация Brython выполняется с отключённым кешированием.
