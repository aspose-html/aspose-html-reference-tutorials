---
category: general
date: 2026-12-19
description: Pobierz atrybut src obrazu w Javie, odczytując plik HTML, parsując go
  za pomocą XPath i wybierając element po klasie. Postępuj zgodnie z pełnym przewodnikiem
  krok po kroku.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: pl
lastmod: 2026-12-19
og_description: Szybko pobierz src obrazu w Javie. Ten tutorial pokazuje, jak odczytać
  plik HTML, sparsować go przy użyciu XPath i znaleźć elementy po klasie.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Pobierz src obrazu w Javie – pełny przewodnik po parsowaniu HTML i wybieraniu
  elementów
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
title: Pobierz src obrazu i znajdź element po klasie w Javie
url: /pl/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Pobierz src obrazu i znajdź element po klasie w Javie

Jeśli potrzebujesz **pobrać src obrazu** z strony HTML pracując w Javie, ten tutorial pokazuje dokładnie, jak to zrobić. Po zakończeniu przewodnika będziesz w stanie odczytać plik HTML, sparsować go przy użyciu XPath i znaleźć elementy po ich klasie CSS — bez konieczności używania zewnętrznych narzędzi.

Wielu programistów zaczyna od wyciągania elementu ceny lub miniatury obrazu, ale często napotykają trudności w połączeniu operacji I/O na plikach, zapytań XPath i selektorów w stylu CSS w jednym, czystym przepływie pracy. Ten artykuł przechodzi przez każdy krok, wyjaśnia, dlaczego każde wywołanie API ma znaczenie, i dostarcza kompletny, działający przykład, który możesz skopiować i wkleić do swojego projektu.

## Czego się nauczysz

* Jak **read html file java** przy użyciu nowoczesnego parsera.
* Jak **parse html with xpath** aby znaleźć dowolny węzeł.
* Jak **find element by class** przy użyciu selektora podobnego do CSS.
* Jak **select element xpath** i bezpiecznie wyodrębnić atrybut `src`.
* Typowe pułapki, takie jak brakujące przestrzenie nazw, nullowe węzły i problemy z kodowaniem.

Wystarczy Java 17 lub nowsza oraz biblioteka [HtmlUnit](https://htmlunit.sourceforge.io/) (lub dowolna kompatybilna implementacja DOM). Koncepcje mają zastosowanie równie dobrze do Jsoup, Selenium lub wbudowanych API `javax.xml`.

## Wymagania wstępne

| Requirement | Why it matters |
|-------------|----------------|
| Java 17+    | Zapewnia `var` oraz ulepszone obsługiwanie `Path`. |
| HtmlUnit 2.70+ (or similar) | Dostarcza `HtmlDocument`, `HtmlNode`, XPath oraz wsparcie dla selektorów CSS w jednym pakiecie. |
| Basic knowledge of HTML structure | Pomaga tworzyć dokładne zapytania XPath lub CSS. |

If you prefer Jsoup, replace the `HtmlDocument`/`HtmlNode` calls with `Jsoup.parse(...)` and adjust the selector syntax accordingly—the core ideas stay the same.

## Krok 1: Odczytaj plik HTML w Javie

Zanim będziesz mógł wykonać jakiekolwiek zapytanie, musisz załadować plik do obiektu DOM. Poniższy kod tworzy `HtmlDocument` z lokalnej ścieżki pliku.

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

**Why this matters:**  
Reading the file as a string preserves the original encoding and lets the parser work with an in‑memory representation. Using `Files.readString` (available since Java 11) avoids the boiler‑plate of `InputStreamReader`.

> **Pro tip:** If the HTML contains a declared charset different from UTF‑8, read the bytes first and let the parser detect the encoding:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Krok 2: Parsuj HTML przy użyciu XPath, aby znaleźć cenę

XPath excels at navigating hierarchical structures. To extract a price wrapped in `<div class="price">…</div>`, use the following query.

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

**Explanation:**  
* `//div[@class='price']` selects any `<div>` whose `class` attribute equals `"price"`.  
* `evaluate(doc)` returns a `NodeList`; we take the first item because we expect a single price per page.  
* `getTextContent()` returns the raw text inside the `<div>`, which we trim to remove whitespace.

### Przypadek szczególny: wiele klas

If the element has several classes, e.g. `<div class="price highlighted">`, the exact match fails. Use the `contains` function instead:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Krok 3: Znajdź miniaturę obrazu używając selektora w stylu CSS

When you need to **find element by class** and also retrieve the image URL, a CSS selector is often more concise than XPath. HtmlUnit’s `querySelector` works like the browser’s `document.querySelector`.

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

**Why this works:**  
* `"img.thumbnail"` matches an `<img>` element that has the class `"thumbnail"`.  
* `getAttribute("src")` returns the exact value of the `src` attribute, which is the answer to the **get image src** problem.

### Gdy `src` jest względny

If the `src` attribute is a relative URL (`/images/thumb.jpg`), you’ll probably want an absolute URL for downstream processing:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Krok 4: Połącz XPath i selektory CSS w jednym przepływie pracy

Sometimes you need to **select element xpath** for a node that isn’t easily expressed with CSS, then switch to CSS for a child element. The following pattern demonstrates that hybrid approach.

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

**Key takeaway:**  
*XPath* gives you powerful hierarchical targeting, while *CSS selectors* excel at quick class‑based lookups. Mixing them lets you write concise, readable code without sacrificing flexibility.

## Typowe pułapki i jak ich unikać

| Issue | Symptoms | Fix |
|-------|----------|-----|
| Null node returned | `priceNode` or `thumbnailImg` is `null` | Verify the HTML actually contains the class/attribute. Use `contains(@class, '…')` for multi‑class values. |
| Wrong encoding | Garbled characters in `priceNode.getTextContent()` | Read the file with the correct charset, or let HtmlUnit auto‑detect. |
| Relative `src` | Output shows `/images/pic.jpg` instead of a full URL | Resolve against the document’s base URL with `new URL(base, relative)`. |
| Namespace conflicts (XML‑based HTML) | XPath throws `XPathExpressionException` | Register the HTML namespace or use `//*[local-name()='div']` style queries. |

## Pełny, działający przykład

Below is a self‑contained program that you can compile and run with `javac`/`java`. It demonstrates **read html file java**, **parse html with xpath**, **find element by class**, and **get image src**—all in one flow.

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

**Expected output (assuming the sample HTML contains the relevant nodes):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

If either node is missing, the program prints an error message to `stderr`, making debugging straightforward.

## Zakończenie

Teraz wiesz, jak **pobrać src obrazu** i **znaleźć element po klasie** w Javie, wykonując:

1. **Reading the HTML file** (`read html file java`).
2. **Parsing the DOM with XPath** (`parse html with xpath`).
3. **Selecting nodes via CSS selectors** (`select element xpath` when

## Co powinieneś nauczyć się dalej?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Iteruj NodeList w Javie – Odczytaj HTML i Pobierz src obrazu](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java ładowanie pliku HTML – wybór elementu po klasie – Kompletny przewodnik How‑To](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [Jak uzyskać CSS z elementu HTML w Javie – Kompletny przewodnik](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}