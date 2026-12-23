---
category: general
date: 2026-12-22
description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render HTML
  to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: en
lastmod: 2026-12-22
og_description: Create PNG from HTML in C#. This tutorial shows how to render HTML
  to PNG, convert HTML to PNG, and save HTML as PNG efficiently.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Create PNG from HTML with C# – quick step‑by‑step guide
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
title: How to create PNG from HTML with C# and GroupDocs.Viewer
url: /net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to create PNG from HTML with C# and GroupDocs.Viewer

If you need to **create PNG from HTML** in a .NET application, this guide walks you through the exact steps. You’ll see how to render HTML to PNG, convert HTML to PNG, and save HTML as PNG using just a few lines of C# code.

Rendering HTML as an image is handy when you want to generate thumbnails, embed web content in reports, or archive pages as static visuals. The example below uses the official GroupDocs.Viewer for .NET library, so the code relies only on real API calls.

## Prerequisites

Before you start, make sure you have:

* .NET 6.0 SDK or later installed  
* A C#‑compatible IDE (Visual Studio, Rider, VS Code, etc.)  
* A valid GroupDocs.Viewer for .NET license (the free trial works for testing)  
* An HTML file (`styled.html`) that you want to convert  

## Step 1: Install the GroupDocs.Viewer NuGet package

Open a terminal in your project folder and run:

```bash
dotnet add package GroupDocs.Viewer
```

The package adds the `Viewer` class and the `ImageOptions` type that you need to **render HTML to PNG**.

## Step 2: Set up the project and import namespaces

Create a new console application or add the following code to an existing project:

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

### Why these namespaces?

* `GroupDocs.Viewer` provides the `Viewer` class that parses HTML and other document types.  
* `GroupDocs.Viewer.Options` contains `ImageOptions`, which control how the PNG is generated (size, resolution, etc.).  

## Step 3: Explain each part of the code

### Initialize the viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*The `Viewer` constructor reads the HTML file and builds an internal representation ready for rendering.*  
`LoadOptions.BasePath` tells the viewer where to look for linked CSS files, images, or fonts, preventing “resource not found” errors.

### Configure image rendering options

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` does not expose a `FontStyle` property because the viewer automatically respects `<b>`, `<i>`, and CSS font‑weight/‑style declarations found in the source HTML. You can still control the output size and DPI, which is useful for high‑resolution thumbnails.

### Render and save the PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

The `View` method writes the rendered image directly to the supplied `Stream`. The file extension (`.png`) determines the image format, so you could switch to `.jpeg` by simply changing the output path.

## Step 4: Run the program and verify the output

1. Build the project: `dotnet build`  
2. Execute it: `dotnet run`  

After the program finishes, open `C:\Temp\styled.png`. You should see a pixel‑perfect rendering of `styled.html`.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Alt text for the image above: “HTML rendered as PNG using GroupDocs.Viewer in C#”*  

## Common variations and edge cases

| Situation | How to handle it |
|-----------|-----------------|
| **Large HTML files** | Loop over `viewer.PageCount` and call `viewer.View(options, stream)` for each page to generate multiple PNG files. |
| **External resources (CSS, images)** | Set `LoadOptions.BasePath` to the folder that contains those resources (as shown in the code). |
| **Transparent background needed** | Add `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG supports transparency. |
| **Different DPI** | Set `options.Resolution = 300;` for print‑quality output. |
| **Only a portion of the page** | Use `options.CropArea` to define a rectangle that should be captured. |

**Pro tip:** When converting many HTML files in a batch, reuse a single `Viewer` instance per file and dispose it promptly. This reduces memory pressure in long‑running services.

## Step 5: Clean up resources (optional)

The `Viewer` class implements `IDisposable`. Wrapping it in a `using` block, as shown above, ensures that unmanaged resources (native libraries, file handles) are released as soon as the conversion finishes.

If you prefer explicit disposal, you can write:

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

## Conclusion

You now know how to **create PNG from HTML** using C# and GroupDocs.Viewer. The complete solution loads an HTML file, configures image rendering options, and saves the result as a PNG image—all in a few concise lines of code.

### What to explore next

* **Render HTML to JPEG** – change the output extension to `.jpeg` and adjust compression settings via `options.JpegQuality`.  
* **Batch conversion** – iterate over a directory of HTML files and call `ConvertHtmlToPng` for each file.  
* **ASP.NET Core endpoint** – return the PNG stream directly from a controller action for on‑the‑fly rendering.  

Feel free to experiment with the rendering options to match your project’s visual requirements. Happy coding!


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create HTML Document C# – Render HTML to PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Create HTML Document C# – Render to PNG with High‑Quality Output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML to PNG and Save to ZIP with C# – Complete Guide](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}