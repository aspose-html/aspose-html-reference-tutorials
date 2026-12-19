---
category: general
date: 2026-12-19
description: Získejte src obrázku v Javě načtením HTML souboru, parsováním pomocí
  XPath a výběrem elementu podle třídy. Postupujte podle kompletního krok‑za‑krokem
  návodu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: cs
lastmod: 2026-12-19
og_description: Získejte src obrázku v Javě rychle. Tento tutoriál ukazuje, jak načíst
  HTML soubor, parsovat jej pomocí XPath a najít prvky podle třídy.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Získání src obrázku v Javě – kompletní průvodce parsováním HTML a výběrem
  elementů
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
title: Získat src obrázku a najít prvek podle třídy v Javě
url: /cs/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Získání src obrázku a vyhledání elementu podle třídy v Javě

Pokud potřebujete **získat src obrázku** z HTML stránky při práci v Javě, tento tutoriál vám přesně ukáže, jak na to. Na konci průvodce budete schopni načíst HTML soubor, parsovat jej pomocí XPath a najít elementy podle jejich CSS třídy — bez potřeby externích nástrojů.

Mnoho vývojářů začíná získáváním elementu s cenou nebo miniatury obrázku, ale často narazí na to, jak zkombinovat práci se soubory, XPath dotazy a CSS‑stylové selektory v jednom čistém workflow. Tento článek vás provede každým krokem, vysvětlí, proč je každé volání API důležité, a poskytne kompletní, spustitelný příklad, který můžete zkopírovat a vložit do svého projektu.

## Co se naučíte

* Jak **read html file java** pomocí moderního parseru.
* Jak **parse html with xpath** k nalezení libovolného uzlu.
* Jak **find element by class** pomocí CSS‑podobného selektoru.
* Jak **select element xpath** a bezpečně získat atribut `src`.
* Běžné úskalí jako chybějící jmenné prostory, null uzly a problémy s kódováním.

Stačí vám Java 17 nebo novější a knihovna [HtmlUnit](https://htmlunit.sourceforge.io/) (nebo jakákoliv kompatibilní implementace DOM). Koncepty platí stejně pro Jsoup, Selenium nebo vestavěné API `javax.xml`.

## Požadavky

| Požadavek | Proč je to důležité |
|-------------|----------------|
| Java 17+    | Poskytuje `var` a vylepšenou práci s `Path`. |
| HtmlUnit 2.70+ (or similar) | Poskytuje `HtmlDocument`, `HtmlNode`, XPath a podporu CSS‑selektorů v jednom balíčku. |
| Basic knowledge of HTML structure | Pomáhá vám vytvářet přesné XPath nebo CSS dotazy. |

Pokud dáváte přednost Jsoup, nahraďte volání `HtmlDocument`/`HtmlNode` za `Jsoup.parse(...)` a podle toho upravte syntaxi selektoru — základní myšlenky zůstávají stejné.

## Krok 1: Načtení HTML souboru v Javě

Než budete moci něco dotazovat, musíte načíst soubor do DOM objektu. Následující kód vytvoří `HtmlDocument` z lokální cesty k souboru.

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

**Proč je to důležité:**  
Načtení souboru jako řetězce zachovává původní kódování a umožňuje parseru pracovat s reprezentací v paměti. Použití `Files.readString` (k dispozici od Javy 11) eliminuje boiler‑plate kódu `InputStreamReader`.

> **Tip:** Pokud HTML obsahuje deklarované kódování odlišné od UTF‑8, nejprve načtěte bajty a nechte parser detekovat kódování:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Krok 2: Parsování HTML pomocí XPath pro nalezení ceny

XPath vyniká při navigaci hierarchických struktur. Pro získání ceny zabalené v `<div class="price">…</div>` použijte následující dotaz.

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

**Vysvětlení:**  
* `//div[@class='price']` vybírá jakýkoli `<div>`, jehož atribut `class` je roven `"price"`.  
* `evaluate(doc)` vrací `NodeList`; vezmeme první položku, protože očekáváme jednu cenu na stránce.  
* `getTextContent()` vrací surový text uvnitř `<div>`, který ořízneme, aby se odstranily mezery.

### Okrajový případ: více tříd

Pokud má element několik tříd, např. `<div class="price highlighted">`, přesná shoda selže. Použijte místo toho funkci `contains`:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Krok 3: Najděte miniaturu obrázku pomocí CSS‑stylového selektoru

Když potřebujete **find element by class** a zároveň získat URL obrázku, CSS selektor je často stručnější než XPath. `querySelector` v HtmlUnit funguje jako `document.querySelector` v prohlížeči.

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

**Proč to funguje:**  
* `"img.thumbnail"` odpovídá elementu `<img>`, který má třídu `"thumbnail"`.  
* `getAttribute("src")` vrací přesnou hodnotu atributu `src`, což je odpověď na problém **get image src**.

### Když je `src` relativní

Pokud je atribut `src` relativní URL (`/images/thumb.jpg`), pravděpodobně budete chtít absolutní URL pro další zpracování:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Krok 4: Kombinace XPath a CSS selektorů v jednom workflow

Někdy potřebujete **select element xpath** pro uzel, který není snadno vyjádřit pomocí CSS, a pak přepnout na CSS pro podřízený element. Následující vzor ukazuje tento hybridní přístup.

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

**Klíčová myšlenka:**  
*XPath* vám poskytuje výkonné hierarchické cílení, zatímco *CSS selektory* vynikají při rychlých vyhledáváních podle třídy. Kombinací obou můžete psát stručný, čitelný kód bez ztráty flexibility.

## Běžné úskalí a jak se jim vyhnout

| Problém | Příznaky | Řešení |
|-------|----------|-----|
| Vrácen null uzel | `priceNode` nebo `thumbnailImg` je `null` | Ověřte, že HTML skutečně obsahuje požadovanou třídu/atribut. Použijte `contains(@class, '…')` pro hodnoty s více třídami. |
| Špatné kódování | Poškozené znaky v `priceNode.getTextContent()` | Načtěte soubor se správným znakovým kódováním, nebo nechte HtmlUnit automaticky detekovat. |
| Relativní `src` | Výstup ukazuje `/images/pic.jpg` místo úplné URL | Vyřešte relativní cestu vůči základní URL dokumentu pomocí `new URL(base, relative)`. |
| Konflikty jmenných prostorů (HTML založené na XML) | XPath vyvolá `XPathExpressionException` | Zaregistrujte HTML jmenný prostor nebo použijte dotazy ve stylu `//*[local-name()='div']`. |

## Kompletní, spustitelný příklad

Níže je samostatný program, který můžete zkompilovat a spustit pomocí `javac`/`java`. Demonstruje **read html file java**, **parse html with xpath**, **find element by class** a **get image src** — vše v jednom toku.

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

**Očekávaný výstup (předpokládá se, že ukázkové HTML obsahuje požadované uzly):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Pokud některý uzel chybí, program vypíše chybovou zprávu na `stderr`, což usnadňuje ladění.

## Závěr

Nyní víte, jak **get image src** a **find element by class** v Javě pomocí:

1. **Načtení HTML souboru** (`read html file java`).
2. **Parsování DOM pomocí XPath** (`parse html with xpath`).
3. **Výběru uzlů pomocí CSS selektorů** (`select element xpath` when

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Iterovat NodeList v Javě – Načíst HTML a získat src obrázku](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java načíst html soubor – vybrat element podle třídy – Kompletní návod](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [Jak získat CSS z HTML elementu v Javě – Kompletní průvodce](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}