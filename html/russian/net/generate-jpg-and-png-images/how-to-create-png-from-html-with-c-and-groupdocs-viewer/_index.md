---
category: general
date: 2026-12-22
description: Создайте PNG из HTML с помощью C# и GroupDocs.Viewer. Узнайте, как отобразить
  HTML в PNG, преобразовать HTML в PNG и сохранить HTML как PNG в несколько строк
  кода.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: ru
lastmod: 2026-12-22
og_description: Создайте PNG из HTML на C#. Этот учебник показывает, как отрисовать
  HTML в PNG, конвертировать HTML в PNG и эффективно сохранять HTML как PNG.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Создайте PNG из HTML с помощью C# – быстрый пошаговый гид
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  headline: How to create PNG from HTML with C# and GroupDocs.Viewer
  type: TechArticle
- description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  name: How to create PNG from HTML with C# and GroupDocs.Viewer
  steps:
  - name: Why these namespaces?
    text: '* `GroupDocs.Viewer` provides the `Viewer` class that parses HTML and other
      document types. * `GroupDocs.Viewer.Options` contains `ImageOptions`, which
      control how the PNG is generated (size, resolution, etc.).'
  - name: Initialize the viewer
    text: '```csharp var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath)
      }; using (var viewer = new Viewer(htmlPath, loadOptions)) ```'
  - name: Configure image rendering options
    text: '```csharp var options = new ImageOptions { // Width, Height, and Resolution
      can be set here. }; ```'
  - name: Render and save the PNG
    text: '```csharp using (var outStream = new FileStream(pngPath, FileMode.Create))
      { viewer.View(options, outStream); } ```'
  - name: What to explore next
    text: '* **Render HTML to JPEG** – change the output extension to `.jpeg` and
      adjust compression settings via `options.JpegQuality`. * **Batch conversion**
      – iterate over a directory of HTML files and call `ConvertHtmlToPng` for each
      file. * **ASP.NET Core endpoint** – return the PNG stream directly from a'
  type: HowTo
tags:
- C#
- GroupDocs.Viewer
- Image conversion
title: Как создать PNG из HTML с помощью C# и GroupDocs.Viewer
url: /ru/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать PNG из HTML с помощью C# и GroupDocs.Viewer

Если вам нужно **создать PNG из HTML** в .NET‑приложении, это руководство проведёт вас через все необходимые шаги. Вы увидите, как отрисовать HTML в PNG, конвертировать HTML в PNG и сохранить HTML как PNG, используя всего несколько строк кода на C#.

Отрисовка HTML в виде изображения удобна, когда нужно создавать миниатюры, встраивать веб‑контент в отчёты или архивировать страницы как статические визуалы. Пример ниже использует официальную библиотеку GroupDocs.Viewer for .NET, поэтому код опирается только на реальные вызовы API.

## Предварительные требования

* .NET 6.0 SDK или более поздняя версия, установленная  
* IDE, совместимая с C# (Visual Studio, Rider, VS Code и т.д.)  
* Действительная лицензия GroupDocs.Viewer for .NET (бесплатный пробный период подходит для тестирования)  
* HTML‑файл (`styled.html`), который вы хотите конвертировать  

## Шаг 1: Установите пакет GroupDocs.Viewer NuGet

Откройте терминал в папке вашего проекта и выполните:

```bash
dotnet add package GroupDocs.Viewer
```

Пакет добавляет класс `Viewer` и тип `ImageOptions`, которые вам нужны для **отрисовки HTML в PNG**.

## Шаг 2: Настройте проект и импортируйте пространства имён

Создайте новое консольное приложение или добавьте следующий код в существующий проект:

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace HtmlToPngDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Convert the HTML file to a PNG image
            ConvertHtmlToPng(
                htmlPath: @"C:\Temp\styled.html",
                pngPath:  @"C:\Temp\styled.png");
        }

        /// <summary>
        /// Renders a local HTML file to a PNG image using GroupDocs.Viewer.
        /// </summary>
        private static void ConvertHtmlToPng(string htmlPath, string pngPath)
        {
            // Initialize the viewer with the HTML document.
            // The optional LoadOptions lets you set a base directory for external resources.
            var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
            using (var viewer = new Viewer(htmlPath, loadOptions))
            {
                // Configure image rendering options.
                var options = new ImageOptions
                {
                    // The output format is inferred from the file extension (.png).
                    // You can also set Width, Height, or Resolution for custom sizing.
                    // Example: options.Width = 1024;
                    // Example: options.Resolution = 300;
                };

                // Render the whole document to a PNG file.
                using (var outStream = new FileStream(pngPath, FileMode.Create))
                {
                    // The View method writes the rendered image to the provided stream.
                    viewer.View(options, outStream);
                }
            }
        }
    }
}
```

### Зачем эти пространства имён?

* `GroupDocs.Viewer` предоставляет класс `Viewer`, который разбирает HTML и другие типы документов.  
* `GroupDocs.Viewer.Options` содержит `ImageOptions`, который управляет тем, как генерируется PNG (размер, разрешение и т.д.).  

## Шаг 3: Объяснение каждой части кода

### Инициализация просмотрщика

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Конструктор `Viewer` читает HTML‑файл и формирует внутреннее представление, готовое к отрисовке.*  
`LoadOptions.BasePath` указывает просмотрщику, где искать связанные CSS‑файлы, изображения или шрифты, предотвращая ошибки «ресурс не найден».

### Настройка параметров отрисовки изображения

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` не содержит свойства `FontStyle`, потому что просмотрщик автоматически учитывает теги `<b>`, `<i>` и CSS‑объявления `font-weight`/`font-style`, найденные в исходном HTML. Вы всё равно можете по‑прежнему управлять размером вывода и DPI, что полезно для высоко‑разрешённых миниатюр.

### Отрисовка и сохранение PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

Метод `View` записывает отрисованное изображение непосредственно в предоставленный `Stream`. Расширение файла (`.png`) определяет формат изображения, поэтому вы можете переключиться на `.jpeg`, просто изменив путь вывода.

## Шаг 4: Запустите программу и проверьте результат

1. Сборка проекта: `dotnet build`  
2. Запуск: `dotnet run`  

После завершения программы откройте `C:\Temp\styled.png`. Вы должны увидеть пиксель‑совершенную отрисовку `styled.html`.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Текст альтернативы для изображения выше: “HTML отрисован как PNG с помощью GroupDocs.Viewer в C#”*  

## Общие варианты и граничные случаи

| Ситуация | Как решить |
|-----------|-----------------|
| **Большие HTML‑файлы** | Итерировать `viewer.PageCount` и вызывать `viewer.View(options, stream)` для каждой страницы, чтобы создать несколько PNG‑файлов. |
| **Внешние ресурсы (CSS, изображения)** | Установите `LoadOptions.BasePath` в папку, содержащую эти ресурсы (как показано в коде). |
| **Требуется прозрачный фон** | Добавьте `options.BackgroundColor = System.Drawing.Color.Transparent;` — PNG поддерживает прозрачность. |
| **Другое DPI** | Установите `options.Resolution = 300;` для вывода печатного качества. |
| **Только часть страницы** | Используйте `options.CropArea`, чтобы задать прямоугольник, который следует захватить. |

**Полезный совет:** При пакетном конвертировании большого количества HTML‑файлов повторно используйте один экземпляр `Viewer` на файл и своевременно освобождайте его. Это снижает нагрузку на память в длительно работающих сервисах.

## Шаг 5: Очистка ресурсов (необязательно)

Класс `Viewer` реализует `IDisposable`. Оборачивание его в блок `using`, как показано выше, гарантирует, что неуправляемые ресурсы (нативные библиотеки, файловые дескрипторы) будут освобождены сразу после завершения конвертации.

Если вы предпочитаете явное освобождение, вы можете написать:

```csharp
var viewer = new Viewer(htmlPath, loadOptions);
try
{
    viewer.View(options, outStream);
}
finally
{
    viewer.Dispose();
}
```

## Заключение

Теперь вы знаете, как **создать PNG из HTML** с помощью C# и GroupDocs.Viewer. Полное решение загружает HTML‑файл, настраивает параметры отрисовки изображения и сохраняет результат как PNG‑изображение — всё в нескольких лаконичных строках кода.

### Что изучить дальше

* **Отрисовка HTML в JPEG** — измените расширение вывода на `.jpeg` и настройте параметры сжатия через `options.JpegQuality`.  
* **Пакетное преобразование** — пройдитесь по каталогу HTML‑файлов и вызовите `ConvertHtmlToPng` для каждого файла.  
* **Конечная точка ASP.NET Core** — возвращайте поток PNG напрямую из действия контроллера для динамической отрисовки.  

Не стесняйтесь экспериментировать с параметрами отрисовки, чтобы соответствовать визуальным требованиям вашего проекта. Приятного кодинга!

## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые опираются на техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Создать HTML‑документ C# – Отрисовать HTML в PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Создать HTML‑документ C# – Отрисовать в PNG с высоким качеством](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Отрисовать HTML в PNG и сохранить в ZIP с C# – Полное руководство](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}