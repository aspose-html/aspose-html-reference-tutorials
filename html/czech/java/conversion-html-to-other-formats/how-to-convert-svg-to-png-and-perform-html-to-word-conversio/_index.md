---
category: general
date: 2026-12-19
description: Naučte se, jak převést SVG na PNG a provést konverzi HTML do Wordu pomocí
  kompletního průvodce v C# s využitím GroupDocs.Conversion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert svg to png
- html to word conversion
- vector to raster conversion
- how to convert xhtml
- how to convert svg
language: cs
lastmod: 2026-12-19
og_description: Převod SVG na PNG a konverze HTML do Wordu v C#. Postupujte podle
  tohoto kompletního návodu, jak zvládnout převod vektorů na rastrové obrázky a práci
  s dokumenty XHTML.
og_image_alt: Screenshot showing C# code that converts SVG to PNG and XHTML to DOCX
og_title: Převod SVG na PNG a HTML na Word v C# – krok za krokem průvodce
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
title: Jak převést SVG na PNG a provést konverzi HTML do Wordu v C#
url: /cs/java/conversion-html-to-other-formats/how-to-convert-svg-to-png-and-perform-html-to-word-conversio/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak převést SVG na PNG a provést konverzi HTML na Word v C#

Pokud potřebujete **convert svg to png** rychle, tento návod vám ukáže připravené řešení. Také pokrývá **html to word conversion**, takže můžete převádět soubory XHTML na dokumenty DOCX ve stejném projektu. Uvidíte, proč použití jediné knihovny zjednodušuje jak *vector to raster conversion*, tak *HTML to Word conversion*.

V tomto tutoriálu se naučíte:

* Nastavit .NET konzolovou aplikaci s požadovaným NuGet balíčkem.  
* Převést SVG obrázek na PNG soubor (klasická *vector to raster conversion*).  
* Převést XHTML soubor na DOCX dokument (typická *html to word conversion*).  
* Spustit program a ověřit výstup.

Jedinou podmínkou je aktuální .NET SDK (6.0 nebo novější) a Visual Studio 2022 nebo jakékoli IDE, které preferujete.

## Prerequisites

| Requirement | Why it matters |
|-------------|----------------|
| .NET 6.0 SDK nebo novější | Poskytuje runtime pro C# konzolovou aplikaci. |
| GroupDocs.Conversion pro .NET (`GroupDocs.Conversion`) | Zpracovává jak konverzi SVG → PNG, tak XHTML → DOCX pomocí jednotného API. |
| Základní znalost C# | Umožní vám pochopit a upravit ukázkový kód. |

> **Pro tip:** Bezplatná úroveň GroupDocs.Conversion stačí pro vývoj a testování. Pro produkční zatížení můžete potřebovat komerční licenci.

## Step 1: Create the project and add the conversion library

Otevřete terminál a spusťte:

```bash
dotnet new console -n FileConversionDemo
cd FileConversionDemo
dotnet add package GroupDocs.Conversion --version 23.10
```

Příkaz `dotnet add package` stáhne knihovnu **GroupDocs.Conversion**, která implementuje funkce *how to convert svg* a *how to convert xhtml*, které potřebujeme.

## Step 2: Write the conversion code

Nahraďte obsah souboru `Program.cs` následujícím kompletním programem. Obsahuje dvě nezávislé metody — jednu pro **convert svg to png** a druhou pro **html to word conversion**.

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

* `Converter` je jediná třída, která abstrahuje detekci formátu souboru.  
* `PngConvertOptions` říká knihovně, aby vykreslila SVG jako rastrový obrázek — přesně *vector to raster conversion*, kterou požadujete.  
* `DocxConvertOptions` instruuje engine, aby vygeneroval Word dokument a automaticky zvládl *html to word conversion*.  
* Použití `using` bloků zaručuje, že neřízené zdroje (např. streamy) jsou uvolněny okamžitě.

## Step 3: Prepare sample input files

Umístěte dva soubory do `YOUR_DIRECTORY`:

1. **input.svg** – libovolná platná SVG značka (například jednoduchý kruh).  
2. **input.xhtml** – XHTML dokument, který splňuje specifikaci W3C XHTML 1.0.

Příklad `input.svg`:

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <rect width="200" height="200" fill="#4CAF50"/>
  <text x="100" y="115" font-size="30" text-anchor="middle" fill="white">SVG</text>
</svg>
```

Příklad `input.xhtml`:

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

Měli byste vidět výstup v konzoli podobný tomuto:

```
✅ SVG converted to PNG: YOUR_DIRECTORY\output.png
✅ XHTML converted to DOCX: YOUR_DIRECTORY\output.docx
```

### Expected results

* **output.png** – rastrový obrázek, který vypadá přesně jako původní SVG (operace *convert svg to png* byla úspěšná).  
* **output.docx** – Word dokument zachovávající nadpisy a strukturu odstavců ze zdroje XHTML (operace *html to word conversion* byla úspěšná).

Otevřete PNG v libovolném prohlížeči obrázků a DOCX v Microsoft Word nebo LibreOffice Writer a ověřte, že konverze zachovala vizuální věrnost.

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| *Mohu ovládat rozlišení PNG?* | Ano. Nastavte `pngOptions.Width` a `pngOptions.Height` před voláním `Convert`. |
| *Co když SVG obsahuje externí fonty?* | Vložte fonty přímo do SVG nebo poskytněte vlastní `FontResolver` konvertoru. |
| *Zvládne konvertor CSS v XHTML?* | GroupDocs respektuje inline styly a vložené `<style>` bloky. Externí CSS soubory musí být předem vloženy. |
| *Jak převést dávku SVG souborů?* | Zabalte `ConvertSvgToPng` do smyčky `foreach (var file in Directory.GetFiles(..., "*.svg"))`. |
| *Existuje způsob, jak převést SVG na JPEG místo PNG?* | Použijte `JpegConvertOptions` místo `PngConvertOptions`. |

## Step 5: Extending the solution (optional)

Pokud potřebujete **convert svg to png** pro mnoho obrázků, zvažte:

* Paralelizaci konverze pomocí `Parallel.ForEach`.  
* Caching instance konvertoru pro opakované použití (konstruktor je nenáročný).  

Pro pokročilejší scénáře *html to word conversion* prozkoumejte:

* `DocxConvertOptions.PreserveFormatting` pro zachování CSS stylů.  
* Přidání vlastního `IImageHandler` pro nahrazení chybějících obrázků během konverze.

## Conclusion

Nyní máte kompletní, produkčně připravený příklad, který **convert svg to png** a provádí **html to word conversion** pomocí jediné .NET knihovny. Průvodce pokryl nastavení projektu, celý zdrojový kód, přípravu vstupů, spuštění a ověření výsledků.  

Odtud můžete experimentovat s dalšími formáty podporovanými GroupDocs (např. SVG → JPEG, HTML → PDF) nebo integrovat konverzní logiku do webového API pro zpracování na vyžádání.  

Šťastné programování a neváhejte prozkoumat další kroky, jako je **vector to raster conversion** pro dávkové zpracování obrázků nebo rozšíření **how to convert xhtml** na další formáty Office.

## What Should You Learn Next?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vlastních projektech.

- [Převod SVG na PNG v Javě – Průvodce hromadnou konverzí](/html/english/java/conversion-html-to-various-image-formats/convert-svg-to-png-in-java-batch-conversion-guide/)
- [Převod SVG na PNG v Pythonu – Kompletní průvodce krok za krokem](/html/english/python/general/convert-svg-to-png-in-python-complete-step-by-step-guide/)
- [Jak převést soubor HTML na dokument Word a obrázky PNG pomocí Pythonu](/html/english/python/general/how-to-convert-html-file-to-word-document-and-png-images-wit/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}