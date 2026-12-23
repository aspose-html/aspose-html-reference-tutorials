---
category: general
date: 2026-12-22
description: Конвертировать docx в png в C# с помощью GroupDocs.Viewer и антиалиасинга.
  Узнайте, как быстро и надёжно экспортировать документ Word в PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: ru
lastmod: 2026-12-22
og_description: Конвертировать docx в png на C# с полным примером кода. Этот учебник
  показывает, как экспортировать документ Word в PNG с использованием сглаживания
  для чётких результатов.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Конвертация docx в png в C# – пошаговое руководство
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  headline: Convert docx to png in C# – complete programming guide
  type: TechArticle
- description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  name: Convert docx to png in C# – complete programming guide
  steps:
  - name: 5‑a. Render a single page (or the first page only)
    text: '```csharp // Render only the first page viewOptions.PageNumber = 1; viewer.View(viewOptions);
      Console.WriteLine("Page 1 rendered as PNG."); ```'
  - name: 5‑b. Render every page in a multi‑page DOCX
    text: '```csharp int pageCount = viewer.GetPagesCount();'
  - name: How to run
    text: '1. Replace `YOUR_DIRECTORY` with an absolute or relative path on your machine.
      2. Build the project: `dotnet build`. 3. Execute: `dotnet run`.'
  type: HowTo
tags:
- C#
- Word
- Image conversion
title: Конвертировать docx в png в C# – полное руководство по программированию
url: /ru/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Преобразование docx в png на C# – полное руководство по программированию

Если вам нужно **преобразовать docx в png**, это руководство покажет, как это сделать. Вы узнаете надёжный способ **экспортировать документ Word в png**, сохраняя плавные края на любой платформе.

Мы пройдём каждый необходимый шаг, от установки пакета NuGet до обработки распространённых проблем, таких как отсутствие файлов или особенности рендеринга на разных платформах. К концу урока у вас будет автономное консольное приложение, которое создаёт высококачественные PNG‑изображения из любого файла DOCX.

## Что вы узнаете

* Как загрузить файл `.docx` с помощью библиотеки **GroupDocs.Viewer** for .NET.  
* Как настроить `ImageViewOptions` для сглаживания.  
* Как отрисовать и сохранить каждую страницу как PNG‑файл.  
* Советы по устранению неполадок и расширению решения для многостраничных документов.  

## Предварительные требования

| Требование | Причина |
|-------------|--------|
| .NET 6.0 SDK или новее | Пример ориентирован на .NET 6, но любой рантайм .NET 5+ подходит. |
| Visual Studio 2022 (или любой IDE) | Обеспечивает IntelliSense и упрощённое создание проекта. |
| GroupDocs.Viewer for .NET (NuGet) | Поставляет классы `Viewer` и `ImageViewOptions`, используемые в коде. |
| Файл DOCX для тестирования | Исходный документ, который вы хотите конвертировать. |

> **Pro tip:** Если вы предпочитаете другую библиотеку (например, Aspose.Words), общий порядок действий остаётся тем же — загрузить, настроить, затем отрисовать. Приведённые ниже фрагменты кода специфичны для GroupDocs.Viewer, потому что его `ImageViewOptions` уже поддерживают сглаживание «из коробки».

## Шаг 1: Установите пакет GroupDocs.Viewer NuGet

Откройте терминал в папке проекта и выполните:

```bash
dotnet add package GroupDocs.Viewer
```

Пакет добавляет пространство имён `GroupDocs.Viewer`, которое содержит класс `Viewer` для рендеринга.

## Шаг 2: Создайте консольный проект и добавьте директивы using

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Эти директивы дают доступ к основному API рендеринга и параметрам, специфичным для изображений, которые нам понадобятся.

## Шаг 3: Проверьте входной файл и создайте экземпляр viewer

```csharp
// Replace with the actual path to your .docx file
string inputPath = @"YOUR_DIRECTORY/input.docx";

if (!System.IO.File.Exists(inputPath))
{
    Console.WriteLine($"Error: The file '{inputPath}' does not exist.");
    return;
}

// The Viewer class represents the Word file you want to render
Viewer viewer = new Viewer(inputPath);
```

*Почему этот шаг важен*: `Viewer` абстрагирует формат Word и подготавливает его к рендерингу. Проверка существования файла предотвращает возникновение `FileNotFoundException` во время выполнения.

## Шаг 4: Настройте `ImageViewOptions` для сглаживания

Сглаживание (antialiasing) делает края плавными в Linux, macOS и на дисплеях с низким разрешением. Без него текст и векторная графика могут выглядеть «зубчатыми».

```csharp
ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(@"YOUR_DIRECTORY", "page_{0}.png"))
{
    // Render each page as a PNG image
    ImageFormat = ImageFileType.Png,

    // Enable antialiasing for smoother edges
    UseAntialiasing = true,

    // Optional: set the DPI to control image size and quality (default is 96)
    // DpiX = 150,
    // DpiY = 150
};
```

> **Note:** `ImageViewOptions` работает с PNG, JPEG и BMP. Флаг `UseAntialiasing` — единственное свойство, необходимое для получения чёткого PNG‑вывода.

## Шаг 5: Рендер документа — сценарии одностраничного и многостраничного вывода

### 5‑a. Рендер одной страницы (или только первой)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Рендер каждой страницы в многостраничном DOCX

```csharp
int pageCount = viewer.GetPagesCount();

for (int i = 1; i <= pageCount; i++)
{
    viewOptions.PageNumber = i;                     // Set the current page
    viewOptions.OutputFilePath = 
        string.Format(@"YOUR_DIRECTORY\page_{0}.png", i); // Unique file name per page

    viewer.View(viewOptions);
    Console.WriteLine($"Page {i} saved as PNG.");
}
```

Метод `Viewer.GetPagesCount()` возвращает общее количество страниц, избавляя от необходимости использовать несуществующее свойство `Pages.Count`.

## Шаг 6: Проверьте результат

Откройте сгенерированные PNG‑файлы в любом просмотрщике изображений. Вы должны увидеть пиксельно‑точное представление оригинальных страниц Word, с плавным текстом и линиями благодаря сглаживанию.

Если изображения выглядят размытыми, увеличьте значения `DpiX` и `DpiY` в `ImageViewOptions`. Более высокий DPI даёт больше пикселей на дюйм, улучшая чёткость, но увеличивая размер файлов.

## Полный, готовый к запуску пример

Ниже представлен полностью готовый `Program.cs`, который можно скопировать в новый консольный проект.

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace DocxToPngDemo
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Define input and output folder
            // -------------------------------------------------
            string inputPath = @"YOUR_DIRECTORY/input.docx";
            string outputFolder = @"YOUR_DIRECTORY";

            // -------------------------------------------------
            // 2️⃣ Validate the source file
            // -------------------------------------------------
            if (!File.Exists(inputPath))
            {
                Console.WriteLine($"Error: File not found – {inputPath}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Create the Viewer instance
            // -------------------------------------------------
            Viewer viewer = new Viewer(inputPath);

            // -------------------------------------------------
            // 4️⃣ Prepare rendering options (antialiasing enabled)
            // -------------------------------------------------
            ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(outputFolder, "page_{0}.png"))
            {
                ImageFormat = ImageFileType.Png,
                UseAntialiasing = true,
                // DpiX = 150,
                // DpiY = 150
            };

            // -------------------------------------------------
            // 5️⃣ Render each page as a separate PNG
            // -------------------------------------------------
            int pageCount = viewer.GetPagesCount();

            for (int i = 1; i <= pageCount; i++)
            {
                viewOptions.PageNumber = i;
                viewOptions.OutputFilePath = string.Format(Path.Combine(outputFolder, "page_{0}.png"), i);
                viewer.View(viewOptions);
                Console.WriteLine($"Page {i} saved to {viewOptions.OutputFilePath}");
            }

            Console.WriteLine("Document conversion completed successfully.");
        }
    }
}
```

### Как запустить

1. Замените `YOUR_DIRECTORY` на абсолютный или относительный путь на вашем компьютере.  
2. Сборка проекта: `dotnet build`.  
3. Запуск: `dotnet run`.  

Вы увидите сообщение об успешном выполнении и один PNG‑файл на каждую страницу в целевой папке.

## Распространённые подводные камни и как их избежать

| Симптом | Причина | Решение |
|---------|-------|-----|
| `System.TypeInitializationException` | Отсутствие нативных зависимостей в Linux | Установите `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Пустой PNG‑файл | Входной файл защищён паролем или повреждён | Передайте пароль через `LoadOptions` при создании `Viewer`. |
| Очень большие PNG‑файлы | DPI оставлен высоким для простых документов | Используйте значение по умолчанию 96 DPI или задайте умеренное (150–300) только при необходимости. |
| Несколько PNG‑файлов с неожиданными именами | `OutputFilePath` не обновляется в каждой итерации | Убедитесь, что путь к файлу включает индекс страницы, как показано в цикле выше. |

## Расширение решения

* **Экспорт в JPEG** — измените `ImageFormat = ImageFileType.Jpeg` и поправьте расширение в `OutputFilePath`.  
* **Пакетная конверсия** — оберните логику рендеринга в цикл `foreach`, который проходит по всем файлам `.docx` в директории.  
* **Интеграция с ASP.NET Core** — возвращайте PNG как `FileResult` из действия контроллера для конвертации «на лету».  

## Заключение

Теперь вы знаете, как **преобразовать docx в png** на C# с помощью GroupDocs.Viewer, включая сглаживание для получения чётких результатов. В этом руководстве рассмотрены все шаги от установки библиотеки до работы с многостраничными документами.

## Что изучать дальше?

Следующие учебники охватывают тесно связанные темы, расширяющие техники, продемонстрированные в этом руководстве. Каждый ресурс содержит полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Как включить сглаживание при конвертации DOCX в PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Convert docx to png in C# – Полное пошаговое руководство](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Export docx as png – Полное руководство на C#](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}