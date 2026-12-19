---
category: general
date: 2026-12-19
description: Bild‑src in Java erhalten, indem man eine HTML‑Datei liest, mit XPath
  parst und das Element nach Klasse auswählt. Folgen Sie einer vollständigen Schritt‑für‑Schritt‑Anleitung.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: de
lastmod: 2026-12-19
og_description: Erhalte das Bild‑src in Java schnell. Dieses Tutorial zeigt, wie man
  eine HTML‑Datei liest, sie mit XPath parst und Elemente nach Klasse findet.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Bild‑src in Java erhalten – vollständige Anleitung zum Parsen von HTML und
  Auswählen von Elementen
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  headline: Get image src and find element by class in Java
  type: TechArticle
- description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  name: Get image src and find element by class in Java
  steps:
  - name: '**Reading the HTML file** (`read html file java`).'
    text: '**Reading the HTML file** (`read html file java`).'
  - name: '**Parsing the DOM with XPath** (`parse html with xpath`).'
    text: '**Parsing the DOM with XPath** (`parse html with xpath`).'
  - name: '**Selecting nodes via CSS selectors** (`select element xpath` when'
    text: '**Selecting nodes via CSS selectors** (`select element xpath` when'
  type: HowTo
tags:
- Java
- HTML parsing
- XPath
- DOM manipulation
title: Bild‑src abrufen und Element nach Klasse in Java finden
url: /de/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Bild‑src abrufen und Element nach Klasse in Java finden

Wenn Sie in Java **get image src** von einer HTML‑Seite erhalten müssen, zeigt Ihnen dieses Tutorial genau, wie das geht. Am Ende der Anleitung können Sie eine HTML‑Datei lesen, sie mit XPath parsen und Elemente anhand ihrer CSS‑Klasse finden – ohne externe Werkzeuge.

Viele Entwickler beginnen damit, ein Preiselement oder ein Thumbnail‑Bild zu scrapen, stoßen jedoch häufig darauf, wie man Datei‑I/O, XPath‑Abfragen und CSS‑ähnliche Selektoren in einem einzigen, sauberen Workflow kombiniert. Dieser Artikel führt Sie Schritt für Schritt durch, erklärt, warum jeder API‑Aufruf wichtig ist, und liefert ein komplettes, ausführbares Beispiel, das Sie in Ihr Projekt kopieren‑und‑einfügen können.

## Was Sie lernen werden

* Wie man **read html file java** mit einem modernen Parser liest.  
* Wie man **parse html with xpath** verwendet, um beliebige Knoten zu finden.  
* Wie man **find element by class** mit einem CSS‑ähnlichen Selektor findet.  
* Wie man **select element xpath** verwendet und das `src`‑Attribut sicher extrahiert.  
* Häufige Fallstricke wie fehlende Namespaces, null‑Knoten und Kodierungsprobleme.

Sie benötigen lediglich Java 17 oder neuer und die [HtmlUnit](https://htmlunit.sourceforge.io/)‑Bibliothek (oder eine kompatible DOM‑Implementierung). Die Konzepte gelten gleichermaßen für Jsoup, Selenium oder die integrierten `javax.xml`‑APIs.

## Voraussetzungen

| Anforderung | Warum es wichtig ist |
|-------------|----------------------|
| Java 17+    | Bietet `var` und verbesserte `Path`‑Verarbeitung. |
| HtmlUnit 2.70+ (oder ähnlich) | Stellt `HtmlDocument`, `HtmlNode`, XPath und CSS‑Selektor‑Unterstützung in einem Paket bereit. |
| Grundkenntnisse der HTML‑Struktur | Hilft Ihnen, präzise XPath‑ oder CSS‑Abfragen zu erstellen. |

Wenn Sie Jsoup bevorzugen, ersetzen Sie die `HtmlDocument`/`HtmlNode`‑Aufrufe durch `Jsoup.parse(...)` und passen die Selektor‑Syntax entsprechend an – die Kernideen bleiben gleich.

## Schritt 1: HTML‑Datei in Java lesen

Bevor Sie irgendetwas abfragen können, müssen Sie die Datei in ein DOM‑Objekt laden. Der folgende Code erzeugt ein `HtmlDocument` aus einem lokalen Dateipfad.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import java.nio.file.Files;
import java.nio.file.Path;

// Step 1: Load the HTML document from disk
Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");

// HtmlUnit can parse a raw string; we read the file as UTF‑8.
String htmlContent = Files.readString(htmlPath);
HtmlDocument doc = new HtmlDocument(htmlContent);
```

**Warum das wichtig ist:**  
Das Einlesen der Datei als String bewahrt die ursprüngliche Kodierung und ermöglicht dem Parser, mit einer In‑Memory‑Repräsentation zu arbeiten. Die Verwendung von `Files.readString` (verfügbar seit Java 11) vermeidet den Boiler‑Plate‑Code von `InputStreamReader`.

> **Pro‑Tipp:** Wenn das HTML ein deklariertes Charset enthält, das von UTF‑8 abweicht, lesen Sie zuerst die Bytes und lassen den Parser die Kodierung erkennen:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Schritt 2: HTML mit XPath parsen, um den Preis zu finden

XPath glänzt beim Navigieren hierarchischer Strukturen. Um einen Preis, der in `<div class="price">…</div>` eingeschlossen ist, zu extrahieren, verwenden Sie die folgende Abfrage.

```java
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

// Step 2: Find the price element using an XPath query
XPath xpath = new XPath("//div[@class='price']");
HtmlNode priceNode = (HtmlNode) xpath.evaluate(doc).item(0);

if (priceNode == null) {
    System.err.println("Price element not found – check the class name or HTML structure.");
} else {
    System.out.println("Price: " + priceNode.getTextContent().trim());
}
```

**Erklärung:**  
* `//div[@class='price']` wählt jedes `<div>` aus, dessen `class`‑Attribut gleich `"price"` ist.  
* `evaluate(doc)` gibt eine `NodeList` zurück; wir nehmen das erste Element, weil wir pro Seite einen einzelnen Preis erwarten.  
* `getTextContent()` liefert den rohen Text innerhalb des `<div>`, den wir trimmen, um Leerzeichen zu entfernen.

### Sonderfall: mehrere Klassen

Hat das Element mehrere Klassen, z. B. `<div class="price highlighted">`, schlägt die exakte Übereinstimmung fehl. Verwenden Sie stattdessen die `contains`‑Funktion:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Schritt 3: Das Thumbnail‑Bild mit einem CSS‑ähnlichen Selektor finden

Wenn Sie **find element by class** benötigen und gleichzeitig die Bild‑URL abrufen wollen, ist ein CSS‑Selektor oft kompakter als XPath. HtmlUnits `querySelector` funktioniert wie `document.querySelector` im Browser.

```java
// Step 3: Find the thumbnail image using a CSS selector query
HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");

if (thumbnailImg == null) {
    System.err.println("Thumbnail image not found – verify the selector.");
} else {
    // Step 4: Get the image src attribute (the core “get image src” operation)
    String imgSrc = thumbnailImg.getAttribute("src");
    System.out.println("Thumbnail src: " + imgSrc);
}
```

**Warum das funktioniert:**  
* `"img.thumbnail"` entspricht einem `<img>`‑Element, das die Klasse `"thumbnail"` hat.  
* `getAttribute("src")` gibt den genauen Wert des `src`‑Attributs zurück, was die Lösung für das **get image src**‑Problem ist.

### Wenn das `src` relativ ist

Ist das `src`‑Attribut eine relative URL (`/images/thumb.jpg`), möchten Sie wahrscheinlich eine absolute URL für nachgelagerte Verarbeitung:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Schritt 4: XPath‑ und CSS‑Selektoren in einem Workflow kombinieren

Manchmal müssen Sie **select element xpath** für einen Knoten verwenden, der sich nicht leicht mit CSS ausdrücken lässt, und dann zu CSS für ein Kind‑Element wechseln. Das folgende Muster demonstriert diesen hybriden Ansatz.

```java
// Locate a product container with XPath
XPath productXPath = new XPath("//div[contains(@class, 'product')]");
HtmlNode productNode = (HtmlNode) productXPath.evaluate(doc).item(0);

if (productNode != null) {
    // Within the product container, use CSS to find the thumbnail
    HtmlNode img = productNode.querySelector("img.thumbnail");
    if (img != null) {
        String src = img.getAttribute("src");
        System.out.println("Product thumbnail src: " + src);
    }
}
```

**Wichtige Erkenntnis:**  
*XPath* liefert leistungsstarke hierarchische Zielsetzung, während *CSS‑Selektoren* bei schnellen klassenbasierten Lookups glänzen. Die Kombination ermöglicht es, prägnanten, lesbaren Code zu schreiben, ohne an Flexibilität zu verlieren.

## Häufige Fallstricke und wie man sie vermeidet

| Problem | Symptome | Lösung |
|---------|----------|--------|
| Null‑Knoten zurückgegeben | `priceNode` oder `thumbnailImg` ist `null` | Prüfen Sie, ob das HTML tatsächlich die Klasse/ das Attribut enthält. Verwenden Sie `contains(@class, '…')` für Mehrfach‑Klassenwerte. |
| Falsche Kodierung | Verzerrte Zeichen in `priceNode.getTextContent()` | Lesen Sie die Datei mit dem korrekten Charset oder lassen Sie HtmlUnit automatisch erkennen. |
| Relatives `src` | Ausgabe zeigt `/images/pic.jpg` statt einer vollständigen URL | Lösen Sie den relativen Pfad gegen die Basis‑URL des Dokuments mit `new URL(base, relative)`. |
| Namespace‑Konflikte (XML‑basiertes HTML) | XPath wirft `XPathExpressionException` | Registrieren Sie den HTML‑Namespace oder nutzen Sie Abfragen im Stil von `//*[local-name()='div']`. |

## Vollständiges, ausführbares Beispiel

Unten finden Sie ein eigenständiges Programm, das Sie mit `javac`/`java` kompilieren und ausführen können. Es demonstriert **read html file java**, **parse html with xpath**, **find element by class** und **get image src** – alles in einem Durchlauf.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCharsets;

public class HtmlExtractor {

    public static void main(String[] args) throws Exception {
        // ----- Step 1: Load the HTML file -----
        Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);
        HtmlDocument doc = new HtmlDocument(html);

        // ----- Step 2: Extract price with XPath -----
        XPath priceXPath = new XPath("//div[contains(@class, 'price')]");
        HtmlNode priceNode = (HtmlNode) priceXPath.evaluate(doc).item(0);
        if (priceNode != null) {
            System.out.println("Price: " + priceNode.getTextContent().trim());
        } else {
            System.err.println("Price element not found.");
        }

        // ----- Step 3: Find thumbnail image with CSS selector -----
        HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");
        if (thumbnailImg != null) {
            String src = thumbnailImg.getAttribute("src");
            // Resolve relative URLs if needed
            String base = doc.getUrl().toString(); // may be null for local files
            if (base != null && !src.startsWith("http")) {
                src = new java.net.URL(new java.net.URL(base), src).toString();
            }
            System.out.println("Thumbnail src: " + src);
        } else {
            System.err.println("Thumbnail image not found.");
        }
    }
}
```

**Erwartete Ausgabe (vorausgesetzt, das Beispiel‑HTML enthält die relevanten Knoten):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Fehlt einer der Knoten, gibt das Programm eine Fehlermeldung an `stderr` aus, was das Debuggen erleichtert.

## Fazit

Sie wissen jetzt, wie Sie **get image src** und **find element by class** in Java durchführen, indem Sie:

1. **Lesen der HTML‑Datei** (`read html file java`).  
2. **Parsen des DOM mit XPath** (`parse html with xpath`).  
3. **Auswählen von Knoten über CSS‑Selektoren** (`select element xpath` wenn

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [NodeList in Java iterieren – HTML lesen & Bild‑src erhalten](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [Java HTML‑Datei laden – Element nach Klasse auswählen – Vollständige Anleitung](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [Wie man CSS aus einem HTML‑Element in Java erhält – Vollständige Anleitung](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}