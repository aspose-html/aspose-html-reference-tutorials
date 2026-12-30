---
category: general
date: 2026-12-30
description: Naučte se konfigurovat zpracování HTML zdrojů pomocí Aspose.HTML. Omezte
  hloubku vnořených zdrojů a efektivně ukládejte dokumenty pomocí HtmlSaveOptions.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: cs
lastmod: 2026-12-30
og_description: Nakonfigurujte zpracování HTML zdrojů v Aspose.HTML tak, aby omezovalo
  hloubku vnořených zdrojů. Postupujte podle tohoto kompletního návodu pro efektivní
  ukládání HTML.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: Konfigurace zpracování HTML zdrojů – krok za krokem průvodce pro Aspose.HTML
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: Jak nakonfigurovat zpracování HTML zdrojů v Aspose.HTML
url: /cs/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# Jak nakonfigurovat zpracování HTML zdrojů v Aspose.HTML

Pokud potřebujete **konfigurovat zpracování HTML zdrojů** pro velké webové stránky, tento průvodce vám ukáže přesné kroky. Omezením hloubky vnořených zdrojů zabráníte nekontrolovaným stahováním a zajistíte předvídatelnost výstupních souborů.

V tomto tutoriálu uvidíte, jak použít **ResourceHandlingOptions**, připojit je k **HtmlSaveOptions** a nakonec uložit `HTMLDocument` s nastavenými limity. Nejsou potřeba žádné externí nástroje – stačí knihovna Aspose.HTML pro .NET.

## Předpoklady

* .NET 6.0 nebo novější nainstalovaný  
* Licence nebo bezplatná zkušební kopie **Aspose.HTML for .NET**  
* IDE, například Visual Studio 2022 (funguje jakýkoli editor podporující C#)  

Ukázky kódu předpokládají, že jste do svého projektu přidali balíček `Aspose.Html` z NuGet:

```bash
dotnet add package Aspose.Html
```

## Krok 1: Vytvořte a nakonfigurujte **resource handling options**

Prvním krokem je vytvořit objekt `ResourceHandlingOptions` a nastavit vlastnost `MaxHandlingDepth`. Tato vlastnost říká ukladači, kolik úrovní propojených zdrojů (obrázky, CSS, skripty atd.) má sledovat, než se zastaví.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*Proč je to důležité:* Velké HTML stránky často odkazují na jiné stránky, které zase odkazují na další zdroje. Bez omezení hloubky může ukladač procházet celé webové prostředí, což vede k chybám nedostatku paměti nebo příliš velkým výstupním souborům. Nastavením `MaxHandlingDepth` na rozumné číslo, například **5**, dosáhnete rovnováhy mezi úplností a výkonem.

## Krok 2: Připojte možnosti k **HtmlSaveOptions**

Dále vytvořte instanci `HtmlSaveOptions` a přiřaďte jí `ResourceHandlingOptions`, které jste právě nakonfigurovali. `HtmlSaveOptions` řídí, jak je dokument zapisován na disk, včetně toho, zda jsou zdroje vloženy, uloženy externě nebo ignorovány.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*Proč je to důležité:* Propojením `ResourceHandlingOptions` s `HtmlSaveOptions` zajistíte, že omezení hloubky bude během ukládání respektováno. Příznak `EmbedResources` je volitelný, ale často užitečný, když potřebujete jediný samostatný HTML soubor.

## Krok 3: Načtěte zdrojový HTML dokument a uložte jej s nakonfigurovanými možnostmi

Nyní načtěte původní HTML soubor pomocí `HTMLDocument` a zavolejte `Save`, přičemž předáte `HtmlSaveOptions`. Ukladač bude respektovat maximální hloubku zpracování, kterou jste definovali dříve.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*Proč je to důležité:* Toto jediné volání provádí těžkou práci – parsování zdroje, stahování propojených zdrojů až po definovanou hloubku a zápis finálního HTML. Protože jste **nakonfigurovali zpracování HTML zdrojů**, operace proběhne rychle a velikost výstupu zůstane pod kontrolou.

### Očekávaný výstup

Po spuštění programu bude `out.html` obsahovat:

* Původní značkování ze souboru `big.html`  
* Všechny zdroje až do pěti úrovní (obrázky, CSS, fonty atd.) vložené přímo, pokud je `EmbedResources` nastaveno na `true`  
* Žádné odkazy na zdroje za pátou úrovní, což zabraňuje poškozeným nebo nekonečným stahováním  

Otevřete `out.html` v prohlížeči a ověřte, že se stránka vykresluje správně a že nejsou prováděny žádné externí síťové volání pro hlubší zdroje.

## Běžné varianty a okrajové případy

| Situace | Jak upravit kód |
|-----------|-----------------------|
| **Chcete ignorovat všechny externí zdroje** | Nastavte `saveOptions.EmbedResources = false` a volitelně `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **Pro konkrétní projekt je potřeba jiná hloubka** | Změňte `handlingOptions.MaxHandlingDepth` na požadované číslo (např. `2` pro mělké ukládání). |
| **Ukládání do paměťového proudu místo souboru** | Nahraďte `document.Save(outputPath, saveOptions);` výrazem `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **Spuštění na .NET Core bez licence** | Použijte režim bezplatné zkušební verze; používání API zůstává stejné. |
| **Zpracování mnoha HTML souborů v dávce** | Zabalte logiku ve třech krocích do smyčky `foreach` a znovu použijte stejný objekt `saveOptions`, abyste se vyhnuli zbytečným alokacím. |

**Tip:** Pokud po uložení zjistíte chybějící obrázky, zvyšte `MaxHandlingDepth` nebo prozkoumejte zdrojové HTML na hluboce vnořené `<iframe>` nebo CSS `@import` příkazy, které mohou limit překročit.

## Kompletní, spustitelný příklad

Níže je kompletní konzolová aplikace, která demonstruje celý postup. Zkopírujte kód do nového `.csproj` a spusťte jej.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**Co tento program dělá:**

1. Nastaví limit hloubky na pět úrovní pro zpracování zdrojů.  
2. Vloží všechny povolené zdroje přímo do výstupního HTML.  
3. Načte `big.html` ze zadaného adresáře.  
4. Uloží zpracovaný soubor jako `out.html`, respektujíc limit hloubky.  

Spusťte program, poté otevřete `out.html` v libovolném prohlížeči. Měli byste vidět stránku vykreslenou přesně jako originál, ale bez síťových požadavků na zdroje hlubší než pět úrovní.

## Závěr

Nyní víte, jak **konfigurovat zpracování HTML zdrojů** v Aspose.HTML, omezit hloubku vnořených zdrojů a efektivně ukládat dokumenty. Vytvořením objektu `ResourceHandlingOptions`, jeho připojením k `HtmlSaveOptions` a použitím těchto možností při volání `HTMLDocument.Save` získáte plnou kontrolu nad tím, jak jsou externí aktiva zpracovávána.

Dále můžete prozkoumat:

* **Doladění režimů ukládání zdrojů** (např. `ResourceSavingMode.External`)  
* **Komprimaci vložených zdrojů** pro snížení velikosti souboru  
* **Dávkové zpracování více HTML souborů** s paralelizací pro rozsáhlé migrace  

Experimentujte s různými hodnotami `MaxHandlingDepth` a strategií vkládání, abyste našli optimální rovnováhu pro výkon a požadavky na velikost vašeho projektu. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vlastní manipulátor zdrojů v Aspose HTML – Průvodce ukládáním do proudu](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Jak omezit hloubku vnořených zdrojů s Aspose.HTML v Pythonu](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [Vytvoření možností zpracování zdrojů a načtení HTML dokumentu v Pythonu](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)