---
category: general
date: 2026-11-30
description: Konvertera HTML till PDF med Python med ett enkelt skript. Lär dig också
  hur du sparar HTML som PNG och snabbt genererar PDF från HTML.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: sv
lastmod: 2026-11-30
og_description: Konvertera HTML till PDF med Python och spara även HTML som PNG. Följ
  den här steg‑för‑steg‑handledningen för att snabbt generera PDF-filer och bilder
  från HTML.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Konvertera HTML till PDF och spara HTML som PNG – Python‑guide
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
title: Konvertera HTML till PDF och spara HTML som PNG i Python – komplett guide
url: /sv/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Konvertera HTML till PDF och spara HTML som PNG i Python – komplett guide

Om du behöver **konvertera HTML till PDF** i farten, visar den här handledningen ett färdigt Python‑skript som gör exakt det. Dessutom får du se hur du **sparar HTML som PNG** så att du kan generera en bild från samma källfil utan att lämna din kodbas.

Du kommer att gå igenom installation av ett lättviktigt wrapper, konfigurering av den underliggande motorn och skriva några rader kod som hanterar både PDF‑ och PNG‑utmatning. I slutet kan du **generera PDF från HTML** och **generera bild från HTML** med bara ett funktionsanrop.

## Förutsättningar

Innan du börjar, se till att du har:

- Python 3.8 eller nyare installerat
- Grundläggande kunskap om kommandoraden
- En HTML‑fil som du vill konvertera (t.ex. `report.html`)

Inga externa tjänster krävs; allt körs lokalt.

## Steg 1: Installera de nödvändiga biblioteken

Vi använder **pdfkit** för PDF‑utmatning och **imgkit** för PNG‑utmatning. Båda är tunna Python‑wrappers runt `wkhtmltopdf`/`wkhtmltoimage`‑binärerna, som renderar HTML med WebKit‑motorn.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Varför dessa verktyg?**  
> `wkhtmltopdf` och `wkhtmltoimage` ger pixelperfekta resultat eftersom de renderar sidan exakt som en webbläsare skulle. De stödjer också CSS, JavaScript och moderna HTML5‑funktioner, vilket gör dem pålitliga för produktionsarbetsbelastningar.

## Steg 2: Verifiera binärernas placering

Wrappers måste veta var `wkhtmltopdf`‑ och `wkhtmltoimage`‑exekverbara filerna finns. På de flesta system placerar installatörerna dem i `PATH`, men du kan också ange en explicit sökväg.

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

> **Tips:** Om binärerna redan finns i din `PATH` kan du utelämna den explicita sökvägen och bara använda `pdfkit.configuration()` utan argument.

## Steg 3: Skriv en återanvändbar konverteringsfunktion

Nedan är en kompakt funktion som tar emot en HTML‑filväg och producerar både en PDF och en PNG. Den demonstrerar **save HTML as PDF** och **save HTML as PNG** i ett enda anrop.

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

### Förklaring av nyckeldelar

- **Kontroll av filens existens** – förhindrar ett tyst fel när HTML‑sökvägen är fel.
- **`enable-local-file-access`** – krävs när din HTML refererar till lokala CSS‑ eller bildfiler.
- **Separata alternativ‑ordböcker** – ger dig fin‑granulär kontroll över PDF‑ respektive PNG‑generering.
- **Undantagshantering** – visar tydliga felmeddelanden, vilket är viktigt för felsökning i CI‑pipelines.

## Steg 4: Kör konverteringsskriptet

Skapa ett litet driver‑skript (eller kör interaktivt) som pekar på din HTML‑fil och önskade utdataplaceringar.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

När du kör skriptet:

```bash
python convert_html.py
```

bör du se:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Båda filerna kommer att dyka upp i den angivna katalogen, redo för vidare bearbetning (t.ex. e‑postbilagor, arkiveringslagring eller webbserver).

## Steg 5: Verifiera utdata (valfritt)

Du kan snabbt bekräfta resultaten med några Python‑kontroller:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

En icke‑noll storlek indikerar en lyckad konvertering. Öppna PDF‑filen i en valfri läsare och PNG‑filen i en bildredigerare för att säkerställa att layouten matchar den ursprungliga HTML‑filen.

## Edge Cases & Common Pitfalls

| Situation                               | Lösning                                                                                     |
|---------------------------------------- |-------------------------------------------------------------------------------------------- |
| HTML använder relativa URL:er för resurser | Kör skriptet från katalogen som innehåller HTML‑filen, eller ange `base_url` i alternativen. |
| Stora sidor orsakar minnesökningar      | Lägg till `--javascript-delay` eller `--zoom`‑alternativ för att styra renderingen.        |
| Typsnitt saknas på servern               | Installera de nödvändiga typsnittspaketen eller bädda in webbtypsnitt via `<link>` i HTML. |
| Konvertering misslyckas med “exit status 1” | Säkerställ att `enable-local-file-access` är satt; kontrollera också att wkhtml‑binärerna är körbara. |

## Pro tip: Batch‑konvertering

Om du behöver **generera PDF från HTML** för dussintals filer, slå in `convert_html`‑anropet i en loop:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Detta mönster skalar till tusentals dokument med minimala kodändringar.

## Slutsats

Du har nu en pålitlig, plattformsoberoende metod för att **konvertera HTML till PDF** och **spara HTML som PNG** med Python. Den enkla `convert_html`‑funktionen demonstrerar både **save HTML as PDF** och **save HTML as PNG**, medan den omgivande uppsättningen förklarar **generate PDF from HTML** och **generate image from HTML** på ett tydligt, reproducerbart sätt.

Härifrån kan du utforska avancerade ämnen såsom:

- Lägga till sidhuvuden/sidfötter i PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Rendera sidor med JavaScript‑drivna diagram (`pdf_options["javascript-delay"]`)
- Parallellisera batch‑jobb med `concurrent.futures`

Känn dig fri att experimentera med olika alternativ, bädda in egen CSS eller integrera skriptet i en webbtjänst som tar emot HTML‑payloads.

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}