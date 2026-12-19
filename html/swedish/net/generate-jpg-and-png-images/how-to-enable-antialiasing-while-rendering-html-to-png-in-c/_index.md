---
category: general
date: 2026-12-19
description: Hur man aktiverar kantutjämning vid rendering av HTML till PNG med Aspose.HTML.
  Konvertera HTML till bild, konfigurera renderingsalternativ och spara den renderade
  PNG‑filen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to enable antialiasing while rendering HTML to PNG
- render html to png
- convert html to image
- render html as png
- save rendered image
language: sv
lastmod: 2026-12-19
og_description: Hur du aktiverar kantutjämning vid rendering av HTML till PNG med
  Aspose.HTML. Lär dig konvertera HTML till bild, ställa in renderingsalternativ och
  spara PNG-filen.
og_image_alt: Screenshot of a PNG generated from HTML with antialiasing enabled
og_title: Aktivera kantutjämning vid rendering av HTML till PNG – steg‑för‑steg C#‑guide
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: How to enable antialiasing while rendering HTML to PNG using Aspose.HTML.
    Convert HTML to image, configure rendering options, and save the rendered PNG.
  headline: How to enable antialiasing while rendering HTML to PNG in C#
  type: TechArticle
tags:
- Aspose.HTML
- C#
- Image rendering
title: Hur man aktiverar kantutjämning vid rendering av HTML till PNG i C#
url: /sv/net/generate-jpg-and-png-images/how-to-enable-antialiasing-while-rendering-html-to-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man aktiverar kantutjämning vid rendering av HTML till PNG i C#

Om du behöver **how to enable antialiasing while rendering HTML to PNG**, den här guiden går igenom de exakta stegen. Antialiasing förbättrar den visuella kvaliteten på den genererade bilden och förhindrar hackiga kanter. Du kommer också att lära dig hur du **render HTML to PNG**, **convert HTML to image**, och **save rendered image** med Aspose.HTML för .NET.

Handledningen täcker:

* Att sätta upp ett C#-projekt med Aspose.HTML-biblioteket.  
* Ladda en HTML-sträng eller fil.  
* Konfigurera `ImageRenderingOptions` för att aktivera antialiasing och texthintning.  
* Rendera HTML som PNG och skriva filen till disk.  

Inga externa verktyg krävs; den kompletta, körbara koden finns nedan.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 SDK eller senare installerat.  
* En giltig Aspose.HTML för .NET-licens (gratis provversion fungerar för utvärdering).  
* En IDE såsom Visual Studio 2022 eller VS Code.

## Steg 1: Skapa ett nytt .NET-konsolprojekt

Öppna en terminal och kör:

```bash
dotnet new console -n HtmlToPngDemo
cd HtmlToPngDemo
dotnet add package Aspose.HTML
```

Detta skapar en konsolapplikation med namnet **HtmlToPngDemo** och lägger till Aspose.HTML NuGet-paketet, som tillhandahåller klasserna som behövs för att **render HTML to PNG**.

## Steg 2: Ladda HTML-innehållet du vill konvertera

Du kan ladda HTML från en fil, en URL eller en rå sträng. För enkelhetens skull använder exemplet nedan en inline-sträng:

```csharp
using Aspose.Html;
using Aspose.Html.Drawing;
using Aspose.Html.Rendering.Image;

// Load a simple HTML snippet
var htmlDocument = new HTMLDocument(
    "<html><body><p style='font-family:Arial; font-size:24px;'>Sample text</p></body></html>");
```

`HTMLDocument`-klassen analyserar markupen och förbereder den för rendering. Alla giltiga HTML-, CSS- eller JavaScript‑element stöds, vilket betyder att du också kan **convert HTML to image** från komplexa webbsidor.

## Steg 3: Konfigurera antialiasing – how to enable antialiasing

Antialiasing styrs via `ImageRenderingOptions`. Att sätta `UseAntialiasing` till `true` instruerar renderaren att jämna ut kanterna på former och text. Flaggan `TextRenderingOptions.UseHinting` förfinar ytterligare glyf‑renderingen.

```csharp
// Configure rendering options to enable antialiasing
var renderingOptions = new ImageRenderingOptions()
{
    UseAntialiasing = true,
    TextOptions = new TextRenderingOptions()
    {
        UseHinting = true
    }
};
```

**Varför detta är viktigt:** När du **render HTML as PNG**, kan standard‑rasterizern producera hackiga linjer, särskilt på diagonala kanter eller små teckensnitt. Att aktivera antialiasing eliminerar dessa artefakter och ger en bild av professionell kvalitet.

## Steg 4: Välj en web‑fontstil (valfritt) och rendera dokumentet

Aspose.HTML låter dig ange en `WebFontStyle`. Exemplet använder normal stil, men du kan byta till `Bold`, `Italic` eller `BoldItalic` vid behov.

```csharp
var fontStyle = WebFontStyle.Normal; // optional, shown for completeness

// Render the HTML document to a PNG file
using (var renderer = new ImageRenderer(htmlDocument, renderingOptions))
{
    // The output path can be absolute or relative to the project folder
    renderer.RenderToFile("output.png");
}
```

`ImageRenderer`‑klassen gör det tunga arbetet: den analyserar DOM, tillämpar CSS, rasteriserar layouten och skriver slutligen en PNG‑fil. Detta steg demonstrerar kärnan i **render html as png**.

## Steg 5: Verifiera den sparade bilden

När programmet är klart kommer du att se en fil med namnet `output.png` i projektkatalogen. Öppna den med någon bildvisare för att bekräfta att texten är jämn och kanterna är antialiasade.

```csharp
Console.WriteLine("Rendered image saved as output.png");
```

Om bilden ser suddig ut, dubbelkolla att `UseAntialiasing` är satt till `true` och att käll‑HTML använder en teckenstorlek som är tillräckligt stor för tydlig rendering.

## Fullt fungerande exempel

Kopiera följande kod till `Program.cs` och kör `dotnet run` för att generera PNG‑filen.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Drawing;
using Aspose.Html.Rendering.Image;

class RenderWithAntialiasing
{
    static void Main()
    {
        // Step 2: Load the HTML content to be rendered.
        var htmlDocument = new HTMLDocument(
            "<html><body><p style='font-family:Arial; font-size:24px;'>Sample text</p></body></html>");

        // Step 3: Configure antialiasing and text hinting (how to enable antialiasing).
        var renderingOptions = new ImageRenderingOptions()
        {
            UseAntialiasing = true,
            TextOptions = new TextRenderingOptions()
            {
                UseHinting = true
            }
        };

        // Optional: choose a web‑font style.
        var fontStyle = WebFontStyle.Normal;

        // Step 4: Render the document to a PNG file and save rendered image.
        using (var renderer = new ImageRenderer(htmlDocument, renderingOptions))
        {
            renderer.RenderToFile("output.png");
        }

        Console.WriteLine("Rendered image saved as output.png");
    }
}
```

### Förväntad output

När programmet körs skrivs följande ut:

```
Rendered image saved as output.png
```

Och den genererade `output.png` innehåller texten **Sample text** renderad med jämna kanter tack vare antialiasing.

## Vanliga frågor och kantfall

* **Kan jag rendera en fjärr-URL istället för en sträng?**  
  Ja. Ersätt `HTMLDocument`‑konstruktorn med `new HTMLDocument("https://example.com")`. Renderaren laddar ner sidan, löser resurser och tillämpar samma antialiasing‑inställningar.

* **Vilka bildformat stöds?**  
  Förutom PNG kan Aspose.HTML exportera JPEG, BMP och TIFF genom att ändra filändelsen i `RenderToFile`. Renderingsalternativen förblir desamma.

* **Hur styr jag bildens dimensioner?**  
  Sätt `renderingOptions.Width` och `renderingOptions.Height` innan du skapar `ImageRenderer`. Om de utelämnas använder renderaren den naturliga storleken på HTML‑layouten.

* **Är antialiasing tillgängligt på alla plattformar?**  
  Flaggan `UseAntialiasing` fungerar på Windows, Linux och macOS så länge runtime‑miljön stödjer GDI+ eller SkiaSharp, vilket Aspose.HTML använder internt.

## Slutsats

Du vet nu **how to enable antialiasing while rendering HTML to PNG** med Aspose.HTML för .NET. Handledningen visade dig hur du **convert HTML to image**, konfigurerar renderingsalternativ och **save rendered image** med hög visuell kvalitet.

Nästa steg, prova **render html as png** med olika sidstorlekar, experimentera med anpassade web‑fonter eller utforska export till andra format såsom JPEG. Att förstå dessa alternativ ger dig full kontroll över HTML‑till‑bild‑konverteringspipelines i vilken C#‑applikation som helst.

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to Use Aspose to Render HTML to PNG in C#](/html/english/net/rendering-html-documents/how-to-use-aspose-to-render-html-to-png-in-c/)
- [How to Use Aspose to Render HTML to PNG – Step‑by‑Step Guide](/html/english/net/rendering-html-documents/how-to-use-aspose-to-render-html-to-png-step-by-step-guide/)
- [How to Render HTML to PNG with Aspose – Complete Guide](/html/english/net/rendering-html-documents/how-to-render-html-to-png-with-aspose-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}