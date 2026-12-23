---
category: general
date: 2026-12-22
description: Converteer docx naar png in C# met GroupDocs.Viewer en antialiasing.
  Leer hoe je een Word‑document snel en betrouwbaar als PNG kunt exporteren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: nl
lastmod: 2026-12-22
og_description: Converteer docx naar png in C# met een volledig codevoorbeeld. Deze
  tutorial laat zien hoe je een Word-document exporteert als PNG met antialiasing
  voor scherpe resultaten.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Docx naar png converteren in C# – stapsgewijze handleiding
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  headline: Convert docx to png in C# – complete programming guide
  type: TechArticle
- description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  name: Convert docx to png in C# – complete programming guide
  steps:
  - name: 5‑a. Render a single page (or the first page only)
    text: '```csharp // Render only the first page viewOptions.PageNumber = 1; viewer.View(viewOptions);
      Console.WriteLine("Page 1 rendered as PNG."); ```'
  - name: 5‑b. Render every page in a multi‑page DOCX
    text: '```csharp int pageCount = viewer.GetPagesCount();'
  - name: How to run
    text: '1. Replace `YOUR_DIRECTORY` with an absolute or relative path on your machine.
      2. Build the project: `dotnet build`. 3. Execute: `dotnet run`.'
  type: HowTo
tags:
- C#
- Word
- Image conversion
title: Docx naar png converteren in C# – volledige programmeergids
url: /nl/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Converteer docx naar png in C# – volledige programmeergids

Als je **docx naar png wilt converteren**, laat deze gids je precies zien hoe je dat doet. Je leert een betrouwbare manier om **Word-documenten als png te exporteren** terwijl de randen op elk platform glad blijven.

We lopen elke benodigde stap door, van het installeren van het NuGet‑pakket tot het afhandelen van veelvoorkomende valkuilen zoals ontbrekende bestanden of platformspecifieke render‑eigenaardigheden. Aan het einde van de tutorial heb je een zelfstandige console‑app die hoogwaardige PNG‑afbeeldingen produceert van elk DOCX‑bestand.

## Wat je zult leren

* Hoe een `.docx`‑bestand te laden met de **GroupDocs.Viewer** voor .NET‑bibliotheek.  
* Hoe `ImageViewOptions` te configureren voor antialiasing.  
* Hoe elke pagina te renderen en op te slaan als een PNG‑bestand.  
* Tips voor probleemoplossing en het uitbreiden van de oplossing naar documenten met meerdere pagina's.  

## Vereisten

| Vereiste | Reden |
|-------------|--------|
| .NET 6.0 SDK of later | Het voorbeeld richt zich op .NET 6, maar elke .NET 5+ runtime werkt. |
| Visual Studio 2022 (of een IDE) | Biedt IntelliSense en eenvoudige projectcreatie. |
| GroupDocs.Viewer voor .NET (NuGet) | Levert de `Viewer` en `ImageViewOptions` klassen die in de code worden gebruikt. |
| Een DOCX‑bestand om mee te testen | Het bron‑document dat je wilt converteren. |

> **Pro tip:** Als je de voorkeur geeft aan een andere bibliotheek (bijv. Aspose.Words), is de algemene workflow hetzelfde—laden, configureren, dan renderen. De code‑fragmenten hieronder zijn specifiek voor GroupDocs.Viewer omdat de `ImageViewOptions` antialiasing direct ondersteunen.

## Stap 1: Installeer het GroupDocs.Viewer NuGet‑pakket

Open een terminal in je projectmap en voer uit:

```bash
dotnet add package GroupDocs.Viewer
```

Het pakket voegt de `GroupDocs.Viewer` namespace toe, die de `Viewer`‑klasse bevat die wordt gebruikt voor rendering.

## Stap 2: Maak een console‑project aan en voeg de using‑directives toe

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Deze directives geven je toegang tot de kern‑rendering‑API en de afbeelding‑specifieke opties die we nodig hebben.

## Stap 3: Valideer het invoerbestand en instantieer de viewer

```csharp
// Replace with the actual path to your .docx file
string inputPath = @"YOUR_DIRECTORY/input.docx";

if (!System.IO.File.Exists(inputPath))
{
    Console.WriteLine($"Error: The file '{inputPath}' does not exist.");
    return;
}

// The Viewer class represents the Word file you want to render
Viewer viewer = new Viewer(inputPath);
```

*Waarom deze stap belangrijk is*: `Viewer` abstraheert het Word‑formaat en maakt het klaar voor rendering. Het controleren van het bestaan van het bestand voorkomt een runtime `FileNotFoundException`.

## Stap 4: Configureer `ImageViewOptions` voor antialiasing

Antialiasing maakt randen glad op Linux, macOS en low‑resolution displays. Zonder antialiasing kunnen tekst en vector‑graphics er gekarteld uitzien.

```csharp
ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(@"YOUR_DIRECTORY", "page_{0}.png"))
{
    // Render each page as a PNG image
    ImageFormat = ImageFileType.Png,

    // Enable antialiasing for smoother edges
    UseAntialiasing = true,

    // Optional: set the DPI to control image size and quality (default is 96)
    // DpiX = 150,
    // DpiY = 150
};
```

> **Opmerking:** `ImageViewOptions` werkt voor PNG, JPEG en BMP. De `UseAntialiasing`‑vlag is de enige eigenschap die nodig is voor een scherp PNG‑resultaat.

## Stap 5: Render het document – scenario's voor één pagina en meerdere pagina's

### 5‑a. Render een enkele pagina (of alleen de eerste pagina)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Render elke pagina in een DOCX met meerdere pagina's

```csharp
int pageCount = viewer.GetPagesCount();

for (int i = 1; i <= pageCount; i++)
{
    viewOptions.PageNumber = i;                     // Set the current page
    viewOptions.OutputFilePath = 
        string.Format(@"YOUR_DIRECTORY\page_{0}.png", i); // Unique file name per page

    viewer.View(viewOptions);
    Console.WriteLine($"Page {i} saved as PNG.");
}
```

`Viewer.GetPagesCount()` geeft het totale aantal pagina's terug, waardoor de niet‑bestaande `Pages.Count`‑eigenschap overbodig is.

## Stap 6: Verifieer de output

Open de gegenereerde PNG‑bestanden met een willekeurige afbeeldingsviewer. Je zou een pixel‑perfecte weergave van de originele Word‑pagina's moeten zien, met gladde tekst en lijntekeningen dankzij antialiasing.

Als de afbeeldingen onscherp lijken, verhoog dan de `DpiX`‑ en `DpiY`‑waarden in `ImageViewOptions`. Een hogere DPI levert meer pixels per inch op, waardoor de helderheid verbetert ten koste van een grotere bestandsgrootte.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat een volledige `Program.cs` die je kunt kopiëren naar een nieuw console‑project.

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace DocxToPngDemo
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Define input and output folder
            // -------------------------------------------------
            string inputPath = @"YOUR_DIRECTORY/input.docx";
            string outputFolder = @"YOUR_DIRECTORY";

            // -------------------------------------------------
            // 2️⃣ Validate the source file
            // -------------------------------------------------
            if (!File.Exists(inputPath))
            {
                Console.WriteLine($"Error: File not found – {inputPath}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Create the Viewer instance
            // -------------------------------------------------
            Viewer viewer = new Viewer(inputPath);

            // -------------------------------------------------
            // 4️⃣ Prepare rendering options (antialiasing enabled)
            // -------------------------------------------------
            ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(outputFolder, "page_{0}.png"))
            {
                ImageFormat = ImageFileType.Png,
                UseAntialiasing = true,
                // DpiX = 150,
                // DpiY = 150
            };

            // -------------------------------------------------
            // 5️⃣ Render each page as a separate PNG
            // -------------------------------------------------
            int pageCount = viewer.GetPagesCount();

            for (int i = 1; i <= pageCount; i++)
            {
                viewOptions.PageNumber = i;
                viewOptions.OutputFilePath = string.Format(Path.Combine(outputFolder, "page_{0}.png"), i);
                viewer.View(viewOptions);
                Console.WriteLine($"Page {i} saved to {viewOptions.OutputFilePath}");
            }

            Console.WriteLine("Document conversion completed successfully.");
        }
    }
}
```

### Hoe uit te voeren

1. Vervang `YOUR_DIRECTORY` door een absoluut of relatief pad op jouw machine.  
2. Bouw het project: `dotnet build`.  
3. Voer uit: `dotnet run`.  

Je zou een succesbericht moeten zien, gevolgd door één PNG‑bestand per pagina in de doelmap.

## Veelvoorkomende valkuilen en hoe ze te vermijden

| Symptoom | Oorzaak | Oplossing |
|----------|---------|-----------|
| `System.TypeInitializationException` | Ontbrekende native afhankelijkheden op Linux | Installeer `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Lege PNG‑output | Invoervergelijk is beveiligd met een wachtwoord of corrupt | Geef een wachtwoord op via `LoadOptions` bij het aanmaken van de `Viewer`. |
| Zeer grote PNG‑bestanden | DPI staat op een hoge waarde voor eenvoudige documenten | Gebruik de standaard 96 DPI of stel een bescheiden waarde (150–300) alleen in wanneer nodig. |
| Meerdere PNG‑bestanden met onverwachte namen | `OutputFilePath` niet per iteratie bijgewerkt | Zorg ervoor dat het bestandspad de paginanaam bevat, zoals getoond in de bovenstaande lus. |

## De oplossing uitbreiden

* **Exporteren naar JPEG** – Verander `ImageFormat = ImageFileType.Jpeg` en pas de bestandsextensie aan in `OutputFilePath`.  
* **Batch‑conversie** – Plaats de renderlogica in een `foreach`‑lus die over alle `.docx`‑bestanden in een map iterereert.  
* **ASP.NET Core‑integratie** – Retourneer de PNG als een `FileResult` vanuit een controller‑actie voor on‑demand conversie.  

## Conclusie

Je weet nu hoe je **docx naar png kunt converteren** in C# met behulp van GroupDocs.Viewer, compleet met antialiasing voor scherpe resultaten. De tutorial behandelde alles van het installeren van de bibliotheek tot het omgaan met documenten met meerdere pagina's

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe antialiasing in te schakelen bij het converteren van DOCX naar PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Converteer docx naar png in C# – volledige stap‑voor‑stap gids](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Export docx als png – volledige C#‑gids](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}