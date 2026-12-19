---
category: general
date: 2026-12-19
description: Hämta bild‑src i Java genom att läsa en HTML‑fil, parsning med XPath
  och välja elementet efter klass. Följ en komplett steg‑för‑steg‑guide.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: sv
lastmod: 2026-12-19
og_description: Hämta bildens src i Java snabbt. Den här handledningen visar hur du
  läser en HTML‑fil, parsar den med XPath och hittar element efter klass.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Hämta bild‑src i Java – fullständig guide för att parsra HTML och välja
  element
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
title: Hämta bildens src och hitta element efter klass i Java
url: /sv/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hämta bild‑src och hitta element efter klass i Java

Om du behöver **get image src** från en HTML‑sida när du arbetar i Java, visar den här handledningen exakt hur du gör det. I slutet av guiden kommer du att kunna läsa en HTML‑fil, parsra den med XPath och hitta element efter deras CSS‑klass—utan externa verktyg.

Många utvecklare börjar med att skrapa ett pris‑element eller en miniatyrbild, men de fastnar ofta på hur man kombinerar fil‑I/O, XPath‑frågor och CSS‑liknande selektorer i ett enda, rent arbetsflöde. Den här artikeln går igenom varje steg, förklarar varför varje API‑anrop är viktigt, och ger ett komplett, körbart exempel som du kan kopiera‑klistra in i ditt projekt.

## Vad du kommer att lära dig

* Hur man **read html file java** med en modern parser.
* Hur man **parse html with xpath** för att hitta vilken nod som helst.
* Hur man **find element by class** med en CSS‑liknande selektor.
* Hur man **select element xpath** och säkert extraherar `src`‑attributet.
* Vanliga fallgropar såsom saknade namnrymder, null‑noder och kodningsproblem.

Du behöver bara Java 17 eller senare samt [HtmlUnit](https://htmlunit.sourceforge.io/)‑biblioteket (eller någon kompatibel DOM‑implementation). Koncepten gäller lika för Jsoup, Selenium eller de inbyggda `javax.xml`‑API:erna.

## Förutsättningar

| Krav | Varför det är viktigt |
|------|------------------------|
| Java 17+    | Ger `var` och förbättrad `Path`‑hantering. |
| HtmlUnit 2.70+ (eller liknande) | Tillhandahåller `HtmlDocument`, `HtmlNode`, XPath och CSS‑selektor‑stöd i ett paket. |
| Grundläggande kunskap om HTML‑struktur | Hjälper dig att skapa korrekta XPath‑ eller CSS‑frågor. |

Om du föredrar Jsoup, ersätt `HtmlDocument`/`HtmlNode`‑anropen med `Jsoup.parse(...)` och justera selektorsyntaxen därefter—grundidéerna förblir desamma.

## Steg 1: Läs HTML‑filen i Java

Innan du kan göra någon fråga måste du läsa in filen i ett DOM‑objekt. Följande kod skapar ett `HtmlDocument` från en lokal filsökväg.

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

**Varför detta är viktigt:**  
Att läsa filen som en sträng bevarar den ursprungliga kodningen och låter parsern arbeta med en in‑memory‑representation. Att använda `Files.readString` (tillgängligt sedan Java 11) undviker boiler‑plate‑koden för `InputStreamReader`.

> **Proffstips:** Om HTML‑dokumentet innehåller en deklarerad teckenkodning som skiljer sig från UTF‑8, läs först bytes och låt parsern upptäcka kodningen:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Steg 2: Parsra HTML med XPath för att hitta priset

XPath är utmärkt för att navigera hierarkiska strukturer. För att extrahera ett pris inbäddat i `<div class="price">…</div>` använder du följande fråga.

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

**Förklaring:**  
* `//div[@class='price']` väljer alla `<div>` vars `class`‑attribut är lika med "price".  
* `evaluate(doc)` returnerar en `NodeList`; vi tar det första objektet eftersom vi förväntar oss ett enda pris per sida.  
* `getTextContent()` returnerar den råa texten inuti `<div>`, som vi trimmar för att ta bort blanksteg.

### Kantfall: flera klasser

Om elementet har flera klasser, t.ex. `<div class="price highlighted">`, misslyckas exakt matchning. Använd `contains`‑funktionen istället:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Steg 3: Hitta miniatyrbilden med en CSS‑liknande selektor

När du behöver **find element by class** och även hämta bild‑URL:en är en CSS‑selektor ofta mer koncis än XPath. HtmlUnits `querySelector` fungerar som webbläsarens `document.querySelector`.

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

**Varför detta fungerar:**  
* "img.thumbnail" matchar ett `<img>`‑element som har klassen "thumbnail".  
* `getAttribute("src")` returnerar det exakta värdet av `src`‑attributet, vilket är svaret på problemet **get image src**.

### När `src` är relativ

Om `src`‑attributet är en relativ URL (`/images/thumb.jpg`) vill du förmodligen ha en absolut URL för vidare bearbetning:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Steg 4: Kombinera XPath‑ och CSS‑selektorer i ett arbetsflöde

Ibland behöver du **select element xpath** för en nod som inte enkelt kan uttryckas med CSS, och sedan byta till CSS för ett underordnat element. Följande mönster demonstrerar den hybrid‑metoden.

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

**Viktig slutsats:**  
*XPath* ger dig kraftfull hierarkisk målning, medan *CSS‑selektorer* är utmärkta för snabba klass‑baserade sökningar. Att blanda dem låter dig skriva koncis, läsbar kod utan att offra flexibilitet.

## Vanliga fallgropar och hur du undviker dem

| Problem | Symptom | Lösning |
|---------|---------|---------|
| Null‑nod returnerad | `priceNode` eller `thumbnailImg` är `null` | Verifiera att HTML‑en faktiskt innehåller klassen/attributet. Använd `contains(@class, '…')` för värden med flera klasser. |
| Fel kodning | Förvrängda tecken i `priceNode.getTextContent()` | Läs filen med rätt teckenkodning, eller låt HtmlUnit auto‑detektera. |
| Relativ `src` | Utdata visar `/images/pic.jpg` istället för en fullständig URL | Lös upp mot dokumentets bas‑URL med `new URL(base, relative)`. |
| Namnrymdskonflikter (XML‑baserad HTML) | XPath kastar `XPathExpressionException` | Registrera HTML‑namnrymden eller använd `//*[local-name()='div']`‑stilfrågor. |

## Fullt, körbart exempel

Nedan är ett fristående program som du kan kompilera och köra med `javac`/`java`. Det demonstrerar **read html file java**, **parse html with xpath**, **find element by class**, och **get image src**—allt i ett flöde.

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

**Förväntad output (förutsatt att exempel‑HTML innehåller de relevanta noderna):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Om någon av noderna saknas skriver programmet ett felmeddelande till `stderr`, vilket gör felsökning enkel.

## Slutsats

Du vet nu hur du **get image src** och **find element by class** i Java genom att:

1. **Läsa HTML‑filen** (`read html file java`).
2. **Parsra DOM‑en med XPath** (`parse html with xpath`).
3. **Välja noder via CSS‑selektorer** (`select element xpath` när

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}