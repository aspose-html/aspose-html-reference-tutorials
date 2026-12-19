---
category: general
date: 2026-12-19
description: Haal de image‑src op in Java door een HTML‑bestand te lezen, te parseren
  met XPath en het element te selecteren op basis van class. Volg een volledige stapsgewijze
  handleiding.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: nl
lastmod: 2026-12-19
og_description: Haal de afbeelding‑src snel op in Java. Deze tutorial laat zien hoe
  je een HTML‑bestand leest, het parseert met XPath en elementen op klasse vindt.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Afbeeldings‑src ophalen in Java – volledige gids voor het parseren van HTML
  en selecteren van elementen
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
title: Afbeeldings‑src ophalen en element vinden op class in Java
url: /nl/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Afbeeldings‑src ophalen en element vinden op klasse in Java

Als je **get image src** moet ophalen van een HTML‑pagina terwijl je in Java werkt, laat deze tutorial je precies zien hoe je dat doet. Aan het einde van de gids kun je een HTML‑bestand lezen, het met XPath parseren en elementen vinden op hun CSS‑klasse—zonder externe tools.

Veel ontwikkelaars beginnen met het scrapen van een prijs‑element of een thumbnail‑afbeelding, maar ze struikelen vaak over hoe ze bestands‑I/O, XPath‑queries en CSS‑achtige selectors in één schone workflow kunnen combineren. Dit artikel loopt elke stap door, legt uit waarom elke API‑aanroep belangrijk is, en biedt een compleet, uitvoerbaar voorbeeld dat je kunt copy‑pasten in je project.

## Wat je zult leren

* Hoe je **read html file java** gebruikt met een moderne parser.
* Hoe je **parse html with xpath** toepast om elk knooppunt te vinden.
* Hoe je **find element by class** gebruikt met een CSS‑achtige selector.
* Hoe je **select element xpath** toepast en veilig het `src`‑attribuut extraheert.
* Veelvoorkomende valkuilen zoals ontbrekende namespaces, null‑knooppunten en codering‑problemen.

Je hebt alleen Java 17 of nieuwer nodig en de [HtmlUnit](https://htmlunit.sourceforge.io/)‑bibliotheek (of een vergelijkbare DOM‑implementatie). De concepten zijn even toepasbaar op Jsoup, Selenium of de ingebouwde `javax.xml`‑API’s.

## Vereisten

| Vereiste | Waarom het belangrijk is |
|----------|--------------------------|
| Java 17+ | Biedt `var` en verbeterde `Path`‑afhandeling. |
| HtmlUnit 2.70+ (of vergelijkbaar) | Levert `HtmlDocument`, `HtmlNode`, XPath en CSS‑selectorondersteuning in één pakket. |
| Basiskennis van HTML‑structuur | Helpt je nauwkeurige XPath‑ of CSS‑queries te maken. |

Als je de voorkeur geeft aan Jsoup, vervang je de `HtmlDocument`/`HtmlNode`‑aanroepen door `Jsoup.parse(...)` en pas je de selector‑syntaxis dienovereenkomstig aan—de kernideeën blijven hetzelfde.

## Stap 1: Lees het HTML‑bestand in Java

Voordat je iets kunt queryen, moet je het bestand laden in een DOM‑object. De volgende code maakt een `HtmlDocument` aan vanuit een lokaal bestandspad.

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

**Waarom dit belangrijk is:**  
Het lezen van het bestand als een string behoudt de oorspronkelijke codering en laat de parser werken met een in‑memory representatie. Het gebruik van `Files.readString` (beschikbaar sinds Java 11) vermijdt de boiler‑plate van `InputStreamReader`.

> **Pro tip:** Als de HTML een verklaarde charset heeft die verschilt van UTF‑8, lees dan eerst de bytes en laat de parser de codering detecteren:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Stap 2: Parse HTML met XPath om de prijs te vinden

XPath blinkt uit in het navigeren door hiërarchische structuren. Om een prijs te extraheren die is ingesloten in `<div class="price">…</div>`, gebruik je de volgende query.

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

**Uitleg:**  
* `//div[@class='price']` selecteert elk `<div>`‑element waarvan het `class`‑attribuut gelijk is aan `"price"`.  
* `evaluate(doc)` geeft een `NodeList` terug; we nemen het eerste item omdat we één prijs per pagina verwachten.  
* `getTextContent()` levert de ruwe tekst binnen het `<div>`‑element, die we trimmen om witruimte te verwijderen.

### Randgeval: meerdere klassen

Als het element meerdere klassen heeft, bv. `<div class="price highlighted">`, faalt de exacte overeenkomst. Gebruik in plaats daarvan de `contains`‑functie:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Stap 3: Vind de thumbnail‑afbeelding met een CSS‑stijl selector

Wanneer je **find element by class** moet gebruiken en tevens de afbeeldings‑URL wilt ophalen, is een CSS‑selector vaak beknopter dan XPath. HtmlUnit’s `querySelector` werkt zoals de browser‑functie `document.querySelector`.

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

**Waarom dit werkt:**  
* `"img.thumbnail"` matcht een `<img>`‑element dat de klasse `"thumbnail"` heeft.  
* `getAttribute("src")` geeft de exacte waarde van het `src`‑attribuut terug, wat het antwoord is op het **get image src**‑probleem.

### Wanneer de `src` relatief is

Als het `src`‑attribuut een relatieve URL is (`/images/thumb.jpg`), wil je waarschijnlijk een absolute URL voor verdere verwerking:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Stap 4: Combineer XPath‑ en CSS‑selectors in één workflow

Soms moet je **select element xpath** gebruiken voor een knooppunt dat niet gemakkelijk met CSS kan worden uitgedrukt, en vervolgens overschakelen naar CSS voor een kind‑element. Het volgende patroon demonstreert die hybride aanpak.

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

**Belangrijk inzicht:**  
*XPath* biedt krachtige hiërarchische targeting, terwijl *CSS‑selectors* uitblinken in snelle klasse‑gebaseerde opzoekingen. Door ze te mixen kun je beknopte, leesbare code schrijven zonder flexibiliteit op te offeren.

## Veelvoorkomende valkuilen en hoe ze te vermijden

| Probleem | Symptomen | Oplossing |
|----------|-----------|-----------|
| Null‑knooppunt geretourneerd | `priceNode` of `thumbnailImg` is `null` | Controleer of de HTML daadwerkelijk de klasse/attribuut bevat. Gebruik `contains(@class, '…')` voor waarden met meerdere klassen. |
| Verkeerde codering | Vervormde tekens in `priceNode.getTextContent()` | Lees het bestand met de juiste charset, of laat HtmlUnit automatisch detecteren. |
| Relatieve `src` | Output toont `/images/pic.jpg` in plaats van een volledige URL | Los op tegen de basis‑URL van het document met `new URL(base, relative)`. |
| Namespace‑conflicten (XML‑gebaseerde HTML) | XPath gooit `XPathExpressionException` | Registreer de HTML‑namespace of gebruik queries in de vorm `//*[local-name()='div']`. |

## Volledig, uitvoerbaar voorbeeld

Hieronder staat een zelfstandig programma dat je kunt compileren en uitvoeren met `javac`/`java`. Het demonstreert **read html file java**, **parse html with xpath**, **find element by class**, en **get image src**—alles in één stroom.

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

**Verwachte output (ervan uitgaande dat de voorbeeld‑HTML de relevante knooppunten bevat):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Als een van de knooppunten ontbreekt, print het programma een foutmelding naar `stderr`, waardoor debuggen eenvoudig is.

## Conclusie

Je weet nu hoe je **get image src** en **find element by class** in Java kunt uitvoeren door:

1. **Het HTML‑bestand lezen** (`read html file java`).
2. **De DOM parseren met XPath** (`parse html with xpath`).
3. **Knooppunten selecteren via CSS‑selectors** (`select element xpath` when

## Wat kun je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}