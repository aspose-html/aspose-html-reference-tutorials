---
category: general
date: 2026-11-30
description: Конвертировать HTML в PDF с помощью Python с простым скриптом. Также
  узнайте, как сохранить HTML как PNG и быстро создать PDF из HTML.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: ru
lastmod: 2026-11-30
og_description: Конвертируйте HTML в PDF с помощью Python и также сохраняйте HTML
  как PNG. Следуйте этому пошаговому руководству, чтобы быстро генерировать PDF и
  изображения из HTML.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Преобразовать HTML в PDF и сохранить HTML как PNG – руководство по Python
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Convert HTML to PDF using Python with a simple script. Also learn how
    to save HTML as PNG and generate PDF from HTML quickly.
  headline: Convert HTML to PDF and save HTML as PNG in Python – complete guide
  type: TechArticle
tags:
- html conversion
- pdf generation
- image generation
title: Конвертировать HTML в PDF и сохранять HTML как PNG в Python — полное руководство
url: /ru/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Преобразование HTML в PDF и сохранение HTML как PNG в Python – полное руководство

Если вам нужно **convert HTML to PDF** «на лету», этот учебник покажет готовый к запуску скрипт на Python, который делает именно это. Кроме того, вы увидите, как **save HTML as PNG**, чтобы создать изображение из того же исходного файла, не выходя из вашего кода.

Вы пройдёте процесс установки лёгкой обёртки, настройки базового движка и написания нескольких строк кода, которые обрабатывают вывод как в PDF, так и в PNG. К концу вы сможете **generate PDF from HTML** и **generate image from HTML** одним вызовом функции.

## Требования

- Установлен Python 3.8 или новее
- Базовые навыки работы с командной строкой
- HTML‑файл, который вы хотите конвертировать (например, `report.html`)

Внешние сервисы не требуются; всё работает локально.

## Шаг 1: Установите необходимые библиотеки

Мы будем использовать **pdfkit** для вывода PDF и **imgkit** для вывода PNG. Оба являются тонкими обёртками Python вокруг бинарных файлов `wkhtmltopdf`/`wkhtmltoimage`, которые рендерят HTML с помощью движка WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Почему эти инструменты?**  
> `wkhtmltopdf` и `wkhtmltoimage` дают пиксель‑точные результаты, потому что они рендерят страницу точно так же, как браузер. Они также поддерживают CSS, JavaScript и современные возможности HTML5, что делает их надёжными для производственных нагрузок.

## Шаг 2: Проверьте расположение бинарных файлов

Обёрткам необходимо знать, где находятся исполняемые файлы `wkhtmltopdf` и `wkhtmltoimage`. На большинстве систем установщики размещают их в `PATH`, но вы также можете указать явный путь.

```python
import pdfkit
import imgkit
import os

# Detect the platform‑specific binary locations
if os.name == "nt":  # Windows
    WKHTMLTOPDF_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe"
    WKHTMLTOIMAGE_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltoimage.exe"
else:  # macOS / Linux
    WKHTMLTOPDF_PATH = "/usr/local/bin/wkhtmltopdf"
    WKHTMLTOIMAGE_PATH = "/usr/local/bin/wkhtmltoimage"

# Create configuration objects for pdfkit and imgkit
pdf_config = pdfkit.configuration(wkhtmltopdf=WKHTMLTOPDF_PATH)
img_config = imgkit.config(wkhtmltoimage=WKHTMLTOIMAGE_PATH)
```

> **Подсказка:** Если бинарные файлы уже находятся в вашем `PATH`, вы можете опустить явный путь и просто использовать `pdfkit.configuration()` без аргументов.

## Шаг 3: Напишите переиспользуемую функцию конвертации

Ниже представлена компактная функция, принимающая путь к HTML‑файлу и создающая как PDF, так и PNG. Она демонстрирует **save HTML as PDF** и **save HTML as PNG** одним вызовом.

```python
def convert_html(input_html: str, output_pdf: str, output_png: str) -> None:
    """
    Convert an HTML document to PDF and PNG.

    Args:
        input_html: Path to the source HTML file.
        output_pdf: Desired path for the generated PDF.
        output_png: Desired path for the generated PNG image.

    Raises:
        FileNotFoundError: If ``input_html`` does not exist.
        RuntimeError: If the conversion tools return a non‑zero exit code.
    """
    if not os.path.isfile(input_html):
        raise FileNotFoundError(f"HTML source not found: {input_html}")

    # 1️⃣ Save HTML as PDF
    pdf_options = {
        "enable-local-file-access": None,  # allow loading local CSS/JS
        "quiet": ""                         # suppress console output
    }
    try:
        pdfkit.from_file(input_html, output_pdf, options=pdf_options, configuration=pdf_config)
        print(f"✅ PDF saved to {output_pdf}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PDF: {e}")

    # 2️⃣ Save HTML as PNG
    png_options = {
        "format": "png",
        "quality": "100",
        "enable-local-file-access": None,
        "quiet": ""
    }
    try:
        imgkit.from_file(input_html, output_png, options=png_options, config=img_config)
        print(f"✅ PNG saved to {output_png}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PNG: {e}")
```

### Объяснение ключевых частей

- **Проверка существования файла** – предотвращает тихий сбой, когда путь к HTML неверен.
- **`enable-local-file-access`** – требуется, когда ваш HTML ссылается на локальные CSS или изображения.
- **Отдельные словари опций** – дают тонкий контроль над генерацией PDF и PNG.
- **Обработка исключений** – выводит понятные сообщения об ошибках, что важно для отладки в CI‑конвейерах.

## Шаг 4: Запустите скрипт конвертации

Создайте небольшой драйвер‑скрипт (или запустите интерактивно), указывающий ваш HTML‑файл и желаемые места вывода.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

При выполнении скрипта:

```bash
python convert_html.py
```

вы должны увидеть:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Оба файла появятся в указанном каталоге, готовые к дальнейшей обработке (например, вложения в письма, архивное хранение или публикация в вебе).

## Шаг 5: Проверьте вывод (необязательно)

Вы можете быстро подтвердить результаты несколькими проверками в Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Ненулевой размер указывает на успешную конвертацию. Откройте PDF в любом просмотрщике и PNG в редакторе изображений, чтобы убедиться, что макет соответствует оригинальному HTML.

## Пограничные случаи и распространённые подводные камни

| Ситуация                               | Решение                                                                                     |
|----------------------------------------|--------------------------------------------------------------------------------------------|
| HTML использует относительные URL для ресурсов      | Запустите скрипт из каталога, содержащего HTML, либо задайте `base_url` в опциях.   |
| Большие страницы вызывают всплески памяти         | Добавьте параметры `--javascript-delay` или `--zoom` для контроля рендеринга.                          |
| Шрифты отсутствуют на сервере             | Установите необходимые пакеты шрифтов или внедрите веб‑шрифты через `<link>` в HTML.            |
| Конвертация завершается с ошибкой “exit status 1”   | Убедитесь, что установлен `enable-local-file-access`; также проверьте, что бинарные файлы wkhtml исполняемы. |

## Профессиональный совет: пакетная конвертация

Если вам нужно **generate PDF from HTML** для десятков файлов, оберните вызов `convert_html` в цикл:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Этот шаблон масштабируется до тысяч документов с минимальными изменениями кода.

## Заключение

Теперь у вас есть надёжный кросс‑платформенный метод **convert HTML to PDF** и **save HTML as PNG** с помощью Python. Одна функция `convert_html` демонстрирует как **save HTML as PDF**, так и **save HTML as PNG**, в то время как окружающая настройка объясняет **generate PDF from HTML** и **generate image from HTML** понятным, воспроизводимым способом.

Отсюда вы можете изучать продвинутые темы, такие как:

- Добавление заголовков/подвалов в PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Рендеринг страниц с графиками, управляемыми JavaScript (`pdf_options["javascript-delay"]`)
- Параллелизация пакетных задач с помощью `concurrent.futures`

Не стесняйтесь экспериментировать с различными опциями, внедрять пользовательский CSS или интегрировать скрипт в веб‑сервис, принимающий HTML‑полезные нагрузки

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, которые опираются на техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Преобразование HTML в PDF в Python – Полное пошаговое руководство](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Как сохранить HTML как PDF в Python с использованием Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Как конвертировать HTML в PDF в Python с использованием Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}