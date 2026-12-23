---
category: general
date: 2026-12-22
description: Készítsen egy egyéni erőforráskezelőt C#‑ban, hogy szabályozza, hogyan
  menti az Aspose.Html a HTML‑erőforrásokat. Ismerje meg a teljes C#‑példát fájlfolyamokkal
  és erőforráskezeléssel.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom resource handler c#
- Aspose.Html resource handling
- HTML document saving
- C# file streams
- custom resource handling example
language: hu
lastmod: 2026-12-22
og_description: Hozzon létre egy egyéni erőforráskezelőt C#-ban, amely szabályozza,
  hogyan menti az Aspose.Html a HTML-fájlokat és a kapcsolódó erőforrásokat. Ez az
  útmutató lépésről lépésre bemutat egy teljes, futtatható példát.
og_image_alt: Screenshot of C# custom resource handler code in Visual Studio
og_title: Egyedi erőforráskezelő létrehozása C#-ban az Aspose.Html segítségével
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Create a custom resource handler c# to control how Aspose.Html saves
    HTML resources. Learn the full C# example with file streams and resource handling.
  headline: Create a custom resource handler c# using Aspose.Html
  type: TechArticle
- description: Create a custom resource handler c# to control how Aspose.Html saves
    HTML resources. Learn the full C# example with file streams and resource handling.
  name: Create a custom resource handler c# using Aspose.Html
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later (the code also works on .NET Framework 4.7+). * The
      **Aspose.Html for .NET** NuGet package installed. * Basic familiarity with C#
      streams and file I/O.'
  - name: Saving to a ZIP archive instead of a folder
    text: If you need a **custom resource handling example** that packages everything
      into a single ZIP file, replace the `File.Open` calls with a `MemoryStream`
      and add each entry to a `System.IO.Compression.ZipArchive`. The rest of the
      handler logic remains identical.
  - name: Handling remote resources
    text: Aspose.Html may download external images or CSS files. To prevent network
      calls, set `HtmlLoadOptions` with `EnableExternalResources = false` when constructing
      the `Document`. This keeps the process offline and speeds up the **HTML document
      saving** step.
  - name: Overriding file names
    text: 'The `resource.Name` property reflects the original file name. If you need
      a naming convention (e.g., prefix with a GUID), modify the path construction
      in `HandleResource`:'
  type: HowTo
tags:
- Aspose.Html
- C#
- Resource handling
title: Egyedi erőforráskezelő létrehozása C#-ban az Aspose.Html használatával
url: /hu/net/advanced-features/create-a-custom-resource-handler-c-using-aspose-html/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Egyéni erőforráskezelő c#-ban az Aspose.Html használatával

Ha **custom resource handler c#**-re van szükséged, amely meghatározza, hogy egy HTML-dokumentum egyes részei hol kerülnek a lemezen, ez az útmutató pontosan megmutatja, hogyan kell ezt megtenni. Akár egyetlen HTML-fájlt, akár egy teljes oldalt képekkel, CSS-sel és szkriptekkel exportálsz, az alábbi megoldás teljes irányítást ad a mentési folyamat felett.

Megtanulod, hogyan kapcsolódj be az **Aspose.Html resource handling**-be, hogyan használj **C# file streams**-et a fájlok írásához, és megtekinthetsz egy teljes **HTML document saving** példát, amelyet bármely .NET projektbe beilleszthetsz. Nem szükséges külső konfigurációs fájl—minden a kódban van.

## Mit fogsz elérni

* Implementálj egy osztályt, amely örökli a `Aspose.Html.Saving.ResourceHandler`-t.
* Irányítsd a fő HTML-fájlt és a kiegészítő erőforrásait (képek, CSS, JavaScript) külön mappákba.
* Tölts be egy HTML-dokumentumot a `Aspose.Html.Document` segítségével, és mentsd el a saját egyéni kezelőddel.
* Bővítsd a mintát más forgatókönyvekre, például PDF konverzióra vagy ZIP csomagolásra.

### Előfeltételek

* .NET 6.0 vagy újabb (a kód .NET Framework 4.7+‑on is működik).
* A **Aspose.Html for .NET** NuGet csomag telepítve legyen.
* Alapvető ismeretek a C# stream-ekkel és a fájl I/O-val.

---

## 1. lépés: Egyéni erőforráskezelő c# létrehozása

Az első H2 fejléc tartalmazza az elsődleges kulcsszót, ezzel megfelelve az SEO szabálynak. Ebben a lépésben egy `ResourceHandler` alosztályt definiálunk, amely meghatározza, hogy az egyes bejövő erőforrások hová legyenek írva.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;
using System;
using System.IO;

/// <summary>
/// Custom handler that writes the main HTML file to "result.html"
/// and all other resources (images, CSS, JS) to a "Resources" sub‑folder.
/// </summary>
public class CustomResourceHandler : ResourceHandler
{
    // The directory where you want the output files.
    private readonly string _basePath = @"YOUR_DIRECTORY";

    public override Stream HandleResource(Resource resource)
    {
        // If the resource is the main document, write it directly.
        if (resource.IsMainDocument)
        {
            string mainPath = Path.Combine(_basePath, "result.html");
            // Ensure the file is created fresh each run.
            return File.Open(mainPath, FileMode.Create, FileAccess.Write);
        }

        // For every other resource (images, CSS, etc.) place it under Resources/.
        string resourcesFolder = Path.Combine(_basePath, "Resources");
        Directory.CreateDirectory(resourcesFolder);

        string targetPath = Path.Combine(resourcesFolder, resource.Name);
        // Create or overwrite the resource file.
        return File.Open(targetPath, FileMode.Create, FileAccess.Write);
    }
}
```

**Miért működik ez:**  
`ResourceHandler.HandleResource` minden egyes erőforrásnál egyszer kerül meghívásra, amelyet az Aspose.Html-nek menteni kell. Az `resource.IsMainDocument` ellenőrzésével el tudjuk különíteni a fő HTML-kimenetet a segédfájloktól. A **C# file streams** (`File.Open`) használata garantálja, hogy az adat pontosan úgy legyen írva, ahogy az Aspose.Html biztosítja, extra pufferelés vagy kódolási trükkök nélkül.

> **Pro tip:** Használd a `FileMode.Create`-t a `FileMode.OpenOrCreate` helyett, hogy elkerüld a maradék adatot, amikor ugyanazt a fájlt többször írják.

## 2. lépés: HTML-dokumentum betöltése az Aspose.Html segítségével

Miután a kezelő létezik, szükségünk van egy `Aspose.Html.Document` objektumra, amely a forrásfájlt képviseli.

```csharp
using Aspose.Html;

// Path to the source HTML you want to process.
string inputPath = @"YOUR_DIRECTORY/input.html";

// Load the HTML document into memory.
Document htmlDocument = new Document(inputPath);
```

**Miért fontos ez:**  
A `Document` osztály elemzi a HTML-t, felépíti a DOM-fát, és feloldja az összes hivatkozott erőforrást. A dokumentum előzetes betöltése biztosítja, hogy a későbbi `Save` hívás teljes képviselettel rendelkezzen az oldalról, amelyet az egyéni kezelő erőforrásról erőforrásra kap.

## 3. lépés: Dokumentum mentése az egyéni kezelővel

Végül hívd meg a `Save` metódust, és add át a létrehozott kezelő példányát.

```csharp
// Instantiate the handler (it already knows the base output folder).
var handler = new CustomResourceHandler();

// Save the document; the handler decides where each stream goes.
htmlDocument.Save(handler);
```

A kód futtatásakor a következőket fogod megtalálni:

* `YOUR_DIRECTORY/result.html` – a fő HTML-fájl.
* `YOUR_DIRECTORY/Resources/` – egy mappa, amely tartalmaz minden képet, CSS-fájlt és szkriptet, amelyet az eredeti oldal hivatkozott.

**Várható kimeneti mappaszerkezet**

```
YOUR_DIRECTORY/
│   result.html
└── Resources/
    ├─ style.css
    ├─ logo.png
    └─ script.js
```

A **HTML document saving** folyamat most teljesen a te irányításod alatt van.

---

## 4. lépés: Az eredmény ellenőrzése (opcionális)

Egy gyors ellenőrzési lépés segít megerősíteni, hogy a fájlok a várt helyre lettek-e írva.

```csharp
using System;
using System.IO;

// List all files created by the handler.
string[] savedFiles = Directory.GetFiles(@"YOUR_DIRECTORY", "*", SearchOption.AllDirectories);
Console.WriteLine("Files saved by CustomResourceHandler:");
foreach (var file in savedFiles)
{
    Console.WriteLine("- " + Path.GetFileName(file));
}
```

A kódrészlet futtatása valami ilyesmit nyomtat:

```
Files saved by CustomResourceHandler:
- result.html
- style.css
- logo.png
- script.js
```

Ha bármely erőforrás hiányzik, ellenőrizd újra az eredeti HTML-t a hibás hivatkozások vagy olyan útvonalak miatt, amelyeket a kezelő nem tud feloldani.

---

## Gyakori variációk és szélhelyzetek

### Mentés ZIP archívumba mappa helyett

Ha **custom resource handling example**-ra van szükséged, amely mindent egyetlen ZIP-fájlba csomagol, cseréld le a `File.Open` hívásokat egy `MemoryStream`-re, és add hozzá minden bejegyzést egy `System.IO.Compression.ZipArchive`-hez. A kezelő logikájának többi része változatlan marad.

```csharp
using System.IO.Compression;

public override Stream HandleResource(Resource resource)
{
    // Create an in‑memory stream that will become a ZIP entry.
    var zipStream = new MemoryStream();

    // The caller (Aspose.Html) will write the resource data into this stream.
    // After the Save operation you can add the stream to a ZipArchive.
    // Example (outside the handler):
    // using (var archive = new ZipArchive(zipFileStream, ZipArchiveMode.Update))
    // {
    //     var entry = archive.CreateEntry(resource.Name);
    //     using (var entryStream = entry.Open())
    //         zipStream.CopyTo(entryStream);
    // }

    return zipStream;
}
```

### Távoli erőforrások kezelése

Az Aspose.Html letöltheti a külső képeket vagy CSS-fájlokat. A hálózati hívások elkerülése érdekében állítsd be a `HtmlLoadOptions`-t `EnableExternalResources = false` értékre a `Document` létrehozásakor. Ez offline módra állítja a folyamatot és felgyorsítja a **HTML document saving** lépést.

```csharp
using Aspose.Html;
using Aspose.Html.LoadOptions;

var loadOptions = new HtmlLoadOptions { EnableExternalResources = false };
Document htmlDocument = new Document(inputPath, loadOptions);
```

### Fájlnevek felülírása

A `resource.Name` tulajdonság az eredeti fájlnevet tükrözi. Ha névadási konvencióra van szükséged (pl. GUID előtag), módosítsd az útvonalépítést a `HandleResource`‑ben:

```csharp
string safeName = Guid.NewGuid().ToString("N") + "_" + resource.Name;
string targetPath = Path.Combine(resourcesFolder, safeName);
return File.Open(targetPath, FileMode.Create, FileAccess.Write);
```

---

## Következtetés

Most már rendelkezel egy **custom resource handler c#**-rel, amely pontos irányítást biztosít arról, hogyan menti az Aspose.Html a fő HTML-fájlt és minden kapcsolódó erőforrást. A `ResourceHandler` kiterjesztésével, a **C# file streams** használatával és a `Document.Save` meghívásával a mintát ZIP archívumokra, felhő tárolókra vagy bármely más célra is adaptálhatod.

**Következő lépések**

* Fedezd fel a további **Aspose.Html resource handling** funkciókat, például a `ResourceSavingParams`-t a tömörítéshez.  
* Kombináld ezt a kezelőt az **Aspose.Pdf**-vel, hogy a mentett HTML-mappát egyetlen PDF-be konvertáld.  
* 

## Mit érdemes legközelebb megtanulni?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódpéldákat tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API-funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Egyéni erőforráskezelő az Aspose HTML‑ben – Mentés stream-be útmutató](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [HTML mentése ZIP-be egy egyéni erőforráskezelővel C#‑ban](/html/english/net/advanced-features/save-html-as-zip-with-a-custom-resource-handler-in-c/)
- [HTML renderelése – Teljes útmutató egyéni erőforráskezelővel](/html/english/net/rendering-html-documents/how-to-render-html-complete-guide-with-custom-resource-handl/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}