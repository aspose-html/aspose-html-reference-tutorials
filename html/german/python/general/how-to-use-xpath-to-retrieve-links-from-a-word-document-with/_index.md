---
category: general
date: 2026-12-03
description: Erfahren Sie, wie Sie XPath in Python mit Aspose.Words verwenden, um
  Elemente nach Klasse auszuwählen und Links aus einem Word‑Dokument abzurufen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to use xpath
- select elements by class
- how to query word
- retrieve links from word
- select nodes with xpath
language: de
lastmod: 2026-12-03
og_description: Wie man XPath in Python mit Aspose.Words verwendet, um Elemente nach
  Klasse auszuwählen und Links aus einem Word‑Dokument abzurufen. Folgen Sie dem vollständigen
  Beispiel.
og_image_alt: Diagram illustrating how to use XPath to select link elements in a Word
  document
og_title: Wie man XPath verwendet, um Links aus einem Word‑Dokument abzurufen – Schritt‑für‑Schritt‑Anleitung
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn how to use XPath in Python with Aspose.Words to select elements
    by class and retrieve links from a Word document.
  headline: How to use XPath to retrieve links from a Word document with Aspose.Words
  type: TechArticle
tags:
- Aspose.Words
- Python
- XPath
- Word automation
title: Wie man XPath verwendet, um Links aus einem Word‑Dokument mit Aspose.Words
  abzurufen
url: /de/python/general/how-to-use-xpath-to-retrieve-links-from-a-word-document-with/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man XPath verwendet, um Links aus einem Word‑Dokument mit Aspose.Words abzurufen

Wenn Sie **wie man XPath verwendet** benötigen, um bestimmte Daten aus einer Word‑Datei zu extrahieren, zeigt Ihnen dieser Leitfaden genau das. Sie sehen, wie man eine .docx abfragt, Elemente nach Klasse auswählt und Links aus Word abruft, ohne XML von Hand zu schreiben.

Das Beispiel verwendet Aspose.Words für Python via .NET, aber die Konzepte — XPath‑Syntax, klassenbasierte Auswahl und Knoten‑Abruf — gelten für jede Bibliothek, die das Word‑DOM bereitstellt. Am Ende dieses Tutorials können Sie:

* Ein Word‑Dokument programmgesteuert laden.  
* Einen XPath‑Ausdruck verwenden, um **Elemente nach Klasse** auszuwählen.  
* Einen CSS‑Selektor als Alternative nutzen.  
* Das Ergebnis‑Set iterieren und die Hyperlink‑URLs extrahieren.

> **Voraussetzung** – Sie sollten über eine gültige Aspose.Words‑für‑Python‑Lizenz verfügen (oder die kostenlose Evaluation nutzen) und Python 3.8+ installiert haben.

---

## Wie man XPath mit Aspose.Words verwendet

Der erste Schritt besteht darin, ein `Document`‑Objekt zu erstellen, das die .docx‑Datei repräsentiert. Aspose.Words lädt das gesamte Open‑XML‑Paket in den Speicher und stellt eine DOM‑ähnliche API bereit, die Sie mit XPath abfragen können.

```python
# Step 1: Load the document you want to query
from aspose.words import Document

# Replace the path with your own .docx file
doc = Document("YOUR_DIRECTORY/input.docx")
```

**Warum das wichtig ist:** Das einmalige Laden des Dokuments liefert Ihnen eine einzige Quelle der Wahrheit. Alle nachfolgenden Abfragen laufen gegen dieses In‑Memory‑Modell, was schnell und sicher für wiederholten Zugriff ist.

---

## Elemente nach Klasse mit XPath auswählen

XPath kann Knoten anhand von Attributwerten filtern und ist damit ideal für Szenarien wie „Elemente nach Klasse auswählen“. In einem Word‑Dokument werden Hyperlinks als `<w:hyperlink>`‑Elemente gespeichert, die in der HTML‑Ansicht als `<a>` gerendert werden. Das Attribut `class` ist nicht Teil des nativen Word‑Schemas, aber wenn Sie benutzerdefiniertes HTML eingefügt oder Inhaltssteuerelemente verwendet haben, die einer Klasse zugeordnet sind, ist das Attribut vorhanden.

```python
# Step 2: Select all <a> elements with class="link" using an XPath expression
xpath_nodes = doc.select_nodes("//a[@class='link']")
```

**Erklärung**

* `//a` – wählt jedes `<a>`‑Element in beliebiger Tiefe aus.  
* `[@class='link']` – schränkt die Auswahl auf Knoten ein, deren `class`‑Attribut exakt **link** entspricht.  

Das Ergebnis, `xpath_nodes`, ist eine Sammlung von `Node`‑Objekten, über die Sie iterieren können.

---

## Links aus Word mit einem CSS‑Selektor abrufen

Aspose.Words unterstützt außerdem CSS‑ähnliche Selektoren über die Methode `query_selector_all`. Das ist praktisch, wenn Sie mit CSS‑Syntax vertrauter sind oder mehrere Selektoren kombinieren müssen.

```python
# Step 3: Select the same elements using a CSS selector
css_nodes = doc.query_selector_all("a.link")
```

**Warum CSS verwenden?**  
CSS‑Selektoren sind oft kürzer und lesbarer für Entwickler, die im Web‑Frontend arbeiten. Der Selektor `a.link` bedeutet „jedes `<a>`‑Element mit der Klasse *link*“, was exakt dem XPath‑Ausdruck entspricht, den wir zuvor verwendet haben.

---

## Die ausgewählten Knoten iterieren und URLs extrahieren

Sowohl `xpath_nodes` als auch `css_nodes` enthalten Hyperlink‑Objekte. Sie können das `href`‑Attribut (die eigentliche URL) wie folgt auslesen:

```python
def extract_hyperlinks(node_collection):
    links = []
    for node in node_collection:
        # The node represents a hyperlink; its "href" attribute holds the URL.
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

# Using XPath result
xpath_links = extract_hyperlinks(xpath_nodes)
print("Links found with XPath:", xpath_links)

# Using CSS selector result
css_links = extract_hyperlinks(css_nodes)
print("Links found with CSS selector:", css_links)
```

**Erwartete Ausgabe**

```
Links found with XPath: ['https://example.com/page1', 'https://example.org/resource']
Links found with CSS selector: ['https://example.com/page1', 'https://example.org/resource']
```

Enthält das Dokument keine passenden `<a class="link">`‑Elemente, sind beide Listen leer.

---

## Knoten mit XPath auswählen – erweiterte Tipps

Während der einfache Ausdruck für eine einzelne Klasse funktioniert, enthalten reale Word‑Dateien oft mehrere Klassen oder zusätzliche Attribute. Hier einige Muster, die Sie benötigen könnten:

| Ziel | XPath‑Ausdruck | Erklärung |
|------|------------------|-------------|
| Jedes `<a>` auswählen, das **link** *oder* **button** als Klasse hat | `//a[contains(@class, 'link') or contains(@class, 'button')]` | `contains()` prüft auf Teilzeichenketten, nützlich, wenn das `class`‑Attribut mehrere durch Leerzeichen getrennte Werte enthält. |
| Hyperlinks auswählen, deren URL `example.com` enthält | `//a[contains(@href, 'example.com')]` | Filtert direkt nach dem `href`‑Attribut. |
| Links innerhalb eines bestimmten Absatz‑Stils abrufen | `//p[@style='Heading1']//a[@class='link']` | Begrenzt die Suche auf einen speziell formatierten Bereich. |

**Pro‑Tipp:** Bei mehreren Klassen vermeiden Sie Fehlklassifikationen, indem Sie ganze Wörter abgleichen:

```python
# Exact match for a single class among many
xpath_nodes = doc.select_nodes("//a[contains(concat(' ', normalize-space(@class), ' '), ' link ')]")
```

---

## Häufige Stolperfallen und wie man sie vermeidet

| Problem | Symptom | Lösung |
|-------|----------|-----|
| **Fehlendes `class`‑Attribut** – Sie haben einen Hyperlink eingefügt, aber die Klasse nicht gesetzt. | `xpath_nodes` liefert 0 Ergebnisse. | Stellen Sie sicher, dass Sie beim Einfügen des Hyperlinks die Klasse setzen, z. B. `doc.insert_hyperlink(..., class_name='link')`. |
| **Namespace‑Verwirrung** – Word‑XML verwendet Namespaces (`w:`), die einfache XPath‑Ausdrücke brechen können. | XPath wirft „Invalid expression“-Fehler. | Verwenden Sie die Überladung von `select_nodes`, die einen `NamespaceManager` akzeptiert, oder nutzen Sie die vereinfachte HTML‑Ansicht, die Aspose.Words bereitstellt (wie oben gezeigt). |
| **Groß‑/Kleinschreibung** – XPath ist case‑sensitive. | Suche nach `//A[@class='link']` liefert nichts. | Immer exakt die Schreibweise des Elementnamens verwenden (`a`). |
| **Große Dokumente** – Das Abfragen einer 100‑Seiten‑Word‑Datei kann langsam sein. | Die Performance wirkt träge. | Laden Sie das Dokument einmal, verwenden Sie dasselbe `Document`‑Objekt wieder und begrenzen Sie den XPath‑Bereich nach Möglichkeit auf einen kleineren Teilbaum (z. B. `//body//a[@class='link']`). |

---

## Vollständiges, ausführbares Beispiel

Unten finden Sie ein eigenständiges Skript, das Sie kopieren, den Dateipfad anpassen und direkt ausführen können.

```python
# ------------------------------------------------------------
# Full example: retrieve all hyperlinks with class="link"
# from a Word document using Aspose.Words for Python.
# ------------------------------------------------------------
from aspose.words import Document

def load_document(path: str) -> Document:
    """Loads a .docx file and returns the Document object."""
    return Document(path)

def select_by_xpath(doc: Document):
    """Selects <a> elements with class='link' using XPath."""
    return doc.select_nodes("//a[@class='link']")

def select_by_css(doc: Document):
    """Selects the same elements using a CSS selector."""
    return doc.query_selector_all("a.link")

def extract_hyperlinks(nodes):
    """Extracts the href attribute from a collection of nodes."""
    links = []
    for node in nodes:
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

def main():
    # Adjust this path to point at your .docx file
    doc_path = "YOUR_DIRECTORY/input.docx"
    doc = load_document(doc_path)

    xpath_nodes = select_by_xpath(doc)
    css_nodes   = select_by_css(doc)

    xpath_links = extract_hyperlinks(xpath_nodes)
    css_links   = extract_hyperlinks(css_nodes)

    print("Links found with XPath:", xpath_links)
    print("Links found with CSS selector:", css_links)

if __name__ == "__main__":
    main()
```

Beim Ausführen des Skripts werden zwei identische Listen ausgegeben — eine erzeugt durch **wie man XPath verwendet**, die andere durch die CSS‑Alternative. Das zeigt, dass beide Abfragemethoden für den Anwendungsfall „Elemente nach Klasse auswählen“ austauschbar sind.

---

## Fazit

Sie wissen jetzt, **wie man XPath** mit Aspose.Words verwendet, um **Elemente nach Klasse** auszuwählen, **Links aus Word** abzurufen und sogar **Knoten mit XPath** mittels fortgeschrittener Muster zu selektieren. Mit denselben Techniken können Sie **wie man Word‑Dokumente abfragt** für beliebige attributbasierte Daten, was Ihnen feinkörnige Kontrolle über Word‑Automatisierungsaufgaben gibt.

Nächste Schritte, die Sie erkunden könnten:

* XPath mit Word‑Inhaltssteuerelementen kombinieren, um Formulardaten zu extrahieren.  
* Den CSS‑Selektor für dynamische Abfragen nutzen, wenn der Klassenname vom Benutzer eingegeben wird.  
* Die extrahierten URLs in CSV oder eine Datenbank exportieren, um sie weiterzuverarbeiten.  

Experimentieren Sie gern mit den oben gezeigten Mustern und passen Sie sie an Ihre eigenen Dokumentstrukturen an. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, damit Sie weitere API‑Funktionen meistern und alternative Implementierungsansätze in Ihren Projekten erkunden können.

- [How to Use Aspose – Convert HTML to Markdown and Extract Links](/html/english/python/general/how-to-use-aspose-convert-html-to-markdown-and-extract-links/)
- [How to Export Links: Convert HTML to Markdown with Aspose.Words](/html/english/python/general/how-to-export-links-convert-html-to-markdown-with-aspose-wor/)
- [How to use resource options with Aspose.HTML for Python](/html/english/python/general/how-to-use-resource-options-with-aspose-html-for-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}