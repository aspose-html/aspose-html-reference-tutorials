---
category: general
date: 2026-11-30
description: Узнайте, как создать SVG‑документ, задать цвет заливки в SVG и сохранить
  SVG‑файл в Python для экспорта логотипа в формате SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: ru
lastmod: 2026-11-30
og_description: Создайте SVG‑документ с помощью Python, задайте цвет заливки SVG и
  сохраните файл SVG, чтобы экспортировать логотип в формате SVG за несколько простых
  шагов.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Создайте SVG‑документ в Python — пошаговое руководство
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create SVG document, set fill color SVG, and save SVG
    file in Python to export a logo as SVG.
  headline: How to create SVG document and export a logo with Python
  type: TechArticle
tags:
- SVG
- Python
- graphics
title: Как создать SVG‑документ и экспортировать логотип с помощью Python
url: /ru/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать SVG‑документ и экспортировать логотип с помощью Python

Если вам нужно **программно создать SVG‑документ**, это руководство покажет, как это сделать. Вы увидите, как задать цвет заливки в SVG, добавить базовые формы и **сохранить SVG‑файл**, чтобы **экспортировать логотип как SVG** для веба или печати.

Генерация векторной графики «на лету» устраняет необходимость в ручных инструментах дизайна. К концу этого урока у вас будет переиспользуемая функция на Python, которая создаёт чистый SVG‑логотип любого размера, который вы укажете.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

* Python 3.8+ установлен  
* Библиотека `svgwrite` (`pip install svgwrite`) – лёгкая библиотека для генерации SVG  
* Базовое знакомство с функциями Python и файловыми путями  

Дополнительные системные зависимости не требуются.

## Шаг 1: Создать SVG‑документ с помощью svgwrite

Первый шаг – создать объект `svgwrite.Drawing`. Этот объект представляет весь SVG‑файл и предоставляет методы для добавления фигур, текста и других векторных элементов.

```python
import svgwrite
from pathlib import Path

def create_svg_document(filename: str, size: tuple[int, int] = (200, 200)) -> svgwrite.Drawing:
    """
    Returns a new SVG document ready for drawing.

    Args:
        filename: Path where the SVG will be saved.
        size: Width and height of the canvas in pixels.

    Returns:
        An svgwrite.Drawing instance.
    """
    # The `profile='tiny'` flag keeps the output lightweight for logos.
    dwg = svgwrite.Drawing(filename=filename, size=size, profile='tiny')
    return dwg
```

*Почему это важно*: Инициализация документа изолирует контекст рисования, позволяя переиспользовать одну и ту же функцию для множества логотипов или иконок без повторного написания шаблонного кода.

## Шаг 2: Задать цвет заливки SVG и добавить формы

Логотип обычно состоит из простых геометрических фигур. Ниже мы рисуем синее кольцо и белый прямоугольник, демонстрируя **задание цвета заливки SVG** для каждого элемента.

```python
def add_logo_elements(dwg: svgwrite.Drawing) -> None:
    """
    Draws a sample logo consisting of a circle and a rectangle.

    The circle uses a custom fill color, while the rectangle uses the default (none).
    """
    # Center the circle in the canvas
    circle = dwg.circle(center=('50%', '50%'), r=60)
    # set fill color SVG – blue with 80% opacity
    circle.fill(color='#1E90FF', opacity=0.8)
    dwg.add(circle)

    # Add a white rectangle on top of the circle
    rect = dwg.rect(insert=('30%', '30%'), size=('40%', '40%'))
    rect.fill(color='white')
    dwg.add(rect)
```

*Почему это важно*: Явное указание цвета заливки обеспечивает одинаковый рендеринг во всех браузерах и векторных редакторах. Метод `fill` принимает любую строку CSS‑цвета, позволяя точно соответствовать фирменной палитре.

## Шаг 3: Сохранить SVG‑файл на диск

После построения графики необходимо **сохранить SVG‑файл**, чтобы его могли использовать браузеры, инструменты дизайна или CI‑конвейеры.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Метод `svgwrite.Drawing.save()` записывает файл `.svg` в кодировке UTF‑8. Поскольку имя файла задаётся при создании документа, место вывода определяется однозначно.

## Полный пример: Экспортировать логотип как SVG

Объединив все части, получаем одну вызываемую функцию, которая **экспортирует логотип как SVG** одной строкой кода.

```python
def export_logo_as_svg(output_dir: Path, filename: str = "logo.svg") -> Path:
    """
    Generates a simple logo and saves it as an SVG file.

    Returns the path to the created file.
    """
    output_path = output_dir / filename
    dwg = create_svg_document(str(output_path))
    add_logo_elements(dwg)
    save_svg(dwg)
    return output_path

# ------------------------------------------------------------------
# Usage example
if __name__ == "__main__":
    # Choose a directory where you have write permission
    target_dir = Path.cwd() / "generated_svgs"
    target_dir.mkdir(parents=True, exist_ok=True)

    svg_path = export_logo_as_svg(target_dir)
    print(f"✅ SVG logo created at: {svg_path.resolve()}")
```

### Ожидаемый результат

Запуск скрипта создаёт файл `generated_svgs/logo.svg` со содержимым, похожим на:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Открытие файла в браузере отображает синее кольцо с наложенным белым квадратом — именно тот логотип, который мы запрограммировали.

![Диаграмма, показывающая созданный SVG‑документ с логотипом](logo-preview.svg){alt="Диаграмма, показывающая созданный SVG‑документ с логотипом"}

## Распространённые варианты и особые случаи

| Ситуация | Как адаптировать код |
|-----------|-----------------------|
| **Другой размер холста** | Передайте пользовательский кортеж `size` в `create_svg_document`, например, `(400, 400)`. |
| **Несколько цветов** | Вызывайте `element.fill(color='…')` для каждой формы; также можно использовать градиенты через `svgwrite.gradients`. |
| **Прозрачный фон** | Не задавайте `fill` для корневого элемента `<svg>`; по умолчанию фон прозрачный. |
| **Вставка текста** | Используйте `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Пакетная генерация** | Пройдитесь циклом по списку имён файлов и вызывайте `export_logo_as_svg` для каждого, переиспользуя одну и ту же логику рисования. |

**Совет:** При генерации большого количества SVG в CI‑конвейере задавайте `profile='tiny'`, чтобы размер файла оставался ниже 5 KB, что ускоряет последующую обработку.

## Заключение

Теперь вы знаете, как **создать SVG‑документ**, **задать цвет заливки SVG** и **сохранить SVG‑файл**, чтобы **экспортировать логотип как SVG** с помощью библиотеки `svgwrite` на Python. Полное решение упаковано в переиспользуемые функции, что упрощает интеграцию в веб‑сервисы, автоматические скрипты сборки или настольные утилиты.

Дальше вы можете изучить:

* Добавление **как генерировать анимацию SVG** с элементами `<animate>`  
* Преобразование SVG в PNG «на лету» с помощью `cairosvg`  
* Встраивание сгенерированного SVG напрямую в HTML‑шаблоны для динамического брендинга  

Экспериментируйте с различными формами, цветами и размерами — векторная графика даёт бесконечную масштабируемость без потери качества. Приятного кодинга!

## Что изучать дальше?

Следующие уроки охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы в своих проектах.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}