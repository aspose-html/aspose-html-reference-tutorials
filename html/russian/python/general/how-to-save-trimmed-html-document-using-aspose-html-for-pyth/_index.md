---
category: general
date: 2026-12-30
description: Узнайте, как сохранить обрезанный HTML‑документ с помощью Aspose.HTML
  для Python. Настройте глубину обработки ресурсов и создайте чистый вывод за несколько
  минут.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save trimmed html document
- Aspose.HTML for Python
- HTMLDocument class
- HtmlSaveOptions
- resource handling depth
- trim HTML resources
language: ru
lastmod: 2026-12-30
og_description: Сохраните обрезанный HTML‑документ с помощью Aspose.HTML для Python.
  Следуйте этому руководству, чтобы настроить глубину обработки ресурсов и получить
  чистый HTML‑вывод.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Сохранение обрезанного HTML‑документа с помощью Aspose.HTML для Python –
  пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  headline: How to save trimmed HTML document using Aspose.HTML for Python
  type: TechArticle
- description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  name: How to save trimmed HTML document using Aspose.HTML for Python
  steps:
  - name: Understanding “resource handling depth”
    text: '- **Depth 0** – No external resources are saved; only the original HTML
      remains. - **Depth 1** – Directly linked resources (images, CSS, JS) are saved.
      - **Depth 2‑4** – Nested resources (e.g., CSS importing other CSS) are also
      saved. - **Depth > 4** – Rarely needed; may increase processing time.'
  - name: 1. Missing resources
    text: 'If a linked resource does not exist on disk or cannot be downloaded, Aspose.HTML
      skips it silently. To detect missing assets, enable logging:'
  - name: 2. Large CSS files with many imports
    text: Deep CSS import chains can exceed the default depth. Increase `max_handling_depth`
      cautiously, as higher values may increase memory consumption.
  - name: 3. Preserving specific resources
    text: 'If you need to keep a particular script or stylesheet regardless of depth,
      add it manually after saving:'
  - name: 4. Encoding issues
    text: 'Aspose.HTML respects the original document’s encoding. For UTF‑8 source
      files, no extra steps are required. For other encodings, specify the charset
      when loading:'
  type: HowTo
- questions:
  - answer: Yes. Inline `style` attributes are part of the HTML markup and are preserved
      regardless of depth.
    question: Does the trimmed document retain inline styles?
  - answer: Set `save_options.resource_handling_options.resource_type = ResourceType.CSS`
      to limit handling to CSS only.
    question: Can I exclude JavaScript while keeping CSS?
  - answer: 'Fonts referenced via `@font-face` are treated as resources. Their inclusion
      depends on the configured depth and the `resource_type` filter. ## Conclusion
      You now know how to **save trimmed HTML document** using Aspose.HTML for Python,
      configure `resource handling depth`, and verify the clean output.'
    question: Will external fonts be downloaded?
  type: FAQPage
tags:
- Aspose.HTML
- Python
- HTML processing
- resource handling
title: Как сохранить обрезанный HTML‑документ с помощью Aspose.HTML для Python
url: /ru/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Как сохранить обрезанный HTML‑документ с помощью Aspose.HTML для Python

Если вам нужно **сохранить обрезанный HTML‑документ** после удаления ненужных ресурсов, это руководство покажет точные шаги. Вы увидите, как загрузить HTML‑файл, настроить глубину обработки ресурсов и записать чистый выходной файл с помощью Aspose.HTML для Python.

Обрезка HTML уменьшает размер страницы, ускоряет загрузку и устраняет битые ссылки. В руководстве рассматривается полный рабочий процесс — от предварительных требований до проверки, а также отвечаются типичные сценарии «что если», такие как обработка глубоких деревьев ресурсов или сохранение конкретных активов.

## Prerequisites

- Установлен Python 3.8 или новее.
- Активная лицензия Aspose.HTML для Python (или временный оценочный ключ).
- Пакет `aspose-html`, установленный через `pip install aspose-html`.
- Исходный HTML‑файл (`input.html`), размещённый в известной директории.

Эти элементы гарантируют, что код будет работать без дополнительной настройки.

## Шаг 1: Загрузка HTML‑документа с помощью класса HTMLDocument

Класс `HTMLDocument` представляет исходный файл в памяти. Загрузка файла — первое требование для любой дальнейшей обработки.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Почему это важно*: Создание экземпляра `HTMLDocument` разбирает разметку, строит дерево DOM и подготавливает документ к манипуляциям. Без загрузки документа последующие параметры сохранения не имеют контекста.

## Шаг 2: Создание HtmlSaveOptions и установка глубины обработки ресурсов

`HtmlSaveOptions` позволяет управлять тем, как ресурсы (изображения, CSS, скрипты) обрабатываются во время операции сохранения. Настройка `resource_handling_options.max_handling_depth` определяет, сколько уровней связанных ресурсов библиотека будет прослеживать.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Почему это важно*: Глубина `4` указывает Aspose.HTML следовать до четырёх уровней связанных ресурсов (например, CSS‑файл, который импортирует другой CSS‑файл). Установка глубины предотвращает бесконечную рекурсию и обрезает вывод до наиболее релевантных активов.

### Понимание «глубины обработки ресурсов»

- **Depth 0** – Внешние ресурсы не сохраняются; остаётся только оригинальный HTML.
- **Depth 1** – Сохраняются напрямую связанные ресурсы (изображения, CSS, JS).
- **Depth 2‑4** – Сохраняются также вложенные ресурсы (например, CSS, импортирующий другой CSS).
- **Depth > 4** – Редко требуется; может увеличить время обработки.

Выберите глубину, соответствующую требованиям вашего проекта. Для большинства задач по обрезке веб‑страниц глубина 3‑4 обеспечивает баланс между полнотой и производительностью.

## Шаг 3: Сохранение обрезанного HTML‑документа

После настройки параметров вызовите метод `save`, чтобы записать очищенный файл. Эта операция учитывает установленную глубину и удаляет все ресурсы, превышающие заданный предел.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Почему это важно*: Метод `save` записывает новый HTML‑файл, содержащий только ресурсы до указанной глубины. В результате получается **обрезанный html‑документ**, который загружается быстрее и проще архивировать.

## Шаг 4: Проверка результата (необязательно, но рекомендуется)

После сохранения откройте `output.html` в браузере или разберите его с помощью инструмента, например BeautifulSoup, чтобы убедиться, что нежелательные ресурсы удалены.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Выведенное количество должно отражать только изображения, находящиеся в пределах глубины обработки. Если число превышает ожидаемое, проверьте значение `max_handling_depth`.

## Обработка распространённых граничных случаев

### 1. Отсутствующие ресурсы

Если связанный ресурс отсутствует на диске или его нельзя загрузить, Aspose.HTML пропускает его без сообщений. Чтобы обнаружить отсутствующие активы, включите логирование:

```python
save_options.logging = True  # Enable detailed logs
```

Проверьте вывод консоли на наличие предупреждений о недоступных файлах.

### 2. Большие CSS‑файлы с множеством импортов

Глубокие цепочки импортов CSS могут превышать глубину по умолчанию. Увеличивайте `max_handling_depth` осторожно, так как большие значения могут повысить потребление памяти.

### 3. Сохранение конкретных ресурсов

Если необходимо сохранить определённый скрипт или таблицу стилей независимо от глубины, добавьте его вручную после сохранения:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Проблемы с кодировкой

Aspose.HTML учитывает кодировку оригинального документа. Для исходных файлов UTF‑8 дополнительные действия не требуются. Для других кодировок укажите charset при загрузке:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Профессиональные советы для оптимального обрезания

- **Повторное использование параметров сохранения**: Создайте один экземпляр `HtmlSaveOptions`, если обрабатываете множество файлов в цикле; это уменьшает накладные расходы на создание объектов.
- **Пакетная обработка**: Объедините загрузку, настройку и сохранение внутри цикла `for`, чтобы автоматизировать обрезку всей директории.
- **Профилирование производительности**: Используйте модуль `time` в Python, чтобы измерить, как разные значения глубины влияют на время обработки, особенно для крупных сайтов.

```python
import time, os

def trim_html(file_path, out_path, depth=4):
    start = time.time()
    doc = HTMLDocument(file_path)
    opts = HtmlSaveOptions()
    opts.resource_handling_options = ResourceHandlingOptions()
    opts.resource_handling_options.max_handling_depth = depth
    doc.save(out_path, opts)
    print(f"Trimmed {os.path.basename(file_path)} in {time.time() - start:.2f}s")

# Example batch call
for file in os.listdir("YOUR_DIRECTORY"):
    if file.endswith(".html"):
        trim_html(f"YOUR_DIRECTORY/{file}", f"YOUR_DIRECTORY/trimmed/{file}")
```

## Часто задаваемые вопросы

**В: Сохраняет ли обрезанный документ встроенные стили?**  
**О: Да. Атрибуты `style` встроены в разметку HTML и сохраняются независимо от глубины.**

**В: Можно ли исключить JavaScript, оставив CSS?**  
**О: Установите `save_options.resource_handling_options.resource_type = ResourceType.CSS`, чтобы ограничить обработку только CSS.**

**В: Будут ли загружаться внешние шрифты?**  
**О: Шрифты, указанные через `@font-face`, рассматриваются как ресурсы. Их включение зависит от настроенной глубины и фильтра `resource_type`.**

## Заключение

Теперь вы знаете, как **сохранить обрезанный HTML‑документ** с помощью Aspose.HTML для Python, настроить `resource handling depth` и проверить чистый результат. Руководство охватывало загрузку класса HTMLDocument, настройку HtmlSaveOptions, обработку граничных случаев и оптимизацию пакетных операций.

Далее изучайте связанные темы, такие как **конвертация HTML в PDF с помощью Aspose.HTML**, **встраивание шрифтов в обрезанные страницы** или **интеграция процесса обрезки в CI‑конвейер**. Экспериментируйте с различными значениями глубины и фильтрами ресурсов, чтобы адаптировать вывод к целям производительности вашего проекта.

---  

## Что изучать дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Как настроить обработку HTML‑ресурсов в Python и загрузить HTML‑документ](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [Как установить max_handling_depth в Aspose.HTML Python – Полное руководство](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [Как ограничить вложенную глубину ресурсов с помощью Aspose.HTML в Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)