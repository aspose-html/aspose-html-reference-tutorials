---
category: document-processing
date: 2026-12-30
description: Spara HTML med bilder med en anpassad resurs‑hanterare i Aspose.HTML
  och paketera allt i ett ZIP‑arkiv. Följ den här steg‑för‑steg‑handledningen i C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: sv
lastmod: 2026-12-30
og_description: Spara HTML med bilder med en anpassad resurshanterare i Aspose.HTML
  och paketera markupen och resurserna i en ZIP‑fil. Lär dig den kompletta C#‑implementationen.
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: Spara HTML med bilder med en anpassad resurs‑hanterare – C#‑handledning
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
title: Spara HTML med bilder med en anpassad resurs‑hanterare – komplett C#‑guide
url: /sv/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# Spara HTML med bilder med en anpassad resurs‑hanterare – komplett C#‑guide

Om du behöver **spara HTML med bilder med en anpassad resurs‑hanterare**, visar den här handledningen exakt hur du gör det med Aspose.HTML för .NET. Genom att bifoga en hanterare som fångar varje extern resurs kan du paketera markup‑en och dess bilder i en enda ZIP‑fil som fungerar offline.

Du kommer att lära dig hur du:

* Implementerar en anpassad `ResourceHandler` som tar emot varje bildförfrågan.  
* Laddar en HTML‑sträng som refererar till externa filer.  
* Konfigurerar `SaveOptions` för att använda hanteraren.  
* **Create ZIP from HTML** så att utdata innehåller både markup‑en och dess resurser.

Inga tredjepartsverktyg krävs—bara Aspose.HTML och några rader C#.

## Förutsättningar

* .NET 6.0 eller senare (koden körs också på .NET Framework 4.7+).  
* Aspose.HTML för .NET NuGet‑paket (`Aspose.Html`).  
* Grundläggande kunskap om C# och streams.

## Steg 1: Implementera den anpassade resurs‑hanteraren

Skapa en klass som ärver från `ResourceHandler` och åsidosätter `HandleResource`. Metoden tar emot ett `Resource`‑objekt som beskriver den begärda resursen (t.ex. en bildfil). Returnera en skrivbar `Stream` där Aspose.HTML kommer att skriva innehållet.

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

**Varför detta är viktigt:** Utan en hanterare skulle Aspose.HTML ignorera externa referenser vid sparande till ZIP, vilket resulterar i trasiga bilder. Hanteraren garanterar att varje länkad fil lagras tillsammans med HTML‑filen.

## Steg 2: Ladda HTML‑innehållet

Du kan ladda HTML från en sträng, en fil eller en URL. I det här exemplet innehåller markup‑en en `<img>`‑tagg som pekar på `logo.png`. När dokumentet sparas kommer Aspose.HTML att begära `logo.png` från hanteraren.

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **Tips:** Om bilden finns på disken, placera den i samma mapp som utdata‑ZIP‑filen eller justera `src`‑attributet till en relativ sökväg som hanteraren kan lösa.

## Steg 3: Bifoga hanteraren till `SaveOptions`

`SaveOptions` låter dig ange `ResourceHandler`. När du senare anropar `Save` kommer Aspose.HTML att anropa hanteraren för varje extern resurs.

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## Steg 4: Spara dokumentet som ett ZIP‑arkiv

Att anropa `Save` med `SaveFormat.ZIP` skapar ett enda arkiv som innehåller HTML‑filen och alla fångade resurser. Den resulterande filen kan öppnas i vilken webbläsare som helst utan saknade bilder.

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**Förväntat resultat:**  

`output.zip` innehåller:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

Öppna `output.html` från ZIP‑filen i en webbläsare så ser du bilden korrekt.

## Ytterligare överväganden för stora resurser

### Använd en fil‑baserad stream istället för `MemoryStream`

`MemoryStream` fungerar för små bilder, men kan tömma minnet med stora resurser. Ersätt den med en `FileStream` som skriver direkt till den temporära mappen:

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

Aspose.HTML inkluderar automatiskt de temporära filerna i ZIP‑filen och raderar dem efter sparoperationen.

### Bevara mapphierarkin

Om du behöver att resurser ska visas i undermappar (t.ex. `images/logo.png`), sätt `RelativePath`‑egenskapen på `Resource`‑objektet innan du returnerar streamen:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### Hantera CSS och typsnitt

Samma hanterare fångar CSS‑filer och typsnittsfiler som refereras av HTML‑markupen. Ingen extra kod krävs; se bara till att markupen pekar på dessa resurser korrekt.

## Fullständigt fungerande exempel

Nedan är det kompletta, färdiga programmet. Ersätt värdet för `outputDir` med en befintlig mapp på din maskin.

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

När programmet körs skapas `output.zip` i `C:\Temp\AsposeDemo`. Extrahera arkivet och öppna `output.html`; bilden visas exakt som i den ursprungliga markupen.

## Vanliga frågor och kantfall

| Question | Answer |
|----------|--------|
| **Vad händer om bildfilen saknas på disken?** | Hanteraren får en begäran om `logo.png`. Om filen inte kan öppnas skriver Aspose.HTML en tom stream, vilket resulterar i en trasig bildreferens. Lägg till felhantering i `HandleResource` för att logga saknade filer eller tillhandahålla en platshållarbild. |
| **Kan jag styra komprimeringsnivån för ZIP‑filen?** | `SaveFormat.ZIP` använder redan standard ZIP‑komprimering. Aspose.HTML exponerar inte någon inställning för komprimeringsnivå; du skulle behöva efterbearbeta arkivet med ett eget ZIP‑bibliotek om du har speciella krav. |
| **Är det möjligt att spara direkt till en stream istället för en fil?** | Ja. Skapa en `MemoryStream zipStream = new MemoryStream();` och anropa `doc.Save(zipStream, SaveFormat.ZIP, opts);`. Skriv sedan `zipStream` till en databas, ett HTTP‑svar eller molnlagring. |
| **Fungerar detta på .NET Core / .NET 5+?** | Absolut. Aspose.HTML riktar sig mot .NET Standard 2.0, så samma kod körs på .NET Core, .NET 5, .NET 6 och senare versioner. |

## Slutsats

Du vet nu hur du **sparar HTML med bilder med en anpassad resurs‑hanterare** och använder **create ZIP from HTML**‑funktionen i Aspose.HTML. Lösningen fångar varje extern resurs, bevarar mappstrukturen och fungerar på alla stödda .NET‑runtime.

Från och med nu kan du:

* **Paketera HTML‑resurser** för e‑postmallar, offline‑dokumentation eller statiska webbplats‑generatorer.  
* Utöka hanteraren för att skriva resurser till molnlagring (Azure Blob, AWS S

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementeringsmetoder i dina egna projekt.

- [save html as zip with a custom resource handler – step‑by‑step guide](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Create HTML Document C# – Complete Guide with Custom Resource Handler](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)