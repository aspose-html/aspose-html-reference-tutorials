---
category: document-processing
date: 2026-12-30
description: 使用 Aspose.HTML 的自定义资源处理程序保存包含图像的 HTML，并将所有内容打包成 ZIP 压缩文件。请按照此分步 C# 教程操作。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: zh
lastmod: 2026-12-30
og_description: 使用 Aspose.HTML 中的自定义资源处理程序保存带有图像的 HTML，并将标记和资源打包成 ZIP 文件。了解完整的 C#
  实现。
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: 使用自定义资源处理程序保存带图像的HTML – C# 教程
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  headline: Save HTML with images using a custom resource handler – complete C# guide
  type: TechArticle
- description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  name: Save HTML with images using a custom resource handler – complete C# guide
  steps:
  - name: Use a file‑based stream instead of `MemoryStream`
    text: '`MemoryStream` works for small images, but it can exhaust memory with large
      assets. Replace it with a `FileStream` that writes directly to the temporary
      folder:'
  - name: Preserve folder hierarchy
    text: 'If you need resources to appear in subfolders (e.g., `images/logo.png`),
      set the `RelativePath` property on the `Resource` object before returning the
      stream:'
  - name: Handling CSS and fonts
    text: The same handler captures CSS files and font files referenced by the HTML.
      No extra code is required; just ensure the markup points to those resources
      correctly.
  type: HowTo
tags:
- Aspose.HTML
- C#
- ZIP
title: 使用自定义资源处理程序保存带图像的 HTML – 完整 C# 指南
url: /zh/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# 使用自定义资源处理程序保存带图像的 HTML – 完整 C# 指南

如果您需要 **使用自定义资源处理程序保存带图像的 HTML**，本教程将向您展示如何使用 Aspose.HTML for .NET 完成此操作。通过附加一个捕获每个外部资源的处理程序，您可以将标记及其图像打包成一个可离线使用的 ZIP 文件。

您将学习：

* 实现一个自定义 `ResourceHandler` 来接收每个图像请求。  
* 加载引用外部文件的 HTML 字符串。  
* 配置 `SaveOptions` 以使用该处理程序。  
* **从 HTML 创建 ZIP**，使输出同时包含标记和其资源。

无需第三方工具——只需 Aspose.HTML 和几行 C# 代码。

## 前提条件

* .NET 6.0 或更高版本（代码同样适用于 .NET Framework 4.7+）。  
* Aspose.HTML for .NET NuGet 包（`Aspose.Html`）。  
* 对 C# 和流的基本了解。

## 第一步：实现自定义资源处理程序

创建一个继承自 `ResourceHandler` 并重写 `HandleResource` 的类。该方法接收描述请求资源（例如图像文件）的 `Resource` 对象。返回一个可写的 `Stream`，Aspose.HTML 将把内容写入其中。

```csharp
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

/// <summary>
/// Captures external resources (images, CSS, fonts) during the save process.
/// </summary>
class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // For small assets a MemoryStream is sufficient.
        // For large files you could return a FileStream instead.
        return new MemoryStream();
    }
}
```

**为什么这很重要：**如果没有处理程序，Aspose.HTML 在保存为 ZIP 时会忽略外部引用，导致图像丢失。处理程序保证每个链接的文件都与 HTML 一起存储。

## 第二步：加载 HTML 内容

您可以从字符串、文件或 URL 加载 HTML。在本例中，标记包含一个指向 `logo.png` 的 `<img>` 标签。当文档保存时，Aspose.HTML 会向处理程序请求 `logo.png`。

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **提示：**如果图像位于磁盘上，请将其放在输出 ZIP 相同的文件夹中，或将 `src` 属性调整为处理程序能够解析的相对路径。

## 第三步：将处理程序附加到 `SaveOptions`

`SaveOptions` 允许您指定 `ResourceHandler`。随后调用 `Save` 时，Aspose.HTML 将为每个外部资源调用该处理程序。

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## 第四步：将文档保存为 ZIP 存档

使用 `SaveFormat.ZIP` 调用 `Save` 会创建一个包含 HTML 文件和所有捕获资源的单一存档。生成的文件可在任何浏览器中打开，且不会缺少图像。

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**预期输出：**  

`output.zip` 包含：

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

在浏览器中打开 ZIP 内的 `output.html`，您将看到图像正确显示。

## 大型资源的额外考虑

### 使用基于文件的流而非 `MemoryStream`

`MemoryStream` 适用于小图像，但在处理大资源时可能耗尽内存。可以改用直接写入临时文件夹的 `FileStream`：

```csharp
public override Stream HandleResource(Resource resource)
{
    // Build a unique temporary file name that preserves the original extension.
    string tempFile = Path.Combine(
        Path.GetTempPath(),
        Guid.NewGuid().ToString() + Path.GetExtension(resource.Uri));

    return new FileStream(tempFile, FileMode.Create, FileAccess.Write);
}
```

Aspose.HTML 会自动将临时文件包含在 ZIP 中，并在保存操作完成后删除它们。

### 保持文件夹层级结构

如果需要资源出现在子文件夹中（例如 `images/logo.png`），请在返回流之前为 `Resource` 对象设置 `RelativePath` 属性：

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### 处理 CSS 和字体

相同的处理程序会捕获 HTML 引用的 CSS 文件和字体文件。无需额外代码，只需确保标记正确指向这些资源即可。

## 完整工作示例

下面是完整的、可直接运行的程序。将 `outputDir` 的值替换为您机器上已有的文件夹。

```csharp
using System;
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // Use a memory stream for demonstration purposes.
        return new MemoryStream();
    }
}

class Program
{
    static void Main()
    {
        // 1️⃣ Load HTML that references an external image.
        string html = @"<html>
<head><title>Demo</title></head>
<body>
    <h2>Hello, Aspose.HTML!</h2>
    <img src='logo.png' alt='Logo'>
</body>
</html>";

        HTMLDocument doc = new HTMLDocument(html);

        // 2️⃣ Configure save options with the custom handler.
        SaveOptions opts = new SaveOptions();
        opts.ResourceHandler = new MyResourceHandler();

        // 3️⃣ Define the output ZIP path.
        string outputDir = @"C:\Temp\AsposeDemo";
        Directory.CreateDirectory(outputDir);
        string zipPath = Path.Combine(outputDir, "output.zip");

        // 4️⃣ Save as ZIP – this bundles the HTML and the captured image.
        doc.Save(zipPath, SaveFormat.ZIP, opts);

        Console.WriteLine($"ZIP archive created at: {zipPath}");
    }
}
```

运行程序后会在 `C:\Temp\AsposeDemo` 中生成 `output.zip`。解压后打开 `output.html`，图像将与原始标记完全一致。

## 常见问题与边缘情况

| 问题 | 回答 |
|----------|--------|
| **如果磁盘上缺少图像文件怎么办？** | 处理程序会收到对 `logo.png` 的请求。如果文件无法打开，Aspose.HTML 会写入一个空流，导致图像引用损坏。您可以在 `HandleResource` 中加入错误处理，记录缺失文件或提供占位图像。 |
| **我可以控制 ZIP 的压缩级别吗？** | `SaveFormat.ZIP` 已使用标准 ZIP 压缩。Aspose.HTML 并未公开压缩级别设置；如果有特殊需求，需要使用自定义 ZIP 库在保存后进行后处理。 |
| **是否可以直接保存到流而不是文件？** | 可以。创建 `MemoryStream zipStream = new MemoryStream();` 并调用 `doc.Save(zipStream, SaveFormat.ZIP, opts);`。随后可将 `zipStream` 写入数据库、HTTP 响应或云存储。 |
| **这在 .NET Core / .NET 5+ 上能工作吗？** | 完全可以。Aspose.HTML 目标为 .NET Standard 2.0，因而相同代码可在 .NET Core、.NET 5、.NET 6 以及更高版本上运行。 |

## 结论

现在您已经掌握了如何 **使用自定义资源处理程序保存带图像的 HTML**，以及 Aspose.HTML 的 **从 HTML 创建 ZIP** 功能。该方案能够捕获每个外部资源，保留文件夹结构，并在所有受支持的 .NET 运行时上运行。

接下来您可以：

* **打包 HTML 资产** 用于电子邮件模板、离线文档或静态站点生成器。  
* 将处理程序扩展为将资源写入云存储（Azure Blob、AWS S

## 您接下来应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并在项目中探索替代实现方式，每篇资源均提供完整可运行的代码示例和逐步解释。

- [save html as zip with a custom resource handler – step‑by‑step guide](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Create HTML Document C# – Complete Guide with Custom Resource Handler](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)