---
category: document-processing
date: 2026-12-30
description: Uložte HTML s obrázky pomocí vlastního manipulátoru zdrojů v Aspose.HTML
  a vše zabalte do ZIP archivu. Postupujte podle tohoto krok‑za‑krokem C# tutoriálu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: cs
lastmod: 2026-12-30
og_description: Uložte HTML s obrázky pomocí vlastního manipulátoru zdrojů v Aspose.HTML
  a zabalte značkový kód i prostředky do souboru ZIP. Naučte se kompletní implementaci
  v C#.
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: Uložte HTML s obrázky pomocí vlastního obslužného programu zdrojů – C# tutoriál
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
title: Uložení HTML s obrázky pomocí vlastního obslužného programu zdrojů – kompletní
  průvodce C#
url: /cs/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# Uložení HTML s obrázky pomocí vlastního resource handleru – kompletní průvodce v C#

Pokud potřebujete **uložit HTML s obrázky pomocí vlastního resource handleru**, tento tutoriál vám přesně ukáže, jak to provést s Aspose.HTML pro .NET. Připojením handleru, který zachytí každý externí asset, můžete spojit markup a jeho obrázky do jediného ZIP souboru, který funguje offline.

Dozvíte se, jak:

* Implementovat vlastní `ResourceHandler`, který přijímá každý požadavek na obrázek.  
* Načíst HTML řetězec, který odkazuje na externí soubory.  
* Konfigurovat `SaveOptions` tak, aby používaly handler.  
* **Vytvořit ZIP z HTML**, aby výstup obsahoval jak markup, tak jeho assety.

Není potřeba žádné nástroje třetích stran – stačí Aspose.HTML a několik řádků C#.

## Požadavky

* .NET 6.0 nebo novější (kód také běží na .NET Framework 4.7+).  
* NuGet balíček Aspose.HTML pro .NET (`Aspose.Html`).  
* Základní znalost C# a streamů.

## Krok 1: Implementace vlastního resource handleru

Vytvořte třídu, která dědí z `ResourceHandler` a přepisuje metodu `HandleResource`. Metoda přijímá objekt `Resource`, který popisuje požadovaný asset (například soubor obrázku). Vraťte zapisovatelný `Stream`, do kterého Aspose.HTML zapíše obsah.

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

**Proč je to důležité:** Bez handleru by Aspose.HTML ignoroval externí odkazy při ukládání do ZIP, což by vedlo k poškozeným obrázkům. Handler zajišťuje, že každý odkazovaný soubor je uložen spolu s HTML.

## Krok 2: Načtení HTML obsahu

HTML můžete načíst ze řetězce, souboru nebo URL. V tomto příkladu markup obsahuje tag `<img>`, který odkazuje na `logo.png`. Když se dokument uloží, Aspose.HTML požádá handler o `logo.png`.

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **Tip:** Pokud obrázek leží na disku, umístěte jej do stejné složky jako výstupní ZIP nebo upravte atribut `src` na relativní cestu, kterou handler dokáže rozpoznat.

## Krok 3: Připojení handleru k `SaveOptions`

`SaveOptions` vám umožňuje specifikovat `ResourceHandler`. Když později zavoláte `Save`, Aspose.HTML vyvolá handler pro každý externí asset.

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## Krok 4: Uložení dokumentu jako ZIP archiv

Volání `Save` s `SaveFormat.ZIP` vytvoří jeden archiv, který obsahuje HTML soubor a všechny zachycené zdroje. Výsledný soubor lze otevřít v libovolném prohlížeči bez chybějících obrázků.

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**Očekávaný výstup:**  

`output.zip` obsahuje:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

Otevřete `output.html` z ZIP v prohlížeči a obrázek se zobrazí správně.

## Další úvahy pro velké zdroje

### Použijte stream založený na souboru místo `MemoryStream`

`MemoryStream` funguje pro malé obrázky, ale u velkých assetů může vyčerpat paměť. Nahraďte jej `FileStream`, který zapisuje přímo do dočasné složky:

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

Aspose.HTML automaticky zahrne dočasné soubory do ZIP a po operaci ukládání je smaže.

### Zachování hierarchie složek

Pokud potřebujete, aby se zdroje objevily ve podsložkách (např. `images/logo.png`), nastavte vlastnost `RelativePath` na objektu `Resource` před vrácením streamu:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### Zpracování CSS a fontů

Stejný handler zachytává CSS soubory a fontové soubory odkazované v HTML. Žádný další kód není potřeba; stačí zajistit, aby markup správně odkazoval na tyto zdroje.

## Kompletní funkční příklad

Níže je kompletní, připravený k běhu program. Nahraďte hodnotu `outputDir` existující složkou ve vašem počítači.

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

Spuštěním programu vznikne `output.zip` v `C:\Temp\AsposeDemo`. Rozbalte archiv a otevřete `output.html`; obrázek se zobrazí přesně tak, jako v původním markupu.

## Časté otázky a okrajové případy

| Otázka | Odpověď |
|----------|--------|
| **Co když chybí soubor obrázku na disku?** | Handler obdrží požadavek na `logo.png`. Pokud soubor nelze otevřít, Aspose.HTML zapíše prázdný stream, což vede k poškozenému odkazu na obrázek. Přidejte zpracování chyb uvnitř `HandleResource`, abyste zaznamenali chybějící soubory nebo poskytli zástupný obrázek. |
| **Mohu řídit úroveň komprese ZIP?** | `SaveFormat.ZIP` již používá standardní ZIP kompresi. Aspose.HTML neexponuje nastavení úrovně komprese; pokud máte speciální požadavky, museli byste archiv po uložení zpracovat vlastní knihovnou ZIP. |
| **Je možné uložit přímo do streamu místo souboru?** | Ano. Vytvořte `MemoryStream zipStream = new MemoryStream();` a zavolejte `doc.Save(zipStream, SaveFormat.ZIP, opts);`. Poté můžete `zipStream` zapsat do databáze, HTTP odpovědi nebo cloudového úložiště. |
| **Bude to fungovat na .NET Core / .NET 5+?** | Rozhodně. Aspose.HTML cílí na .NET Standard 2.0, takže stejný kód běží na .NET Core, .NET 5, .NET 6 i novějších verzích. |

## Závěr

Nyní víte, jak **uložit HTML s obrázky pomocí vlastního resource handleru** a jak využít funkci **vytvořit ZIP z HTML** v Aspose.HTML. Řešení zachytí každý externí asset, zachová strukturu složek a funguje napříč všemi podporovanými .NET runtime.

Odtud můžete:

* **Zabalit HTML assety** pro e‑mailové šablony, offline dokumentaci nebo generátory statických stránek.  
* Extend the handler to write resources to cloud storage (Azure Blob, AWS S

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [save html as zip with a custom resource handler – step‑by‑step guide](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Create HTML Document C# – Complete Guide with Custom Resource Handler](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)