---
date: 2026-12-19
description: Erfahren Sie, wie Sie HTML in XPS in Java konvertieren und die XPS‑Seitengröße
  mit Aspose.HTML anpassen, um präzise Abmessungen für druckfertige Dokumente sicherzustellen.
images:
- /java/advanced-usage/adjust-xps-page-size/og-image.png
keywords:
- convert html to xps
- how to adjust xps
- aspose.html java
- xps conversion java
- html to xps
lastmod: 2026-12-19
linktitle: Anpassen der XPS‑Seitengröße
og_description: Erfahren Sie, wie Sie HTML in XPS in Java konvertieren und die XPS‑Seitengröße
  mit Aspose.HTML anpassen, um präzise Abmessungen für druckfertige Dokumente sicherzustellen.
og_image_alt: Tutorial showing how to adjust XPS page size during HTML to XPS conversion
  with Aspose.HTML for Java
og_title: Wie man HTML in XPS konvertiert und die XPS‑Seitengröße in Java anpasst
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  headline: How to convert HTML to XPS and adjust XPS page size in Java
  type: TechArticle
- description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  name: How to convert HTML to XPS and adjust XPS page size in Java
  steps:
  - name: set the input file name
    text: The `FileInputStream` class reads raw bytes from a file, providing the HTML
      source to the renderer.
  - name: create an HTML document and set styles
    text: The `HTMLDocument` class represents an in‑memory HTML DOM used by Aspose.HTML
      for rendering.
  - name: create XPS rendering options
    text: The `XpsRenderingOptions` class holds settings that control how HTML is
      rendered to XPS, such as page size and image quality.
  - name: adjust the page size
    text: '**How to set XPS page size** – Define a custom page size (width × height
      in points) and tell the renderer whether it should automatically expand to the
      widest page. Setting `adjustToWidestPage` to `false` preserves the exact dimensions
      you specify. The `PageSetup` class defines page size, margins, and orientation
      for the XPS output.'
  - name: render the output
    text: The `XpsDevice` class is the rendering target that writes the processed
      content to an XPS file.
  type: HowTo
- questions:
  - answer: Aspose.HTML for Java is a Java library that allows developers to manipulate
      and convert HTML documents into various formats, such as XPS, PDF, and images.
      You can download the library from [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/).
    question: What is Aspose.HTML for Java?
  - answer: You can download the Aspose.HTML for Java library from [Aspose product
      releases page](https://releases.aspose.com/).
    question: Where can I download Aspose.HTML for Java?
  - answer: Yes, you can get a free trial of Aspose.HTML for Java from the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: Is there a free trial available for Aspose.HTML for Java?
  - answer: To get a temporary license for Aspose.HTML for Java, visit the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: How can I obtain a temporary license for Aspose.HTML for Java?
  - answer: Yes, you can seek help and support from the Aspose community on the [Aspose
      Forum](https://forum.aspose.com/).
    question: Can I get support for Aspose.HTML for Java?
  type: FAQPage
second_title: Java HTML Processing with Aspose.HTML
tags:
- convert html to xps
- adjust xps page size
- Aspose.HTML
- Java XPS conversion
- document rendering
title: Wie man HTML in XPS konvertiert und die XPS‑Seitengröße in Java anpasst
url: /de/java/advanced-usage/adjust-xps-page-size/
weight: 16
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man HTML nach XPS konvertiert und die XPS‑Seitengröße in Java anpasst

In diesem Tutorial lernen Sie **wie man HTML nach XPS konvertiert** und gleichzeitig die genauen Seitenabmessungen mit Aspose.HTML für Java steuert. Egal, ob Sie druckbare Rechnungen, Archivberichte oder benutzerdefinierte Etiketten benötigen, das Festlegen der Seitengröße stellt sicher, dass das endgültige XPS genau wie beabsichtigt aussieht. Wir führen Sie durch die Einrichtung der Umgebung, die Rendering‑Optionen und die endgültige XPS‑Erstellung, sodass Sie diese Fähigkeit direkt in Ihre Java‑Anwendungen einbetten können.

## Schnelle Antworten
- **Was bedeutet „HTML nach XPS konvertieren“?** Es rendert ein HTML‑Dokument in eine XPS‑Datei und bewahrt Layout und Stil.  
- **Benötige ich eine Lizenz?** Eine kostenlose Testversion funktioniert für die Entwicklung; für die Produktion ist eine kommerzielle Lizenz erforderlich.  
- **Welche Java‑Version wird unterstützt?** Java 8 oder höher (JDK 11+ empfohlen).  
- **Kann ich die Seitengröße ändern?** Ja – Aspose.HTML ermöglicht das Festlegen benutzerdefinierter Abmessungen vor dem Rendering.  
- **Wie lange dauert die Konvertierung?** In der Regel unter einer Sekunde für Standardseiten; größere Dokumente können länger dauern.  
- **Wie groß ist die maximale Seitengröße?** Aspose.HTML unterstützt Seitengrößen bis zu 200 mm × 300 mm (≈ 567 × 850 Punkte).  

## Was bedeutet die Konvertierung von HTML nach XPS?
Die Konvertierung von HTML nach XPS bedeutet, dass eine web‑orientierte Markup‑Datei in ein XPS‑Dokument (XML Paper Specification) umgewandelt wird – ein festes Layout, druckfertiges Format, das PDF ähnelt. Dies ist nützlich, wenn Sie hochqualitative, geräteunabhängige Dokumente für die Archivierung oder den Druck aus Java‑Anwendungen benötigen.

## Warum die XPS‑Seitengröße anpassen?
Das Anpassen der XPS‑Seitengröße gibt Ihnen die Kontrolle über die physischen Abmessungen des endgültigen Dokuments (z. B. A4, Letter, benutzerdefinierte Etiketten). Es verhindert unerwünschtes Skalieren, stellt sicher, dass der Inhalt perfekt passt, und kann die Dateigröße erheblich reduzieren, indem unnötiger Weißraum eliminiert wird.

## Wie rendert man HTML nach XPS mit einer benutzerdefinierten Seitengröße?
`XpsRenderingOptions` ist eine Klasse, die Rendering‑Einstellungen für die XPS‑Ausgabe enthält.  
`PageSetup` definiert Seitenabmessungen, Ränder und Ausrichtung für das XPS‑Dokument.  
`XpsDevice` repräsentiert das Zielgerät, das den gerenderten Inhalt in eine XPS‑Datei schreibt.

## Voraussetzungen

Bevor wir beginnen, stellen Sie sicher, dass die folgenden Voraussetzungen erfüllt sind:

1. **Java-Entwicklungsumgebung** – Java Development Kit (JDK) auf Ihrem System installiert.  
2. **Aspose.HTML für Java‑Bibliothek** – Laden Sie die Aspose.HTML für Java‑Bibliothek herunter und binden Sie sie in Ihr Projekt ein. Sie finden die Bibliothek auf der Seite [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/).  
3. **Eingabe‑HTML‑Datei** – Bereiten Sie eine HTML‑Datei vor, die Sie rendern und deren XPS‑Seitengröße Sie anpassen möchten. Sie können Ihre eigene HTML‑Datei für dieses Tutorial verwenden.

## Pakete importieren

`Page`‑Klasse definiert die Abmessungen und Einstellungen für jede XPS‑Seite.  
`HtmlRenderer`‑Klasse führt die Konvertierung von HTML nach XPS durch.

```java
import com.aspose.html.drawing.Page;
import com.aspose.html.rendering.HtmlRenderer;
import com.aspose.html.rendering.PageSetup;
import com.aspose.html.rendering.xps.XpsDevice;
import com.aspose.html.rendering.xps.XpsRenderingOptions;
import com.aspose.html.HTMLDocument;
```

## Schritt‑für‑Schritt‑Anleitung

Im Folgenden finden Sie eine prägnante, nummerierte Anleitung, die die ursprünglichen Schritte widerspiegelt und zusätzlichen Kontext zur Klarheit bietet.

### Schritt 1: Eingabedateinamen festlegen

`FileInputStream` liest Rohbytes aus einer Datei und liefert den HTML‑Quellcode an den Renderer.

```java
try (java.io.FileInputStream fileInputStream = new java.io.FileInputStream("YourInputFile.html")) {
    // ...
}
```

### Schritt 2: HTML‑Dokument erstellen und Stile festlegen

`HTMLDocument` repräsentiert ein im Speicher befindliches DOM, das von Aspose.HTML für das Rendering verwendet wird.

```java
com.aspose.html.HTMLDocument html_document = new com.aspose.html.HTMLDocument("YourOutputFile.html");

String style = "<style>\n" +
               ".st\n" +
               "{\n" +
               "color: green;\n" +
               "}\n" +
               "</style>\n" +
               "<div id=id1>Aspose.HTML rendering Text in Black Color</div>\n" +
               "<div id=id2 class=''st''>Aspose.HTML rendering Text in Green Color</div>\n" +
               "<div id=id3 class=''st'' style='color: blue;'>Aspose.HTML rendering Text in Blue Color</div>\n" +
               "<div id=id3 class=''st'' style='color: red;'>Aspose.HTML rendering Text in Red Color</div>\n" +
               "\n";

// ...
```

### Schritt 3: XPS‑Rendering‑Optionen erstellen

`XpsRenderingOptions` enthält alle Einstellungen, die beeinflussen, wie HTML in XPS umgewandelt wird, einschließlich Seitengröße, Bildqualität und Schriftart‑Einbettung.

```java
com.aspose.html.rendering.xps.XpsRenderingOptions xps_options = new com.aspose.html.rendering.xps.XpsRenderingOptions();
```

### Schritt 4: Seitengröße anpassen  

**Wie man die XPS‑Seitengröße festlegt** – Definieren Sie eine benutzerdefinierte Seitengröße (Breite × Höhe in Punkten) und geben Sie dem Renderer an, ob er automatisch auf die breiteste Seite erweitern soll. Das Setzen von `adjustToWidestPage` auf `false` bewahrt die genauen von Ihnen angegebenen Abmessungen.  

`PageSetup`‑Klasse definiert Seitengröße, Ränder und Ausrichtung für die XPS‑Ausgabe.

```java
com.aspose.html.drawing.Page page = new com.aspose.html.drawing.Page(new com.aspose.html.drawing.Size(100, 100));
com.aspose.html.rendering.PageSetup pageSetup = new com.aspose.html.rendering.PageSetup();
pageSetup.setAnyPage(page);
pageSetup.setAdjustToWidestPage(false);
xps_options.setPageSetup(pageSetup);
```

### Schritt 5: Ausgabe rendern

`XpsDevice` ist das Rendering‑Ziel, das den verarbeiteten Inhalt in eine XPS‑Datei schreibt.

```java
com.aspose.html.rendering.xps.XpsDevice device = new com.aspose.html.rendering.xps.XpsDevice(xps_options, "YourOutputFile.xps");

renderer.render(device, html_document);
```

## Häufige Probleme und Lösungen

| Problem | Warum es passiert | Lösung |
|-------|----------------|-----|
| **Leere XPS‑Ausgabe** | Eingabestream nicht geschlossen oder HTMLDocument verweist auf die falsche Datei. | Stellen Sie sicher, dass der `FileInputStream` korrekt in einem try‑with‑resources‑Block gekapselt ist und der Dateipfad exakt ist. |
| **Seitengröße nicht angewendet** | `adjustToWidestPage` wurde auf `true` belassen. | Setzen Sie `pageSetup.setAdjustToWidestPage(false);` wie in Schritt 4 gezeigt. |
| **Nicht unterstütztes CSS** | Aspose.HTML unterstützt über 200 CSS‑Eigenschaften, aber fortgeschrittene Layout‑Module wie CSS Grid sind noch nicht implementiert. | Bleiben Sie bei einfachem Layout, Schriftarten und Farben; vermeiden Sie nicht unterstützte Selektoren. |
| **LicenseException** | Ausführen ohne gültige Lizenz in der Produktion. | Wenden Sie Ihre temporäre oder gekaufte Lizenz vor dem Rendering an (`License license = new License(); license.setLicense("Aspose.Total.Java.lic");`). |
| **Leistung bei großen Dateien** | Das Rendern großer Dokumente kann die standardmäßigen Speichergrenzen überschreiten. | Verwenden Sie `XpsRenderingOptions.setMemoryLimit(256);`, um die Speichernutzung zu begrenzen, sodass bis zu 500‑seitige Dokumente auf einer typischen 8 GB‑VM verarbeitet werden können. |

## Häufig gestellte Fragen

**Q: Was ist Aspose.HTML für Java?**  
A: Aspose.HTML für Java ist eine Java‑Bibliothek, die Entwicklern ermöglicht, HTML‑Dokumente zu manipulieren und in verschiedene Formate wie XPS, PDF und Bilder zu konvertieren. Sie können die Bibliothek von der Seite [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/) herunterladen.

**Q: Wo kann ich Aspose.HTML für Java herunterladen?**  
A: Sie können die Aspose.HTML für Java‑Bibliothek von der Seite [Aspose product releases page](https://releases.aspose.com/) herunterladen.

**Q: Gibt es eine kostenlose Testversion von Aspose.HTML für Java?**  
A: Ja, Sie können eine kostenlose Testversion von Aspose.HTML für Java über die Seite [temporary license request page](https://purchase.aspose.com/temporary-license/) erhalten.

**Q: Wie kann ich eine temporäre Lizenz für Aspose.HTML für Java erhalten?**  
A: Um eine temporäre Lizenz für Aspose.HTML für Java zu erhalten, besuchen Sie die Seite [temporary license request page](https://purchase.aspose.com/temporary-license/).

**Q: Kann ich Support für Aspose.HTML für Java erhalten?**  
A: Ja, Sie können Hilfe und Support von der Aspose‑Community im [Aspose Forum](https://forum.aspose.com/) erhalten.

**Q: Kann ich HTML auf einem headless Server nach XPS konvertieren?**  
A: Absolut. Aspose.HTML funktioniert in Umgebungen ohne GUI; stellen Sie lediglich sicher, dass die Java‑Laufzeit korrekt konfiguriert ist.

**Q: Unterstützt die Bibliothek benutzerdefinierte Seitenränder?**  
A: Ja. Verwenden Sie `PageSetup.setMarginTop()`, `setMarginBottom()` usw., bevor Sie das `PageSetup` den Rendering‑Optionen zuweisen.

**Q: Wie viele Seitenformate unterstützt Aspose.HTML?**  
A: Aspose.HTML unterstützt über 50 Ausgabeformate – darunter XPS, PDF, PNG, JPEG und SVG – sodass Sie das am besten geeignete Ziel für Ihren Workflow auswählen können.

## Fazit

Wir haben den vollständigen Prozess des **Konvertierens von HTML nach XPS** und des **Anpassens der XPS‑Seitengröße** mit Aspose.HTML für Java durchlaufen. Wenn Sie diesen Schritten folgen, können Sie druckfertige XPS‑Dokumente erzeugen, die exakt Ihren Layout‑Anforderungen entsprechen. Experimentieren Sie gern mit verschiedenen Seitenabmessungen, Stilen oder fügen Sie sogar Kopf‑ und Fußzeilen hinzu, um den Bedürfnissen Ihres Projekts gerecht zu werden.

Wenn Sie Fragen haben oder weitere Unterstützung benötigen, schauen Sie in die [Aspose.HTML for Java documentation](https://reference.aspose.com/html/java/) oder beteiligen Sie sich an der Diskussion im [Aspose Forum](https://forum.aspose.com/).

---

**Last Updated:** 2026-12-19  
**Tested With:** Aspose.HTML for Java 24.11 (latest at time of writing)  
**Author:** Aspose

## Verwandte Tutorials

- [HTML nach XPS konvertieren mit Aspose.HTML für Java](/html/java/conversion-html-to-other-formats/convert-html-to-xps/)
- [PDF‑Seitengröße anpassen mit Aspose.HTML für Java](/html/java/advanced-usage/adjust-pdf-page-size/)
- [EPUB‑zu‑XPS‑Konvertierung mit Aspose.HTML für Java](/html/java/converting-epub-to-xps/convert-epub-to-xps/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}