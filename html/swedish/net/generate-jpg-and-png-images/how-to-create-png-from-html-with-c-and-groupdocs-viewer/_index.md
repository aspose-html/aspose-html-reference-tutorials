---
category: general
date: 2026-12-22
description: Skapa PNG från HTML med C# och GroupDocs.Viewer. Lär dig rendera HTML
  till PNG, konvertera HTML till PNG och spara HTML som PNG på några rader kod.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: sv
lastmod: 2026-12-22
og_description: Skapa PNG från HTML i C#. Den här handledningen visar hur man renderar
  HTML till PNG, konverterar HTML till PNG och sparar HTML som PNG på ett effektivt
  sätt.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Skapa PNG från HTML med C# – snabb steg‑för‑steg‑guide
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
title: Hur man skapar PNG från HTML med C# och GroupDocs.Viewer
url: /sv/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar PNG från HTML med C# och GroupDocs.Viewer

Om du behöver **skapa PNG från HTML** i en .NET‑applikation, visar den här guiden exakt hur du går tillväga. Du får se hur du renderar HTML till PNG, konverterar HTML till PNG och sparar HTML som PNG med bara några rader C#‑kod.

Att rendera HTML som en bild är praktiskt när du vill generera miniatyrbilder, bädda in webbcontent i rapporter eller arkivera sidor som statiska visuella representationer. Exemplet nedan använder det officiella GroupDocs.Viewer för .NET‑biblioteket, så koden bygger enbart på riktiga API‑anrop.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 SDK eller senare installerat  
* En C#‑kompatibel IDE (Visual Studio, Rider, VS Code, osv.)  
* En giltig GroupDocs.Viewer för .NET‑licens (gratis provversion fungerar för test)  
* En HTML‑fil (`styled.html`) som du vill konvertera  

## Steg 1: Installera GroupDocs.Viewer NuGet‑paketet

Öppna en terminal i din projektmapp och kör:

```bash
dotnet add package GroupDocs.Viewer
```

Paketet lägger till klassen `Viewer` och typen `ImageOptions` som du behöver för att **rendera HTML till PNG**.

## Steg 2: Ställ in projektet och importera namnrymder

Skapa ett nytt konsolprogram eller lägg till följande kod i ett befintligt projekt:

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

### Varför dessa namnrymder?

* `GroupDocs.Viewer` tillhandahåller klassen `Viewer` som parsar HTML och andra dokumenttyper.  
* `GroupDocs.Viewer.Options` innehåller `ImageOptions`, som styr hur PNG‑filen genereras (storlek, upplösning osv.).  

## Steg 3: Förklara varje del av koden

### Initiera viewern

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*`Viewer`‑konstruktorn läser HTML‑filen och bygger en intern representation som är klar för rendering.*  
`LoadOptions.BasePath` talar om för viewern var den ska leta efter länkade CSS‑filer, bilder eller teckensnitt, vilket förhindrar fel som “resource not found”.

### Konfigurera bildrenderingsalternativ

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` har ingen `FontStyle`‑egenskap eftersom viewern automatiskt respekterar `<b>`, `<i>` och CSS‑deklarationer för font‑weight/‑style som finns i käll‑HTML. Du kan fortfarande kontrollera utdata‑storlek och DPI, vilket är användbart för högupplösta miniatyrbilder.

### Rendera och spara PNG‑filen

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

`View`‑metoden skriver den renderade bilden direkt till den angivna `Stream`. Filändelsen (`.png`) bestämmer bildformatet, så du kan byta till `.jpeg` genom att helt enkelt ändra utdata‑sökvägen.

## Steg 4: Kör programmet och verifiera resultatet

1. Bygg projektet: `dotnet build`  
2. Kör det: `dotnet run`  

När programmet är klart, öppna `C:\Temp\styled.png`. Du bör se en pixel‑perfekt rendering av `styled.html`.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Alt‑text för bilden ovan: “HTML rendered as PNG using GroupDocs.Viewer in C#”*  

## Vanliga varianter och kantfall

| Situation | Hur du hanterar det |
|-----------|---------------------|
| **Stora HTML‑filer** | Loopa över `viewer.PageCount` och anropa `viewer.View(options, stream)` för varje sida för att generera flera PNG‑filer. |
| **Externa resurser (CSS, bilder)** | Sätt `LoadOptions.BasePath` till mappen som innehåller dessa resurser (som i koden). |
| **Transparent bakgrund behövs** | Lägg till `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG stödjer transparens. |
| **Olika DPI** | Sätt `options.Resolution = 300;` för utskriftskvalitet. |
| **Endast en del av sidan** | Använd `options.CropArea` för att definiera en rektangel som ska fångas. |

**Proffstips:** När du konverterar många HTML‑filer i ett batch‑jobb, återanvänd en enda `Viewer`‑instans per fil och disponera den omedelbart. Detta minskar minnesbelastningen i långlivade tjänster.

## Steg 5: Rensa upp resurser (valfritt)

Klassen `Viewer` implementerar `IDisposable`. Att omsluta den i ett `using`‑block, som visas ovan, säkerställer att okontrollerade resurser (inhemska bibliotek, filhandtag) frigörs så snart konverteringen är klar.

Om du föredrar explicit disponering kan du skriva:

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

## Slutsats

Du vet nu hur du **skapar PNG från HTML** med C# och GroupDocs.Viewer. Den kompletta lösningen laddar en HTML‑fil, konfigurerar bildrenderingsalternativ och sparar resultatet som en PNG‑bild – allt i några koncisa kodrader.

### Vad du kan utforska härnäst

* **Rendera HTML till JPEG** – ändra utdata‑ändelsen till `.jpeg` och justera komprimeringsinställningarna via `options.JpegQuality`.  
* **Batch‑konvertering** – iterera över en katalog med HTML‑filer och anropa `ConvertHtmlToPng` för varje fil.  
* **ASP.NET Core‑endpoint** – returnera PNG‑strömmen direkt från en controller‑action för rendering i realtid.  

Känn dig fri att experimentera med renderingsalternativen för att matcha ditt projekts visuella krav. Lycka till med kodandet!


## Vad bör du lära dig härnäst?


Följande handledningar täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationssätt i dina egna projekt.

- [Create HTML Document C# – Render HTML to PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Create HTML Document C# – Render to PNG with High‑Quality Output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML to PNG and Save to ZIP with C# – Complete Guide](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}