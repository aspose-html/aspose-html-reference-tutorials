---
category: general
date: 2026-11-30
description: Leer hoe je een SVG‑document maakt, de vulkleur van SVG instelt en een
  SVG‑bestand opslaat in Python om een logo als SVG te exporteren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: nl
lastmod: 2026-11-30
og_description: Maak een SVG‑document met Python, stel de vulkleur van de SVG in en
  sla het SVG‑bestand op om het logo als SVG te exporteren in een paar eenvoudige
  stappen.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: SVG-document maken in Python – stapsgewijze handleiding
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
title: Hoe maak je een SVG‑document en exporteer je een logo met Python
url: /nl/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe maak je een SVG-document en exporteer je een logo met Python

Als je een **SVG-document** programmatisch moet **maken**, laat deze gids je precies zien hoe. Je zult zien hoe je de **fill color SVG** instelt, basisvormen toevoegt, en **SVG-bestand opslaat** zodat je **logo als SVG kunt exporteren** voor web- of printgebruik.

Het genereren van vectorafbeeldingen on-the-fly elimineert de noodzaak van handmatige ontwerptools. Aan het einde van deze tutorial heb je een herbruikbare Python-functie die een schoon SVG-logo produceert in elke gewenste grootte.

## Vereisten

* Python 3.8+ geïnstalleerd  
* De `svgwrite`-bibliotheek (`pip install svgwrite`) – een lichte SVG-generatiebibliotheek  
* Basiskennis van Python-functies en bestandspaden  

Er zijn geen extra systeemafhankelijkheden vereist.

## Stap 1: Maak een SVG-document met svgwrite

De eerste stap is het instantieren van een `svgwrite.Drawing`-object. Dit object vertegenwoordigt het volledige SVG‑bestand en biedt methoden om vormen, tekst en andere vector‑elementen toe te voegen.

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

*Waarom dit belangrijk is*: Het initialiseren van het document isoleert de tekencontext, waardoor je dezelfde functie kunt hergebruiken voor meerdere logo's of iconen zonder de boilerplate‑code opnieuw te definiëren.

## Stap 2: Stel de fill‑kleur van SVG in en voeg vormen toe

Een logo bestaat meestal uit eenvoudige geometrische vormen. Hieronder tekenen we een blauwe cirkel en een wit rechthoek, waarmee we **set fill color SVG** voor elk element demonstreren.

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

*Waarom dit belangrijk is*: Het expliciet instellen van de vulkleur zorgt voor consistente weergave in browsers en vector‑editors. De `fill`‑methode accepteert elke CSS‑kleurstring, zodat je merkpaletten nauwkeurig kunt nabootsen.

## Stap 3: Sla SVG‑bestand op schijf

Na het bouwen van de afbeelding moet je **SVG‑bestand opslaan** zodat het kan worden gebruikt door browsers, ontwerptools of CI‑pipelines.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

De `svgwrite.Drawing.save()`‑methode schrijft een UTF‑8‑gecodeerd `.svg`‑bestand. Omdat de bestandsnaam werd opgegeven bij het aanmaken van het document, is de uitvoerlocatie deterministisch.

## Volledig voorbeeld: Export logo als SVG

Door de onderdelen samen te voegen krijg je een enkele aanroepbare routine die **logo als SVG exporteert** met slechts één regel code.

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

### Verwachte output

Het uitvoeren van het script genereert een bestand `generated_svgs/logo.svg` met inhoud die lijkt op:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Het openen van het bestand in een browser toont een blauwe cirkel met een witte vierkant overlay—precies het logo dat we hebben gescript.

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="Diagram dat een gemaakt SVG-document met een logo toont"}

## Veelvoorkomende variaties en randgevallen

| Situatie | Hoe de code aan te passen |
|-----------|---------------------------|
| **Verschillende canvasgrootte** | Geef een aangepaste `size`‑tuple door aan `create_svg_document`, bijv. `(400, 400)`. |
| **Meerdere kleuren** | Roep `element.fill(color='…')` aan voor elke vorm; je kunt ook verlopen gebruiken via `svgwrite.gradients`. |
| **Transparante achtergrond** | Laat elke `fill` op het root `<svg>`‑element weg; de standaard is transparant. |
| **Tekst insluiten** | Gebruik `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Batchgeneratie** | Loop over een lijst met bestandsnamen en roep `export_logo_as_svg` aan voor elk, waarbij je dezelfde tekenlogica hergebruikt. |

**Pro tip:** Wanneer je veel SVG's genereert in een CI‑pipeline, stel `profile='tiny'` in om de bestandsgrootte onder de 5 KB te houden, wat de downstream‑verwerking versnelt.

## Conclusie

Je weet nu hoe je een **SVG-document maakt**, **fill color SVG instelt**, en **SVG‑bestand opslaat** om **logo als SVG te exporteren** met de `svgwrite`‑bibliotheek van Python. De volledige oplossing is verpakt in herbruikbare functies, waardoor het eenvoudig te integreren is in webservices, geautomatiseerde build‑scripts of desktop‑hulpmiddelen.

Vervolgens kun je verkennen:

* Het toevoegen van **hoe SVG‑animaties te genereren** met `<animate>`‑elementen  
* Het on‑the‑fly converteren van SVG naar PNG met `cairosvg`  
* Het direct insluiten van de gegenereerde SVG in HTML‑templates voor dynamische branding  

Voel je vrij om te experimenteren met verschillende vormen, kleuren en groottes—vectorafbeeldingen bieden oneindige schaalbaarheid zonder kwaliteitsverlies. Veel plezier met coderen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Maak SVG-document – Voeg een cirkel toe en sla op als SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Maak SVG-document in Python – Gids voor het converteren van SVG naar PNG](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Laad SVG-bestand Python – Complete gids voor export, insluiten & converteren](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}