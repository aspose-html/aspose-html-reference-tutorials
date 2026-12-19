---
category: general
date: 2026-12-19
description: Узнайте, как преобразовать SVG в PNG и выполнить конвертацию HTML в Word
  с полным руководством на C# с использованием GroupDocs.Conversion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert svg to png
- html to word conversion
- vector to raster conversion
- how to convert xhtml
- how to convert svg
language: ru
lastmod: 2026-12-19
og_description: Конвертировать SVG в PNG и преобразовать HTML в Word на C#. Следуйте
  этому полному руководству, чтобы работать с преобразованием векторного изображения
  в растровое и с документами XHTML.
og_image_alt: Screenshot showing C# code that converts SVG to PNG and XHTML to DOCX
og_title: Конвертировать SVG в PNG и HTML в Word на C# – пошаговое руководство
schemas:
- author: GroupDocs
  dateModified: '2026-12-19'
  description: Learn how to convert svg to png and achieve html to word conversion
    with a complete C# guide using GroupDocs.Conversion.
  headline: How to convert svg to png and perform html to word conversion in C#
  type: TechArticle
tags:
- C#
- file conversion
- GroupDocs
- SVG
- DOCX
title: Как преобразовать SVG в PNG и выполнить конвертацию HTML в Word на C#
url: /ru/java/conversion-html-to-other-formats/how-to-convert-svg-to-png-and-perform-html-to-word-conversio/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как конвертировать svg в png и выполнить преобразование html в word в C#

Если вам нужно **convert svg to png** быстро, это руководство покажет готовое решение. Оно также охватывает **html to word conversion**, так что вы можете преобразовать файлы XHTML в документы DOCX в том же проекте. Вы увидите, почему использование единой библиотеки упрощает как *vector to raster conversion*, так и *HTML to Word conversion*.

В этом руководстве вы:

* Настроите консольное приложение .NET с необходимым пакетом NuGet.  
* Конвертируете изображение SVG в файл PNG (классическое *vector to raster conversion*).  
* Конвертируете файл XHTML в документ DOCX (типичное *html to word conversion*).  
* Запустите программу и проверите результат.

Единственное требование — актуальный .NET SDK (6.0 или новее) и Visual Studio 2022 или любая другая IDE по вашему выбору.

## Prerequisites

| Требование | Почему это важно |
|-------------|----------------|
| .NET 6.0 SDK or newer | Provides the runtime for the C# console app. |
| GroupDocs.Conversion for .NET (`GroupDocs.Conversion`) | Handles both SVG → PNG and XHTML → DOCX conversions with a unified API. |
| Basic C# knowledge | Enables you to understand and modify the sample code. |

> **Pro tip:** Бесплатный уровень GroupDocs.Conversion достаточен для разработки и тестирования. Для производственных нагрузок может потребоваться коммерческая лицензия.

## Step 1: Create the project and add the conversion library

Откройте терминал и выполните:

```bash
dotnet new console -n FileConversionDemo
cd FileConversionDemo
dotnet add package GroupDocs.Conversion --version 23.10
```

Команда `dotnet add package` загружает библиотеку **GroupDocs.Conversion**, которая реализует функции *how to convert svg* и *how to convert xhtml*, необходимые нам.

## Step 2: Write the conversion code

Замените содержимое `Program.cs` следующим полным примером программы. Он содержит два независимых метода — один для **convert svg to png**, другой для **html to word conversion**.

```csharp
using System;
using GroupDocs.Conversion;
using GroupDocs.Conversion.Options.Convert;

namespace FileConversionDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Define input and output folders (adjust to your environment)
            string basePath = @"YOUR_DIRECTORY";
            string svgInput  = System.IO.Path.Combine(basePath, "input.svg");
            string pngOutput = System.IO.Path.Combine(basePath, "output.png");
            string xhtmlInput  = System.IO.Path.Combine(basePath, "input.xhtml");
            string docxOutput = System.IO.Path.Combine(basePath, "output.docx");

            try
            {
                // 1️⃣ Convert SVG to PNG (vector to raster conversion)
                ConvertSvgToPng(svgInput, pngOutput);
                Console.WriteLine($"✅ SVG converted to PNG: {pngOutput}");

                // 2️⃣ Convert XHTML to DOCX (html to word conversion)
                ConvertXhtmlToDocx(xhtmlInput, docxOutput);
                Console.WriteLine($"✅ XHTML converted to DOCX: {docxOutput}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"❌ Conversion failed: {ex.Message}");
            }
        }

        /// <summary>
        /// Converts an SVG image to a PNG file.
        /// This method demonstrates the recommended way to **convert svg to png** using GroupDocs.
        /// </summary>
        static void ConvertSvgToPng(string inputPath, string outputPath)
        {
            // Load the source SVG file
            using var converter = new Converter(inputPath);

            // Set PNG as the target format
            var pngOptions = new PngConvertOptions();

            // Execute the conversion
            converter.Convert(outputPath, pngOptions);
        }

        /// <summary>
        /// Converts an XHTML document to a DOCX file.
        /// This fulfills the typical **html to word conversion** scenario.
        /// </summary>
        static void ConvertXhtmlToDocx(string inputPath, string outputPath)
        {
            // Load the source XHTML file
            using var converter = new Converter(inputPath);

            // DOCX is the desired output format
            var docxOptions = new DocxConvertOptions();

            // Perform the conversion
            converter.Convert(outputPath, docxOptions);
        }
    }
}
```

### Why this code works

* `Converter` — единственный класс, который абстрагирует определение формата файла.  
* `PngConvertOptions` указывает библиотеке отрисовать SVG как растровое изображение — именно *vector to raster conversion*, которое вам нужно.  
* `DocxConvertOptions` инструктирует движок создать документ Word, автоматически обрабатывая *html to word conversion*.  
* Использование операторов `using` гарантирует своевременное освобождение неуправляемых ресурсов (например, потоков).

## Step 3: Prepare sample input files

Поместите два файла в `YOUR_DIRECTORY`:

1. **input.svg** — любой корректный SVG‑разметка (например, простой круг).  
2. **input.xhtml** — документ XHTML, соответствующий спецификации W3C XHTML 1.0.

Пример `input.svg`:

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <rect width="200" height="200" fill="#4CAF50"/>
  <text x="100" y="115" font-size="30" text-anchor="middle" fill="white">SVG</text>
</svg>
```

Пример `input.xhtml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
  <head><title>Sample XHTML</title></head>
  <body>
    <h1>Hello, Word!</h1>
    <p>This paragraph will appear in the generated DOCX file.</p>
  </body>
</html>
```

## Step 4: Run the application

```bash
dotnet run
```

Вы должны увидеть вывод консоли, похожий на:

```
✅ SVG converted to PNG: YOUR_DIRECTORY\output.png
✅ XHTML converted to DOCX: YOUR_DIRECTORY\output.docx
```

### Expected results

* **output.png** — растровое изображение, точно соответствующее оригинальному SVG (операция *convert svg to png* выполнена успешно).  
* **output.docx** — документ Word, сохраняющий заголовки и структуру абзацев из исходного XHTML (операция *html to word conversion* выполнена успешно).

Откройте PNG в любом просмотрщике изображений, а DOCX — в Microsoft Word или LibreOffice Writer, чтобы убедиться, что визуальная точность сохранена.

## Common questions and edge cases

| Вопрос | Ответ |
|----------|--------|
| *Can I control PNG resolution?* | Да. Установите `pngOptions.Width` и `pngOptions.Height` перед вызовом `Convert`. |
| *What if the SVG contains external fonts?* | Встроите шрифты в SVG или предоставьте пользовательский `FontResolver` конвертеру. |
| *Will the converter handle CSS in XHTML?* | GroupDocs учитывает встроенные стили и блоки `<style>`. Внешние CSS‑файлы необходимо предварительно инлайнить. |
| *How to convert a batch of SVG files?* | Оберните `ConvertSvgToPng` в цикл `foreach (var file in Directory.GetFiles(..., "*.svg"))`. |
| *Is there a way to convert SVG to JPEG instead of PNG?* | Используйте `JpegConvertOptions` вместо `PngConvertOptions`. |

## Step 5: Extending the solution (optional)

Если вам нужно **convert svg to png** для большого количества изображений, рассмотрите:

* Параллелизацию конвертации с помощью `Parallel.ForEach`.  
* Кеширование экземпляра конвертера для повторного использования (конструктор лёгкий).  

Для более продвинутых сценариев *html to word conversion* изучите:

* `DocxConvertOptions.PreserveFormatting` для сохранения CSS‑стилей.  
* Добавление пользовательского `IImageHandler` для замены недостающих изображений во время конвертации.

## Conclusion

Теперь у вас есть полностью готовый к продакшену пример, который **convert svg to png** и выполняет **html to word conversion** с помощью одной .NET‑библиотеки. Руководство охватывало настройку проекта, полный исходный код, подготовку входных файлов, запуск и проверку результатов.  

Отсюда вы можете экспериментировать с другими форматами, поддерживаемыми GroupDocs (например, SVG → JPEG, HTML → PDF), или интегрировать логику конвертации в веб‑API для обработки по запросу.  

Счастливого кодинга, и не стесняйтесь исследовать дальнейшие шаги, такие как *vector to raster conversion* для пакетных конвейеров изображений или расширение *how to convert xhtml* на другие форматы Office.

## What Should You Learn Next?

Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими освоить дополнительные возможности API и изучить альтернативные подходы в ваших проектах.

- [Конвертировать SVG в PNG на Java – Руководство по пакетной конвертации](/html/english/java/conversion-html-to-various-image-formats/convert-svg-to-png-in-java-batch-conversion-guide/)
- [Конвертировать SVG в PNG на Python – Полное пошаговое руководство](/html/english/python/general/convert-svg-to-png-in-python-complete-step-by-step-guide/)
- [Как конвертировать HTML‑файл в документ Word и изображения PNG с помощью Python](/html/english/python/general/how-to-convert-html-file-to-word-document-and-png-images-wit/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}