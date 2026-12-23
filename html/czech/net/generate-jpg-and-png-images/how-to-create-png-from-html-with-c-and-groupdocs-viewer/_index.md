---
category: general
date: 2026-12-22
description: Vytvořte PNG z HTML pomocí C# a GroupDocs.Viewer. Naučte se renderovat
  HTML do PNG, převádět HTML na PNG a uložit HTML jako PNG během několika řádků kódu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: cs
lastmod: 2026-12-22
og_description: Vytvořte PNG z HTML v C#. Tento tutoriál ukazuje, jak renderovat HTML
  do PNG, převést HTML na PNG a efektivně uložit HTML jako PNG.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Vytvořte PNG z HTML pomocí C# – rychlý návod krok za krokem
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
title: Jak vytvořit PNG z HTML pomocí C# a GroupDocs.Viewer
url: /cs/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit PNG z HTML pomocí C# a GroupDocs.Viewer

Pokud potřebujete **vytvořit PNG z HTML** v .NET aplikaci, tento návod vás provede přesné kroky. Ukážeme si, jak renderovat HTML do PNG, převést HTML na PNG a uložit HTML jako PNG pomocí několika řádků C# kódu.

Renderování HTML jako obrázku je užitečné, když chcete generovat náhledy, vložit webový obsah do reportů nebo archivovat stránky jako statické vizuály. Příklad níže používá oficiální knihovnu GroupDocs.Viewer pro .NET, takže kód spoléhá jen na skutečná API volání.

## Požadavky

Než začnete, ujistěte se, že máte:

* .NET 6.0 SDK nebo novější nainstalované  
* IDE kompatibilní s C# (Visual Studio, Rider, VS Code, atd.)  
* Platnou licenci GroupDocs.Viewer pro .NET (bezplatná zkušební verze funguje pro testování)  
* HTML soubor (`styled.html`), který chcete převést  

## Krok 1: Nainstalujte NuGet balíček GroupDocs.Viewer

Otevřete terminál ve složce projektu a spusťte:

```bash
dotnet add package GroupDocs.Viewer
```

Balíček přidá třídu `Viewer` a typ `ImageOptions`, které potřebujete k **renderování HTML do PNG**.

## Krok 2: Nastavte projekt a importujte jmenné prostory

Vytvořte novou konzolovou aplikaci nebo přidejte následující kód do existujícího projektu:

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

### Proč tyto jmenné prostory?

* `GroupDocs.Viewer` poskytuje třídu `Viewer`, která parsuje HTML a další typy dokumentů.  
* `GroupDocs.Viewer.Options` obsahuje `ImageOptions`, které řídí, jak je PNG generováno (velikost, rozlišení, atd.).  

## Krok 3: Vysvětlení jednotlivých částí kódu

### Inicializace vieweru

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Konstruktor `Viewer` načte HTML soubor a vytvoří interní reprezentaci připravenou k renderování.*  
`LoadOptions.BasePath` říká vieweru, kde hledat propojené CSS soubory, obrázky nebo fonty, čímž zabraňuje chybám „resource not found“.

### Nastavení možností renderování obrázku

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` neobsahuje vlastnost `FontStyle`, protože viewer automaticky respektuje `<b>`, `<i>` a CSS deklarace `font-weight`/`font-style` nalezené ve zdrojovém HTML. Stále můžete ovládat výstupní velikost a DPI, což je užitečné pro vysoce rozlišené náhledy.

### Renderování a uložení PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

Metoda `View` zapíše vykreslený obrázek přímo do předaného `Stream`. Přípona souboru (`.png`) určuje formát obrázku, takže můžete přepnout na `.jpeg` pouhým změněním výstupní cesty.

## Krok 4: Spusťte program a ověřte výstup

1. Sestavte projekt: `dotnet build`  
2. Spusťte jej: `dotnet run`  

Po dokončení programu otevřete `C:\Temp\styled.png`. Měli byste vidět pixel‑dokonalé vykreslení souboru `styled.html`.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Alternativní text k obrázku výše: „HTML vykreslené jako PNG pomocí GroupDocs.Viewer v C#“*  

## Běžné varianty a okrajové případy

| Situace | Jak to řešit |
|-----------|-----------------|
| **Velké HTML soubory** | Procházejte `viewer.PageCount` a volajte `viewer.View(options, stream)` pro každou stránku, abyste vygenerovali více PNG souborů. |
| **Externí zdroje (CSS, obrázky)** | Nastavte `LoadOptions.BasePath` na složku, která obsahuje tyto zdroje (jak je ukázáno v kódu). |
| **Potřebné průhledné pozadí** | Přidejte `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG podporuje průhlednost. |
| **Jiné DPI** | Nastavte `options.Resolution = 300;` pro výstup v tiskové kvalitě. |
| **Pouze část stránky** | Použijte `options.CropArea` k definování obdélníku, který má být zachycen. |

**Tip:** Při konverzi mnoha HTML souborů najednou znovu použijte jedinou instanci `Viewer` pro každý soubor a okamžitě ji uvolněte. Tím snížíte zatížení paměti v dlouho běžících službách.

## Krok 5: Uvolnění prostředků (volitelné)

Třída `Viewer` implementuje `IDisposable`. Zabalení do bloku `using`, jak je ukázáno výše, zajišťuje, že neřízené prostředky (nativní knihovny, souborové handly) jsou uvolněny ihned po dokončení konverze.

Pokud dáváte přednost explicitnímu uvolnění, můžete napsat:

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

## Závěr

Nyní víte, jak **vytvořit PNG z HTML** pomocí C# a GroupDocs.Viewer. Kompletní řešení načte HTML soubor, nastaví možnosti renderování obrázku a uloží výsledek jako PNG – vše během několika stručných řádků kódu.

### Co zkusit dál

* **Renderovat HTML do JPEG** – změňte výstupní příponu na `.jpeg` a upravte nastavení komprese pomocí `options.JpegQuality`.  
* **Dávková konverze** – projděte adresář s HTML soubory a zavolejte `ConvertHtmlToPng` pro každý soubor.  
* **ASP.NET Core endpoint** – vraťte PNG stream přímo z akce kontroleru pro renderování za běhu.  

Neváhejte experimentovat s možnostmi renderování, aby vyhovovaly vizuálním požadavkům vašeho projektu. Šťastné kódování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, která vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy ve vlastních projektech.

- [Create HTML Document C# – Render HTML to PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Create HTML Document C# – Render to PNG with High‑Quality Output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML to PNG and Save to ZIP with C# – Complete Guide](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}