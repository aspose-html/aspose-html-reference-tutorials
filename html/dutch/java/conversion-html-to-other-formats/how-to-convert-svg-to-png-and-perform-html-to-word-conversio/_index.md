---
category: general
date: 2026-12-19
description: Leer hoe je SVG naar PNG kunt converteren en HTML‑naar‑Word-conversie
  kunt uitvoeren met een volledige C#‑gids met behulp van GroupDocs.Conversion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert svg to png
- html to word conversion
- vector to raster conversion
- how to convert xhtml
- how to convert svg
language: nl
lastmod: 2026-12-19
og_description: Converteer SVG naar PNG en HTML naar Word in C#. Volg deze complete
  gids om vector‑naar‑raster conversie en XHTML‑documenten te behandelen.
og_image_alt: Screenshot showing C# code that converts SVG to PNG and XHTML to DOCX
og_title: SVG naar PNG en HTML naar Word converteren in C# – stapsgewijze handleiding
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
title: Hoe SVG naar PNG te converteren en HTML‑naar‑Word-conversie in C# uit te voeren
url: /nl/java/conversion-html-to-other-formats/how-to-convert-svg-to-png-and-perform-html-to-word-conversio/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe svg naar png te converteren en html naar word-conversie uit te voeren in C#

Als je snel **svg naar png wilt converteren**, laat deze gids je een kant‑klaar werkende oplossing zien. Het behandelt ook **html naar word-conversie**, zodat je XHTML‑bestanden kunt omzetten naar DOCX‑documenten binnen hetzelfde project. Je zult zien waarom het gebruik van één enkele bibliotheek zowel *vector‑naar‑raster conversie* als *HTML‑naar‑Word conversie* vereenvoudigt.

In deze tutorial zul je:

* Een .NET console‑applicatie opzetten met het vereiste NuGet‑pakket.  
* Een SVG‑afbeelding naar een PNG‑bestand converteren (de klassieke *vector‑naar‑raster conversie*).  
* Een XHTML‑bestand naar een DOCX‑document converteren (de typische *html‑naar‑word conversie*).  
* Het programma uitvoeren en de output verifiëren.

De enige vereiste is een recente .NET SDK (6.0 of hoger) en Visual Studio 2022 of een IDE naar keuze.

## Prerequisites

| Vereiste | Waarom het belangrijk is |
|----------|--------------------------|
| .NET 6.0 SDK of nieuwer | Biedt de runtime voor de C# console‑app. |
| GroupDocs.Conversion for .NET (`GroupDocs.Conversion`) | Verwerkt zowel SVG → PNG als XHTML → DOCX conversies met een eendrachtige API. |
| Basiskennis van C# | Stelt je in staat de voorbeeldcode te begrijpen en aan te passen. |

> **Pro tip:** Het gratis niveau van GroupDocs.Conversion is voldoende voor ontwikkeling en testen. Voor productie‑workloads heb je mogelijk een commerciële licentie nodig.

## Step 1: Create the project and add the conversion library

Open een terminal en voer uit:

```bash
dotnet new console -n FileConversionDemo
cd FileConversionDemo
dotnet add package GroupDocs.Conversion --version 23.10
```

Het `dotnet add package`‑commando downloadt de **GroupDocs.Conversion**‑bibliotheek, die de *hoe svg te converteren* en *hoe xhtml te converteren* functionaliteiten implementeert die we nodig hebben.

## Step 2: Write the conversion code

Vervang de inhoud van `Program.cs` door het onderstaande volledige programma. Het bevat twee onafhankelijke methoden—een voor **svg naar png converteren** en een andere voor **html naar word conversie**.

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

* `Converter` is een enkele klasse die de detectie van bestandsformaten abstraheert.  
* `PngConvertOptions` geeft de bibliotheek de opdracht om de SVG als rasterafbeelding te renderen—precies de *vector‑naar‑raster conversie* die je vroeg.  
* `DocxConvertOptions` instrueert de engine om een Word‑document te genereren, waarbij de *html‑naar‑word conversie* automatisch wordt afgehandeld.  
* Het gebruik van `using`‑statements garandeert dat niet‑beheerde resources (bijv. streams) direct worden vrijgegeven.

## Step 3: Prepare sample input files

Plaats twee bestanden in `YOUR_DIRECTORY`:

1. **input.svg** – elke geldige SVG‑markup (bijvoorbeeld een eenvoudige cirkel).  
2. **input.xhtml** – een XHTML‑document dat voldoet aan de W3C XHTML 1.0‑specificatie.

Voorbeeld `input.svg`:

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <rect width="200" height="200" fill="#4CAF50"/>
  <text x="100" y="115" font-size="30" text-anchor="middle" fill="white">SVG</text>
</svg>
```

Voorbeeld `input.xhtml`:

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

Je zou console‑output moeten zien die lijkt op:

```
✅ SVG converted to PNG: YOUR_DIRECTORY\output.png
✅ XHTML converted to DOCX: YOUR_DIRECTORY\output.docx
```

### Expected results

* **output.png** – een rasterafbeelding die er precies uitziet als de originele SVG (de *svg naar png conversie* geslaagd is).  
* **output.docx** – een Word‑document dat de koppen en alinea‑structuur van de XHTML‑bron behoudt (de *html‑naar‑word conversie* geslaagd is).

Open de PNG in een willekeurige afbeeldingsviewer en de DOCX in Microsoft Word of LibreOffice Writer om te verifiëren dat de conversie de visuele nauwkeurigheid heeft behouden.

## Common questions and edge cases

| Vraag | Antwoord |
|-------|----------|
| *Kan ik de PNG‑resolutie regelen?* | Ja. Stel `pngOptions.Width` en `pngOptions.Height` in voordat je `Convert` aanroept. |
| *Wat als de SVG externe lettertypen bevat?* | Integreer de lettertypen in de SVG of lever een aangepaste `FontResolver` aan de converter. |
| *Ondersteunt de converter CSS in XHTML?* | GroupDocs respecteert inline‑stijlen en ingebedde `<style>`‑blokken. Externe CSS‑bestanden moeten vooraf worden ingesloten. |
| *Hoe een batch SVG‑bestanden converteren?* | Plaats `ConvertSvgToPng` in een `foreach (var file in Directory.GetFiles(..., "*.svg"))`‑lus. |
| *Is er een manier om SVG naar JPEG in plaats van PNG te converteren?* | Gebruik `JpegConvertOptions` in plaats van `PngConvertOptions`. |

## Step 5: Extending the solution (optional)

Als je **svg naar png wilt converteren** voor veel afbeeldingen, overweeg dan:

* De conversie paralleliseren met `Parallel.ForEach`.  
* De converter‑instantie cachen voor herhaald gebruik (de constructor is lichtgewicht).  

Voor meer geavanceerde *html‑naar‑word conversie* scenario's, verken:

* `DocxConvertOptions.PreserveFormatting` om CSS‑stijlen te behouden.  
* Een aangepaste `IImageHandler` toevoegen om ontbrekende afbeeldingen tijdens de conversie te vervangen.

## Conclusion

Je hebt nu een volledig, productie‑klaar voorbeeld dat **svg naar png converteert** en **html naar word conversie** uitvoert met één enkele .NET‑bibliotheek. De gids besprak projectopzet, volledige broncode, invoer‑voorbereiding, uitvoering en verificatiestappen.  

Vanaf hier kun je experimenteren met andere formaten die door GroupDocs worden ondersteund (bijv. SVG → JPEG, HTML → PDF) of de conversielogica integreren in een web‑API voor on‑demand verwerking.  

Veel plezier met coderen, en voel je vrij om de volgende stappen te verkennen, zoals **vector‑naar‑raster conversie** voor batch‑beeldpijplijnen of het uitbreiden van **hoe xhtml te converteren** naar andere Office‑formaten.

## What Should You Learn Next?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [SVG naar PNG converteren in Java – Batchconversiegids](/html/english/java/conversion-html-to-various-image-formats/convert-svg-to-png-in-java-batch-conversion-guide/)
- [SVG naar PNG converteren in Python – Complete stapsgewijze gids](/html/english/python/general/convert-svg-to-png-in-python-complete-step-by-step-guide/)
- [Hoe een HTML‑bestand naar een Word‑document en PNG‑afbeeldingen te converteren met Python](/html/english/python/general/how-to-convert-html-file-to-word-document-and-png-images-wit/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}