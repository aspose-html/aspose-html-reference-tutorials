---
category: general
date: 2026-12-19
description: Get image src in Java by reading an HTML file, parsing with XPath, and
  selecting element by class. Follow a complete step‑by‑step guide.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: en
lastmod: 2026-12-19
og_description: Get image src in Java quickly. This tutorial shows how to read an
  HTML file, parse it with XPath, and find elements by class.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Get image src in Java – full guide to parse HTML and select elements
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
title: Get image src and find element by class in Java
url: /java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Get image src and find element by class in Java

If you need to **get image src** from an HTML page while working in Java, this tutorial shows you exactly how to do it. By the end of the guide you’ll be able to read an HTML file, parse it with XPath, and locate elements by their CSS class—no external tools required.

Many developers start by scraping a price element or a thumbnail image, but they often stumble over how to combine file I/O, XPath queries, and CSS‑style selectors in a single, clean workflow. This article walks through each step, explains why each API call matters, and provides a complete, runnable example you can copy‑paste into your project.

## What you’ll learn

* How to **read html file java** using a modern parser.
* How to **parse html with xpath** to locate any node.
* How to **find element by class** with a CSS‑like selector.
* How to **select element xpath** and safely extract the `src` attribute.
* Common pitfalls such as missing namespaces, null nodes, and encoding issues.

You only need Java 17 or newer and the [HtmlUnit](https://htmlunit.sourceforge.io/) library (or any compatible DOM implementation). The concepts apply equally to Jsoup, Selenium, or the built‑in `javax.xml` APIs.

## Prerequisites

| Requirement | Why it matters |
|-------------|----------------|
| Java 17+    | Provides `var` and improved `Path` handling. |
| HtmlUnit 2.70+ (or similar) | Supplies `HtmlDocument`, `HtmlNode`, XPath, and CSS‑selector support in one package. |
| Basic knowledge of HTML structure | Helps you craft accurate XPath or CSS queries. |

If you prefer Jsoup, replace the `HtmlDocument`/`HtmlNode` calls with `Jsoup.parse(...)` and adjust the selector syntax accordingly—the core ideas stay the same.

## Step 1: Read the HTML file in Java

Before you can query anything, you must load the file into a DOM object. The following code creates an `HtmlDocument` from a local file path.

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

## Step 2: Parse HTML with XPath to locate the price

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

### Edge case: multiple classes

If the element has several classes, e.g. `<div class="price highlighted">`, the exact match fails. Use the `contains` function instead:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Step 3: Find the thumbnail image using a CSS‑style selector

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

### When the `src` is relative

If the `src` attribute is a relative URL (`/images/thumb.jpg`), you’ll probably want an absolute URL for downstream processing:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Step 4: Combine XPath and CSS selectors in a single workflow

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

## Common pitfalls and how to avoid them

| Issue | Symptoms | Fix |
|-------|----------|-----|
| Null node returned | `priceNode` or `thumbnailImg` is `null` | Verify the HTML actually contains the class/attribute. Use `contains(@class, '…')` for multi‑class values. |
| Wrong encoding | Garbled characters in `priceNode.getTextContent()` | Read the file with the correct charset, or let HtmlUnit auto‑detect. |
| Relative `src` | Output shows `/images/pic.jpg` instead of a full URL | Resolve against the document’s base URL with `new URL(base, relative)`. |
| Namespace conflicts (XML‑based HTML) | XPath throws `XPathExpressionException` | Register the HTML namespace or use `//*[local-name()='div']` style queries. |

## Full, runnable example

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

## Conclusion

You now know how to **get image src** and **find element by class** in Java by:

1. **Reading the HTML file** (`read html file java`).
2. **Parsing the DOM with XPath** (`parse html with xpath`).
3. **Selecting nodes via CSS selectors** (`select element xpath` when


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}