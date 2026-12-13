---
category: general
date: 2026-11-30
description: Naučte se, jak vytvořit SVG dokument, nastavit barvu výplně SVG a uložit
  SVG soubor v Pythonu pro export loga jako SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: cs
lastmod: 2026-11-30
og_description: Vytvořte SVG dokument pomocí Pythonu, nastavte výplňovou barvu SVG
  a uložte SVG soubor pro export loga jako SVG během několika jednoduchých kroků.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Vytvořte SVG dokument v Pythonu – krok za krokem průvodce
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create SVG document, set fill color SVG, and save SVG
    file in Python to export a logo as SVG.
  headline: How to create SVG document and export a logo with Python
  type: TechArticle
tags:
- SVG
- Python
- graphics
title: Jak vytvořit SVG dokument a exportovat logo pomocí Pythonu
url: /cs/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vytvořit SVG dokument a exportovat logo pomocí Pythonu

Pokud potřebujete **vytvořit SVG dokument** programově, tento návod vám přesně ukáže, jak na to. Uvidíte, jak nastavit barvu výplně SVG, přidat základní tvary a **uložit SVG soubor**, abyste mohli **exportovat logo jako SVG** pro web nebo tisk.

Generování vektorové grafiky za běhu eliminuje potřebu ručních designových nástrojů. Na konci tohoto tutoriálu budete mít znovupoužitelnou funkci v Pythonu, která vytvoří čisté SVG logo v libovolné velikosti, kterou si zvolíte.

## Požadavky

* Python 3.8+ nainstalován  
* Knihovna `svgwrite` (`pip install svgwrite`) – lehká knihovna pro generování SVG  
* Základní znalost Python funkcí a souborových cest  

Žádné další systémové závislosti nejsou vyžadovány.

## Krok 1: Vytvořit SVG dokument pomocí svgwrite

Prvním krokem je vytvořit instanci objektu `svgwrite.Drawing`. Tento objekt představuje celý SVG soubor a poskytuje metody pro přidání tvarů, textu a dalších vektorových elementů.

```python
import svgwrite
from pathlib import Path

def create_svg_document(filename: str, size: tuple[int, int] = (200, 200)) -> svgwrite.Drawing:
    """
    Returns a new SVG document ready for drawing.

    Args:
        filename: Path where the SVG will be saved.
        size: Width and height of the canvas in pixels.

    Returns:
        An svgwrite.Drawing instance.
    """
    # The `profile='tiny'` flag keeps the output lightweight for logos.
    dwg = svgwrite.Drawing(filename=filename, size=size, profile='tiny')
    return dwg
```

*Proč je to důležité*: Inicializace dokumentu izoluje kontext kreslení, což vám umožní znovu použít stejnou funkci pro více log nebo ikon, aniž byste museli znovu definovat základní kód.

## Krok 2: Nastavit barvu výplně SVG a přidat tvary

Logo se obvykle skládá z jednoduchých geometrických tvarů. Níže nakreslíme modrý kruh a bílý obdélník, což demonstruje **nastavení barvy výplně SVG** pro každý element.

```python
def add_logo_elements(dwg: svgwrite.Drawing) -> None:
    """
    Draws a sample logo consisting of a circle and a rectangle.

    The circle uses a custom fill color, while the rectangle uses the default (none).
    """
    # Center the circle in the canvas
    circle = dwg.circle(center=('50%', '50%'), r=60)
    # set fill color SVG – blue with 80% opacity
    circle.fill(color='#1E90FF', opacity=0.8)
    dwg.add(circle)

    # Add a white rectangle on top of the circle
    rect = dwg.rect(insert=('30%', '30%'), size=('40%', '40%'))
    rect.fill(color='white')
    dwg.add(rect)
```

*Proč je to důležité*: Výslovné nastavení barvy výplně zajišťuje konzistentní vykreslování napříč prohlížeči a vektorovými editory. Metoda `fill` přijímá libovolný CSS řetězec barvy, což vám umožní přesně odpovídat paletám značky.

## Krok 3: Uložit SVG soubor na disk

Po vytvoření grafiky musíte **uložit SVG soubor**, aby mohl být použit prohlížeči, designovými nástroji nebo CI pipeline.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Metoda `svgwrite.Drawing.save()` zapíše soubor `.svg` kódovaný v UTF‑8. Protože název souboru byl zadán při vytvoření dokumentu, je výstupní umístění deterministické.

## Kompletní příklad: Exportovat logo jako SVG

Sestavením všech částí získáte jedinou volatelnou funkci, která **exportuje logo jako SVG** pomocí jediné řádky kódu.

```python
def export_logo_as_svg(output_dir: Path, filename: str = "logo.svg") -> Path:
    """
    Generates a simple logo and saves it as an SVG file.

    Returns the path to the created file.
    """
    output_path = output_dir / filename
    dwg = create_svg_document(str(output_path))
    add_logo_elements(dwg)
    save_svg(dwg)
    return output_path

# ------------------------------------------------------------------
# Usage example
if __name__ == "__main__":
    # Choose a directory where you have write permission
    target_dir = Path.cwd() / "generated_svgs"
    target_dir.mkdir(parents=True, exist_ok=True)

    svg_path = export_logo_as_svg(target_dir)
    print(f"✅ SVG logo created at: {svg_path.resolve()}")
```

### Očekávaný výstup

Spuštěním skriptu se vytvoří soubor `generated_svgs/logo.svg` s obsahem podobným tomuto:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Otevřením souboru v prohlížeči se zobrazí modrý kruh s bílým čtvercovým překryvem – přesně logo, které jsme naprogramovali.

![Diagram ukazující vytvořený SVG dokument s logem](logo-preview.svg){alt="Diagram ukazující vytvořený SVG dokument s logem"}

## Běžné varianty a okrajové případy

| Situace | Jak upravit kód |
|-----------|-----------------------|
| **Různá velikost plátna** | Pass a custom `size` tuple to `create_svg_document`, e.g., `(400, 400)`. |
| **Více barev** | Call `element.fill(color='…')` for each shape; you can also use gradients via `svgwrite.gradients`. |
| **Transparentní pozadí** | Omit any `fill` on the root `<svg>` element; the default is transparent. |
| **Vkládání textu** | Use `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Dávková generace** | Loop over a list of filenames and call `export_logo_as_svg` for each, reusing the same drawing logic. |

**Pro tip:** Při generování mnoha SVG v CI pipeline nastavte `profile='tiny'`, aby velikost souboru zůstala pod 5 KB, což urychluje následné zpracování.

## Závěr

Nyní víte, jak **vytvořit SVG dokument**, **nastavit barvu výplně SVG** a **uložit SVG soubor**, abyste **exportovali logo jako SVG** pomocí knihovny `svgwrite` v Pythonu. Kompletní řešení je zabaleno do znovupoužitelných funkcí, což usnadňuje integraci do webových služeb, automatizovaných build skriptů nebo desktopových utilit.

Dále můžete prozkoumat:

* Přidání **jak generovat SVG** animace pomocí elementů `<animate>`  
* Převod SVG na PNG za běhu pomocí `cairosvg`  
* Vkládání vygenerovaného SVG přímo do HTML šablon pro dynamické brandování  

Neváhejte experimentovat s různými tvary, barvami a velikostmi — vektorová grafika vám poskytuje nekonečnou škálovatelnost bez ztráty kvality. Šťastné kódování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vytvořit SVG dokument – Přidat kruh a uložit jako SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Vytvořit SVG dokument v Pythonu – Průvodce konverzí SVG na PNG](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Načíst SVG soubor v Pythonu – Kompletní průvodce exportem, vkládáním a konverzí](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}