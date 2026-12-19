---
category: general
date: 2026-12-19
description: 学习如何将 SVG 转换为 PNG，并使用 GroupDocs.Conversion 的完整 C# 指南实现 HTML 到 Word 的转换。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert svg to png
- html to word conversion
- vector to raster conversion
- how to convert xhtml
- how to convert svg
language: zh
lastmod: 2026-12-19
og_description: 在 C# 中将 SVG 转换为 PNG 并将 HTML 转换为 Word。请遵循本完整指南，处理矢量转光栅转换和 XHTML 文档。
og_image_alt: Screenshot showing C# code that converts SVG to PNG and XHTML to DOCX
og_title: 在 C# 中将 SVG 转换为 PNG，将 HTML 转换为 Word 的逐步指南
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
title: 如何在 C# 中将 SVG 转换为 PNG 并执行 HTML 到 Word 的转换
url: /zh/java/conversion-html-to-other-formats/how-to-convert-svg-to-png-and-perform-html-to-word-conversio/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 C# 中将 svg 转换为 png 并执行 html 到 word 的转换

如果您需要快速 **convert svg to png**，本指南为您提供一个即开即用的解决方案。它还涵盖 **html to word conversion**，因此您可以在同一项目中将 XHTML 文件转换为 DOCX 文档。您将了解使用单一库如何简化 *vector to raster conversion* 和 *HTML to Word conversion*。

在本教程中，您将：

* 使用所需的 NuGet 包设置 .NET 控制台应用程序。  
* 将 SVG 图像转换为 PNG 文件（经典的 *vector to raster conversion*）。  
* 将 XHTML 文件转换为 DOCX 文档（典型的 *html to word conversion*）。  
* 运行程序并验证输出。

唯一的前提是最近的 .NET SDK（6.0 或更高）以及 Visual Studio 2022 或您喜欢的任何 IDE。

## Prerequisites

| Requirement | Why it matters |
|-------------|----------------|
| .NET 6.0 SDK 或更高版本 | 为 C# 控制台应用提供运行时。 |
| GroupDocs.Conversion for .NET (`GroupDocs.Conversion`) | 使用统一的 API 处理 SVG → PNG 和 XHTML → DOCX 转换。 |
| Basic C# knowledge | 使您能够理解并修改示例代码。 |

> **专业提示：** GroupDocs.Conversion 的免费层已足以用于开发和测试。对于生产工作负载，您可能需要商业许可证。

## Step 1: Create the project and add the conversion library

打开终端并运行：

```bash
dotnet new console -n FileConversionDemo
cd FileConversionDemo
dotnet add package GroupDocs.Conversion --version 23.10
```

`dotnet add package` 命令会下载 **GroupDocs.Conversion** 库，该库实现了我们需要的 *how to convert svg* 和 *how to convert xhtml* 功能。

## Step 2: Write the conversion code

将 `Program.cs` 的内容替换为以下完整程序。它包含两个独立的方法——一个用于 **convert svg to png**，另一个用于 **html to word conversion**。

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

### 为什么这段代码有效

* `Converter` 是一个抽象文件格式检测的单一类。  
* `PngConvertOptions` 告诉库将 SVG 渲染为栅格图像——正是您所需的 *vector to raster conversion*。  
* `DocxConvertOptions` 指示引擎生成 Word 文档，自动处理 *html to word conversion*。  
* 使用 `using` 语句可确保及时释放非托管资源（例如流）。

## Step 3: Prepare sample input files

在 `YOUR_DIRECTORY` 中放置两个文件：

1. **input.svg** – 任意有效的 SVG 标记（例如，一个简单的圆形）。  
2. **input.xhtml** – 符合 W3C XHTML 1.0 规范的 XHTML 文档。

Example `input.svg`:

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <rect width="200" height="200" fill="#4CAF50"/>
  <text x="100" y="115" font-size="30" text-anchor="middle" fill="white">SVG</text>
</svg>
```

Example `input.xhtml`:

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

您应该会看到类似以下的控制台输出：

```
✅ SVG converted to PNG: YOUR_DIRECTORY\output.png
✅ XHTML converted to DOCX: YOUR_DIRECTORY\output.docx
```

### 预期结果

* **output.png** – 与原始 SVG 完全相同的栅格图像（*convert svg to png* 操作成功）。  
* **output.docx** – 保留了 XHTML 源文件中的标题和段落结构的 Word 文档（*html to word conversion* 成功）。

在任意图像查看器中打开 PNG，在 Microsoft Word 或 LibreOffice Writer 中打开 DOCX，以验证转换保持了视觉保真度。

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| *我可以控制 PNG 分辨率吗？* | 可以。在调用 `Convert` 之前设置 `pngOptions.Width` 和 `pngOptions.Height`。 |
| *如果 SVG 包含外部字体怎么办？* | 将字体嵌入 SVG，或向转换器提供自定义 `FontResolver`。 |
| *转换器会处理 XHTML 中的 CSS 吗？* | GroupDocs 尊重内联样式和嵌入的 `<style>` 块。外部 CSS 文件必须预先内联。 |
| *如何批量转换 SVG 文件？* | 在 `foreach (var file in Directory.GetFiles(..., "*.svg"))` 循环中调用 `ConvertSvgToPng`。 |
| *有没有办法将 SVG 转换为 JPEG 而不是 PNG？* | 使用 `JpegConvertOptions` 而不是 `PngConvertOptions`。 |

## Step 5: Extending the solution (optional)

如果您需要为大量图像 **convert svg to png**，可以考虑：

* 使用 `Parallel.ForEach` 并行化转换。  
* 缓存转换器实例以重复使用（构造函数开销小）。  

对于更高级的 *html to word conversion* 场景，探索：

* `DocxConvertOptions.PreserveFormatting` 用于保留 CSS 样式。  
* 添加自定义 `IImageHandler` 以在转换期间替换缺失的图像。

## Conclusion

您现在拥有一个完整的、可投入生产的示例，使用单一 .NET 库 **convert svg to png** 并执行 **html to word conversion**。本指南涵盖了项目设置、完整源代码、输入准备、执行以及验证步骤。

接下来，您可以尝试 GroupDocs 支持的其他格式（例如，SVG → JPEG、HTML → PDF），或将转换逻辑集成到 Web API 中，实现按需处理。

祝编码愉快，欢迎探索后续步骤，如批量图像管道的 *vector to raster conversion* 或将 *how to convert xhtml* 扩展到其他 Office 格式。

## What Should You Learn Next?

以下教程涵盖与本指南技术紧密相关的主题，每个资源都包含完整的可运行代码示例和逐步说明，帮助您掌握更多 API 功能并在项目中探索替代实现方式。

- [将 SVG 转换为 PNG（Java） – 批量转换指南](/html/english/java/conversion-html-to-various-image-formats/convert-svg-to-png-in-java-batch-conversion-guide/)
- [将 SVG 转换为 PNG（Python） – 完整分步指南](/html/english/python/general/convert-svg-to-png-in-python-complete-step-by-step-guide/)
- [如何使用 Python 将 HTML 文件转换为 Word 文档和 PNG 图像](/html/english/python/general/how-to-convert-html-file-to-word-document-and-png-images-wit/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}