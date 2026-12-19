---
category: general
date: 2026-12-19
description: Kép src lekérése Java-ban HTML-fájl beolvasásával, XPath-szel történő
  feldolgozással és osztály alapján történő elem kiválasztással. Kövesse a teljes
  lépésről‑lépésre útmutatót.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: hu
lastmod: 2026-12-19
og_description: Gyorsan szerezd meg a kép src attribútumát Java-ban. Ez a bemutató
  megmutatja, hogyan olvass be egy HTML fájlt, parse-olod XPath-szel, és találj elemeket
  osztály szerint.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Kép src lekérése Java-ban – teljes útmutató HTML feldolgozásához és elemek
  kiválasztásához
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
title: Kép src lekérése és elem keresése osztály szerint Java-ban
url: /hu/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Kép src lekérése és elem keresése osztály alapján Java-ban

Ha Java-ban dolgozva szeretnél **get image src** egy HTML oldalról, ez a tutorial pontosan megmutatja, hogyan teheted ezt. A útmutató végére képes leszel HTML fájlt beolvasni, XPath-szel feldolgozni, és elemeket megtalálni CSS osztályuk alapján – külső eszközök nélkül.

Sok fejlesztő a ár vagy egy miniatűr kép elemének kigyűjtésével kezdi, de gyakran elakadnak abban, hogyan kombinálják a fájl‑I/O‑t, az XPath lekérdezéseket és a CSS‑stílusú szelektorokat egy tiszta munkafolyamatban. Ez a cikk lépésről‑lépésre végigvezet, elmagyarázza, miért fontos minden API‑hívás, és egy teljes, futtatható példát ad, amit egyszerűen beilleszthetsz a projektedbe.

## Mit fogsz megtanulni

* Hogyan **read html file java** egy modern parserrel.
* Hogyan **parse html with xpath** a bármely csomópont megtalálásához.
* Hogyan **find element by class** egy CSS‑szerű selectorral.
* Hogyan **select element xpath** és biztonságosan kinyerni a `src` attribútumot.
* Gyakori buktatók, mint hiányzó névtér, null csomópontok és kódolási problémák.

Csak Java 17 vagy újabb, valamint a [HtmlUnit](https://htmlunit.sourceforge.io/) könyvtár (vagy bármely kompatibilis DOM implementáció) szükséges. A koncepciók ugyanolyan jól alkalmazhatók Jsoup, Selenium vagy a beépített `javax.xml` API‑k esetén is.

## Előfeltételek

| Követelmény | Miért fontos |
|-------------|---------------|
| Java 17+    | `var` és fejlett `Path` kezelés biztosítja. |
| HtmlUnit 2.70+ (vagy hasonló) | `HtmlDocument`, `HtmlNode`, XPath és CSS‑selector támogatás egy csomagban. |
| Alapvető HTML struktúra ismerete | Segít pontos XPath vagy CSS lekérdezéseket írni. |

Ha inkább Jsoup‑ot használsz, cseréld le a `HtmlDocument`/`HtmlNode` hívásokat `Jsoup.parse(...)`‑ra, és igazítsd a selector szintaxist – a lényeges ötletek változatlanok maradnak.

## 1. lépés: HTML fájl beolvasása Java-ban

Mielőtt bármit lekérdeznél, be kell tölteni a fájlt egy DOM objektumba. Az alábbi kód egy `HtmlDocument`‑et hoz létre egy helyi fájl útvonalból.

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

**Miért fontos:**  
A fájl karakterláncként való beolvasása megőrzi az eredeti kódolást, és lehetővé teszi, hogy a parser egy memóriában lévő reprezentációval dolgozzon. A `Files.readString` (Java 11 óta elérhető) használata elkerüli az `InputStreamReader` körüli felesleges kódot.

> **Pro tip:** Ha a HTML deklarált karakterkészlete eltér az UTF‑8‑tól, először olvasd be a bájtokat, és hagyd, hogy a parser felismerje a kódolást:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## 2. lépés: HTML feldolgozása XPath-szel az ár megtalálásához

Az XPath kiválóan alkalmas hierarchikus struktúrák bejárására. Egy `<div class="price">…</div>` elemben lévő ár kinyeréséhez használd a következő lekérdezést.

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

**Magyarázat:**  
* `//div[@class='price']` bármely `<div>` elemet kiválaszt, amelynek a `class` attribútuma pontosan `"price"`.  
* `evaluate(doc)` egy `NodeList`‑et ad vissza; az első elemet vesszük, mivel egy oldalon általában csak egy ár van.  
* `getTextContent()` visszaadja a `<div>` belsejében lévő nyers szöveget, amelyet a felesleges szóközök eltávolítására `trim`‑elünk.

### Szélhelyzet: több osztály

Ha az elem több osztályt is tartalmaz, pl. `<div class="price highlighted">`, a pontos egyezés nem működik. Használd a `contains` függvényt helyette:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## 3. lépés: Miniatűr kép megtalálása CSS‑stílusú selectorral

Amikor **find element by class**-ra van szükséged, és egyben le is akarod kérni a kép URL‑jét, egy CSS selector gyakran tömörebb, mint az XPath. A HtmlUnit `querySelector`‑je úgy működik, mint a böngésző `document.querySelector`.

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

**Miért működik ez:**  
* `"img.thumbnail"` olyan `<img>` elemet talál, amelynek a `"thumbnail"` osztálya van.  
* `getAttribute("src")` visszaadja a `src` attribútum pontos értékét, ami a **get image src** feladat megoldása.

### Amikor a `src` relatív

Ha a `src` attribútum relatív URL (`/images/thumb.jpg`), valószínűleg abszolút URL‑re lesz szükséged a további feldolgozáshoz:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## 4. lépés: XPath és CSS selectorok kombinálása egy munkafolyamatban

Néha szükség van **select element xpath**‑re egy olyan csomóponthoz, amelyet nehéz CSS‑sel kifejezni, majd a gyermek elemhez CSS‑t használni. Az alábbi minta bemutatja ezt a hibrid megközelítést.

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

**Fő tanulság:**  
*XPath* erőteljes hierarchikus célzást biztosít, míg a *CSS selectorok* gyors osztály‑alapú keresésben jeleskednek. Kombinálásukkal tömör, olvasható kódot írhatsz anélkül, hogy feláldoznád a rugalmasságot.

## Gyakori buktatók és elkerülésük módjai

| Probléma | Tünetek | Megoldás |
|----------|---------|----------|
| Null node returned | `priceNode` vagy `thumbnailImg` `null` | Ellenőrizd, hogy a HTML valóban tartalmazza-e az adott osztályt/attribútumot. Használd a `contains(@class, '…')`‑t több‑osztályos értékekhez. |
| Wrong encoding | Torz karakterek a `priceNode.getTextContent()`‑ben | Olvasd be a fájlt a megfelelő karakterkészlettel, vagy hagyd, hogy a HtmlUnit automatikusan felismerje. |
| Relative `src` | A kimenet `/images/pic.jpg` helyett csak relatív útvonalat mutat | Oldd fel a dokumentum alap‑URL‑jével a `new URL(base, relative)` segítségével. |
| Namespace conflicts (XML‑based HTML) | XPath `XPathExpressionException`‑t dob | Regisztráld a HTML névteret, vagy használj `//*[local-name()='div']` típusú lekérdezéseket. |

## Teljes, futtatható példa

Az alábbi önálló programot lefordíthatod és futtathatod `javac`/`java`‑val. Bemutatja a **read html file java**, **parse html with xpath**, **find element by class** és **get image src** folyamatot egyetlen áramlásban.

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

**Várt kimenet (feltételezve, hogy a minta HTML tartalmazza a szükséges csomópontokat):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Ha bármelyik csomópont hiányzik, a program hibajelzést ír a `stderr`‑re, így a hibakeresés egyszerű.

## Összegzés

Most már tudod, hogyan **get image src** és **find element by class** Java‑ban a következő lépések szerint:

1. **HTML fájl beolvasása** (`read html file java`).
2. **DOM feldolgozása XPath‑szel** (`parse html with xpath`).
3. **Csomópontok kiválasztása CSS selectorokkal** (`select element xpath` when

## Mit érdemes következőként tanulni?

A következő tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépés‑ről‑lépésre magyarázatokkal, hogy segítsenek további API‑funkciók elsajátításában és alternatív megvalósítási megközelítések felfedezésében saját projektjeidben.

- [NodeList Java iterálása – HTML olvasása és Kép src lekérése](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java HTML fájl betöltése – elem kiválasztása osztály alapján – Teljes útmutató](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [CSS lekérése HTML elemből Java-ban – Teljes útmutató](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}