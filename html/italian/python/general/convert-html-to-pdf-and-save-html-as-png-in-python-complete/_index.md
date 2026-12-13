---
category: general
date: 2026-11-30
description: Converti HTML in PDF usando Python con uno script semplice. Scopri anche
  come salvare HTML come PNG e generare PDF da HTML rapidamente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: it
lastmod: 2026-11-30
og_description: Converti HTML in PDF usando Python e salva anche l'HTML come PNG.
  Segui questo tutorial passo‑passo per generare PDF e immagini dall'HTML rapidamente.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Converti HTML in PDF e salva HTML come PNG – Guida Python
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
title: Converti HTML in PDF e salva HTML come PNG in Python – guida completa
url: /it/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertire HTML in PDF e salvare HTML come PNG in Python – guida completa

Se hai bisogno di **convertire HTML in PDF** al volo, questo tutorial ti mostra uno script Python pronto all'uso che fa esattamente questo. Inoltre, vedrai come **salvare HTML come PNG** così potrai generare un'immagine dallo stesso file sorgente senza uscire dal tuo codice.

Percorrerai l'installazione di un wrapper leggero, la configurazione del motore sottostante e la scrittura di poche righe di codice che gestiscono sia l'output PDF sia quello PNG. Alla fine sarai in grado di **generare PDF da HTML** e **generare immagine da HTML** con una sola chiamata di funzione.

## Prerequisiti

Prima di iniziare, assicurati di avere:

- Python 3.8 o versioni successive installato
- Familiarità di base con la riga di comando
- Un file HTML che desideri convertire (ad es., `report.html`)

Non sono richiesti servizi esterni; tutto viene eseguito localmente.

## Passo 1: Installa le librerie richieste

Useremo **pdfkit** per l'output PDF e **imgkit** per l'output PNG. Entrambi sono sottili wrapper Python attorno ai binari `wkhtmltopdf`/`wkhtmltoimage`, che renderizzano HTML usando il motore WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Perché questi strumenti?**  
> `wkhtmltopdf` e `wkhtmltoimage` producono risultati pixel‑perfect perché renderizzano la pagina esattamente come farebbe un browser. Supportano anche CSS, JavaScript e le moderne funzionalità HTML5, rendendoli affidabili per carichi di lavoro di produzione.

## Passo 2: Verifica la posizione dei binari

I wrapper devono sapere dove si trovano gli eseguibili `wkhtmltopdf` e `wkhtmltoimage`. Nella maggior parte dei sistemi gli installer li collocano nel `PATH`, ma è possibile specificare un percorso esplicito.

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

> **Suggerimento:** Se i binari sono già nel tuo `PATH`, puoi omettere il percorso esplicito e usare semplicemente `pdfkit.configuration()` senza argomenti.

## Passo 3: Scrivi una funzione di conversione riutilizzabile

Di seguito trovi una funzione compatta che accetta il percorso di un file HTML e produce sia un PDF sia un PNG. Dimostra **salvare HTML come PDF** e **salvare HTML come PNG** in una singola chiamata.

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

### Spiegazione delle parti chiave

- **Controllo dell'esistenza del file** – previene un fallimento silenzioso quando il percorso HTML è errato.  
- **`enable-local-file-access`** – necessario quando il tuo HTML fa riferimento a CSS o immagini locali.  
- **Dizionari di opzioni separati** – ti danno un controllo dettagliato sulla generazione di PDF vs. PNG.  
- **Gestione delle eccezioni** – mostra messaggi di errore chiari, essenziali per il debug nei pipeline CI.

## Passo 4: Esegui lo script di conversione

Crea un piccolo script driver (o eseguilo interattivamente) che punti al tuo file HTML e alle destinazioni di output desiderate.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Quando esegui lo script:

```bash
python convert_html.py
```

dovresti vedere:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Entrambi i file appariranno nella directory specificata, pronti per l'elaborazione successiva (ad es., allegati email, archiviazione, o servizio web).

## Passo 5: Verifica l'output (opzionale)

Puoi confermare rapidamente i risultati con alcuni controlli Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Una dimensione diversa da zero indica una conversione riuscita. Apri il PDF in qualsiasi visualizzatore e il PNG in un editor di immagini per assicurarti che il layout corrisponda all'HTML originale.

## Casi limite e problemi comuni

| Situazione                               | Soluzione                                                                                     |
|------------------------------------------|----------------------------------------------------------------------------------------------|
| HTML utilizza URL relative per le risorse | Esegui lo script dalla directory contenente l'HTML, oppure imposta `base_url` nelle opzioni. |
| Pagine grandi causano picchi di memoria   | Aggiungi le opzioni `--javascript-delay` o `--zoom` per controllare il rendering.           |
| Font mancanti sul server                  | Installa i pacchetti di font richiesti o incorpora font web tramite `<link>` nell'HTML.    |
| La conversione fallisce con “exit status 1” | Assicurati che `enable-local-file-access` sia impostato; verifica anche che i binari wkhtml siano eseguibili. |

## Consiglio professionale: Conversione batch

Se hai bisogno di **generare PDF da HTML** per decine di file, avvolgi la chiamata `convert_html` in un ciclo:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Questo modello scala a migliaia di documenti con minime modifiche al codice.

## Conclusione

Ora disponi di un metodo affidabile e multipiattaforma per **convertire HTML in PDF** e **salvare HTML come PNG** usando Python. La singola funzione `convert_html` dimostra sia **salvare HTML come PDF** sia **salvare HTML come PNG**, mentre la configurazione circostante spiega **generare PDF da HTML** e **generare immagine da HTML** in modo chiaro e riproducibile.

Da qui puoi approfondire argomenti avanzati come:

- Aggiungere intestazioni/piè di pagina al PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Renderizzare pagine con grafici generati da JavaScript (`pdf_options["javascript-delay"]`)
- Parallelizzare lavori batch con `concurrent.futures`

Sentiti libero di sperimentare con opzioni diverse, incorporare CSS personalizzato o integrare lo script in un servizio web che accetta payload HTML.

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑per‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Convertire HTML in PDF in Python – Guida completa passo‑per‑passo](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Come salvare HTML come PDF in Python usando Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Come convertire HTML in PDF in Python usando Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}