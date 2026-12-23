---
category: general
date: 2026-12-22
description: 使用 C# 和 GroupDocs.Viewer 将 HTML 生成 PNG。学习如何将 HTML 渲染为 PNG、将 HTML 转换为
  PNG，以及在几行代码中将 HTML 保存为 PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: zh
lastmod: 2026-12-22
og_description: 在 C# 中将 HTML 生成 PNG。本教程展示了如何将 HTML 渲染为 PNG、将 HTML 转换为 PNG，以及高效地将 HTML
  保存为 PNG。
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: 使用 C# 将 HTML 转换为 PNG – 快速分步指南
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
title: 如何使用 C# 和 GroupDocs.Viewer 将 HTML 转换为 PNG
url: /zh/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 C# 和 GroupDocs.Viewer 将 HTML 创建为 PNG

如果您需要在 .NET 应用程序中 **将 HTML 创建为 PNG**，本指南将逐步带您完成整个过程。您将看到如何将 HTML 渲染为 PNG、将 HTML 转换为 PNG，以及仅使用几行 C# 代码将 HTML 保存为 PNG。

将 HTML 渲染为图像在生成缩略图、在报告中嵌入网页内容或将页面归档为静态视觉素材时非常方便。下面的示例使用官方的 GroupDocs.Viewer for .NET 库，因此代码仅依赖真实的 API 调用。

## 前提条件

* 已安装 .NET 6.0 SDK 或更高版本  
* 支持 C# 的 IDE（Visual Studio、Rider、VS Code 等）  
* 有效的 GroupDocs.Viewer for .NET 许可证（免费试用可用于测试）  
* 您想要转换的 HTML 文件（`styled.html`）  

## 第一步：安装 GroupDocs.Viewer NuGet 包

在项目文件夹的终端中运行：

```bash
dotnet add package GroupDocs.Viewer
```

该包会添加 `Viewer` 类和 `ImageOptions` 类型，您需要它们来 **将 HTML 渲染为 PNG**。

## 第二步：设置项目并导入命名空间

创建一个新的控制台应用程序或将以下代码添加到现有项目中：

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

### 为什么需要这些命名空间？

* `GroupDocs.Viewer` 提供 `Viewer` 类，用于解析 HTML 及其他文档类型。  
* `GroupDocs.Viewer.Options` 包含 `ImageOptions`，用于控制 PNG 的生成方式（尺寸、分辨率等）。  

## 第三步：解释代码的每个部分

### 初始化 Viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*`Viewer` 构造函数读取 HTML 文件并构建内部表示，以便进行渲染。*  
`LoadOptions.BasePath` 告诉 Viewer 在哪里查找链接的 CSS 文件、图像或字体，防止出现 “资源未找到” 错误。

### 配置图像渲染选项

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` 不暴露 `FontStyle` 属性，因为 Viewer 会自动遵循源 HTML 中的 `<b>`、`<i>` 以及 CSS 的 font‑weight/font‑style 声明。您仍然可以控制输出尺寸和 DPI，这对高分辨率缩略图非常有用。

### 渲染并保存 PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

`View` 方法直接将渲染后的图像写入提供的 `Stream`。文件扩展名（`.png`）决定图像格式，因此只需更改输出路径即可切换为 `.jpeg`。

## 第四步：运行程序并验证输出

1. 构建项目：`dotnet build`  
2. 执行程序：`dotnet run`  

程序完成后，打开 `C:\Temp\styled.png`。您应该能看到 `styled.html` 的像素级完美渲染。

![HTML 渲染为 PNG](rendered-html.png "将 styled.html 渲染为 PNG 的结果")

*上图的替代文字：“使用 GroupDocs.Viewer 在 C# 中将 HTML 渲染为 PNG”*  

## 常见变体和边缘情况

| 情况 | 处理方法 |
|-----------|-----------------|
| **大型 HTML 文件** | 循环遍历 `viewer.PageCount`，对每一页调用 `viewer.View(options, stream)`，生成多个 PNG 文件。 |
| **外部资源（CSS、图像）** | 如代码所示，将 `LoadOptions.BasePath` 设置为包含这些资源的文件夹。 |
| **需要透明背景** | 添加 `options.BackgroundColor = System.Drawing.Color.Transparent;` —— PNG 支持透明。 |
| **不同 DPI** | 将 `options.Resolution = 300;` 设置为打印质量输出。 |
| **仅渲染页面的一部分** | 使用 `options.CropArea` 定义需要捕获的矩形区域。 |

**专业提示：** 批量转换大量 HTML 文件时，针对每个文件复用一个 `Viewer` 实例并及时释放它。这可以降低长时间运行服务的内存压力。

## 第五步：清理资源（可选）

`Viewer` 类实现了 `IDisposable`。如上所示将其包装在 `using` 块中，可确保在转换完成后立即释放非托管资源（本机库、文件句柄）。

如果您更喜欢显式释放，可以这样写：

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

## 结论

现在您已经掌握了使用 C# 和 GroupDocs.Viewer **将 HTML 创建为 PNG** 的方法。完整的解决方案加载 HTML 文件，配置图像渲染选项，并将结果保存为 PNG 图像——全部只需几行简洁的代码。

### 接下来可以探索的内容

* **将 HTML 渲染为 JPEG** – 将输出扩展名改为 `.jpeg`，并通过 `options.JpegQuality` 调整压缩设置。  
* **批量转换** – 遍历 HTML 文件目录，对每个文件调用 `ConvertHtmlToPng`。  
* **ASP.NET Core 端点** – 在控制器操作中直接返回 PNG 流，实现即时渲染。  

欢迎尝试不同的渲染选项，以满足项目的视觉需求。祝编码愉快！

## 接下来应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 的其他功能，并在自己的项目中探索替代实现方式。每个资源都提供完整的可运行代码示例和逐步说明。

- [Create HTML Document C# – Render HTML to PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Create HTML Document C# – Render to PNG with High‑Quality Output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML to PNG and Save to ZIP with C# – Complete Guide](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}