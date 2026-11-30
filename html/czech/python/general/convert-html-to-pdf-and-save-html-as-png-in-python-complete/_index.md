---
category: general
date: 2026-11-30
description: Převést HTML na PDF pomocí Pythonu s jednoduchým skriptem. Také se naučte,
  jak uložit HTML jako PNG a rychle generovat PDF z HTML.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: cs
lastmod: 2026-11-30
og_description: Převádějte HTML do PDF pomocí Pythonu a také uložte HTML jako PNG.
  Postupujte podle tohoto krok‑za‑krokem tutoriálu a rychle generujte PDF a obrázky
  z HTML.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Převod HTML na PDF a uložení HTML jako PNG – průvodce Pythonem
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
title: Převod HTML na PDF a uložení HTML jako PNG v Pythonu – kompletní průvodce
url: /cs/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Převod HTML na PDF a uložení HTML jako PNG v Pythonu – kompletní průvodce

Pokud potřebujete **převádět HTML na PDF** za běhu, tento tutoriál vám představí připravený Python skript, který to přesně dělá. Navíc uvidíte, jak **uložit HTML jako PNG**, abyste mohli ze stejného zdrojového souboru vygenerovat obrázek, aniž byste opustili svůj kód.

Projdete si instalaci lehkého wrapperu, nastavení podkladového enginu a napsání několika řádků kódu, které zvládnou výstup jak do PDF, tak do PNG. Na konci budete schopni **generovat PDF z HTML** a **generovat obrázek z HTML** jediným voláním funkce.

## Požadavky

Než začnete, ujistěte se, že máte:

- Python 3.8 nebo novější
- Základní orientaci v příkazové řádce
- HTML soubor, který chcete převést (např. `report.html`)

Žádné externí služby nejsou potřeba; vše běží lokálně.

## Krok 1: Instalace potřebných knihoven

Použijeme **pdfkit** pro výstup PDF a **imgkit** pro výstup PNG. Obě jsou tenké Python wrappery kolem binárek `wkhtmltopdf`/`wkhtmltoimage`, které renderují HTML pomocí WebKit enginu.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Proč právě tyto nástroje?**  
> `wkhtmltopdf` a `wkhtmltoimage` poskytují pixel‑dokonalé výsledky, protože stránku vykreslí přesně tak, jak by to udělal prohlížeč. Podporují také CSS, JavaScript a moderní HTML5 funkce, což je činí spolehlivými pro produkční nasazení.

## Krok 2: Ověření umístění binárek

Wrappery potřebují vědět, kde se nacházejí spustitelné soubory `wkhtmltopdf` a `wkhtmltoimage`. Ve většině systémů je instalátory umístí na `PATH`, ale můžete také zadat explicitní cestu.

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

> **Tip:** Pokud jsou binárky již ve vašem `PATH`, můžete vynechat explicitní cestu a jednoduše použít `pdfkit.configuration()` bez argumentů.

## Krok 3: Napsání znovupoužitelné konverzní funkce

Níže je kompaktní funkce, která přijímá cestu k HTML souboru a vytváří jak PDF, tak PNG. Ukazuje **uložení HTML jako PDF** a **uložení HTML jako PNG** v jednom volání.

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

### Vysvětlení klíčových částí

- **Kontrola existence souboru** – zabraňuje tichému selhání, když je špatná cesta k HTML.
- **`enable-local-file-access`** – nutné, pokud vaše HTML odkazuje na lokální CSS nebo obrázky.
- **Samostatné slovníky možností** – poskytují jemno‑granulární kontrolu nad generováním PDF vs. PNG.
- **Zpracování výjimek** – zobrazí srozumitelné chybové zprávy, což je zásadní pro ladění v CI pipelinech.

## Krok 4: Spuštění konverzního skriptu

Vytvořte malý řídící skript (nebo jej spusťte interaktivně), který ukáže na váš HTML soubor a požadovaná výstupní místa.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Po spuštění skriptu:

```bash
python convert_html.py
```

byste měli vidět:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Oba soubory se objeví ve zvoleném adresáři, připravené pro další zpracování (např. e‑mailové přílohy, archivaci nebo webové servírování).

## Krok 5: Ověření výstupu (volitelné)

Výsledek můžete rychle potvrdit několika Python kontrolami:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Nenulová velikost souboru značí úspěšnou konverzi. Otevřete PDF v libovolném prohlížeči a PNG v editoru obrázků, abyste se ujistili, že rozložení odpovídá původnímu HTML.

## Okrajové případy a časté úskalí

| Situace                                   | Řešení                                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------|
| HTML používá relativní URL pro assety     | Spusťte skript z adresáře obsahujícího HTML, nebo nastavte `base_url` v možnostech.      |
| Velké stránky způsobují špičky paměti     | Přidejte volby `--javascript-delay` nebo `--zoom` pro řízení renderování.                |
| Chybějící fonty na serveru                | Nainstalujte potřebné balíčky fontů nebo vložte webové fonty pomocí `<link>` v HTML.    |
| Konverze selže s chybou „exit status 1“   | Ujistěte se, že je nastaveno `enable-local-file-access`; také zkontrolujte, že wkhtml binárky jsou spustitelné. |

## Pro tip: Hromadná konverze

Pokud potřebujete **generovat PDF z HTML** pro desítky souborů, zabalte volání `convert_html` do smyčky:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Tento vzor škáluje na tisíce dokumentů s minimálními úpravami kódu.

## Závěr

Nyní máte spolehlivou, multiplatformní metodu pro **převod HTML na PDF** a **uložení HTML jako PNG** pomocí Pythonu. Jediná funkce `convert_html` demonstruje jak **uložení HTML jako PDF**, tak **uložení HTML jako PNG**, zatímco okolní nastavení vysvětluje **generování PDF z HTML** a **generování obrázku z HTML** jasným a reprodukovatelným způsobem.

Odtud můžete zkoumat pokročilá témata, jako jsou:

- Přidání hlaviček/patiček do PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Renderování stránek s JavaScript‑generovanými grafy (`pdf_options["javascript-delay"]`)
- Paralelizace hromadných úloh pomocí `concurrent.futures`

Neváhejte experimentovat s různými možnostmi, vložit vlastní CSS nebo integrovat skript do webové služby, která přijímá HTML payloady.

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}