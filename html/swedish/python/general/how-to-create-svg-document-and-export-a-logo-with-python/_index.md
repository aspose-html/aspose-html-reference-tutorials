---
category: general
date: 2026-11-30
description: Lär dig hur du skapar ett SVG-dokument, sätter fyllningsfärgen i SVG
  och sparar SVG-filen i Python för att exportera en logotyp som SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: sv
lastmod: 2026-11-30
og_description: Skapa SVG-dokument med Python, sätt fyllningsfärg i SVG och spara
  SVG-filen för att exportera logotypen som SVG i några enkla steg.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Skapa SVG-dokument i Python – steg‑för‑steg‑guide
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
title: Hur man skapar SVG-dokument och exporterar en logotyp med Python
url: /sv/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man skapar SVG-dokument och exporterar en logotyp med Python

Om du behöver **create SVG document** programatiskt, visar den här guiden exakt hur. Du kommer att se hur du **set fill color SVG**, lägger till grundläggande former, och **save SVG file** så att du kan **export logo as SVG** för webb- eller utskriftsbruk.

Att generera vektorgrafik i farten eliminerar behovet av manuella designverktyg. I slutet av den här handledningen har du en återanvändbar Python-funktion som producerar en ren SVG-logotyp i vilken storlek du än väljer.

## Förutsättningar

* Python 3.8+ installerat  
* `svgwrite`-biblioteket (`pip install svgwrite`) – ett lättviktigt SVG-genereringsbibliotek  
* Grundläggande kunskap om Python-funktioner och filsökvägar  

Inga ytterligare systemberoenden krävs.

## Steg 1: Skapa SVG-dokument med svgwrite

Det första steget är att instansiera ett `svgwrite.Drawing`-objekt. Detta objekt representerar hela SVG-filen och ger dig metoder för att lägga till former, text och andra vektorelement.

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

*Varför detta är viktigt*: Att initiera dokumentet isolerar ritkontexten, vilket gör att du kan återanvända samma funktion för flera logotyper eller ikoner utan att omdefiniera boilerplate-kod.

## Steg 2: Ställ in fyllningsfärg SVG och lägg till former

En logotyp består vanligtvis av enkla geometriska former. Nedan ritar vi en blå cirkel och en vit rektangel, vilket demonstrerar **set fill color SVG** för varje element.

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

*Varför detta är viktigt*: Att explicit ange fyllningsfärgen säkerställer konsekvent rendering i olika webbläsare och vektorredigerare. `fill`-metoden accepterar vilken CSS-färgsträng som helst, så att du exakt kan matcha varumärkespaletter.

## Steg 3: Spara SVG-fil till disk

Efter att ha konstruerat grafiken behöver du **save SVG file** så att den kan användas av webbläsare, designverktyg eller CI-pipelines.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

`svgwrite.Drawing.save()`-metoden skriver en UTF‑8‑kodad `.svg`-fil. Eftersom filnamnet angavs när dokumentet skapades är utskriftsplatsen deterministisk.

## Fullständigt exempel: Exportera logotyp som SVG

Genom att sätta ihop delarna får du en enda anropbar rutin som **export logo as SVG** med bara en rad kod.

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

### Förväntat resultat

Att köra skriptet skapar en fil `generated_svgs/logo.svg` med innehåll liknande:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Att öppna filen i en webbläsare visar en blå cirkel med en vit fyrkant överlagrad — exakt den logotyp vi skriptade.

![Diagram som visar ett skapat SVG-dokument med en logotyp](logo-preview.svg){alt="Diagram som visar ett skapat SVG-dokument med en logotyp"}

## Vanliga variationer och edge cases

| Situation | Så anpassar du koden |
|-----------|-----------------------|
| **Olika canvasstorlek** | Skicka en anpassad `size`-tuple till `create_svg_document`, t.ex. `(400, 400)`. |
| **Flera färger** | Anropa `element.fill(color='…')` för varje form; du kan också använda gradienter via `svgwrite.gradients`. |
| **Transparent bakgrund** | Utelämna eventuell `fill` på rot‑elementet `<svg>`; standard är transparent. |
| **Inbäddning av text** | Använd `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Batch‑generering** | Loopa över en lista med filnamn och anropa `export_logo_as_svg` för varje, återanvänd samma ritlogik. |

**Pro tip:** När du genererar många SVG-filer i en CI-pipeline, sätt `profile='tiny'` för att hålla filstorleken under 5 KB, vilket snabbar upp efterföljande bearbetning.

## Slutsats

Du vet nu hur du **create SVG document**, **set fill color SVG**, och **save SVG file** för att **export logo as SVG** med Python‑biblioteket `svgwrite`. Den kompletta lösningen är kapslad i återanvändbara funktioner, vilket gör det enkelt att integrera i webbtjänster, automatiserade byggskript eller skrivbordsverktyg.

Nästa steg kan du utforska:

* Lägga till **how to generate SVG**-animationer med `<animate>`-element  
* Konvertera SVG till PNG i farten med `cairosvg`  
* Bädda in den genererade SVG:n direkt i HTML‑mallar för dynamisk varumärkesprofilering  

Känn dig fri att experimentera med olika former, färger och storlekar — vektorgrafik ger dig oändlig skalbarhet utan kvalitetsförlust. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Skapa SVG-dokument – Lägg till en cirkel och spara som SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Skapa SVG-dokument i Python – Guide för att konvertera SVG till PNG](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Läs in SVG-fil i Python – Komplett guide för export, inbäddning och konvertering](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}