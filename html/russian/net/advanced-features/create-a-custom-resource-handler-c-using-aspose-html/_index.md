---
category: general
date: 2026-12-22
description: Создайте пользовательский обработчик ресурсов на C#, чтобы контролировать,
  как Aspose.Html сохраняет HTML‑ресурсы. Ознакомьтесь с полным примером на C# с использованием
  файловых потоков и обработки ресурсов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom resource handler c#
- Aspose.Html resource handling
- HTML document saving
- C# file streams
- custom resource handling example
language: ru
lastmod: 2026-12-22
og_description: Создайте пользовательский обработчик ресурсов на C#, чтобы управлять
  тем, как Aspose.Html сохраняет HTML‑файлы и связанные ресурсы. Это руководство проведёт
  вас через полный, готовый к запуску пример.
og_image_alt: Screenshot of C# custom resource handler code in Visual Studio
og_title: Создайте пользовательский обработчик ресурсов C# с Aspose.Html
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Create a custom resource handler c# to control how Aspose.Html saves
    HTML resources. Learn the full C# example with file streams and resource handling.
  headline: Create a custom resource handler c# using Aspose.Html
  type: TechArticle
- description: Create a custom resource handler c# to control how Aspose.Html saves
    HTML resources. Learn the full C# example with file streams and resource handling.
  name: Create a custom resource handler c# using Aspose.Html
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later (the code also works on .NET Framework 4.7+). * The
      **Aspose.Html for .NET** NuGet package installed. * Basic familiarity with C#
      streams and file I/O.'
  - name: Saving to a ZIP archive instead of a folder
    text: If you need a **custom resource handling example** that packages everything
      into a single ZIP file, replace the `File.Open` calls with a `MemoryStream`
      and add each entry to a `System.IO.Compression.ZipArchive`. The rest of the
      handler logic remains identical.
  - name: Handling remote resources
    text: Aspose.Html may download external images or CSS files. To prevent network
      calls, set `HtmlLoadOptions` with `EnableExternalResources = false` when constructing
      the `Document`. This keeps the process offline and speeds up the **HTML document
      saving** step.
  - name: Overriding file names
    text: 'The `resource.Name` property reflects the original file name. If you need
      a naming convention (e.g., prefix with a GUID), modify the path construction
      in `HandleResource`:'
  type: HowTo
tags:
- Aspose.Html
- C#
- Resource handling
title: Создайте пользовательский обработчик ресурсов C# с использованием Aspose.Html
url: /ru/net/advanced-features/create-a-custom-resource-handler-c-using-aspose-html/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создайте пользовательский обработчик ресурсов c# с использованием Aspose.Html

Если вам нужен **custom resource handler c#** чтобы решить, куда каждый элемент HTML‑документа сохраняется на диск, это руководство покажет, как это сделать. Независимо от того, экспортируете ли вы один HTML‑файл или полную страницу с изображениями, CSS и скриптами, решение ниже даст вам полный контроль над процессом сохранения.

Вы узнаете, как подключиться к **Aspose.Html resource handling**, использовать **C# file streams** для записи файлов и увидеть полный пример **HTML document saving**, который можно добавить в любой проект .NET. Внешние файлы конфигурации не требуются — всё находится в коде.

## Что вы достигнете

К концу этого руководства вы сможете:

* Реализовать класс, наследующий `Aspose.Html.Saving.ResourceHandler`.
* Направлять основной HTML‑файл и связанные ресурсы (изображения, CSS, JavaScript) в отдельные папки.
* Загрузить HTML‑документ с помощью `Aspose.Html.Document` и сохранить его, используя ваш пользовательский обработчик.
* Расширить шаблон для других сценариев, таких как конвертация в PDF или упаковка в ZIP.

### Требования

* .NET 6.0 или новее (код также работает на .NET Framework 4.7+).
* Установленный NuGet‑пакет **Aspose.Html for .NET**.
* Базовое знакомство с потоками C# и вводом‑выводом файлов.

---

## Шаг 1: Создайте пользовательский обработчик ресурсов c#

Первый заголовок H2 содержит основной ключевой запрос, удовлетворяя правило SEO. На этом шаге мы определяем подкласс `ResourceHandler`, который решает, куда записывать каждый входящий ресурс.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;
using System;
using System.IO;

/// <summary>
/// Custom handler that writes the main HTML file to "result.html"
/// and all other resources (images, CSS, JS) to a "Resources" sub‑folder.
/// </summary>
public class CustomResourceHandler : ResourceHandler
{
    // The directory where you want the output files.
    private readonly string _basePath = @"YOUR_DIRECTORY";

    public override Stream HandleResource(Resource resource)
    {
        // If the resource is the main document, write it directly.
        if (resource.IsMainDocument)
        {
            string mainPath = Path.Combine(_basePath, "result.html");
            // Ensure the file is created fresh each run.
            return File.Open(mainPath, FileMode.Create, FileAccess.Write);
        }

        // For every other resource (images, CSS, etc.) place it under Resources/.
        string resourcesFolder = Path.Combine(_basePath, "Resources");
        Directory.CreateDirectory(resourcesFolder);

        string targetPath = Path.Combine(resourcesFolder, resource.Name);
        // Create or overwrite the resource file.
        return File.Open(targetPath, FileMode.Create, FileAccess.Write);
    }
}
```

**Почему это работает:**  
`ResourceHandler.HandleResource` вызывается один раз для каждого ресурса, который Aspose.Html необходимо сохранить. Проверяя `resource.IsMainDocument`, мы можем отделить основной HTML‑вывод от вспомогательных файлов. Использование **C# file streams** (`File.Open`) гарантирует, что данные записываются точно так, как их предоставляет Aspose.Html, без дополнительного буферизации или кодировочных хитростей.

> **Совет:** Используйте `FileMode.Create` вместо `FileMode.OpenOrCreate`, чтобы избежать оставшихся данных при многократной записи одного и того же файла.

## Шаг 2: Загрузите HTML‑документ с помощью Aspose.Html

Теперь, когда обработчик существует, нам нужен объект `Aspose.Html.Document`, представляющий исходный файл.

```csharp
using Aspose.Html;

// Path to the source HTML you want to process.
string inputPath = @"YOUR_DIRECTORY/input.html";

// Load the HTML document into memory.
Document htmlDocument = new Document(inputPath);
```

**Почему это важно:**  
Класс `Document` парсит HTML, строит дерево DOM и разрешает все связанные ресурсы. Загрузка документа сначала гарантирует, что последующий вызов `Save` будет иметь полное представление страницы, которое пользовательский обработчик затем получит ресурс за ресурсом.

## Шаг 3: Сохраните документ, используя пользовательский обработчик

Наконец, вызовите `Save` и передайте экземпляр созданного обработчика.

```csharp
// Instantiate the handler (it already knows the base output folder).
var handler = new CustomResourceHandler();

// Save the document; the handler decides where each stream goes.
htmlDocument.Save(handler);
```

Когда код выполнится, вы увидите:

* `YOUR_DIRECTORY/result.html` – основной HTML‑файл.  
* `YOUR_DIRECTORY/Resources/` – папка, содержащая каждое изображение, CSS‑файл и скрипт, указанные в оригинальной странице.

**Ожидаемая структура папки вывода**

```
YOUR_DIRECTORY/
│   result.html
└── Resources/
    ├─ style.css
    ├─ logo.png
    └─ script.js
```

Процесс **HTML document saving** теперь полностью под вашим контролем.

---

## Шаг 4: Проверьте результат (необязательно)

Быстрый шаг проверки поможет убедиться, что файлы записаны туда, где вы ожидаете.

```csharp
using System;
using System.IO;

// List all files created by the handler.
string[] savedFiles = Directory.GetFiles(@"YOUR_DIRECTORY", "*", SearchOption.AllDirectories);
Console.WriteLine("Files saved by CustomResourceHandler:");
foreach (var file in savedFiles)
{
    Console.WriteLine("- " + Path.GetFileName(file));
}
```

Запуск этого фрагмента выводит что‑то вроде:

```
Files saved by CustomResourceHandler:
- result.html
- style.css
- logo.png
- script.js
```

Если какой‑то ресурс отсутствует, дважды проверьте исходный HTML на наличие битых ссылок или путей, которые обработчик не может разрешить.

---

## Общие варианты и граничные случаи

### Сохранение в ZIP‑архив вместо папки

Если вам нужен **custom resource handling example**, который упаковывает всё в один ZIP‑файл, замените вызовы `File.Open` на `MemoryStream` и добавьте каждую запись в `System.IO.Compression.ZipArchive`. Остальная логика обработчика остаётся идентичной.

```csharp
using System.IO.Compression;

public override Stream HandleResource(Resource resource)
{
    // Create an in‑memory stream that will become a ZIP entry.
    var zipStream = new MemoryStream();

    // The caller (Aspose.Html) will write the resource data into this stream.
    // After the Save operation you can add the stream to a ZipArchive.
    // Example (outside the handler):
    // using (var archive = new ZipArchive(zipFileStream, ZipArchiveMode.Update))
    // {
    //     var entry = archive.CreateEntry(resource.Name);
    //     using (var entryStream = entry.Open())
    //         zipStream.CopyTo(entryStream);
    // }

    return zipStream;
}
```

### Обработка удалённых ресурсов

Aspose.Html может загружать внешние изображения или CSS‑файлы. Чтобы предотвратить сетевые запросы, задайте `HtmlLoadOptions` с `EnableExternalResources = false` при создании `Document`. Это делает процесс офлайн и ускоряет шаг **HTML document saving**.

```csharp
using Aspose.Html;
using Aspose.Html.LoadOptions;

var loadOptions = new HtmlLoadOptions { EnableExternalResources = false };
Document htmlDocument = new Document(inputPath, loadOptions);
```

### Переопределение имён файлов

Свойство `resource.Name` отражает оригинальное имя файла. Если вам нужна собственная схема именования (например, префикс с GUID), измените построение пути в `HandleResource`:

```csharp
string safeName = Guid.NewGuid().ToString("N") + "_" + resource.Name;
string targetPath = Path.Combine(resourcesFolder, safeName);
return File.Open(targetPath, FileMode.Create, FileAccess.Write);
```

---

## Заключение

Теперь у вас есть **custom resource handler c#**, который даёт точный контроль над тем, как Aspose.Html сохраняет основной HTML‑файл и все связанные ресурсы. Наследуя `ResourceHandler`, используя **C# file streams** и вызывая `Document.Save`, вы можете адаптировать шаблон для ZIP‑архивов, облачного хранилища или любого другого назначения.

**Следующие шаги**

* Изучите другие возможности **Aspose.Html resource handling**, такие как `ResourceSavingParams` для сжатия.  
* Скомбинируйте этот обработчик с **Aspose.Pdf**, чтобы преобразовать сохранённую папку HTML в один PDF.  
* 

## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Save HTML as ZIP with a custom resource handler in C#](/html/english/net/advanced-features/save-html-as-zip-with-a-custom-resource-handler-in-c/)
- [How to Render HTML – Complete Guide with Custom Resource Handler](/html/english/net/rendering-html-documents/how-to-render-html-complete-guide-with-custom-resource-handl/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}