---
category: general
date: 2026-12-30
description: Узнайте, как конвертировать HTML в Markdown и извлекать ссылки из HTML
  с помощью Aspose.HTML для Python. Этот учебник также показывает, как генерировать
  Markdown из HTML‑файлов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to markdown
- extract links from html
- generate markdown from html
- how to convert html
- convert html file md
language: ru
lastmod: 2026-12-30
og_description: Быстро преобразуйте HTML в Markdown с помощью Aspose.HTML для Python.
  Следуйте этому руководству, чтобы извлекать ссылки из HTML и генерировать Markdown
  из HTML‑файлов.
og_image_alt: Code editor showing a Python script that converts an HTML file to a
  Markdown document
og_title: Конвертировать HTML в Markdown в Python — полное руководство
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to convert html to markdown and extract links from html using
    Aspose.HTML for Python. This tutorial also shows how to generate markdown from
    html files.
  headline: How to convert html to markdown in Python – a step‑by‑step guide
  type: TechArticle
tags:
- HTML conversion
- Markdown
- Python
title: Как преобразовать HTML в Markdown в Python — пошаговое руководство
url: /ru/python/general/how-to-convert-html-to-markdown-in-python-a-step-by-step-gui/
---

# Как конвертировать html в markdown в Python – пошаговое руководство

Если вам нужно **convert html to markdown**, это руководство показывает точный код, который вы можете скопировать‑вставить в свой проект. Независимо от того, создаёте ли вы генератор статических сайтов, конвейер документации или просто нужно извлечь ссылки из html, решение работает сразу из коробки.

Вы также увидите, как **extract links from html** и **generate markdown from html** с использованием тех же параметров конвертации, чтобы получить как чистый файл Markdown, так и список URL без написания дополнительных парсеров.

## Требования

* Установлен Python 3.8 или новее.
* Пакет `aspose.html` (официальная библиотека Aspose.HTML для Python). Установите его с помощью:

```bash
pip install aspose-html
```

* Пример HTML‑файла (`sample.html`) в известном каталоге. Файл может содержать заголовки, абзацы, изображения и ссылки.

## Шаг 1: Загрузить исходный HTML‑документ

Первое, что нужно сделать, — создать объект `HTMLDocument`, представляющий исходный файл. Этот объект предоставляет конвертеру полный доступ к дереву DOM.

```python
from aspose.html import HTMLDocument

# Load the source HTML document from disk
src_doc = HTMLDocument("YOUR_DIRECTORY/sample.html")
```

*Почему этот шаг важен*: загрузка документа в память позволяет библиотеке использовать тот же движок рендеринга, что и в браузерах, гарантируя корректную интерпретацию сложной разметки (таблицы, вложенные списки и т.д.) перед конвертацией.

## Шаг 2: Настроить параметры конвертации для **convert html to markdown**

Aspose.HTML предоставляет класс `MarkdownSaveOptions`, где вы можете точно настроить, что будет экспортировано. В этом руководстве мы сосредоточимся на двух возможностях:

1. **Export only links and paragraphs** – это делает вывод лёгким и идеально подходит, когда нужны только текстовое содержание и URL.
2. **Git‑style formatting** – параметр `MarkdownFormatter.GIT` генерирует чистый, удобный для diff Markdown.

```python
from aspose.html import MarkdownSaveOptions, MarkdownFeatures, MarkdownFormatter

# Set up Markdown conversion options
md_options = MarkdownSaveOptions()
md_options.features = MarkdownFeatures.LINKS | MarkdownFeatures.PARAGRAPHS
md_options.formatter = MarkdownFormatter.GIT
```

*Почему эти параметры*:
* `MarkdownFeatures.LINKS` указывает конвертеру сохранять каждый элемент `<a>` как ссылку `[text](url)`.
* `MarkdownFeatures.PARAGRAPHS` сохраняет разрывы абзацев, что улучшает читаемость.
* `MarkdownFormatter.GIT` удаляет ненужные HTML‑сущности и использует обычные разрывы строк, делая результат идеальным для систем контроля версий.

## Шаг 3: Выполнить конвертацию и **extract links from html**

Теперь мы вызываем статический метод `Converter.convert`, передавая загруженный документ, путь к целевому файлу и только что настроенные параметры.

```python
from aspose.html import Converter

# Convert the HTML to Markdown and save the result
Converter.convert(src_doc, "YOUR_DIRECTORY/sample.md", md_options)
```

После завершения конвертации `sample.md` содержит только абзацы и ссылки, отформатированные в стиле Git‑Markdown. Поскольку мы запросили `MarkdownFeatures.LINKS`, тот же процесс также предоставляет чистый список URL, который можно собрать позже при необходимости.

### Быстрый способ прочитать извлечённые ссылки

Если вы хотите работать со ссылками программно, вы можете прочитать сгенерированный Markdown и извлечь URL:

```python
import re

markdown_path = "YOUR_DIRECTORY/sample.md"
with open(markdown_path, "r", encoding="utf-8") as f:
    markdown_text = f.read()

# Regular expression to match Markdown links: [text](url)
links = re.findall(r'\[.*?\]\((.*?)\)', markdown_text)

print("Extracted links:")
for link in links:
    print(link)
```

*Почему это работает*: регулярное выражение захватывает всё между скобками Markdown‑ссылки, предоставляя простой список URL в Python без дополнительного парсинга HTML.

## Дополнительные советы для **generating markdown from html** файлов

| Situation | Recommended tweak |
|-----------|-------------------|
| **Вам нужны изображения** | Add `MarkdownFeatures.IMAGES` to `md_options.features`. |
| **Сохранить таблицы** | Include `MarkdownFeatures.TABLES`. |
| **Полная конвертация документа** (заголовки, списки, блоки кода) | Use `MarkdownFeatures.ALL` or omit the `features` assignment entirely. |
| **Пользовательские окончания строк** | Set `md_options.new_line_type = NewLineType.UNIX` for `\n` or `NewLineType.WINDOWS` for `\r\n`. |

Эти настройки позволяют вам **convert html file md** с точным уровнем детализации, который ожидает ваш последующий конвейер инструментов.

## Полный, исполняемый пример

Ниже представлен единый скрипт, который вы можете поместить в файл `convert_html_to_md.py` и запустить напрямую. Он включает импорты, настройку параметров, конвертацию и извлечение ссылок — всё в одном месте.

```python
# convert_html_to_md.py
# -------------------------------------------------
# Complete example that converts an HTML file to Markdown,
# extracts all links, and prints them to the console.
# -------------------------------------------------

import re
from aspose.html import (
    HTMLDocument,
    MarkdownSaveOptions,
    MarkdownFeatures,
    MarkdownFormatter,
    Converter,
)

def convert_html_to_markdown(src_path: str, dst_path: str) -> None:
    """
    Loads an HTML file, converts it to Markdown, and saves the result.
    The conversion exports only links and paragraphs using Git‑style formatting.
    """
    # Load the HTML document
    src_doc = HTMLDocument(src_path)

    # Configure conversion options
    md_options = MarkdownSaveOptions()
    md_options.features = MarkdownFeatures.LINKS | MarkdownFeatures.PARAGRAPHS
    md_options.formatter = MarkdownFormatter.GIT

    # Perform the conversion
    Converter.convert(src_doc, dst_path, md_options)

def extract_links_from_markdown(md_path: str) -> list[str]:
    """
    Reads a Markdown file and returns a list of URLs found in link definitions.
    """
    with open(md_path, "r", encoding="utf-8") as f:
        markdown = f.read()
    # Find all occurrences of [text](url)
    return re.findall(r'\[.*?\]\((.*?)\)', markdown)

if __name__ == "__main__":
    source_html = "YOUR_DIRECTORY/sample.html"
    markdown_file = "YOUR_DIRECTORY/sample.md"

    # Convert HTML → Markdown
    convert_html_to_markdown(source_html, markdown_file)
    print(f"Markdown saved to: {markdown_file}")

    # Extract and display links
    links = extract_links_from_markdown(markdown_file)
    print("\nExtracted links:")
    for url in links:
        print(url)
```

### Ожидаемый вывод

Предположим, `sample.html` содержит:

```html
<p>Welcome to the <a href="https://example.com">example site</a>.</p>
<p>Read the <a href="https://example.com/docs">documentation</a> for details.</p>
```

Запуск скрипта создаёт `sample.md`:

```markdown
Welcome to the [example site](https://example.com).

Read the [documentation](https://example.com/docs) for details.
```

А консоль выводит:

```
Markdown saved to: YOUR_DIRECTORY/sample.md

Extracted links:
https://example.com
https://example.com/docs
```

## Заключение

Теперь вы знаете, как **convert html to markdown** с помощью Aspose.HTML для Python, как **extract links from html**, и как **generate markdown from html** файлов, содержащих только необходимый контент. Та же схема работает для более крупных проектов — просто настройте `MarkdownFeatures`, чтобы включить изображения, таблицы или блоки кода по необходимости.

Далее вы можете изучить:

* **convert html to markdown** для целых каталогов (пакетная обработка).
* Использование `MarkdownSaveOptions` для **generate markdown from html** с пользовательской обработкой CSS.
* Интеграция скрипта в CI‑конвейер для синхронизации документации с исходным HTML.

Не стесняйтесь экспериментировать с параметрами, позволяя библиотеке выполнять тяжёлую работу, чтобы вы могли сосредоточиться на логике, важной для вашего приложения. Приятного кодинга!

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как использовать Aspose для конвертации HTML в Markdown в Python – Полное руководство](/html/english/python/general/how-to-use-aspose-to-convert-html-to-markdown-in-python-comp/)
- [Как конвертировать HTML в markdown с изображениями, используя Python](/html/english/python/general/how-to-convert-html-to-markdown-with-images-using-python/)
- [Как конвертировать HTML в PDF и HTML в Markdown в Python с Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-and-html-to-markdown-in-python-wi/)