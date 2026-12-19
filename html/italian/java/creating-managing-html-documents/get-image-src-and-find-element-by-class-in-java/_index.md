---
category: general
date: 2026-12-19
description: Ottieni l'attributo src dell'immagine in Java leggendo un file HTML,
  analizzandolo con XPath e selezionando l'elemento per classe. Segui una guida completa
  passo‑passo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: it
lastmod: 2026-12-19
og_description: Ottieni l'attributo src dell'immagine in Java rapidamente. Questo
  tutorial mostra come leggere un file HTML, analizzarlo con XPath e trovare gli elementi
  per classe.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Ottieni l'attributo src dell'immagine in Java – guida completa per analizzare
  HTML e selezionare gli elementi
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
title: Ottieni src dell'immagine e trova l'elemento per classe in Java
url: /it/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ottieni src dell'immagine e trova l'elemento per classe in Java

Se hai bisogno di **ottenere src dell'immagine** da una pagina HTML mentre lavori in Java, questo tutorial ti mostra esattamente come farlo. Alla fine della guida sarai in grado di leggere un file HTML, analizzarlo con XPath e individuare gli elementi per la loro classe CSS—senza strumenti esterni.

Molti sviluppatori iniziano estraendo un elemento di prezzo o un'immagine thumbnail, ma spesso si imbattono in difficoltà su come combinare I/O di file, query XPath e selettori in stile CSS in un unico flusso di lavoro pulito. Questo articolo percorre ogni passo, spiega perché ogni chiamata API è importante e fornisce un esempio completo e eseguibile che puoi copiare‑incollare nel tuo progetto.

## Cosa imparerai

* Come **leggere un file html in java** usando un parser moderno.  
* Come **analizzare html con xpath** per individuare qualsiasi nodo.  
* Come **trovare un elemento per classe** con un selettore in stile CSS.  
* Come **selezionare un elemento con xpath** ed estrarre in modo sicuro l'attributo `src`.  
* Problemi comuni come namespace mancanti, nodi null e problemi di codifica.  

Hai solo bisogno di Java 17 o versioni successive e della libreria [HtmlUnit](https://htmlunit.sourceforge.io/) (o di qualsiasi implementazione DOM compatibile). I concetti si applicano allo stesso modo a Jsoup, Selenium o le API integrate `javax.xml`.

## Prerequisiti

| Requisito | Perché è importante |
|-----------|----------------------|
| Java 17+  | Fornisce `var` e una gestione migliorata di `Path`. |
| HtmlUnit 2.70+ (o simile) | Fornisce `HtmlDocument`, `HtmlNode`, XPath e supporto ai selettori CSS in un unico pacchetto. |
| Conoscenza di base della struttura HTML | Ti aiuta a creare query XPath o CSS accurate. |

Se preferisci Jsoup, sostituisci le chiamate `HtmlDocument`/`HtmlNode` con `Jsoup.parse(...)` e adatta la sintassi del selettore di conseguenza—le idee fondamentali rimangono le stesse.

## Passo 1: Leggi il file HTML in Java

Prima di poter eseguire query, devi caricare il file in un oggetto DOM. Il codice seguente crea un `HtmlDocument` da un percorso di file locale.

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

**Perché questo è importante:**  
Leggere il file come stringa preserva la codifica originale e consente al parser di lavorare con una rappresentazione in memoria. L'uso di `Files.readString` (disponibile da Java 11) evita il boiler‑plate di `InputStreamReader`.

> **Consiglio:** Se l'HTML contiene un charset dichiarato diverso da UTF‑8, leggi prima i byte e lascia che il parser rilevi la codifica:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Passo 2: Analizza HTML con XPath per individuare il prezzo

XPath eccelle nella navigazione di strutture gerarchiche. Per estrarre un prezzo racchiuso in `<div class="price">…</div>`, usa la query seguente.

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

**Spiegazione:**  
* `//div[@class='price']` seleziona qualsiasi `<div>` il cui attributo `class` è uguale a `"price"`.  
* `evaluate(doc)` restituisce un `NodeList`; prendiamo il primo elemento perché ci aspettiamo un unico prezzo per pagina.  
* `getTextContent()` restituisce il testo grezzo all'interno del `<div>`, che trimmamo per rimuovere gli spazi bianchi.

### Caso limite: più classi

Se l'elemento ha più classi, ad esempio `<div class="price highlighted">`, la corrispondenza esatta fallisce. Usa invece la funzione `contains`:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Passo 3: Trova l'immagine thumbnail usando un selettore in stile CSS

Quando devi **trovare un elemento per classe** e anche recuperare l'URL dell'immagine, un selettore CSS è spesso più conciso di XPath. `querySelector` di HtmlUnit funziona come `document.querySelector` del browser.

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

**Perché funziona:**  
* `"img.thumbnail"` corrisponde a un elemento `<img>` che ha la classe `"thumbnail"`.  
* `getAttribute("src")` restituisce il valore esatto dell'attributo `src`, che è la risposta al problema di **ottenere src dell'immagine**.

### Quando il `src` è relativo

Se l'attributo `src` è un URL relativo (`/images/thumb.jpg`), probabilmente vorrai un URL assoluto per l'elaborazione successiva:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Passo 4: Combina selettori XPath e CSS in un unico flusso di lavoro

A volte è necessario **selezionare un elemento con xpath** per un nodo che non è facilmente espresso con CSS, poi passare a CSS per un elemento figlio. Il pattern seguente dimostra questo approccio ibrido.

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

**Punto chiave:**  
*XPath* fornisce un potente targeting gerarchico, mentre i *selettori CSS* eccellono nelle ricerche rapide basate su classi. Mescolarli ti permette di scrivere codice conciso e leggibile senza sacrificare la flessibilità.

## Problemi comuni e come evitarli

| Problema | Sintomi | Soluzione |
|----------|---------|-----------|
| Nodo null restituito | `priceNode` o `thumbnailImg` è `null` | Verifica che l'HTML contenga effettivamente la classe/attributo. Usa `contains(@class, '…')` per valori con più classi. |
| Codifica errata | Caratteri illeggibili in `priceNode.getTextContent()` | Leggi il file con il charset corretto, o lascia che HtmlUnit lo rilevi automaticamente. |
| `src` relativo | L'output mostra `/images/pic.jpg` invece di un URL completo | Risolvi rispetto all'URL base del documento con `new URL(base, relative)`. |
| Conflitti di namespace (HTML basato su XML) | XPath lancia `XPathExpressionException` | Registra il namespace HTML o usa query stile `//*[local-name()='div']`. |

## Esempio completo, eseguibile

Di seguito trovi un programma autonomo che puoi compilare ed eseguire con `javac`/`java`. Dimostra **leggere un file html in java**, **analizzare html con xpath**, **trovare un elemento per classe** e **ottenere src dell'immagine**—tutto in un unico flusso.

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

**Output previsto (supponendo che l'HTML di esempio contenga i nodi rilevanti):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Se uno dei due nodi manca, il programma stampa un messaggio di errore su `stderr`, rendendo il debug semplice.

## Conclusione

Ora sai come **ottenere src dell'immagine** e **trovare un elemento per classe** in Java facendo:

1. **Leggere il file HTML** (`read html file java`).  
2. **Analizzare il DOM con XPath** (`parse html with xpath`).  
3. **Selezionare i nodi tramite selettori CSS** (`select element xpath` when

## Cosa dovresti imparare dopo?

I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}