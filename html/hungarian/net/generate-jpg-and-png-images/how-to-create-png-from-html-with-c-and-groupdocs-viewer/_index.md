---
category: general
date: 2026-12-22
description: Készíts PNG-t HTML-ből C# és a GroupDocs.Viewer segítségével. Tanulja
  meg, hogyan renderelhet HTML-t PNG-re, hogyan konvertálhat HTML-t PNG-re, és hogyan
  mentheti el a HTML-t PNG-ként néhány sor kóddal.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: hu
lastmod: 2026-12-22
og_description: PNG létrehozása HTML-ből C#-ban. Ez az útmutató megmutatja, hogyan
  lehet HTML-t PNG-re renderelni, HTML-t PNG-re konvertálni, és hatékonyan HTML-t
  PNG-ként menteni.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: PNG létrehozása HTML‑ből C#‑val – gyors lépésről‑lépésre útmutató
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
title: Hogyan készítsünk PNG-t HTML-ből C# és a GroupDocs.Viewer használatával
url: /hu/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan hozhatunk létre PNG‑t HTML‑ből C#‑val és a GroupDocs.Viewer‑rel

Ha **PNG‑t szeretnél létrehozni HTML‑ből** egy .NET alkalmazásban, ez az útmutató lépésről lépésre végigvezet. Megmutatjuk, hogyan lehet HTML‑t PNG‑vé renderelni, HTML‑t PNG‑vé konvertálni, és HTML‑t PNG‑ként menteni néhány C#‑sorral.

A HTML képként való renderelése akkor hasznos, ha bélyegképeket kell generálni, webtartalmat kell beágyazni jelentésekbe, vagy oldalakat kell statikus vizuálisként archiválni. Az alábbi példa a hivatalos GroupDocs.Viewer for .NET könyvtárat használja, így a kód kizárólag valós API‑hívásokat tartalmaz.

## Előfeltételek

Mielőtt elkezdenéd, győződj meg róla, hogy a következők telepítve vannak:

* .NET 6.0 SDK vagy újabb
* C#‑kompatibilis IDE (Visual Studio, Rider, VS Code, stb.)
* Érvényes GroupDocs.Viewer for .NET licenc (a ingyenes próbaverzió teszteléshez elegendő)
* Egy HTML‑fájl (`styled.html`), amelyet konvertálni szeretnél  

## 1. lépés: A GroupDocs.Viewer NuGet csomag telepítése

Nyiss egy terminált a projekt mappájában, és futtasd:

```bash
dotnet add package GroupDocs.Viewer
```

A csomag hozzáadja a `Viewer` osztályt és az `ImageOptions` típust, amelyekre **HTML‑t PNG‑vé rendereléshez** szükséged lesz.

## 2. lépés: A projekt beállítása és névterek importálása

Hozz létre egy új konzolalkalmazást, vagy add hozzá a következő kódot egy meglévő projekthez:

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

### Miért ezek a névterek?

* `GroupDocs.Viewer` biztosítja a `Viewer` osztályt, amely a HTML‑t és más dokumentumtípusokat elemzi.  
* `GroupDocs.Viewer.Options` tartalmazza az `ImageOptions`‑t, amely szabályozza, hogyan jön létre a PNG (méret, felbontás stb.).  

## 3. lépés: A kód minden részének magyarázata

### A viewer inicializálása

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*A `Viewer` konstruktor beolvassa a HTML‑fájlt, és egy belső reprezentációt hoz létre a rendereléshez.*  
A `LoadOptions.BasePath` megmondja a viewernek, hol keresse a hivatkozott CSS‑fájlokat, képeket vagy betűtípusokat, ezzel elkerülve a „resource not found” hibákat.

### Kép renderelési beállítások konfigurálása

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

Az `ImageOptions` nem tartalmaz `FontStyle` tulajdonságot, mivel a viewer automatikusan figyelembe veszi a forrás HTML‑ben található `<b>`, `<i>` és CSS `font-weight`/`font-style` deklarációkat. A kimeneti méretet és DPI‑t továbbra is szabályozhatod, ami nagy felbontású bélyegképekhez hasznos.

### Renderelés és PNG mentése

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

A `View` metódus közvetlenül a megadott `Stream`‑be írja a renderelt képet. A fájlkiterjesztés (`.png`) határozza meg a képformátumot, így egyszerűen `.jpeg`‑re is válthatsz, ha csak megváltoztatod a kimeneti útvonalat.

## 4. lépés: A program futtatása és a kimenet ellenőrzése

1. Építsd fel a projektet: `dotnet build`  
2. Futtasd: `dotnet run`  

A program befejezése után nyisd meg a `C:\Temp\styled.png` fájlt. Egy pixel‑pontos renderelést kell látnod a `styled.html`‑ról.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Az előző kép alternatív szövege: „HTML renderelve PNG‑ként a GroupDocs.Viewer segítségével C#‑ban”*  

## Gyakori változatok és szélhelyzetek

| Helyzet | Hogyan kezelhető |
|-----------|-----------------|
| **Nagy HTML‑fájlok** | Iterálj a `viewer.PageCount`‑on, és hívd meg a `viewer.View(options, stream)`‑t minden oldalra, hogy több PNG fájlt generálj. |
| **Külső erőforrások (CSS, képek)** | Állítsd be a `LoadOptions.BasePath`‑t arra a mappára, amely tartalmazza ezeket az erőforrásokat (ahogy a kódban látható). |
| **Átlátszó háttér szükséges** | Add hozzá a `options.BackgroundColor = System.Drawing.Color.Transparent;` sort – a PNG támogatja az átlátszóságot. |
| **Eltérő DPI** | Állítsd be a `options.Resolution = 300;` értéket a nyomtatási minőségű kimenethez. |
| **Az oldal csak egy része** | Használd az `options.CropArea`‑t egy olyan téglalap definiálásához, amelyet le kell képezni. |

**Pro tipp:** Sok HTML‑fájl kötegelt konvertálásakor egy `Viewer` példányt használj fájlonként, és azt gyorsan bontsd le. Ez csökkenti a memóriahasználatot hosszú‑távú szolgáltatásokban.

## 5. lépés: Erőforrások felszabadítása (opcionális)

A `Viewer` osztály implementálja az `IDisposable` interfészt. Ahogy fent látható, egy `using` blokkba ágyazva biztosíthatod, hogy a nem kezelt erőforrások (natív könyvtárak, fájlkezelők) a konverzió befejezésekor felszabaduljanak.

Ha inkább explicit módon szeretnéd felszabadítani, írhatod:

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

## Összegzés

Most már tudod, hogyan **hozz létre PNG‑t HTML‑ből** C#‑val és a GroupDocs.Viewer‑rel. A teljes megoldás betölti a HTML‑fájlt, beállítja a kép renderelési opciókat, és PNG képként menti az eredményt – mindezt néhány tömör kódsorral.

### Mit érdemes még felfedezni

* **HTML renderelése JPEG‑be** – változtasd meg a kimeneti kiterjesztést `.jpeg`‑re, és állítsd be a tömörítési beállításokat az `options.JpegQuality` segítségével.  
* **Kötegelt konvertálás** – iterálj egy HTML‑fájlok könyvtárán, és hívd meg a `ConvertHtmlToPng`‑t minden egyes fájlra.  
* **ASP.NET Core végpont** – térj vissza a PNG‑streammel közvetlenül egy vezérlő‑akcióból a futás‑közbeni rendereléshez.  

Nyugodtan kísérletezz a renderelési beállításokkal, hogy megfeleljenek a projekted vizuális igényeinek. Boldog kódolást!

## Mit tanulj meg legközelebb?

A következő oktatóanyagok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljesen működő kódpéldákat tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API‑funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Create HTML Document C# – Render HTML to PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Create HTML Document C# – Render to PNG with High‑Quality Output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML to PNG and Save to ZIP with C# – Complete Guide](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}