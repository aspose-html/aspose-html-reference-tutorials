---
category: general
date: 2026-11-30
description: Tanulja meg, hogyan hozhat létre SVG-dokumentumot, állíthatja be az SVG
  kitöltőszínét, és mentheti el az SVG-fájlt Pythonban, hogy logót exportáljon SVG-ként.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: hu
lastmod: 2026-11-30
og_description: Készíts SVG dokumentumot Pythonban, állítsd be a kitöltőszínt SVG-ben,
  és mentsd el az SVG fájlt, hogy néhány egyszerű lépésben exportáld a logót SVG formátumban.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: SVG dokumentum létrehozása Pythonban – lépésről lépésre útmutató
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
title: Hogyan készítsünk SVG dokumentumot, és exportáljunk logót Python segítségével
url: /hu/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan hozzunk létre SVG dokumentumot és exportáljunk logót Pythonban

Ha programozott módon **SVG dokumentumot** kell létrehoznod, ez az útmutató pontosan megmutatja, hogyan. Megtanulod, hogyan állítsd be az SVG kitöltőszínét, adj hozzá alapvető alakzatokat, és **SVG fájlt ments** úgy, hogy **logót exportálj SVG‑ként** webes vagy nyomtatási felhasználáshoz.

Vektoros grafikák generálása menet közben megszünteti a kézi tervezőeszközök szükségességét. A tutorial végére egy újrahasználható Python függvényed lesz, amely tiszta SVG logót hoz létre bármilyen méretben, amit kiválasztasz.

## Előfeltételek

* Python 3.8+ telepítve  
* A `svgwrite` könyvtár (`pip install svgwrite`) – egy könnyű SVG generáló könyvtár  
* Alapvető ismeretek a Python függvényekkel és fájlutakkal kapcsolatban  

Nem szükséges további rendszerfüggőségek.

## 1. lépés: SVG dokumentum létrehozása svgwrite‑el

Az első lépés egy `svgwrite.Drawing` objektum példányosítása. Ez az objektum képviseli az egész SVG fájlt, és módszereket biztosít alakzatok, szöveg és egyéb vektor elemek hozzáadásához.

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

*Miért fontos*: A dokumentum inicializálása elkülöníti a rajzolási kontextust, lehetővé téve, hogy ugyanazt a függvényt több logó vagy ikon esetén újrahasználd anélkül, hogy újra definiálnád a sablonkódot.

## 2. lépés: SVG kitöltőszín beállítása és alakzatok hozzáadása

Egy logó általában egyszerű geometriai alakzatokból áll. Az alábbiakban egy kék kört és egy fehér téglalapot rajzolunk, bemutatva az **SVG kitöltőszín beállítását** minden egyes elemhez.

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

*Miért fontos*: A kitöltőszín kifejezett beállítása biztosítja a konzisztens megjelenítést a böngészők és vektor szerkesztők között. A `fill` metódus bármilyen CSS színkarakterláncot elfogad, így pontosan illesztheted a márka színpalettájához.

## 3. lépés: SVG fájl mentése lemezre

Miután elkészítetted a grafikát, **SVG fájlt kell mentened**, hogy azt a böngészők, tervezőeszközök vagy CI folyamatok használhassák.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

A `svgwrite.Drawing.save()` metódus UTF‑8 kódolású `.svg` fájlt ír. Mivel a fájlnév a dokumentum létrehozásakor lett megadva, a kimeneti hely determinisztikus.

## Teljes példa: Logó exportálása SVG‑ként

A részek összerakásával egyetlen hívható rutin jön létre, amely **logót exportál SVG‑ként** egyetlen kódsorral.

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

### Várt kimenet

A szkript futtatása egy `generated_svgs/logo.svg` fájlt hoz létre, amelynek tartalma hasonló a következőhöz:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

A fájl böngészőben történő megnyitása egy kék kört mutat fehér négyzet átfedéssel — pontosan a szkriptelt logót.

![Diagram, amely egy létrehozott SVG dokumentumot logóval mutat](logo-preview.svg){alt="Diagram, amely egy létrehozott SVG dokumentumot logóval mutat"}

## Gyakori variációk és szélhelyzetek

| Helyzet | Hogyan kell módosítani a kódot |
|-----------|-----------------------|
| **Eltérő vászonméret** | Adj meg egy egyedi `size` tuple‑t a `create_svg_document`‑nek, például `(400, 400)`. |
| **Több szín** | Hívd meg az `element.fill(color='…')`‑t minden alakzatra; használhatsz gradienseket is a `svgwrite.gradients`‑on keresztül. |
| **Átlátszó háttér** | Hagyj el minden `fill` attribútumot a gyökér `<svg>` elemen; az alapértelmezett átlátszó. |
| **Szöveg beágyazása** | Használd a `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`-t. |
| **Kötegelt generálás** | Iterálj egy fájlneveket tartalmazó listán, és hívj meg minden egyeshez `export_logo_as_svg`‑t, ugyanazt a rajzolási logikát újrahasználva. |

**Pro tipp:** Sok SVG generálásakor CI pipeline‑ban állítsd be a `profile='tiny'` értéket, hogy a fájlméret 5 KB alatt maradjon, ami felgyorsítja a downstream feldolgozást.

## Következtetés

Most már tudod, hogyan **hozz létre SVG dokumentumot**, **állítsd be az SVG kitöltőszínt**, és **mentsd el az SVG fájlt**, hogy **logót exportálj SVG‑ként** a Python `svgwrite` könyvtárával. A teljes megoldás újrahasználható függvényekben van kapszulázva, ami megkönnyíti integrálását webszolgáltatásokba, automatizált build szkriptekbe vagy asztali segédprogramokba.

A következőket érdemes felfedezni:

* **hogyan generáljunk SVG** animációkat `<animate>` elemekkel  
* Az SVG átalakítása PNG‑re menet közben a `cairosvg` használatával  
* A generált SVG közvetlen beágyazása HTML sablonokba dinamikus márkaépítéshez  

Nyugodtan kísérletezz különböző alakzatokkal, színekkel és méretekkel — a vektoros grafikák végtelen méretezhetőséget biztosítanak minőségromlás nélkül. Jó kódolást!

## Mit érdemes legközelebb megtanulni?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódpéldákat tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}