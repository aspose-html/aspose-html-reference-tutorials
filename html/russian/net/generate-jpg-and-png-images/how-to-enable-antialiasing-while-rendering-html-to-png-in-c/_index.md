---
category: general
date: 2026-12-19
description: Как включить сглаживание при рендеринге HTML в PNG с помощью Aspose.HTML.
  Преобразовать HTML в изображение, настроить параметры рендеринга и сохранить полученный
  PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to enable antialiasing while rendering HTML to PNG
- render html to png
- convert html to image
- render html as png
- save rendered image
language: ru
lastmod: 2026-12-19
og_description: Как включить сглаживание при рендеринге HTML в PNG с помощью Aspose.HTML.
  Узнайте, как преобразовать HTML в изображение, установить параметры рендеринга и
  сохранить файл PNG.
og_image_alt: Screenshot of a PNG generated from HTML with antialiasing enabled
og_title: Включите сглаживание при рендеринге HTML в PNG – пошаговое руководство на
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: How to enable antialiasing while rendering HTML to PNG using Aspose.HTML.
    Convert HTML to image, configure rendering options, and save the rendered PNG.
  headline: How to enable antialiasing while rendering HTML to PNG in C#
  type: TechArticle
tags:
- Aspose.HTML
- C#
- Image rendering
title: Как включить сглаживание при рендеринге HTML в PNG на C#
url: /ru/net/generate-jpg-and-png-images/how-to-enable-antialiasing-while-rendering-html-to-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как включить сглаживание при рендеринге HTML в PNG на C#

Если вам нужно **how to enable antialiasing while rendering HTML to PNG**, это руководство проведет вас через все шаги. Сглаживание улучшает визуальное качество генерируемого изображения и предотвращает зубчатые края. Вы также узнаете, как **render HTML to PNG**, **convert HTML to image**, и **save rendered image** с помощью Aspose.HTML for .NET.

В этом учебнике рассматривается:

* Настройка проекта C# с библиотекой Aspose.HTML.  
* Загрузка строки HTML или файла.  
* Конфигурация `ImageRenderingOptions` для включения сглаживания и подсказок текста.  
* Рендеринг HTML в PNG и запись файла на диск.  

Никакие внешние инструменты не требуются; полный, готовый к запуску код приведён ниже.

## Необходимые условия

Перед началом убедитесь, что у вас есть:

* .NET 6.0 SDK или более поздняя версия, установленная на компьютере.  
* Действительная лицензия Aspose.HTML for .NET (бесплатная пробная версия подходит для оценки).  
* IDE, например Visual Studio 2022 или VS Code.

## Шаг 1: Создать новый .NET консольный проект

Откройте терминал и выполните:

```bash
dotnet new console -n HtmlToPngDemo
cd HtmlToPngDemo
dotnet add package Aspose.HTML
```

Это создаст консольное приложение с именем **HtmlToPngDemo** и добавит пакет Aspose.HTML NuGet, который предоставляет классы, необходимые для **render HTML to PNG**.

## Шаг 2: Загрузить HTML‑контент, который вы хотите конвертировать

Вы можете загрузить HTML из файла, URL или из строки. Для простоты в примере ниже используется встроенная строка:

```csharp
using Aspose.Html;
using Aspose.Html.Drawing;
using Aspose.Html.Rendering.Image;

// Load a simple HTML snippet
var htmlDocument = new HTMLDocument(
    "<html><body><p style='font-family:Arial; font-size:24px;'>Sample text</p></body></html>");
```

Класс `HTMLDocument` разбирает разметку и подготавливает её к рендерингу. Поддерживается любой корректный HTML, CSS или JavaScript, что означает, что вы также можете **convert HTML to image** из сложных веб‑страниц.

## Шаг 3: Настроить сглаживание – how to enable antialiasing

Сглаживание управляется через `ImageRenderingOptions`. Установка `UseAntialiasing` в `true` сообщает рендереру сглаживать края фигур и текста. Флаг `TextRenderingOptions.UseHinting` дополнительно уточняет рендеринг глифов.

```csharp
// Configure rendering options to enable antialiasing
var renderingOptions = new ImageRenderingOptions()
{
    UseAntialiasing = true,
    TextOptions = new TextRenderingOptions()
    {
        UseHinting = true
    }
};
```

**Почему это важно:** При **render HTML as PNG** стандартный растеризатор может создавать зубчатые линии, особенно на диагональных краях или при небольших шрифтах. Включение сглаживания устраняет эти артефакты и даёт изображение профессионального качества.

## Шаг 4: Выбрать стиль веб‑шрифта (необязательно) и отрендерить документ

Aspose.HTML позволяет указать `WebFontStyle`. В примере используется обычный стиль, но при необходимости вы можете переключить его на `Bold`, `Italic` или `BoldItalic`.

```csharp
var fontStyle = WebFontStyle.Normal; // optional, shown for completeness

// Render the HTML document to a PNG file
using (var renderer = new ImageRenderer(htmlDocument, renderingOptions))
{
    // The output path can be absolute or relative to the project folder
    renderer.RenderToFile("output.png");
}
```

Класс `ImageRenderer` выполняет основную работу: он разбирает DOM, применяет CSS, растеризует макет и в конце записывает PNG‑файл. Этот шаг демонстрирует ядро **render html as png**.

## Шаг 5: Проверить сохранённое изображение

После завершения программы вы увидите файл с именем `output.png` в каталоге проекта. Откройте его в любой программе просмотра изображений, чтобы убедиться, что текст выглядит плавным, а края сглажены.

```csharp
Console.WriteLine("Rendered image saved as output.png");
```

Если изображение выглядит размытым, дважды проверьте, что `UseAntialiasing` установлен в `true` и что исходный HTML использует размер шрифта, достаточный для чёткого рендеринга.

## Полный рабочий пример

Скопируйте следующий код в `Program.cs` и выполните `dotnet run`, чтобы создать PNG.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Drawing;
using Aspose.Html.Rendering.Image;

class RenderWithAntialiasing
{
    static void Main()
    {
        // Step 2: Load the HTML content to be rendered.
        var htmlDocument = new HTMLDocument(
            "<html><body><p style='font-family:Arial; font-size:24px;'>Sample text</p></body></html>");

        // Step 3: Configure antialiasing and text hinting (how to enable antialiasing).
        var renderingOptions = new ImageRenderingOptions()
        {
            UseAntialiasing = true,
            TextOptions = new TextRenderingOptions()
            {
                UseHinting = true
            }
        };

        // Optional: choose a web‑font style.
        var fontStyle = WebFontStyle.Normal;

        // Step 4: Render the document to a PNG file and save rendered image.
        using (var renderer = new ImageRenderer(htmlDocument, renderingOptions))
        {
            renderer.RenderToFile("output.png");
        }

        Console.WriteLine("Rendered image saved as output.png");
    }
}
```

### Ожидаемый вывод

Запуск программы выводит:

```
Rendered image saved as output.png
```

А сгенерированный `output.png` содержит текст **Sample text**, отрендеренный с плавными краями благодаря сглаживанию.

## Часто задаваемые вопросы и особые случаи

* **Можно ли рендерить удалённый URL вместо строки?**  
  Да. Замените конструктор `HTMLDocument` на `new HTMLDocument("https://example.com")`. Рендерер загрузит страницу, разрешит ресурсы и применит те же настройки сглаживания.

* **Какие форматы изображений поддерживаются?**  
  Помимо PNG, Aspose.HTML может выводить JPEG, BMP и TIFF, изменив расширение файла в `RenderToFile`. Параметры рендеринга остаются теми же.

* **Как управлять размерами изображения?**  
  Установите `renderingOptions.Width` и `renderingOptions.Height` перед созданием `ImageRenderer`. Если не указать, рендерер использует естественный размер HTML‑макета.

* **Доступно ли сглаживание на всех платформах?**  
  Флаг `UseAntialiasing` работает в Windows, Linux и macOS, при условии, что среда выполнения поддерживает GDI+ или SkiaSharp, которые Aspose.HTML использует внутри.

## Заключение

Теперь вы знаете **how to enable antialiasing while rendering HTML to PNG** с помощью Aspose.HTML for .NET. В учебнике показано, как **convert HTML to image**, настроить параметры рендеринга и **save rendered image** с высоким визуальным качеством.

Далее попробуйте **render html as png** с разными размерами страниц, поэкспериментируйте с пользовательскими веб‑шрифтами или изучите экспорт в другие форматы, такие как JPEG. Понимание этих возможностей даёт вам полный контроль над конвейером преобразования HTML в изображение в любом приложении C#.

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, основанные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и изучить альтернативные подходы к реализации в собственных проектах.

- [Как использовать Aspose для рендеринга HTML в PNG на C#](/html/english/net/rendering-html-documents/how-to-use-aspose-to-render-html-to-png-in-c/)
- [Как использовать Aspose для рендеринга HTML в PNG – пошаговое руководство](/html/english/net/rendering-html-documents/how-to-use-aspose-to-render-html-to-png-step-by-step-guide/)
- [Как рендерить HTML в PNG с помощью Aspose – полное руководство](/html/english/net/rendering-html-documents/how-to-render-html-to-png-with-aspose-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}