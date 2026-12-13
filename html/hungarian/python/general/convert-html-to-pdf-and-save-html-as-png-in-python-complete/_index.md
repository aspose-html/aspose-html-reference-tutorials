---
category: general
date: 2026-11-30
description: HTML konvertálása PDF-be Python segítségével egy egyszerű szkript használatával.
  Tanulja meg, hogyan menthet HTML-t PNG formátumban, és hogyan generálhat gyorsan
  PDF-et HTML-ből.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: hu
lastmod: 2026-11-30
og_description: Konvertálja a HTML-t PDF-re Python segítségével, és mentse a HTML-t
  PNG-ként is. Kövesse ezt a lépésről‑lépésre útmutatót, hogy gyorsan PDF‑fájlokat
  és képeket generáljon a HTML-ből.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: HTML konvertálása PDF-re és HTML mentése PNG-ként – Python útmutató
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Convert HTML to PDF using Python with a simple script. Also learn how
    to save HTML as PNG and generate PDF from HTML quickly.
  headline: Convert HTML to PDF and save HTML as PNG in Python – complete guide
  type: TechArticle
tags:
- html conversion
- pdf generation
- image generation
title: HTML konvertálása PDF-be és HTML mentése PNG-ként Pythonban – teljes útmutató
url: /hu/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# HTML konvertálása PDF-re és HTML mentése PNG-ként Pythonban – teljes útmutató

Ha szükséged van arra, hogy **HTML-t PDF-re** konvertálj menet közben, ez a tutorial egy kész‑a‑futtatásra Python szkriptet mutat, amely pontosan ezt teszi. Emellett megmutatjuk, hogyan **mentheted az HTML-t PNG-ként**, így ugyanabból a forrásfájlból képet generálhatsz anélkül, hogy elhagynád a kódbázist.

Át fogod tekinteni egy könnyűsúlyú wrapper telepítését, az alaprendszer konfigurálását, és néhány kódsort, amelyek mind a PDF, mind a PNG kimenetet kezelik. A végére képes leszel **PDF-et generálni HTML‑ből** és **képet generálni HTML‑ből** egyetlen függvényhívással.

## Prerequisites

Mielőtt elkezdenéd, győződj meg róla, hogy:

- Python 3.8 vagy újabb telepítve van
- Alapvető ismeretekkel rendelkezel a parancssorról
- Van egy HTML fájlod, amelyet konvertálni szeretnél (pl. `report.html`)

Külső szolgáltatások nem szükségesek; minden helyben fut.

## Step 1: Install the required libraries

A PDF kimenethez a **pdfkit**‑et, a PNG kimenethez pedig az **imgkit**‑et fogjuk használni. Mindkettő egy vékony Python wrapper a `wkhtmltopdf`/`wkhtmltoimage` binárisok körül, amelyek a WebKit motorral renderelik a HTML‑t.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Why these tools?**  
> `wkhtmltopdf` és `wkhtmltoimage` pixel‑tökéletes eredményeket adnak, mivel a lapot pontosan úgy renderelik, ahogy egy böngésző tenné. Emellett támogatják a CSS‑t, a JavaScriptet és a modern HTML5 funkciókat, így megbízhatóak a termelési környezetben.

## Step 2: Verify the binary locations

A wrappernek tudnia kell, hogy hol találhatók a `wkhtmltopdf` és `wkhtmltoimage` végrehajtható fájlok. A legtöbb rendszeren a telepítők a `PATH`‑ba helyezik őket, de megadhatsz egy explicit útvonalat is.

```python
import pdfkit
import imgkit
import os

# Detect the platform‑specific binary locations
if os.name == "nt":  # Windows
    WKHTMLTOPDF_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe"
    WKHTMLTOIMAGE_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltoimage.exe"
else:  # macOS / Linux
    WKHTMLTOPDF_PATH = "/usr/local/bin/wkhtmltopdf"
    WKHTMLTOIMAGE_PATH = "/usr/local/bin/wkhtmltoimage"

# Create configuration objects for pdfkit and imgkit
pdf_config = pdfkit.configuration(wkhtmltopdf=WKHTMLTOPDF_PATH)
img_config = imgkit.config(wkhtmltoimage=WKHTMLTOIMAGE_PATH)
```

> **Tip:** Ha a binárisok már a `PATH`‑ban vannak, kihagyhatod az explicit útvonalat, és egyszerűen használhatod a `pdfkit.configuration()`‑t argumentumok nélkül.

## Step 3: Write a reusable conversion function

Az alábbi kompakt függvény egy HTML fájl útvonalat fogad, és mind PDF‑et, mind PNG‑t előállít. Bemutatja a **save HTML as PDF** és a **save HTML as PNG** műveleteket egyetlen hívásban.

```python
def convert_html(input_html: str, output_pdf: str, output_png: str) -> None:
    """
    Convert an HTML document to PDF and PNG.

    Args:
        input_html: Path to the source HTML file.
        output_pdf: Desired path for the generated PDF.
        output_png: Desired path for the generated PNG image.

    Raises:
        FileNotFoundError: If ``input_html`` does not exist.
        RuntimeError: If the conversion tools return a non‑zero exit code.
    """
    if not os.path.isfile(input_html):
        raise FileNotFoundError(f"HTML source not found: {input_html}")

    # 1️⃣ Save HTML as PDF
    pdf_options = {
        "enable-local-file-access": None,  # allow loading local CSS/JS
        "quiet": ""                         # suppress console output
    }
    try:
        pdfkit.from_file(input_html, output_pdf, options=pdf_options, configuration=pdf_config)
        print(f"✅ PDF saved to {output_pdf}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PDF: {e}")

    # 2️⃣ Save HTML as PNG
    png_options = {
        "format": "png",
        "quality": "100",
        "enable-local-file-access": None,
        "quiet": ""
    }
    try:
        imgkit.from_file(input_html, output_png, options=png_options, config=img_config)
        print(f"✅ PNG saved to {output_png}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PNG: {e}")
```

### Explanation of key parts

- **File existence check** – megakadályozza a csendes hibát, ha a HTML útvonal hibás.
- **`enable-local-file-access`** – szükséges, ha a HTML helyi CSS‑t vagy képeket hivatkozik.
- **Separate option dictionaries** – finomhangolt vezérlést biztosít a PDF és a PNG generálásához.
- **Exception handling** – egyértelmű hibaüzeneteket ad, ami elengedhetetlen a CI pipeline‑ok hibakereséséhez.

## Step 4: Run the conversion script

Hozz létre egy kis driver szkriptet (vagy futtasd interaktívan), amely a HTML fájlodra és a kívánt kimeneti helyekre mutat.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Amikor futtatod a szkriptet:

```bash
python convert_html.py
```

a következőt kell látnod:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Mindkét fájl megjelenik a megadott könyvtárban, készen áll a további feldolgozásra (pl. e‑mail mellékletek, archiválás vagy webes kiszolgálás).

## Step 5: Verify the output (optional)

Gyorsan ellenőrizheted az eredményt néhány Python ellenőrzéssel:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

A nem nulla méret sikeres konverziót jelez. Nyisd meg a PDF‑et bármely nézővel, a PNG‑t pedig egy képszerkesztővel, hogy megbizonyosodj róla, a layout megegyezik az eredeti HTML‑lel.

## Edge Cases & Common Pitfalls

| Situation                               | Solution                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| HTML uses relative URLs for assets      | Futtasd a szkriptet a HTML‑t tartalmazó könyvtárból, vagy állítsd be a `base_url`‑t a beállításokban.   |
| Large pages cause memory spikes         | Adj hozzá `--javascript-delay` vagy `--zoom` opciókat a renderelés szabályozásához.                          |
| Fonts missing on the server             | Telepítsd a szükséges betűcsalád csomagokat, vagy ágyazz be web‑fontokat `<link>`‑en keresztül az HTML‑ben.            |
| Conversion fails with “exit status 1”   | Győződj meg róla, hogy az `enable-local-file-access` be van állítva; ellenőrizd továbbá, hogy a wkhtml binárisok végrehajthatóak. |

## Pro tip: Batch conversion

Ha **PDF-et generálsz HTML‑ből** tucatnyi fájlhoz, csomagold a `convert_html` hívást egy ciklusba:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Ez a minta több ezer dokumentumra is skálázható minimális kómmódosítással.

## Conclusion

Most már van egy megbízható, platform‑független módszered a **HTML PDF‑re konvertálására** és a **HTML PNG‑ként mentésére** Python segítségével. Az egyetlen `convert_html` függvény bemutatja mind a **save HTML as PDF**, mind a **save HTML as PNG** műveleteket, míg a környező beállítások elmagyarázzák a **generate PDF from HTML** és a **generate image from HTML** folyamatot egyértelmű, reprodukálható módon.

Innen tovább felfedezheted a haladó témákat, például:

- Fejlécek/láblécek hozzáadása a PDF‑hez (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- JavaScript‑alapú diagramok renderelése (`pdf_options["javascript-delay"]`)
- Közös munkafolyamatok párhuzamosítása a `concurrent.futures`‑szal

Nyugodtan kísérletezz különböző opciókkal, ágyazz be egyedi CSS‑t, vagy integráld a szkriptet egy webszolgáltatásba, amely HTML terhelést fogad.


## What Should You Learn Next?


Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás tartalmaz teljes, működő kódrészleteket lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}