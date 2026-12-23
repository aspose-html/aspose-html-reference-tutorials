---
category: general
date: 2026-12-22
description: Maak PNG van HTML met C# en GroupDocs.Viewer. Leer HTML naar PNG te renderen,
  HTML naar PNG te converteren en HTML als PNG op te slaan in een paar regels code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: nl
lastmod: 2026-12-22
og_description: Maak PNG van HTML in C#. Deze tutorial laat zien hoe je HTML naar
  PNG rendert, HTML naar PNG converteert en HTML efficiënt als PNG opslaat.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Maak PNG van HTML met C# – snelle stapsgewijze handleiding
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
title: Hoe PNG te maken van HTML met C# en GroupDocs.Viewer
url: /nl/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe PNG te maken van HTML met C# en GroupDocs.Viewer

Als je **PNG van HTML wilt maken** in een .NET‑applicatie, leidt deze gids je stap voor stap door het proces. Je ziet hoe je HTML rendert naar PNG, HTML converteert naar PNG, en HTML opslaat als PNG met slechts een paar regels C#‑code.

HTML renderen als afbeelding is handig wanneer je miniaturen wilt genereren, webinhoud in rapporten wilt insluiten, of pagina's wilt archiveren als statische visuals. Het voorbeeld hieronder maakt gebruik van de officiële GroupDocs.Viewer for .NET‑bibliotheek, dus de code vertrouwt alleen op echte API‑aanroepen.

## Vereisten

* .NET 6.0 SDK of later geïnstalleerd  
* Een C#‑compatibele IDE (Visual Studio, Rider, VS Code, enz.)  
* Een geldige GroupDocs.Viewer for .NET‑licentie (de gratis proefversie werkt voor testen)  
* Een HTML‑bestand (`styled.html`) dat je wilt converteren  

## Stap 1: Installeer het GroupDocs.Viewer NuGet‑pakket

Open een terminal in je projectmap en voer uit:

```bash
dotnet add package GroupDocs.Viewer
```

Het pakket voegt de `Viewer`‑klasse en het `ImageOptions`‑type toe die je nodig hebt om **HTML te renderen naar PNG**.

## Stap 2: Stel het project in en importeer namespaces

Maak een nieuwe console‑applicatie of voeg de volgende code toe aan een bestaand project:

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

### Waarom deze namespaces?

* `GroupDocs.Viewer` levert de `Viewer`‑klasse die HTML en andere documenttypen parseert.  
* `GroupDocs.Viewer.Options` bevat `ImageOptions`, die bepalen hoe de PNG wordt gegenereerd (grootte, resolutie, enz.).

## Stap 3: Leg elk deel van de code uit

### Initialiseer de viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*De `Viewer`‑constructor leest het HTML‑bestand en bouwt een interne representatie die klaar is voor rendering.*  
`LoadOptions.BasePath` vertelt de viewer waar gelinkte CSS‑bestanden, afbeeldingen of lettertypen te zoeken, waardoor “resource not found”‑fouten worden voorkomen.

### Configureer afbeeldings‑renderopties

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` heeft geen `FontStyle`‑eigenschap omdat de viewer automatisch `<b>`, `<i>` en CSS `font-weight`/`font-style`‑declaraties in de bron‑HTML respecteert. Je kunt nog steeds de uitvoergrootte en DPI regelen, wat handig is voor high‑resolution miniaturen.

### Render en sla de PNG op

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

De `View`‑methode schrijft de gerenderde afbeelding direct naar de opgegeven `Stream`. De bestandsextensie (`.png`) bepaalt het afbeeldingsformaat, dus je kunt eenvoudig overschakelen naar `.jpeg` door alleen het uitvoerpad te wijzigen.

## Stap 4: Voer het programma uit en controleer de output

1. Bouw het project: `dotnet build`  
2. Voer het uit: `dotnet run`  

Na het uitvoeren van het programma, open `C:\Temp\styled.png`. Je zou een pixel‑perfecte weergave van `styled.html` moeten zien.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Alt‑tekst voor de afbeelding hierboven: “HTML gerenderd als PNG met GroupDocs.Viewer in C#”*  

## Veelvoorkomende variaties en randgevallen

| Situatie | Hoe te behandelen |
|-----------|-------------------|
| **Grote HTML‑bestanden** | Loop over `viewer.PageCount` en roep `viewer.View(options, stream)` aan voor elke pagina om meerdere PNG‑bestanden te genereren. |
| **Externe bronnen (CSS, afbeeldingen)** | Stel `LoadOptions.BasePath` in op de map die die bronnen bevat (zoals getoond in de code). |
| **Transparante achtergrond nodig** | Voeg `options.BackgroundColor = System.Drawing.Color.Transparent;` toe – PNG ondersteunt transparantie. |
| **Andere DPI** | Stel `options.Resolution = 300;` in voor afdruk‑kwaliteit output. |
| **Alleen een deel van de pagina** | Gebruik `options.CropArea` om een rechthoek te definiëren die moet worden vastgelegd. |

**Pro tip:** Wanneer je veel HTML‑bestanden in batch converteert, hergebruik dan één `Viewer`‑instantie per bestand en maak deze direct weer vrij. Dit vermindert het geheugen‑gebruik in langdurige services.

## Stap 5: Ruim bronnen op (optioneel)

De `Viewer`‑klasse implementeert `IDisposable`. Het omhullen met een `using`‑blok, zoals hierboven getoond, zorgt ervoor dat unmanaged resources (native libraries, bestands‑handles) worden vrijgegeven zodra de conversie is voltooid.

Als je liever expliciet opruimt, kun je schrijven:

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

## Conclusie

Je weet nu hoe je **PNG van HTML kunt maken** met C# en GroupDocs.Viewer. De volledige oplossing laadt een HTML‑bestand, configureert afbeeldings‑renderopties, en slaat het resultaat op als een PNG‑afbeelding — alles in een paar beknopte regels code.

### Wat je hierna kunt verkennen

* **Render HTML naar JPEG** – wijzig de uitvoerextensie naar `.jpeg` en pas compressie‑instellingen aan via `options.JpegQuality`.  
* **Batch‑conversie** – doorloop een map met HTML‑bestanden en roep `ConvertHtmlToPng` aan voor elk bestand.  
* **ASP.NET Core‑endpoint** – retourneer de PNG‑stream direct vanuit een controller‑actie voor on‑the‑fly rendering.  

Voel je vrij om te experimenteren met de renderopties om te voldoen aan de visuele eisen van je project. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [HTML‑document maken C# – Render HTML naar PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [HTML‑document maken C# – Render naar PNG met hoge kwaliteit output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [HTML renderen naar PNG en opslaan in ZIP met C# – Complete gids](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}