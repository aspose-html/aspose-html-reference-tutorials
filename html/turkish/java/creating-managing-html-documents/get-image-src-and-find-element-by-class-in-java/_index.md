---
category: general
date: 2026-12-19
description: HTML dosyasını okuyarak, XPath ile ayrıştırarak ve sınıfa göre öğeyi
  seçerek Java’da görüntü src’sini alın. Tam bir adım‑adım kılavuzu izleyin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: tr
lastmod: 2026-12-19
og_description: Java'da görüntü src'sini hızlıca alın. Bu öğreticide bir HTML dosyasını
  nasıl okuyacağınızı, XPath ile nasıl ayrıştıracağınızı ve sınıfa göre öğeleri nasıl
  bulacağınızı gösterir.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Java’da resim src’sini al – HTML’i ayrıştırma ve öğeleri seçme konusunda
  tam rehber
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
title: Java'da resim src'sini al ve sınıfa göre öğeyi bul
url: /tr/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da image src al ve sınıfa göre elementi bul

Java ile çalışırken bir HTML sayfasından **image src** almanız gerekiyorsa, bu öğretici tam olarak nasıl yapılacağını gösterir. Kılavuzun sonunda bir HTML dosyasını okuyabilecek, XPath ile ayrıştırabilecek ve CSS sınıflarına göre elementleri bulabilecek—harici araçlara ihtiyaç duymadan.

Birçok geliştirici, bir fiyat elementini ya da bir küçük resim (thumbnail) alarak işe başlar, ancak dosya I/O, XPath sorguları ve CSS‑stil seçicileri tek bir temiz iş akışında nasıl birleştireceklerini bulmakta zorlanırlar. Bu makale her adımı ayrıntılı olarak inceler, her API çağrısının neden önemli olduğunu açıklar ve projenize kopyalayıp yapıştırabileceğiniz tam, çalıştırılabilir bir örnek sunar.

## Öğrenecekleriniz

* **read html file java** modern bir ayrıştırıcı kullanarak nasıl okunur.
* **parse html with xpath** ile herhangi bir düğüm nasıl bulunur.
* **find element by class** CSS‑benzeri bir seçiciyle nasıl yapılır.
* **select element xpath** ve `src` özniteliğini güvenli bir şekilde nasıl çıkarırsınız.
* Eksik ad alanları, null düğümler ve kodlama sorunları gibi yaygın tuzaklar.

Java 17 veya daha yeni bir sürüm ve [HtmlUnit](https://htmlunit.sourceforge.io/) kütüphanesi (veya uyumlu bir DOM uygulaması) yeterlidir. Kavramlar Jsoup, Selenium veya yerleşik `javax.xml` API’leri için de aynı şekilde geçerlidir.

## Önkoşullar

| Requirement | Why it matters |
|-------------|----------------|
| Java 17+    | `var` ve geliştirilmiş `Path` işleme sağlar. |
| HtmlUnit 2.70+ (or similar) | `HtmlDocument`, `HtmlNode`, XPath ve CSS‑selector desteğini tek pakette sunar. |
| Basic knowledge of HTML structure | Doğru XPath veya CSS sorguları oluşturmanıza yardımcı olur. |

Jsoup tercih ederseniz, `HtmlDocument`/`HtmlNode` çağrılarını `Jsoup.parse(...)` ile değiştirin ve seçici sözdizimini buna göre ayarlayın—temel fikirler aynı kalır.

## Adım 1: HTML dosyasını Java’da okuyun

Herhangi bir sorgu yapmadan önce dosyayı bir DOM nesnesine yüklemeniz gerekir. Aşağıdaki kod, yerel bir dosya yolundan bir `HtmlDocument` oluşturur.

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

**Neden önemli:**  
Dosyayı bir dize olarak okumak, orijinal kodlamayı korur ve ayrıştırıcının bellekteki bir temsil ile çalışmasını sağlar. `Files.readString` (Java 11’den itibaren mevcut) kullanmak, `InputStreamReader` ile gelen gereksiz kod kalıbını ortadan kaldırır.

> **Pro ipucu:** HTML, UTF‑8’den farklı bir charset bildiriyorsa, önce baytları okuyun ve ayrıştırıcının kodlamayı algılamasına izin verin:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Adım 2: XPath ile HTML’i ayrıştırarak fiyatı bulun

XPath, hiyerarşik yapıları gezmede çok etkilidir. `<div class="price">…</div>` içinde sarılmış bir fiyatı çıkarmak için aşağıdaki sorguyu kullanın.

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

**Açıklama:**  
* `//div[@class='price']` `class` özniteliği `"price"` olan herhangi bir `<div>` seçer.  
* `evaluate(doc)` bir `NodeList` döndürür; sayfa başına tek bir fiyat beklediğimiz için ilk öğeyi alırız.  
* `getTextContent()` `<div>` içindeki ham metni verir; boşlukları temizlemek için `trim()` uygulanır.

### Kenar durumu: birden çok sınıf

Elementin birden fazla sınıfı varsa, ör. `<div class="price highlighted">`, tam eşleşme başarısız olur. Bunun yerine `contains` fonksiyonunu kullanın:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Adım 3: CSS‑stil seçiciyle küçük resmi bulun

**find element by class** yapmanız ve aynı zamanda resim URL’sini almanız gerektiğinde, bir CSS seçici genellikle XPath’tan daha özlü olur. HtmlUnit’ın `querySelector` işlevi, tarayıcının `document.querySelector` işlevi gibi çalışır.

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

**Neden çalışır:**  
* `"img.thumbnail"` sınıfı `"thumbnail"` olan bir `<img>` elementini eşleştirir.  
* `getAttribute("src")` `src` özniteliğinin tam değerini döndürür; bu da **get image src** sorununun cevabıdır.

### `src` göreceli olduğunda

`src` özniteliği göreceli bir URL (`/images/thumb.jpg`) ise, sonraki işlemler için mutlak bir URL elde etmek isteyebilirsiniz:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Adım 4: XPath ve CSS seçicileri tek bir iş akışında birleştirin

Bazen CSS ile kolayca ifade edilemeyen bir düğüm için **select element xpath** gerekir, ardından bir alt öğe için CSS’ye geçilir. Aşağıdaki desen bu hibrit yaklaşımı gösterir.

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

**Temel çıkarım:**  
*XPath* güçlü hiyerarşik hedefleme sağlar, *CSS selectors* ise sınıf‑bazlı hızlı aramalarda üstündür. İkisini karıştırmak, esnekliği kaybetmeden özlü ve okunabilir kod yazmanıza olanak tanır.

## Yaygın tuzaklar ve nasıl önlenir

| Issue | Symptoms | Fix |
|-------|----------|-----|
| Null node returned | `priceNode` veya `thumbnailImg` `null` | HTML’nin gerçekten ilgili sınıf/özniteliği içerdiğini doğrulayın. Çoklu sınıf değerleri için `contains(@class, '…')` kullanın. |
| Wrong encoding | `priceNode.getTextContent()` içinde bozuk karakterler | Dosyayı doğru charset ile okuyun veya HtmlUnit’ın otomatik algılamasına bırakın. |
| Relative `src` | Çıktı `/images/pic.jpg` yerine tam URL göstermez | `new URL(base, relative)` ile belgenin temel URL’sine göre çözümleyin. |
| Namespace conflicts (XML‑based HTML) | XPath `XPathExpressionException` fırlatır | HTML ad alanını kaydedin veya `//*[local-name()='div']` tarzı sorgular kullanın. |

## Tam, çalıştırılabilir örnek

Aşağıda, `javac`/`java` ile derleyip çalıştırabileceğiniz, **read html file java**, **parse html with xpath**, **find element by class** ve **get image src** işlemlerini tek bir akışta gösteren bağımsız bir program yer alıyor.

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

**Beklenen çıktı (örnek HTML ilgili düğümleri içeriyorsa):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Herhangi bir düğüm eksikse, program `stderr`e bir hata mesajı yazar; bu da hata ayıklamayı basitleştirir.

## Sonuç

Artık **get image src** ve **find element by class** işlemlerini Java’da şu adımlarla yapabilirsiniz:

1. **HTML dosyasını okuyun** (`read html file java`).
2. **DOM’u XPath ile ayrıştırın** (`parse html with xpath`).
3. **CSS seçicileriyle düğümleri seçin** (`select element xpath` when

## Bir Sonraki Öğrenmeniz Gerekenler

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayalı olarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım‑adım açıklamalı tam çalışan kod örnekleri içerir.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}