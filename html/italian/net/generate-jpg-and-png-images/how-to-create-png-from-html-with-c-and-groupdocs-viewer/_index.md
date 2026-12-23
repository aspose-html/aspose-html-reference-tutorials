---
category: general
date: 2026-12-22
description: Crea PNG da HTML usando C# e GroupDocs.Viewer. Impara a renderizzare
  HTML in PNG, convertire HTML in PNG e salvare HTML come PNG in poche righe di codice.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: it
lastmod: 2026-12-22
og_description: Crea PNG da HTML in C#. Questo tutorial mostra come renderizzare HTML
  in PNG, convertire HTML in PNG e salvare HTML come PNG in modo efficiente.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Crea PNG da HTML con C# – guida rapida passo‑passo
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
title: Come creare PNG da HTML con C# e GroupDocs.Viewer
url: /it/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come creare PNG da HTML con C# e GroupDocs.Viewer

Se hai bisogno di **creare PNG da HTML** in un'applicazione .NET, questa guida ti accompagna passo passo. Vedrai come renderizzare HTML in PNG, convertire HTML in PNG e salvare HTML come PNG usando solo poche righe di codice C#.

Renderizzare HTML come immagine è utile quando vuoi generare miniature, incorporare contenuti web nei report o archiviare pagine come visualizzazioni statiche. L'esempio qui sotto utilizza la libreria ufficiale GroupDocs.Viewer per .NET, quindi il codice si basa solo su chiamate API reali.

## Prerequisiti

* .NET 6.0 SDK o versioni successive installato  
* Un IDE compatibile con C# (Visual Studio, Rider, VS Code, ecc.)  
* Una licenza valida di GroupDocs.Viewer per .NET (la versione di prova gratuita funziona per i test)  
* Un file HTML (`styled.html`) che desideri convertire  

## Passo 1: Installa il pacchetto NuGet GroupDocs.Viewer

Apri un terminale nella cartella del tuo progetto ed esegui:

```bash
dotnet add package GroupDocs.Viewer
```

Il pacchetto aggiunge la classe `Viewer` e il tipo `ImageOptions` di cui hai bisogno per **renderizzare HTML in PNG**.

## Passo 2: Configura il progetto e importa i namespace

Crea una nuova applicazione console o aggiungi il seguente codice a un progetto esistente:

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

### Perché questi namespace?

* `GroupDocs.Viewer` fornisce la classe `Viewer` che analizza HTML e altri tipi di documento.  
* `GroupDocs.Viewer.Options` contiene `ImageOptions`, che controlla come viene generato il PNG (dimensione, risoluzione, ecc.).  

## Passo 3: Spiega ogni parte del codice

### Inizializza il viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Il costruttore `Viewer` legge il file HTML e costruisce una rappresentazione interna pronta per il rendering.*  
`LoadOptions.BasePath` indica al viewer dove cercare i file CSS collegati, le immagini o i font, evitando errori di “risorsa non trovata”.

### Configura le opzioni di rendering dell'immagine

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` non espone una proprietà `FontStyle` perché il viewer rispetta automaticamente i tag `<b>`, `<i>` e le dichiarazioni CSS di font‑weight/‑style presenti nell'HTML di origine. Puoi comunque controllare la dimensione dell'output e i DPI, utile per miniature ad alta risoluzione.

### Renderizza e salva il PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

Il metodo `View` scrive l'immagine renderizzata direttamente nello `Stream` fornito. L'estensione del file (`.png`) determina il formato dell'immagine, quindi potresti passare a `.jpeg` semplicemente cambiando il percorso di output.

## Passo 4: Esegui il programma e verifica l'output

1. Compila il progetto: `dotnet build`  
2. Eseguilo: `dotnet run`  

Dopo che il programma termina, apri `C:\Temp\styled.png`. Dovresti vedere un rendering pixel‑perfect di `styled.html`.

![HTML renderizzato come PNG](rendered-html.png "Risultato del rendering di styled.html in PNG")

*Testo alternativo per l'immagine sopra: “HTML renderizzato come PNG usando GroupDocs.Viewer in C#”*  

## Varianti comuni e casi limite

| Situazione | Come gestirla |
|------------|----------------|
| **File HTML di grandi dimensioni** | Itera su `viewer.PageCount` e chiama `viewer.View(options, stream)` per ogni pagina per generare più file PNG. |
| **Risorse esterne (CSS, immagini)** | Imposta `LoadOptions.BasePath` sulla cartella che contiene tali risorse (come mostrato nel codice). |
| **Sfondo trasparente necessario** | Aggiungi `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG supporta la trasparenza. |
| **DPI diversi** | Imposta `options.Resolution = 300;` per un output di qualità stampa. |
| **Solo una parte della pagina** | Usa `options.CropArea` per definire un rettangolo da catturare. |

**Consiglio professionale:** Quando converti molti file HTML in batch, riutilizza una singola istanza `Viewer` per file e disponila prontamente. Questo riduce la pressione sulla memoria nei servizi a lunga esecuzione.

## Passo 5: Pulisci le risorse (opzionale)

La classe `Viewer` implementa `IDisposable`. Avvolgerla in un blocco `using`, come mostrato sopra, garantisce che le risorse non gestite (librerie native, handle di file) vengano rilasciate non appena la conversione termina.

Se preferisci una disposizione esplicita, puoi scrivere:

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

## Conclusione

Ora sai come **creare PNG da HTML** usando C# e GroupDocs.Viewer. La soluzione completa carica un file HTML, configura le opzioni di rendering dell'immagine e salva il risultato come immagine PNG — tutto in poche righe di codice concise.

### Cosa esplorare dopo

* **Renderizza HTML in JPEG** – cambia l'estensione di output in `.jpeg` e regola le impostazioni di compressione tramite `options.JpegQuality`.  
* **Conversione batch** – itera su una directory di file HTML e chiama `ConvertHtmlToPng` per ogni file.  
* **Endpoint ASP.NET Core** – restituisci lo stream PNG direttamente da un'azione del controller per il rendering on‑the‑fly.  

Sentiti libero di sperimentare con le opzioni di rendering per soddisfare i requisiti visivi del tuo progetto. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Crea documento HTML C# – Renderizza HTML in PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Crea documento HTML C# – Renderizza in PNG con output ad alta qualità](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Renderizza HTML in PNG e salva in ZIP con C# – Guida completa](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}