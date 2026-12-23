---
category: general
date: 2026-12-22
description: Konvertera docx till png i C# med GroupDocs.Viewer och antialiasing.
  Lär dig hur du snabbt och pålitligt exporterar ett Word-dokument som PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: sv
lastmod: 2026-12-22
og_description: Konvertera docx till png i C# med ett komplett kodexempel. Denna handledning
  visar hur du exporterar ett Word‑dokument som PNG med antialiasing för skarpa resultat.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Konvertera docx till png i C# – steg‑för‑steg guide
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
title: Konvertera docx till png i C# – komplett programmeringsguide
url: /sv/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Konvertera docx till png i C# – komplett programmeringsguide

Om du behöver **konvertera docx till png**, visar den här guiden exakt hur du gör det. Du kommer att lära dig ett pålitligt sätt att **exportera Word-dokument som png** samtidigt som kanterna hålls släta på alla plattformar.

Vi går igenom varje nödvändigt steg, från att installera NuGet‑paketet till att hantera vanliga fallgropar som saknade filer eller plattforms‑specifika renderingsproblem. I slutet av tutorialen har du en självständig konsolapp som producerar högkvalitativa PNG‑bilder från vilken DOCX‑fil som helst.

## Vad du kommer att lära dig

* Hur man laddar en `.docx`-fil med **GroupDocs.Viewer** för .NET‑biblioteket.  
* Hur man konfigurerar `ImageViewOptions` för antialiasing.  
* Hur man renderar och sparar varje sida som en PNG‑fil.  
* Tips för felsökning och utökning av lösningen till flersidiga dokument.  

## Förutsättningar

| Krav | Orsak |
|-------------|--------|
| .NET 6.0 SDK or later | Exemplet riktar sig mot .NET 6, men vilken .NET 5+ runtime som helst fungerar. |
| Visual Studio 2022 (or any IDE) | Tillhandahåller IntelliSense och enkel projekt‑skapning. |
| GroupDocs.Viewer for .NET (NuGet) | Tillhandahåller `Viewer`‑ och `ImageViewOptions`‑klasserna som används i koden. |
| A DOCX file to test with | Källdokumentet du vill konvertera. |

> **Proffstips:** Om du föredrar ett annat bibliotek (t.ex. Aspose.Words) är flödet i stort sett detsamma – ladda, konfigurera, sedan rendera. Kodsnuttarna nedan är specifika för GroupDocs.Viewer eftersom dess `ImageViewOptions` har antialiasing inbyggt.

## Steg 1: Installera GroupDocs.Viewer NuGet‑paketet

Öppna en terminal i din projektmapp och kör:

```bash
dotnet add package GroupDocs.Viewer
```

## Steg 2: Skapa ett konsolprojekt och lägg till using‑direktiven

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Dessa direktiv ger dig åtkomst till kärn‑renderings‑API‑et och de bild‑specifika alternativ som vi kommer att behöva.

## Steg 3: Validera indatafilen och skapa en instans av viewer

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

*Varför detta steg är viktigt*: `Viewer` abstraherar Word‑formatet och förbereder det för rendering. Att kontrollera filens existens förhindrar ett runtime‑`FileNotFoundException`.

## Steg 4: Konfigurera `ImageViewOptions` för antialiasing

Antialiasing jämnar ut kanter på Linux, macOS och lågupplösta skärmar. Utan det kan text och vektorgrafik se hackiga ut.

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

> **Obs:** `ImageViewOptions` fungerar för PNG, JPEG och BMP. Flaggan `UseAntialiasing` är den enda egenskap som krävs för en skarp PNG‑utdata.

## Steg 5: Rendera dokumentet – enkelsidiga och flersidiga scenarier

### 5‑a. Rendera en enda sida (eller bara den första sidan)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Rendera varje sida i ett flersidigt DOCX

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

`Viewer.GetPagesCount()` returnerar det totala antalet sidor, vilket eliminerar behovet av en icke‑existerande `Pages.Count`‑egenskap.

## Steg 6: Verifiera utdata

Öppna de genererade PNG‑filerna med någon bildvisare. Du bör se en pixel‑perfekt återgivning av de ursprungliga Word‑sidorna, med slät text och linjekonst tack vare antialiasing.

Om bilderna ser suddiga ut, öka värdena `DpiX` och `DpiY` i `ImageViewOptions`. En högre DPI ger fler pixlar per tum, vilket förbättrar klarheten på bekostnad av större filstorlek.

## Fullt, körbart exempel

Nedan är en komplett `Program.cs` som du kan kopiera in i ett nytt konsolprojekt.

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

### Så kör du

1. Byt ut `YOUR_DIRECTORY` mot en absolut eller relativ sökväg på din maskin.  
2. Bygg projektet: `dotnet build`.  
3. Kör: `dotnet run`.  

Du bör se ett lyckat meddelande följt av en PNG‑fil per sida i mål‑mappen.

## Vanliga fallgropar och hur du undviker dem

| Symptom | Orsak | Lösning |
|---------|-------|-----|
| `System.TypeInitializationException` | Saknade inhemska beroenden på Linux | Installera `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Tom PNG‑utdata | Indatafilen är lösenordsskyddad eller korrupt | Ange ett lösenord via `LoadOptions` när du skapar `Viewer`. |
| Mycket stora PNG‑filer | DPI har lämnats på ett högt värde för enkla dokument | Använd standard‑96 DPI eller sätt ett måttligt värde (150–300) endast när det behövs. |
| Flera PNG‑filer med oväntade namn | `OutputFilePath` uppdateras inte per iteration | Se till att filvägen inkluderar sidindexet, som visas i loopen ovan. |

## Utöka lösningen

* **Exportera till JPEG** – Ändra `ImageFormat = ImageFileType.Jpeg` och justera filändelsen i `OutputFilePath`.  
* **Batch‑konvertering** – Omge renderingslogiken med en `foreach`‑loop som itererar över alla `.docx`‑filer i en katalog.  
* **ASP.NET Core‑integration** – Returnera PNG‑filen som ett `FileResult` från en controller‑action för konvertering på begäran.  

## Slutsats

Du vet nu hur du **konverterar docx till png** i C# med hjälp av GroupDocs.Viewer, komplett med antialiasing för skarpa resultat. Tutorialen täckte allt från att installera biblioteket till att hantera flersidiga

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur du aktiverar antialiasing när du konverterar DOCX till PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Konvertera docx till png i C# – Fullständig steg‑för‑steg‑guide](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Exportera docx som png – Komplett C#‑guide](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}