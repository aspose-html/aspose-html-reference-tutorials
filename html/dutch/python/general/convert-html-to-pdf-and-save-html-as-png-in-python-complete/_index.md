---
category: general
date: 2026-11-30
description: Converteer HTML naar PDF met Python via een eenvoudig script. Leer ook
  hoe je HTML opslaat als PNG en snel een PDF genereert vanuit HTML.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: nl
lastmod: 2026-11-30
og_description: Converteer HTML naar PDF met Python en sla HTML ook op als PNG. Volg
  deze stapsgewijze tutorial om snel PDF‑bestanden en afbeeldingen van HTML te genereren.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: HTML naar PDF converteren en HTML opslaan als PNG – Python‑gids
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
title: HTML naar PDF converteren en HTML opslaan als PNG in Python – volledige gids
url: /nl/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# HTML naar PDF converteren en HTML opslaan als PNG in Python – volledige gids

Als je **HTML naar PDF** on-the-fly moet converteren, laat deze tutorial je een kant-en-klare Python‑script zien die precies dat doet. Daarnaast zie je hoe je **HTML als PNG kunt opslaan** zodat je een afbeelding kunt genereren vanuit hetzelfde bronbestand zonder je codebase te verlaten.

Je doorloopt het installeren van een lichtgewicht wrapper, het configureren van de onderliggende engine en het schrijven van een paar regels code die zowel PDF‑ als PNG‑output afhandelen. Aan het einde kun je **PDF genereren vanuit HTML** en **afbeelding genereren vanuit HTML** met slechts één functie‑aanroep.

## Vereisten

- Python 3.8 of nieuwer geïnstalleerd
- Basiskennis van de commandoregel
- Een HTML‑bestand dat je wilt converteren (bijv. `report.html`)

Er zijn geen externe services vereist; alles draait lokaal.

## Stap 1: Installeer de vereiste bibliotheken

We gebruiken **pdfkit** voor PDF‑output en **imgkit** voor PNG‑output. Beide zijn dunne Python‑wrappers rond de `wkhtmltopdf`/`wkhtmltoimage` binaries, die HTML renderen met de WebKit‑engine.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Waarom deze tools?**  
> `wkhtmltopdf` en `wkhtmltoimage` leveren pixel‑perfecte resultaten omdat ze de pagina exact renderen zoals een browser dat zou doen. Ze ondersteunen ook CSS, JavaScript en moderne HTML5‑functies, waardoor ze betrouwbaar zijn voor productie‑workloads.

## Stap 2: Verifieer de locaties van de binaries

De wrappers moeten weten waar de `wkhtmltopdf`‑ en `wkhtmltoimage`‑executables zich bevinden. Op de meeste systemen plaatsen de installers ze in de `PATH`, maar je kunt ook een expliciet pad opgeven.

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

> **Tip:** Als de binaries al in je `PATH` staan, kun je het expliciete pad weglaten en simpelweg `pdfkit.configuration()` zonder argumenten gebruiken.

## Stap 3: Schrijf een herbruikbare conversiefunctie

Hieronder staat een compacte functie die een HTML‑bestandspad accepteert en zowel een PDF als een PNG produceert. Het demonstreert **HTML opslaan als PDF** en **HTML opslaan als PNG** in één enkele aanroep.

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

### Uitleg van belangrijke onderdelen

- **Bestands‑existentiecontrole** – voorkomt een stille fout wanneer het HTML‑pad onjuist is.
- **`enable-local-file-access`** – vereist wanneer je HTML verwijst naar lokale CSS of afbeeldingen.
- **Aparte optiedictionaries** – geven je fijnmazige controle over PDF‑ versus PNG‑generatie.
- **Exception handling** – toont duidelijke foutmeldingen, wat essentieel is voor debugging in CI‑pipelines.

## Stap 4: Voer het conversiescript uit

Maak een klein driver‑script (of voer interactief uit) dat naar je HTML‑bestand en gewenste output‑locaties wijst.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Wanneer je het script uitvoert:

```bash
python convert_html.py
```

zou je moeten zien:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Beide bestanden verschijnen in de opgegeven map, klaar voor verdere verwerking (bijv. e‑mailbijlagen, archiefopslag of webservering).

## Stap 5: Verifieer de output (optioneel)

Je kunt de resultaten snel bevestigen met een paar Python‑controles:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Een grootte groter dan nul duidt op een geslaagde conversie. Open de PDF in een willekeurige viewer en de PNG in een afbeeldingseditor om te controleren of de lay-out overeenkomt met de originele HTML.

## Randgevallen & Veelvoorkomende valkuilen

| Situatie                               | Oplossing                                                                                     |
|----------------------------------------|----------------------------------------------------------------------------------------------|
| HTML gebruikt relatieve URL's voor assets | Voer het script uit vanuit de map die het HTML‑bestand bevat, of stel `base_url` in de opties in.   |
| Grote pagina's veroorzaken geheugenpieken | Voeg `--javascript-delay` of `--zoom` opties toe om het renderen te beheersen.                          |
| Lettertypen ontbreken op de server      | Installeer de benodigde lettertype‑pakketten of embed webfonts via `<link>` in de HTML.            |
| Conversie mislukt met “exit status 1”   | Zorg ervoor dat `enable-local-file-access` is ingesteld; controleer ook of de wkhtml‑binaries uitvoerbaar zijn. |

## Pro‑tip: Batch‑conversie

Als je **PDF moet genereren vanuit HTML** voor tientallen bestanden, wikkel dan de `convert_html`‑aanroep in een lus:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Dit patroon schaalt naar duizenden documenten met minimale code‑aanpassingen.

## Conclusie

Je hebt nu een betrouwbare, cross‑platform methode om **HTML naar PDF** te **converteren** en **HTML als PNG** op te slaan met Python. De enkele `convert_html`‑functie demonstreert zowel **HTML opslaan als PDF** als **HTML opslaan als PNG**, terwijl de omliggende configuratie **PDF genereren vanuit HTML** en **afbeelding genereren vanuit HTML** duidelijk en reproduceerbaar uitlegt.

Vanuit hier kun je geavanceerde onderwerpen verkennen, zoals:

- Headers/footers toevoegen aan de PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Pagina's renderen met JavaScript‑gedreven grafieken (`pdf_options["javascript-delay"]`)
- Batch‑taken paralleliseren met `concurrent.futures`

Voel je vrij om te experimenteren met verschillende opties, aangepaste CSS in te sluiten, of het script te integreren in een webservice die HTML‑payloads accepteert.

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [HTML naar PDF converteren in Python – Complete stap‑voor‑stap gids](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Hoe HTML opslaan als PDF in Python met Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Hoe HTML converteren naar PDF in Python met Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}