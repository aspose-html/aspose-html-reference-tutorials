---
category: general
date: 2026-11-30
description: Lernen Sie, wie Sie ein SVG‑Dokument erstellen, die Füllfarbe in SVG
  festlegen und eine SVG‑Datei in Python speichern, um ein Logo als SVG zu exportieren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: de
lastmod: 2026-11-30
og_description: Erstelle ein SVG‑Dokument mit Python, setze die Füllfarbe im SVG und
  speichere die SVG‑Datei, um das Logo in wenigen einfachen Schritten als SVG zu exportieren.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: SVG-Dokument in Python erstellen – Schritt‑für‑Schritt‑Anleitung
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
title: Wie man ein SVG‑Dokument erstellt und ein Logo mit Python exportiert
url: /de/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man ein SVG‑Dokument erstellt und ein Logo mit Python exportiert

Wenn Sie **ein SVG‑Dokument** programmgesteuert **erstellen** müssen, zeigt Ihnen diese Anleitung genau, wie es geht. Sie sehen, wie man die **fill‑Farbe in SVG** setzt, Grundformen hinzufügt und die **SVG‑Datei speichert**, sodass Sie das **Logo als SVG** für Web‑ oder Druckzwecke **exportieren** können.

Das Erzeugen von Vektorgrafiken on‑the‑fly eliminiert den Bedarf an manuellen Design‑Tools. Am Ende dieses Tutorials besitzen Sie eine wiederverwendbare Python‑Funktion, die ein sauberes SVG‑Logo in jeder gewünschten Größe erzeugt.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* Python 3.8+ installiert  
* Die Bibliothek `svgwrite` (`pip install svgwrite`) – eine leichtgewichtige SVG‑Generierungsbibliothek  
* Grundlegende Vertrautheit mit Python‑Funktionen und Dateipfaden  

Weitere Systemabhängigkeiten sind nicht erforderlich.

## Schritt 1: SVG‑Dokument mit svgwrite erstellen

Der erste Schritt besteht darin, ein `svgwrite.Drawing`‑Objekt zu instanziieren. Dieses Objekt repräsentiert die gesamte SVG‑Datei und bietet Methoden zum Hinzufügen von Formen, Text und anderen Vektorelementen.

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

*Warum das wichtig ist*: Das Initialisieren des Dokuments isoliert den Zeichenkontext, sodass Sie dieselbe Funktion für mehrere Logos oder Icons wiederverwenden können, ohne Boiler‑Plate‑Code neu zu definieren.

## Schritt 2: fill‑Farbe in SVG setzen und Formen hinzufügen

Ein Logo besteht meist aus einfachen geometrischen Formen. Unten zeichnen wir einen blauen Kreis und ein weißes Rechteck und demonstrieren dabei das **set fill color SVG** für jedes Element.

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

*Warum das wichtig ist*: Das explizite Setzen der fill‑Farbe sorgt für ein konsistentes Rendering in allen Browsern und Vektor‑Editoren. Die `fill`‑Methode akzeptiert jede CSS‑Farbzeichenkette, sodass Sie Markenpaletten exakt nachbilden können.

## Schritt 3: SVG‑Datei auf die Festplatte speichern

Nachdem die Grafik erstellt wurde, müssen Sie die **SVG‑Datei** **speichern**, damit sie von Browsern, Design‑Tools oder CI‑Pipelines verwendet werden kann.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Die Methode `svgwrite.Drawing.save()` schreibt eine UTF‑8‑kodierte `.svg`‑Datei. Da der Dateiname bereits bei der Dokumenterstellung übergeben wurde, ist der Ausgabepfad deterministisch.

## Vollständiges Beispiel: Logo als SVG exportieren

Wenn Sie die einzelnen Teile zusammenfügen, erhalten Sie eine einzige aufrufbare Routine, die **export logo as SVG** mit nur einer Code‑Zeile ermöglicht.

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

### Erwartete Ausgabe

Das Ausführen des Skripts erzeugt die Datei `generated_svgs/logo.svg` mit einem Inhalt, der etwa wie folgt aussieht:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Das Öffnen der Datei in einem Browser zeigt einen blauen Kreis mit einem weißen Quadrat‑Overlay – genau das Logo, das wir programmiert haben.

![Diagramm, das ein erstelltes SVG‑Dokument mit einem Logo zeigt](logo-preview.svg){alt="Diagramm, das ein erstelltes SVG‑Dokument mit einem Logo zeigt"}

## Häufige Varianten und Randfälle

| Situation | Wie man den Code anpasst |
|-----------|--------------------------|
| **Andere Canvas‑Größe** | Übergeben Sie ein benutzerdefiniertes `size`‑Tupel an `create_svg_document`, z. B. `(400, 400)`. |
| **Mehrere Farben** | Rufen Sie `element.fill(color='…')` für jede Form auf; Sie können auch Verläufe über `svgwrite.gradients` nutzen. |
| **Transparenter Hintergrund** | Lassen Sie das `fill`‑Attribut am Root‑`<svg>`‑Element weg; der Standard ist transparent. |
| **Einbetten von Text** | Verwenden Sie `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Batch‑Generierung** | Iterieren Sie über eine Liste von Dateinamen und rufen Sie `export_logo_as_svg` für jedes Element auf, wobei Sie dieselbe Zeichenlogik wiederverwenden. |

**Pro‑Tipp:** Wenn Sie viele SVGs in einer CI‑Pipeline erzeugen, setzen Sie `profile='tiny'`, um die Dateigröße unter 5 KB zu halten – das beschleunigt nachgelagerte Verarbeitungsschritte.

## Fazit

Sie wissen jetzt, wie man **ein SVG‑Dokument erstellt**, **fill‑Farbe in SVG setzt** und **eine SVG‑Datei speichert**, um **ein Logo als SVG** mit der Python‑Bibliothek `svgwrite` zu **exportieren**. Die komplette Lösung ist in wiederverwendbaren Funktionen gekapselt, sodass sie sich leicht in Web‑Services, automatisierte Build‑Skripte oder Desktop‑Utilities integrieren lässt.

Als Nächstes könnten Sie:

* **Wie man SVG‑Animationen** mit `<animate>`‑Elementen erzeugt  
* Das SVG on‑the‑fly in PNG konvertieren mit `cairosvg`  
* Das erzeugte SVG direkt in HTML‑Templates einbetten für dynamisches Branding  

Fühlen Sie sich frei, mit verschiedenen Formen, Farben und Größen zu experimentieren – Vektorgrafiken bieten unendliche Skalierbarkeit ohne Qualitätsverlust. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}