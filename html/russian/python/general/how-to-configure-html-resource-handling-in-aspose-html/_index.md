---
category: general
date: 2026-12-30
description: Научитесь настраивать обработку ресурсов HTML с помощью Aspose.HTML.
  Ограничьте глубину вложенных ресурсов и эффективно сохраняйте документы, используя
  HtmlSaveOptions.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: ru
lastmod: 2026-12-30
og_description: Настройте обработку HTML‑ресурсов в Aspose.HTML, чтобы ограничить
  глубину вложенных ресурсов. Следуйте этому полному руководству, чтобы эффективно
  сохранять HTML.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: Настройка обработки ресурсов HTML – пошаговое руководство по Aspose.HTML
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: Как настроить обработку HTML‑ресурсов в Aspose.HTML
url: /ru/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# Как настроить обработку HTML‑ресурсов в Aspose.HTML

Если вам необходимо **настроить обработку HTML‑ресурсов** для больших веб‑страниц, это руководство покажет вам точные шаги. Ограничивая глубину вложенных ресурсов, вы предотвращаете неконтролируемые загрузки и делаете выходные файлы предсказуемыми.

В этом учебном материале вы увидите, как использовать **ResourceHandlingOptions**, привязать их к **HtmlSaveOptions** и, наконец, сохранить `HTMLDocument` с настроенными ограничениями. Внешние инструменты не требуются — только библиотека Aspose.HTML для .NET.

## Предварительные требования

* .NET 6.0 или более поздняя версия, установленная  
* Лицензия или бесплатная оценочная копия **Aspose.HTML for .NET**  
* IDE, например Visual Studio 2022 (подойдёт любой редактор, поддерживающий C#)

The code snippets assume you have added the `Aspose.Html` NuGet package to your project:

```bash
dotnet add package Aspose.Html
```

## Шаг 1: Создать и настроить **resource handling options**

Первое, что нужно сделать, — создать объект `ResourceHandlingOptions` и задать свойство `MaxHandlingDepth`. Это свойство указывает сохраняющему модулю, сколько уровней связанных ресурсов (изображения, CSS, скрипты и т.д.) следует обрабатывать перед остановкой.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*Почему это важно:* Большие HTML‑страницы часто ссылаются на другие страницы, которые в свою очередь ссылаются на дополнительные ресурсы. Без ограничения глубины сохраняющий модуль может обходить весь веб, что приводит к ошибкам out‑of‑memory или чрезмерно большим выходным файлам. Установка `MaxHandlingDepth` в разумное значение, например **5**, обеспечивает баланс между полнотой и производительностью.

## Шаг 2: Привязать параметры к **HtmlSaveOptions**

Далее создайте экземпляр `HtmlSaveOptions` и назначьте ему `ResourceHandlingOptions`, которые вы только что настроили. `HtmlSaveOptions` управляет тем, как документ записывается на диск, включая то, будут ли ресурсы встроены, сохранены внешне или игнорированы.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*Почему это важно:* Связывая `ResourceHandlingOptions` с `HtmlSaveOptions`, вы гарантируете соблюдение ограничения глубины во время операции сохранения. Флаг `EmbedResources` необязателен, но часто полезен, когда нужен один автономный HTML‑файл.

## Шаг 3: Загрузить исходный HTML‑документ и сохранить его с настроенными параметрами

Теперь загрузите оригинальный HTML‑файл с помощью `HTMLDocument` и вызовите `Save`, передав `HtmlSaveOptions`. Сохраняющий модуль будет учитывать максимальную глубину обработки, которую вы задали ранее.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*Почему это важно:* Этот один вызов выполняет всю тяжёлую работу — парсинг источника, загрузку связанных ресурсов до заданной глубины и запись окончательного HTML. Поскольку вы **настроили обработку HTML‑ресурсов**, операция завершается быстро, а размер вывода остаётся под контролем.

### Ожидаемый результат

После выполнения программы `out.html` будет содержать:

* Исходную разметку из `big.html`  
* Все ресурсы до пяти уровней вложенности (изображения, CSS, шрифты и т.д.), встроенные напрямую, если `EmbedResources` равно `true`  
* Отсутствие ссылок на ресурсы, превышающие пятый уровень, что предотвращает битые или бесконечные загрузки  

Откройте `out.html` в браузере, чтобы убедиться, что страница отображается корректно и что не происходит внешних сетевых запросов к более глубоким ресурсам.

## Распространённые варианты и особые случаи

| Situation | How to adapt the code |
|-----------|-----------------------|
| **Вы хотите игнорировать все внешние ресурсы** | Установите `saveOptions.EmbedResources = false` и, при необходимости, `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **Для конкретного проекта требуется другая глубина** | Измените `handlingOptions.MaxHandlingDepth` на требуемое число (например, `2` для поверхностных сохранений). |
| **Сохранение в поток памяти вместо файла** | Замените `document.Save(outputPath, saveOptions);` на `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **Запуск на .NET Core без лицензии** | Используйте бесплатный оценочный режим; использование API остаётся тем же. |
| **Обработка множества HTML‑файлов пакетно** | Обёрните логику из трёх шагов в цикл `foreach` и переиспользуйте один объект `saveOptions`, чтобы избежать лишних выделений памяти. |

**Совет:** Если после сохранения обнаружены отсутствующие изображения, увеличьте `MaxHandlingDepth` или проверьте исходный HTML на наличие глубоко вложенных `<iframe>` или CSS‑операторов `@import`, которые могут превышать лимит.

## Полный, исполняемый пример

Ниже представлено полное консольное приложение, демонстрирующее весь процесс. Скопируйте код в новый файл `.csproj` и запустите его.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**Что делает эта программа:**

1. Устанавливает ограничение глубины в пять уровней для обработки ресурсов.  
2. Встраивает все разрешённые ресурсы напрямую в выходной HTML.  
3. Загружает `big.html` из указанного каталога.  
4. Сохраняет обработанный файл как `out.html`, соблюдая ограничение глубины.  

Запустите программу, затем откройте `out.html` в любом браузере. Вы должны увидеть страницу, отрендеренную точно как оригинал, но без сетевых запросов к ресурсам глубже пяти уровней.

## Заключение

Теперь вы знаете, как **настроить обработку HTML‑ресурсов** в Aspose.HTML, ограничить глубину вложенных ресурсов и эффективно сохранять документы. Создавая объект `ResourceHandlingOptions`, привязывая его к `HtmlSaveOptions` и используя эти параметры при вызове `HTMLDocument.Save`, вы получаете полный контроль над обработкой внешних ресурсов.

Далее вы можете изучить:

* **Тонкая настройка режимов сохранения ресурсов** (например, `ResourceSavingMode.External`)  
* **Сжатие встроенных ресурсов** для уменьшения размера файла  
* **Пакетная обработка нескольких HTML‑файлов** с параллелизмом для масштабных миграций  

Экспериментируйте с различными значениями `MaxHandlingDepth` и стратегиями встраивания, чтобы найти оптимальный баланс между производительностью и размером для вашего проекта. Приятного кодирования!

## Что стоит изучить дальше?

Следующие учебные материалы охватывают тесно связанные темы, основанные на техниках, продемонстрированных в этом руководстве. Каждый ресурс содержит полностью рабочие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и исследовать альтернативные подходы к реализации в ваших проектах.

- [Пользовательский обработчик ресурсов в Aspose HTML – Руководство по сохранению в поток](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Как ограничить глубину вложенных ресурсов с помощью Aspose.HTML в Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [Создание параметров обработки ресурсов и загрузка HTML‑документа в Python](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)