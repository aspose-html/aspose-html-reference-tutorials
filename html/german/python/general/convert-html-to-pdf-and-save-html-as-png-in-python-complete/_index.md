---
category: general
date: 2026-11-30
description: Konvertiere HTML mit Python und einem einfachen Skript in PDF. Erfahre
  außerdem, wie du HTML als PNG speicherst und schnell ein PDF aus HTML erzeugst.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: de
lastmod: 2026-11-30
og_description: Konvertiere HTML mit Python in PDF und speichere HTML auch als PNG.
  Folge diesem Schritt‑für‑Schritt‑Tutorial, um schnell PDFs und Bilder aus HTML zu
  erzeugen.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: HTML in PDF konvertieren und HTML als PNG speichern – Python‑Guide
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
title: HTML in PDF konvertieren und HTML in Python als PNG speichern – vollständige
  Anleitung
url: /de/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# HTML in PDF konvertieren und HTML als PNG in Python speichern – vollständige Anleitung

Wenn Sie **HTML in PDF** on‑the‑fly konvertieren müssen, zeigt Ihnen dieses Tutorial ein sofort einsatzbereites Python‑Skript, das genau das erledigt. Zusätzlich erfahren Sie, wie Sie **HTML als PNG speichern** können, um aus derselben Quelldatei ein Bild zu erzeugen, ohne Ihren Code zu verlassen.

Sie gehen Schritt für Schritt durch die Installation eines leichten Wrappers, die Konfiguration der zugrunde liegenden Engine und das Schreiben weniger Codezeilen, die sowohl PDF‑ als auch PNG‑Ausgabe handhaben. Am Ende können Sie **PDF aus HTML generieren** und **Bild aus HTML generieren** mit nur einem Funktionsaufruf.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

- Python 3.8 oder neuer installiert
- Grundlegende Erfahrung mit der Kommandozeile
- Eine HTML‑Datei, die Sie konvertieren möchten (z. B. `report.html`)

Es werden keine externen Dienste benötigt; alles läuft lokal.

## Schritt 1: Installieren der benötigten Bibliotheken

Wir verwenden **pdfkit** für die PDF‑Ausgabe und **imgkit** für die PNG‑Ausgabe. Beide sind schlanke Python‑Wrapper um die Binaries `wkhtmltopdf`/`wkhtmltoimage`, die HTML mit der WebKit‑Engine rendern.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Warum diese Werkzeuge?**  
> `wkhtmltopdf` und `wkhtmltoimage` liefern pixel‑perfekte Ergebnisse, weil sie die Seite exakt so rendern, wie ein Browser es tun würde. Sie unterstützen zudem CSS, JavaScript und moderne HTML5‑Features und sind damit zuverlässig für produktive Workloads.

## Schritt 2: Überprüfen der Binary‑Standorte

Die Wrapper müssen wissen, wo sich die Executables `wkhtmltopdf` und `wkhtmltoimage` befinden. Auf den meisten Systemen legen die Installer sie in den `PATH`, Sie können aber auch einen expliziten Pfad angeben.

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

> **Tipp:** Wenn die Binaries bereits in Ihrem `PATH` liegen, können Sie den expliziten Pfad weglassen und einfach `pdfkit.configuration()` ohne Argumente verwenden.

## Schritt 3: Schreiben einer wiederverwendbaren Konvertierungsfunktion

Unten finden Sie eine kompakte Funktion, die einen HTML‑Dateipfad entgegennimmt und sowohl ein PDF als auch ein PNG erzeugt. Sie demonstriert **HTML als PDF speichern** und **HTML als PNG speichern** in einem einzigen Aufruf.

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

### Erklärung der wichtigsten Teile

- **Dateiexistenz‑Check** – verhindert ein stilles Scheitern, wenn der HTML‑Pfad falsch ist.
- **`enable-local-file-access`** – erforderlich, wenn Ihr HTML lokale CSS‑ oder Bilddateien referenziert.
- **Separate Options‑Dictionaries** – geben Ihnen feinkörnige Kontrolle über PDF‑ bzw. PNG‑Erzeugung.
- **Exception‑Handling** – liefert klare Fehlermeldungen, was für das Debuggen in CI‑Pipelines essenziell ist.

## Schritt 4: Ausführen des Konvertierungsskripts

Erstellen Sie ein kleines Driver‑Skript (oder führen Sie interaktiv aus), das auf Ihre HTML‑Datei und die gewünschten Ausgabepfade zeigt.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Wenn Sie das Skript ausführen:

```bash
python convert_html.py
```

sollten Sie Folgendes sehen:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Beide Dateien erscheinen im angegebenen Verzeichnis, bereit für nachgelagerte Verarbeitung (z. B. E‑Mail‑Anhänge, Archivierung oder Web‑Bereitstellung).

## Schritt 5: Ausgabe überprüfen (optional)

Sie können die Ergebnisse schnell mit ein paar Python‑Checks bestätigen:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Eine Größe ungleich Null weist auf eine erfolgreiche Konvertierung hin. Öffnen Sie das PDF in einem beliebigen Viewer und das PNG in einem Bildeditor, um sicherzustellen, dass das Layout dem ursprünglichen HTML entspricht.

## Randfälle & häufige Stolperfallen

| Situation                               | Lösung                                                                                     |
|---------------------------------------- |--------------------------------------------------------------------------------------------|
| HTML verwendet relative URLs für Assets | Führen Sie das Skript aus dem Verzeichnis aus, das die HTML‑Datei enthält, oder setzen Sie `base_url` in den Optionen. |
| Große Seiten verursachen Speicher‑Spikes | Fügen Sie `--javascript-delay` oder `--zoom` Optionen hinzu, um das Rendering zu steuern. |
| Schriftarten fehlen auf dem Server      | Installieren Sie die benötigten Schriftpakete oder betten Sie Web‑Fonts via `<link>` im HTML ein. |
| Konvertierung schlägt mit “exit status 1” fehl | Stellen Sie sicher, dass `enable-local-file-access` gesetzt ist; prüfen Sie zudem, ob die wkhtml‑Binaries ausführbar sind. |

## Pro‑Tipp: Batch‑Konvertierung

Wenn Sie **PDF aus HTML** für Dutzende von Dateien erzeugen müssen, wickeln Sie den Aufruf von `convert_html` in eine Schleife:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Dieses Muster skaliert auf Tausende von Dokumenten mit minimalen Code‑Änderungen.

## Fazit

Sie verfügen nun über eine zuverlässige, plattformübergreifende Methode, **HTML in PDF** zu konvertieren und **HTML als PNG** zu speichern – alles mit Python. Die einzelne `convert_html`‑Funktion demonstriert sowohl **HTML als PDF speichern** als auch **HTML als PNG speichern**, während die begleitende Einrichtung **PDF aus HTML generieren** und **Bild aus HTML generieren** klar und reproduzierbar erklärt.

Ab hier können Sie weiterführende Themen erkunden, z. B.:

- Hinzufügen von Headern/Fußzeilen zum PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Rendern von Seiten mit JavaScript‑basierten Charts (`pdf_options["javascript-delay"]`)
- Parallelisieren von Batch‑Jobs mit `concurrent.futures`

Experimentieren Sie gern mit verschiedenen Optionen, betten Sie eigenes CSS ein oder integrieren Sie das Skript in einen Web‑Service, der HTML‑Payloads entgegennimmt.

## Was sollten Sie als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}