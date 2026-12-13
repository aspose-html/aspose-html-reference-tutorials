---
category: general
date: 2026-11-30
description: Impara a creare un documento SVG, impostare il colore di riempimento
  SVG e salvare il file SVG in Python per esportare un logo come SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: it
lastmod: 2026-11-30
og_description: Crea un documento SVG con Python, imposta il colore di riempimento
  SVG e salva il file SVG per esportare il logo come SVG in pochi semplici passaggi.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Crea documento SVG in Python – guida passo‑passo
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
title: Come creare un documento SVG ed esportare un logo con Python
url: /it/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare un documento SVG ed esportare un logo con Python

Se hai bisogno di **creare un documento SVG** programmaticamente, questa guida ti mostra esattamente come fare. Vedrai come impostare il colore di riempimento SVG, aggiungere forme di base e **salvare il file SVG** così potrai **esportare il logo come SVG** per uso web o stampa.

Generare grafica vettoriale al volo elimina la necessità di strumenti di design manuali. Alla fine di questo tutorial avrai una funzione Python riutilizzabile che produce un logo SVG pulito in qualsiasi dimensione tu scelga.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* Python 3.8+ installato  
* La libreria `svgwrite` (`pip install svgwrite`) – una libreria leggera per la generazione di SVG  
* Familiarità di base con le funzioni Python e i percorsi dei file  

Non sono richieste dipendenze di sistema aggiuntive.

## Passo 1: Creare un documento SVG con svgwrite

Il primo passo è istanziare un oggetto `svgwrite.Drawing`. Questo oggetto rappresenta l'intero file SVG e ti fornisce metodi per aggiungere forme, testo e altri elementi vettoriali.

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

*Perché è importante*: Inizializzare il documento isola il contesto di disegno, permettendoti di riutilizzare la stessa funzione per più loghi o icone senza dover ridefinire il codice boilerplate.

## Passo 2: Impostare il colore di riempimento SVG e aggiungere forme

Un logo di solito è composto da semplici forme geometriche. Di seguito disegniamo un cerchio blu e un rettangolo bianco, dimostrando **impostare il colore di riempimento SVG** per ciascun elemento.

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

*Perché è importante*: Impostare esplicitamente il colore di riempimento garantisce una resa coerente su tutti i browser e editor vettoriali. Il metodo `fill` accetta qualsiasi stringa di colore CSS, permettendoti di abbinare con precisione le palette del brand.

## Passo 3: Salvare il file SVG su disco

Dopo aver costruito la grafica, devi **salvare il file SVG** così potrà essere usato dai browser, dagli strumenti di design o dalle pipeline CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Il metodo `svgwrite.Drawing.save()` scrive un file `.svg` codificato in UTF‑8. Poiché il nome del file è stato fornito al momento della creazione del documento, la posizione di output è deterministica.

## Esempio completo: Esportare il logo come SVG

Unire tutti i pezzi ti fornisce una routine chiamabile che **esporta il logo come SVG** con una sola riga di codice.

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

### Output previsto

Eseguendo lo script si genera un file `generated_svgs/logo.svg` con contenuto simile a:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Aprendo il file in un browser si visualizza un cerchio blu con una sovrapposizione di un quadrato bianco—esattamente il logo che abbiamo scriptato.

![Diagramma che mostra un documento SVG creato con un logo](logo-preview.svg){alt="Diagramma che mostra un documento SVG creato con un logo"}

## Variazioni comuni e casi limite

| Situazione | Come adattare il codice |
|------------|--------------------------|
| **Dimensione della tela diversa** | Passa una tupla `size` personalizzata a `create_svg_document`, ad esempio `(400, 400)`. |
| **Colori multipli** | Chiama `element.fill(color='…')` per ogni forma; puoi anche usare gradienti tramite `svgwrite.gradients`. |
| **Sfondo trasparente** | Ometti qualsiasi `fill` sull'elemento radice `<svg>`; il valore predefinito è trasparente. |
| **Incorporare testo** | Usa `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Generazione batch** | Itera su una lista di nomi file e chiama `export_logo_as_svg` per ciascuno, riutilizzando la stessa logica di disegno. |

**Consiglio professionale:** Quando generi molti SVG in una pipeline CI, imposta `profile='tiny'` per mantenere la dimensione del file sotto i 5 KB, velocizzando l'elaborazione a valle.

## Conclusione

Ora sai come **creare un documento SVG**, **impostare il colore di riempimento SVG** e **salvare il file SVG** per **esportare il logo come SVG** usando la libreria `svgwrite` di Python. La soluzione completa è incapsulata in funzioni riutilizzabili, rendendo facile l'integrazione in servizi web, script di build automatizzati o utility desktop.

Successivamente, potresti approfondire:

* Aggiungere **come generare animazioni SVG** con elementi `<animate>`  
* Convertire l'SVG in PNG al volo usando `cairosvg`  
* Incorporare l'SVG generato direttamente nei template HTML per branding dinamico  

Sentiti libero di sperimentare con forme, colori e dimensioni diverse—la grafica vettoriale ti offre scalabilità infinita senza perdita di qualità. Buon coding!

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}