---
category: general
date: 2026-12-22
description: Erstellen Sie PNG aus HTML mit C# und GroupDocs.Viewer. Lernen Sie, HTML
  zu PNG zu rendern, HTML in PNG zu konvertieren und HTML als PNG zu speichern – in
  nur wenigen Codezeilen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: de
lastmod: 2026-12-22
og_description: Erstelle PNG aus HTML in C#. Dieses Tutorial zeigt, wie man HTML zu
  PNG rendert, HTML in PNG konvertiert und HTML effizient als PNG speichert.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: PNG aus HTML mit C# erstellen – schnelle Schritt‑für‑Schritt‑Anleitung
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  headline: How to create PNG from HTML with C# and GroupDocs.Viewer
  type: TechArticle
- description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  name: How to create PNG from HTML with C# and GroupDocs.Viewer
  steps:
  - name: Why these namespaces?
    text: '* `GroupDocs.Viewer` provides the `Viewer` class that parses HTML and other
      document types. * `GroupDocs.Viewer.Options` contains `ImageOptions`, which
      control how the PNG is generated (size, resolution, etc.).'
  - name: Initialize the viewer
    text: '```csharp var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath)
      }; using (var viewer = new Viewer(htmlPath, loadOptions)) ```'
  - name: Configure image rendering options
    text: '```csharp var options = new ImageOptions { // Width, Height, and Resolution
      can be set here. }; ```'
  - name: Render and save the PNG
    text: '```csharp using (var outStream = new FileStream(pngPath, FileMode.Create))
      { viewer.View(options, outStream); } ```'
  - name: What to explore next
    text: '* **Render HTML to JPEG** – change the output extension to `.jpeg` and
      adjust compression settings via `options.JpegQuality`. * **Batch conversion**
      – iterate over a directory of HTML files and call `ConvertHtmlToPng` for each
      file. * **ASP.NET Core endpoint** – return the PNG stream directly from a'
  type: HowTo
tags:
- C#
- GroupDocs.Viewer
- Image conversion
title: Wie man PNG aus HTML mit C# und GroupDocs.Viewer erstellt
url: /de/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man PNG aus HTML mit C# und GroupDocs.Viewer erstellt

Wenn Sie **PNG aus HTML** in einer .NET‑Anwendung **erstellen** müssen, führt Sie diese Anleitung Schritt für Schritt durch. Sie sehen, wie HTML zu PNG gerendert, HTML in PNG konvertiert und HTML als PNG gespeichert wird – mit nur wenigen Zeilen C#‑Code.

HTML als Bild zu rendern ist praktisch, wenn Sie Thumbnails erzeugen, Web‑Inhalte in Berichten einbetten oder Seiten als statische Visualisierungen archivieren möchten. Das nachfolgende Beispiel verwendet die offizielle GroupDocs.Viewer für .NET‑Bibliothek, sodass der Code ausschließlich auf echten API‑Aufrufen basiert.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* .NET 6.0 SDK oder neuer installiert  
* Eine C#‑kompatible IDE (Visual Studio, Rider, VS Code usw.)  
* Eine gültige GroupDocs.Viewer für .NET‑Lizenz (die kostenlose Testversion funktioniert zum Testen)  
* Eine HTML‑Datei (`styled.html`), die Sie konvertieren möchten  

## Schritt 1: Installieren Sie das GroupDocs.Viewer NuGet‑Paket

Öffnen Sie ein Terminal in Ihrem Projektordner und führen Sie aus:

```bash
dotnet add package GroupDocs.Viewer
```

Das Paket fügt die Klasse `Viewer` und den Typ `ImageOptions` hinzu, die Sie benötigen, um **HTML zu PNG zu rendern**.

## Schritt 2: Projekt einrichten und Namespaces importieren

Erstellen Sie eine neue Konsolenanwendung oder fügen Sie den folgenden Code zu einem bestehenden Projekt hinzu:

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace HtmlToPngDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Convert the HTML file to a PNG image
            ConvertHtmlToPng(
                htmlPath: @"C:\Temp\styled.html",
                pngPath:  @"C:\Temp\styled.png");
        }

        /// <summary>
        /// Renders a local HTML file to a PNG image using GroupDocs.Viewer.
        /// </summary>
        private static void ConvertHtmlToPng(string htmlPath, string pngPath)
        {
            // Initialize the viewer with the HTML document.
            // The optional LoadOptions lets you set a base directory for external resources.
            var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
            using (var viewer = new Viewer(htmlPath, loadOptions))
            {
                // Configure image rendering options.
                var options = new ImageOptions
                {
                    // The output format is inferred from the file extension (.png).
                    // You can also set Width, Height, or Resolution for custom sizing.
                    // Example: options.Width = 1024;
                    // Example: options.Resolution = 300;
                };

                // Render the whole document to a PNG file.
                using (var outStream = new FileStream(pngPath, FileMode.Create))
                {
                    // The View method writes the rendered image to the provided stream.
                    viewer.View(options, outStream);
                }
            }
        }
    }
}
```

### Warum diese Namespaces?

* `GroupDocs.Viewer` stellt die Klasse `Viewer` bereit, die HTML und andere Dokumenttypen analysiert.  
* `GroupDocs.Viewer.Options` enthält `ImageOptions`, mit denen Sie steuern können, wie das PNG erzeugt wird (Größe, Auflösung usw.).  

## Schritt 3: Erklären Sie jeden Teil des Codes

### Viewer initialisieren

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Der `Viewer`‑Konstruktor liest die HTML‑Datei und baut eine interne Repräsentation auf, die bereit zum Rendern ist.*  
`LoadOptions.BasePath` teilt dem Viewer mit, wo nach verknüpften CSS‑Dateien, Bildern oder Schriftarten gesucht werden soll, um „Ressource nicht gefunden“-Fehler zu vermeiden.

### Bild‑Render‑Optionen konfigurieren

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` stellt keine `FontStyle`‑Eigenschaft bereit, weil der Viewer automatisch `<b>`, `<i>` und CSS‑Font‑Weight/‑Style‑Deklarationen aus dem Quell‑HTML beachtet. Sie können dennoch die Ausgabegröße und DPI steuern, was für hochauflösende Thumbnails nützlich ist.

### Rendern und PNG speichern

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

Die Methode `View` schreibt das gerenderte Bild direkt in den bereitgestellten `Stream`. Die Dateierweiterung (`.png`) bestimmt das Bildformat, sodass Sie einfach zu `.jpeg` wechseln können, indem Sie den Ausgabepfad ändern.

## Schritt 4: Programm ausführen und Ausgabe prüfen

1. Projekt bauen: `dotnet build`  
2. Ausführen: `dotnet run`  

Nachdem das Programm beendet ist, öffnen Sie `C:\Temp\styled.png`. Sie sollten ein pixelgenaues Rendering von `styled.html` sehen.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Alt‑Text für das obige Bild: „HTML mit GroupDocs.Viewer in C# zu PNG gerendert“*  

## Häufige Varianten und Sonderfälle

| Situation | Wie man damit umgeht |
|-----------|----------------------|
| **Große HTML‑Dateien** | Durchlaufen Sie `viewer.PageCount` und rufen Sie `viewer.View(options, stream)` für jede Seite auf, um mehrere PNG‑Dateien zu erzeugen. |
| **Externe Ressourcen (CSS, Bilder)** | Setzen Sie `LoadOptions.BasePath` auf den Ordner, der diese Ressourcen enthält (wie im Code gezeigt). |
| **Transparenter Hintergrund benötigt** | Fügen Sie `options.BackgroundColor = System.Drawing.Color.Transparent;` hinzu – PNG unterstützt Transparenz. |
| **Andere DPI** | Setzen Sie `options.Resolution = 300;` für druckqualität. |
| **Nur ein Teil der Seite** | Verwenden Sie `options.CropArea`, um ein Rechteck zu definieren, das erfasst werden soll. |

**Pro‑Tipp:** Beim Konvertieren vieler HTML‑Dateien im Batch‑Modus verwenden Sie für jede Datei eine einzelne `Viewer`‑Instanz und entsorgen Sie sie sofort. Das reduziert den Speicherverbrauch in langlaufenden Diensten.

## Schritt 5: Ressourcen bereinigen (optional)

Die Klasse `Viewer` implementiert `IDisposable`. Das Einbetten in einen `using`‑Block, wie oben gezeigt, stellt sicher, dass nicht verwaltete Ressourcen (native Bibliotheken, Dateihandles) sofort freigegeben werden, sobald die Konvertierung abgeschlossen ist.

Wenn Sie eine explizite Entsorgung bevorzugen, können Sie schreiben:

```csharp
var viewer = new Viewer(htmlPath, loadOptions);
try
{
    viewer.View(options, outStream);
}
finally
{
    viewer.Dispose();
}
```

## Fazit

Sie wissen jetzt, wie Sie **PNG aus HTML** mit C# und GroupDocs.Viewer **erstellen**. Die komplette Lösung lädt eine HTML‑Datei, konfiguriert Bild‑Render‑Optionen und speichert das Ergebnis als PNG‑Bild – alles in wenigen prägnanten Codezeilen.

### Was Sie als Nächstes erkunden können

* **HTML zu JPEG rendern** – ändern Sie die Ausgabenerweiterung zu `.jpeg` und passen Sie die Kompression über `options.JpegQuality` an.  
* **Batch‑Konvertierung** – iterieren Sie über ein Verzeichnis von HTML‑Dateien und rufen Sie `ConvertHtmlToPng` für jede Datei auf.  
* **ASP.NET Core‑Endpoint** – geben Sie den PNG‑Stream direkt aus einer Controller‑Action zurück, um on‑the‑fly zu rendern.  

Experimentieren Sie gern mit den Render‑Optionen, um die visuellen Anforderungen Ihres Projekts zu erfüllen. Viel Spaß beim Coden!


## Was sollten Sie als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, damit Sie weitere API‑Funktionen meistern und alternative Implementierungsansätze in Ihren eigenen Projekten erkunden können.

- [Create HTML Document C# – Render HTML to PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Create HTML Document C# – Render to PNG with High‑Quality Output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML to PNG and Save to ZIP with C# – Complete Guide](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}